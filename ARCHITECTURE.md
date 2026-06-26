# Project Architecture: Prophet Forecasting & Portfolio Optimisation

This document provides a comprehensive overview of the system architecture, pipeline data flow, component implementation details, database schema, and deployment configuration for the **Prophet Forecasting and Portfolio Optimisation** project.

---

## 1. System Overview

The system is an end-to-end, automated machine learning and quantitative finance pipeline. It operates as a daily scheduled batch job that forecasts next-day stock prices and computes an optimal portfolio allocation. 

The core objectives of the system are:
1. **Predictive Modeling**: Forecast the next-day closing price for a basket of assets using **Meta Prophet**, a robust time-series forecasting model that incorporates seasonality, trends, and US stock exchange trading holidays.
2. **Quantitative Optimisation**: Apply **Markowitz Modern Portfolio Theory (MPT)** to find the optimal risk-adjusted portfolio weights (Mean-Variance Optimisation) using the forecasted returns as expected returns, constrained by predefined allocation boundaries.
3. **Data Persistence**: Store daily execution runs, forecasts, historical context, and optimal weights in a central **Supabase (PostgreSQL)** database.
4. **Interactive Visualisation**: Serve a **Streamlit Dashboard** that visualises portfolio allocations, price trends, and historical prediction accuracy.

```mermaid
graph TD
    subgraph Data Acquisition & Processing
        A[yfinance API] -->|Historical Stock Prices| B[extractor.py]
        B -->|Raw DataFrames| C[processor.py]
        C -->|Aligned & Normalised Data| D[Clean Dataset]
    end

    subgraph Machine Learning & Forecasting
        D -->|Price Series| E[model.py: ProphetModel]
        F[pandas-market-calendars] -->|US Trading Holidays| E
        E -->|Next-Day Price & Return Forecasts| G[Predictions]
    end

    subgraph Portfolio Optimisation
        G -->|Expected Returns| H[optimiser.py: SciPy SLSQP]
        D -->|Historical Returns Covariance| H
        H -->|Optimal Portfolio Weights| I[Optimal Allocation]
    end

    subgraph Data Persistence & Serving
        I -->|Structured JSON/Rows| J[database.py]
        G -->|Structured JSON/Rows| J
        J -->|Insert Rows| K[(Supabase PostgreSQL)]
        K -->|Query Table| L[streamlit_app.py]
        L -->|Interactive Charts| M[Streamlit Web UI]
    end
```

---

## 2. Pipeline Data Flow

The pipeline executes sequentially, either programmatically or via the command-line interface (`src/main.py`). The step-by-step execution flow is detailed below:

### Step 1: Historical Data Extraction (`src/extractor.py`)
- The pipeline fetches historical stock price data for the tickers defined in `src/settings.py` (e.g., `AAPL`, `MSFT`, `NVDA`, etc.) using the `yfinance` library.
- The default historical window starts from a configurable date (e.g., `2024-01-01`) up to the current date.
- For each ticker, the raw price series is trimmed to the `Close` price, renamed to `Price`, and daily percentage changes are computed to generate a `Returns` column.

### Step 2: Preprocessing and Alignment (`src/processor.py`)
- Different stocks might have slightly mismatched trading histories due to listing dates or data anomalies.
- `preprocess_data` aligns all ticker DataFrames by identifying the intersection of common trading dates across the entire basket. This ensures that the historical covariance calculations in the optimizer are mathematically sound.

### Step 3: Prophet Forecasting (`src/model.py`)
- The `ProphetModel` class handles fitting and forecasting for each asset.
- To prevent seasonality distortion from non-trading days (weekends and market holidays), the model dynamically queries the New York Stock Exchange (NYSE/XNYS) calendar using `pandas-market-calendars` to construct a custom US trading holidays DataFrame.
- A separate Prophet model is instantiated and fit for each asset's historical price series.
- The model generates a one-step-ahead price prediction ($\hat{y}_{t+1}$) for the next trading day.
- The **predicted return** ($R_{p}$) is calculated as:
  $$R_{p} = \frac{\text{Predicted Price}_{t+1} - \text{Actual Price}_{t}}{\text{Actual Price}_{t}}$$

