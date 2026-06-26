# Prophet Forecasting for Portfolio Optimisation

[![Python Version](https://img.shields.io/badge/python-3.12%2B-blue.svg)](https://www.python.org/)
[![Poetry](https://img.shields.io/badge/dependency--manager-poetry-blueviolet.svg)](https://python-poetry.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

An end-to-end, automated machine learning and quantitative finance pipeline. This project forecasts stock and asset prices using the **Facebook/Meta Prophet** time series forecasting model, then applies **Markowitz Mean-Variance Portfolio Optimisation** (Modern Portfolio Theory) to calculate and recommend optimal portfolio weights based on those forecasts.

---

## 📋 Table of Contents
1. [Project Overview](#-project-overview)
2. [Architecture & Pipeline Workflow](#-architecture--pipeline-workflow)
3. [Repository Structure](#-repository-structure)
4. [Installation & Setup](#-installation--setup)
5. [Database Configuration (Supabase)](#-database-configuration-supabase)
6. [Usage Guide](#-usage-guide)
7. [Testing, Formatting & Quality Assurance](#-testing-formatting--quality-assurance)
8. [Deployment & Automation](#-deployment--automation)
9. [Detailed Technical Architecture](#-detailed-technical-architecture)

---

## 🔍 Project Overview

This project provides an automated, data-driven approach to portfolio management:
* **Prophet Forecasting**: Combines trend, weekly/yearly seasonality, and stock exchange trading holidays to predict next-day asset prices.
* **Markowitz Optimisation**: Solves a constrained quadratic optimization problem using the forecasted returns and the historical covariance matrix to find the optimal allocation weights.
* **Supabase Integration**: Persists the daily forecasts, weights, and historical context for tracking and analysis.
* **Streamlit Dashboard**: A beautiful, interactive dashboard that displays optimal allocations, price predictions, and historical accuracy metrics.

> [!NOTE]  
> This repository is for illustrative, educational, and research purposes only. It is **not** financial advice.

* **Live Application**: This project is hosted on a Hostinger VPS, runs every morning at 9am UTC and is accessible at [portfolio-optimisation.com](https://portfolio-optimisation.com)
* **Presentation Slides**: Accompanied by interactive slides [here](https://gamma.app/docs/Prophet-Forecasting-for-Portfolio-Optimisation-7qsgynwy1h5x3it).

---

## ⚙️ Architecture & Pipeline Workflow

The daily pipeline follows this sequential execution flow:

```
[ Historical Data Extraction (yfinance) ]
                  │
                  ▼
[ Data Preprocessing & Date Alignment ]
                  │
                  ▼
[ Prophet Model Training (incorporating trading holidays) ]
                  │
                  ▼
[ Next-Day Price & Return Forecasting ]
                  │
                  ▼
[ Markowitz Mean-Variance Portfolio Optimisation ]
                  │
                  ▼
[ Save Results to Supabase PostgreSQL Database ]
                  │
                  ▼
[ Serve Interactive Streamlit Dashboard ]
```

For a rigorous, mathematical and architectural explanation of each stage, please see [ARCHITECTURE.md](file:///Users/ten/Documents/Portfolio-Optimisation/ARCHITECTURE.md).

---

## 📁 Repository Structure

```
Portfolio-Optimisation/
├── .gitignore                   # Git ignore configurations for Python, Poetry, and IDEs
├── ARCHITECTURE.md              # Detailed system architecture, mathematics, and diagrams
├── Makefile                     # Task runner for installation, testing, and execution
├── pyproject.toml               # Poetry configuration, dependencies, and linter settings
├── README.md                    # Main project documentation (this file)
├── scripts/
│   └── deploy.sh                # Deployment bash script for VPS synchronization
├── src/
│   ├── __init__.py              # Package initializer
│   ├── database.py              # Supabase connector and database writer
│   ├── extractor.py             # Downloads and processes stock prices from yfinance
│   ├── main.py                  # Main CLI entry point to run the daily pipeline
│   ├── model.py                 # Prophet model class and trading holiday extractor
│   ├── optimiser.py             # Markowitz portfolio optimizer (SLSQP solver)
│   ├── processor.py             # Data alignment, serialization, and window utilities
│   ├── settings.py              # Pipeline configurations and hyperparameters
│   └── streamlit_app.py         # Dashboard web application using Altair/Plotly
└── tests/                       # Complete unit test suite mirroring the src modules
    ├── __init__.py
    ├── test_database.py
    ├── test_extractor.py
    ├── test_model.py
    ├── test_optimiser.py
    └── test_processor.py
```

---

## 🛠️ Installation & Setup

### Prerequisites
* **Python 3.12+**: We recommend managing Python versions using [pyenv](https://github.com/pyenv/pyenv).
* **Poetry**: Used for dependency management and virtual environments. Installation instructions can be found [here](https://python-poetry.org/docs/#installation).

### Step-by-Step Setup

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/yourusername/Portfolio-Optimisation.git
   cd Portfolio-Optimisation
   ```

2. **Install Dependencies**:
   You can install dependencies automatically using the `Makefile`:
   ```bash
   make install-dev
   ```
   Or manually via Poetry:
   ```bash
   poetry install
   ```

3. **Configure Environment Variables**:
   Create a `.env` file in the root directory and populate it with your Supabase credentials:
   ```env
   SUPABASE_URL="https://your-project-id.supabase.co"
   SUPABASE_KEY="your-supabase-anon-or-service-role-key"
   ```

---

## 🗄️ Database Configuration (Supabase)

To store the pipeline's output, you must set up a table named `stock_optimisation_store` in your Supabase PostgreSQL database. 

Run the following SQL script in the **Supabase SQL Editor**:

```sql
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

-- Indexes for optimal performance
create index idx_stock_opt_date on stock_optimisation_store(as_of_date desc);
create index idx_stock_opt_ticker_date on stock_optimisation_store(ticker, as_of_date desc);

-- Prevent duplicate entries for the same stock on the same date
create unique constraint unique_ticker_per_run_date on stock_optimisation_store(as_of_date, ticker);
```

---

## 🚀 Usage Guide

### 1. Configure Settings
You can customize the execution behavior by editing `src/settings.py`:
* **Tickers**: Modify `PORTFOLIO_TICKERS` to change the stock basket.
* **Risk Parameters**: Change `RISK_AVERSION` (higher numbers penalize risk more, shifting weight to low-volatility assets) or `MINIMUM_ALLOCATION` (forces minimum diversification, e.g., 5% per stock).
* **Prophet Hyperparameters**: Tune yearly/weekly seasonalities inside the `PROPHET_PARAMS` dictionary.

### 2. Run the Daily Pipeline
To execute the pipeline, extract historical data, generate forecasts, calculate optimal weights, and save the results to Supabase:
```bash
make run
```
Or manually using poetry:
```bash
poetry run python -m src.main
```

### 3. Run the Dashboard Locally
To launch the interactive dashboard on your local machine:
```bash
make dashboard
```
Or manually:
```bash
poetry run streamlit run src/streamlit_app.py
```
The dashboard will start and be accessible in your browser at `http://localhost:8501`.

### 4. Programmatic Integration
You can import the core pipeline into external scripts or Jupyter notebooks:
```python
from src.main import run_optimisation

# Run optimization for a custom subset
results = run_optimisation(
    tickers=["AAPL", "MSFT", "GOOG"],
    start_date="2024-01-01",
    end_date="2024-12-31"
)

print("Optimal Weights:", results["weights"])
print("Next-Day Price Predictions:", results["predictions"])
```

---

## 🧪 Testing, Formatting & Quality Assurance

The codebase is fully typed and covered by unit tests. You can manage code quality using the `Makefile` task runner:

* **Run Linting**: Check code style using `ruff` and `black`:
  ```bash
  make lint
  ```
* **Auto-format Code**: Automatically fix style and import sorting:
  ```bash
  make format
  ```
* **Run Type Checks**: Validate types using `mypy`:
  ```bash
  make type-check
  ```
* **Run Unit Tests**: Execute the test suite with coverage reporting:
  ```bash
  make test
  ```
* **Full Suite**: Run format, lint, type check, and tests in sequence:
  ```bash
  make check
  ```

---

## 🌐 Deployment & Automation

For running in production, the pipeline is deployed to a Linux VPS (e.g., Hostinger) and automated using Systemd timers.

### Automatic Updates
The script [scripts/deploy.sh](file:///Users/ten/Documents/Portfolio-Optimisation/scripts/deploy.sh) is configured to automatically pull new code from GitHub, install dependencies if `pyproject.toml` changed, and restart the Streamlit dashboard:
```bash
bash scripts/deploy.sh
```

### Automation Services
For the exact Systemd configuration files (`portfolio-run.service`, `portfolio-run.timer`, and `streamlit-app.service`), please refer to the **Deployment and Automation** section in [ARCHITECTURE.md](file:///Users/ten/Documents/Portfolio-Optimisation/ARCHITECTURE.md).

---

## 📘 Detailed Technical Architecture

For a deep dive into the mathematical formulations of Markowitz portfolio optimization, the handling of trading calendars, and the details of data flow engineering, read the [ARCHITECTURE.md](file:///Users/ten/Documents/Portfolio-Optimisation/ARCHITECTURE.md) document.