### Step 4: Portfolio Optimisation (`src/optimiser.py`)
- Uses **Mean-Variance Optimisation** to determine optimal asset allocation.
- The historical covariance matrix ($\Sigma$) is computed from the last 252 trading days (~1 year) of aligned daily returns to represent asset risk and correlations.
- The predicted returns from Prophet are used as the expected return vector ($\mu$).
- The optimisation problem is formulated to maximise the risk-adjusted return (or minimise the negative utility):
  $$\text{Maximise: } U(w) = \mu^T w - \frac{\lambda}{2} (w^T \Sigma w)$$
  Where:
  - $w$ is the vector of portfolio weights.
  - $\Sigma$ is the covariance matrix of returns.
  - $\lambda$ is the risk-aversion parameter (higher values penalise risk/volatility more heavily).
- **Constraints & Bounds**:
  - **Budget Constraint**: Weights must sum to 1.0 ($\sum w_i = 1$).
  - **Allocation Bounds**: Each asset is bounded between `MINIMUM_ALLOCATION` (default: 5% to ensure diversification) and `MAXIMUM_ALLOCATION` (default: 100%).
- The optimization is solved numerically using **Sequential Least Squares Quadratic Programming (SLSQP)** via `scipy.optimize.minimize`.

### Step 5: Database Insertion (`src/database.py`)
- Once predictions and optimal weights are computed, the runner formats the results into flat database rows (one row per ticker).
- To preserve context for the Streamlit dashboard, a 30-day historical trailing window of actual prices is serialized as JSON and saved alongside the predictions.
- The rows are committed to Supabase via its Python client.

### Step 6: Streamlit Dashboard Serving (`src/streamlit_app.py`)
- The dashboard serves as the user-facing presentation layer.
- It pulls historical runs from the Supabase database, orders them by execution date, and allows users to:
  - Select a specific historical run date.
  - View the optimal portfolio allocation in an interactive Plotly donut/pie chart.
  - Inspect predictions, expected returns, and actual prices in formatted tables.
  - Analyze price trends (predicted vs. actual) and review metrics like Mean Absolute Error (MAE) and percentage error over time.

---

## 3. Component Deep-Dives

### 3.1. Settings Configuration (`src/settings.py`)
Centralised configuration management. Key parameters include:
* `PORTFOLIO_TICKERS`: The default list of stock tickers to monitor.
* `MINIMUM_ALLOCATION`: Enforces a floor (e.g., `0.05`) to prevent the optimizer from completely zeroing out assets, maintaining a baseline level of diversification.
* `RISK_AVERSION`: The $\lambda$ parameter. A higher value (e.g. `5`) makes the portfolio highly sensitive to covariance (volatility), leading to a safer, lower-variance allocation.
* `PROPHET_PARAMS`: Prophet configuration settings (e.g., disabling daily seasonality which is irrelevant for daily closing prices, while keeping weekly and yearly seasonality active).

### 3.2. Database Connector (`src/database.py`)
Manages connections to Supabase.
* Uses environment variables `SUPABASE_URL` and `SUPABASE_KEY`.
* Handles batch insertions of structured dicts representing the run results.
* Handles data type conversions (e.g., converting dates and floats into JSON-compatible formats).

### 3.3. Forecasting Module (`src/model.py`)
A wrapper around Meta's Prophet library.
* **Holiday Normalisation**: Maps standard US holiday names to clean, lowercase identifiers and sets a symmetric window (`lower_window=-1, upper_window=1`) to account for market effects immediately before and after holidays.
* **NYSE Calendar Integration**: Programmatically queries the `XNYS` exchange calendar so that the model understands exactly when markets were closed, preventing artificial trend drops or gaps in the time-series forecasting.

### 3.4. Optimiser Module (`src/optimiser.py`)
Encapsulates the mathematical optimization.
* **Covariance Calculation**: Automatically lookbacks over a configurable window (default: 252 trading days) to capture recent correlations, dropping older data that might no longer reflect current market regimes.
* **SLSQP Optimizer**: Utilises SciPy's SLSQP implementation, which is highly efficient for constrained quadratic optimization problems.

---

## 4. Database Schema

The persistence layer uses a single Supabase table named `stock_optimisation_store`. Below is the exact SQL definition to recreate this table, including recommended indexes to optimize dashboard query performance.

```sql
-- Create the main table for storing daily runs
create table stock_optimisation_store (
    id uuid primary key default gen_random_uuid(),
    created_at timestamptz default now() not null,
    as_of_date date not null,
    ticker text not null,
    predicted_price double precision not null,
    predicted_return double precision not null,
    actual_prices_last_month jsonb not null,
    portfolio_weight double precision not null
);

-- Comments for documentation
comment on table stock_optimisation_store is 'Stores daily Prophet stock predictions and Markowitz portfolio weights.';
comment on column stock_optimisation_store.as_of_date is 'The date the optimization run was performed.';
comment on column stock_optimisation_store.actual_prices_last_month is 'Serialized JSON array of the past 30 days of actual stock prices for trend analysis.';

-- Create indexes for fast dashboard retrieval and sorting
create index idx_stock_optimisation_as_of_date 
    on stock_optimisation_store (as_of_date desc);

create index idx_stock_optimisation_ticker_date 
    on stock_optimisation_store (ticker, as_of_date desc);

-- Enforce uniqueness of ticker per run date to maintain data integrity
create unique constraint unique_ticker_per_run_date 
    on stock_optimisation_store (as_of_date, ticker);
```

---

## 5. Deployment and Automation Architecture

The production pipeline is designed to be fully automated, self-healing, and low-maintenance.

```
+-------------------------------------------------------------+
|                       Hostinger VPS                         |
|                                                             |
|  +------------------+    Daily 9 AM    +-----------------+  |
|  |   Systemd Timer  | ---------------> |  Python Runner  |  |
|  |   (Cron Job)     |                  |  (src/main.py)  |  |
|  +------------------+                  +-----------------+  |
|                                                 |           |
|                                                 v           |
|  +------------------+                  +-----------------+  |
|  |  Streamlit App   | <--------------- |  Supabase Cloud |  |
|  |  (Port 8501)     |    Reads Data    |  (PostgreSQL)   |  |
|  +------------------+                  +-----------------+  |
+-------------------------------------------------------------+
```

### 5.1. Daily Automation (Cron / Systemd)
To ensure the portfolio is updated before the US market opens, the pipeline runs every morning at **9:00 AM UTC** on a Hostinger VPS. This is typically configured using a Systemd service and timer (preferred over standard cron for better logging and status tracking):

**Systemd Service File (`/etc/systemd/system/portfolio-run.service`):**
```ini
[Unit]
Description=Run Portfolio Optimisation Pipeline
After=network.target

[Service]
Type=oneshot
WorkingDirectory=/root/Prophet-Forecasting-For-Portfolio-Optimisation
EnvironmentFile=/root/Prophet-Forecasting-For-Portfolio-Optimisation/.env
ExecStart=/root/.local/bin/poetry run python -m src.main
User=root
```

**Systemd Timer File (`/etc/systemd/system/portfolio-run.timer`):**
```ini
[Unit]
Description=Run Portfolio Optimisation Daily

[Timer]
OnCalendar=*-*-* 09:00:00 UTC
Persistent=true

[Install]
WantedBy=timers.target
```

### 5.2. Streamlit Dashboard Hosting
The Streamlit application runs as a background daemon, managed by Systemd to ensure it automatically restarts if it crashes or if the server reboots.

**Streamlit Service File (`/etc/systemd/system/streamlit-app.service`):**
```ini
[Unit]
Description=Streamlit Dashboard Daemon
After=network.target

[Service]
User=root
WorkingDirectory=/root/Prophet-Forecasting-For-Portfolio-Optimisation
EnvironmentFile=/root/Prophet-Forecasting-For-Portfolio-Optimisation/.env
ExecStart=/root/.local/bin/poetry run streamlit run src/streamlit_app.py --server.port 8501 --server.address 0.0.0.0
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### 5.3. Deployment Automation Script (`scripts/deploy.sh`)
The deployment script provides a simple, one-command mechanism to pull code changes, update dependencies, and restart the dashboard:
1. Navigates to the repository path.
2. Performs a `git pull` to fetch the latest changes.
3. Checks if `pyproject.toml` has been modified, and if so, runs `poetry install` to update the virtual environment.
4. Restarts the Systemd `streamlit-app.service` to apply changes.
