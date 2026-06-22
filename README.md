# NASDAQ-100 Trading Signal Decision-Support System — Database & Data Engineering

A relational-database-driven Buy/Hold/Sell signal system for NASDAQ-100 day traders, built for a real industry client (**Move Tickers**, a fictional SaaS company providing real-time market data and visualization tools) during Block D *"Data Science Lifecycle Management"* at Breda University of Applied Sciences (BUas).

> Original team repo: `BredaUniversityADSAI/2024-25-y1d-teamwork-group-5` (BUas student org, private). This repository is my personal portfolio copy, reorganized and documented to showcase my contribution.

## Overview

Move Tickers wanted to cut through the noise of real-time market data and give NASDAQ-100 traders a single, actionable signal — buy, hold, or sell — instead of forcing them to read dozens of conflicting indicators themselves. Our team ("Smart Trade Indicator") built the full lifecycle behind that signal: a relational database to store raw prices, engineered features and model outputs; a feature-engineering and modeling pipeline on top of it; and a deployed web app (Flask API + React dashboard) and desktop app that serve the result.

**My role:** I was the **data engineer** on the team — I owned the database design and build (60% of the team's database-creation task, the largest individual share) and was one of two people who set up the project's collaborative dev environment. Concretely, I designed and implemented the star-schema PostgreSQL database that the entire pipeline runs on, built the ETL that aggregates 100+ individual per-stock minute-level CSVs into multi-timeframe (1-minute/15-minute/1-hour/1-day) market data, and designed the key-value `fact_features` table that lets the team store any number of engineered indicators without changing the schema. I also contributed to the final project proposal (20%) and final presentation (25%).

**Team:** Jeroen Brouwer, Erik Hrina, Asma Moghimi, Hai Anh Nguyen — Group 5, BUas Applied Data Science & AI, Year 1, Block D (May–Jul 2025).

## Architecture

```mermaid
flowchart LR
    A[100+ per-ticker minute CSVs<br/>NASDAQ-100] -->|aggregation + cleaning| B[(Star-schema DB)]
    B --> C[dim_dates / dim_time_interval]
    B --> D[fact_market<br/>OHLCV by date + interval]
    D -->|feature engineering| E[fact_features<br/>key-value indicator store]
    E -->|model inference| F[fact_signals<br/>Buy/Hold/Sell + confidence]
    F --> G[Flask API]
    G --> H[React dashboard]
    G --> I[Desktop app]
```

## Database Design — My Core Contribution

I designed a star schema so that raw prices, engineered features and model predictions stay decoupled but fully traceable back to a single source row:

| Table | Type | Purpose |
|---|---|---|
| `dim_dates` | Dimension | Date/time broken into day, month, year, weekday, hour, minute — built once from the raw timestamps, reused everywhere |
| `dim_time_interval` | Dimension | The 4 supported timeframes: `1m`, `15m`, `1h`, `1d` |
| `dim_users` | Dimension | App users — hashed credentials, role field, for multi-user access |
| `fact_market` | Fact | OHLCV (open/high/low/close/volume) for every ticker, date and interval — the single source of truth all features and signals key off of |
| `fact_features` | Fact | Every engineered indicator stored as a `(market_data_id, feature_name, feature_value)` triple — a key-value/long format chosen specifically so new indicators can be added without an `ALTER TABLE` |
| `fact_signals` | Fact | Model's predicted signal, confidence score and (for backtesting) the actual outcome, linked back to `fact_market` |

**Design decisions I made and can speak to in an interview:**

- **Star schema over a single flat table** — keeps the raw market data, the (frequently-changing) feature set, and model outputs independently extensible, and avoids duplicating OHLCV data once per indicator.
- **Unpivoting features into key-value rows** (`fact_features`) instead of one column per indicator — the team added/removed indicators constantly during feature-engineering experiments (order blocks, RSI, MACD, etc.), so a wide table would have meant a schema migration every time. The long format absorbs that churn for free.
- **`market_data_id` as the join key everywhere** — every feature and every signal links back to the exact `fact_market` row it was computed from, so any prediction is fully traceable to the raw price data behind it.
- **Staging tables + date normalization** — per-ticker CSVs came in with inconsistent timestamp formats; I staged them in temporary tables, normalized timestamps, then aggregated into `dim_dates`/`fact_market` to avoid duplicate or misaligned rows.
- **Security/privacy by design** — `dim_users` stores hashed passwords (never plaintext) and reads secrets from environment variables, not hard-coded config, in line with GDPR-minded design principles the team applied throughout.

## Key Results

**Final model (team-wide, I contributed the data layer it's trained on)**

| Metric | XGBoost (tuned, final) | Naive baseline | Random-guess baseline |
|---|---|---|---|
| Accuracy | **62%** | 52% | ~41% |
| Macro F1 | **0.46** | — | — |

Random Forest and XGBoost were essentially tied under cross-validation (mean accuracy 0.463 vs 0.462), but XGBoost was chosen for deployment after hyperparameter tuning. The model is strong on the "Buy" class (92% recall) but weak on the minority "Hold" class (10% recall) — a class-imbalance limitation the team documented rather than hid.

**Backtesting (via the `backtesting` library, on top of my `fact_market`/`fact_signals` tables)**

| Metric | Best observed |
|---|---|
| Return | 100.56% (on simulated $1,000,000 capital) |
| Sharpe ratio | 1.95 |
| Win rate | 65–72% across scenarios |
| Worst drawdown | -13.85% |

Lower commission rates and a 0.03 stop-loss / 0.06–0.08 take-profit band consistently produced the best risk-adjusted results.

## Feature Engineering (consumed by `fact_features`)

The team engineered both "smart money" trading-floor concepts and classic technical indicators, all of which land in my key-value feature table:

- **Smart money concepts:** order blocks, breaker blocks, liquidity zones, fair value gaps, breaks of structure
- **Traditional indicators:** Simple Moving Averages (60/100/200), RSI (+ divergence detection), MACD (+ signal line, histogram), support/resistance via local maxima/minima
- **Context features:** trading-session flag (pre-market / regular / after-hours)

## Methodology

1. **Project proposal** — defined the problem (NASDAQ-100 day traders overwhelmed by noisy, conflicting signals), success criteria (beat the ~33% random-guess accuracy for a 3-class problem), and data sources.
2. **Database design & ETL** *(my main contribution)* — designed the star schema, staged and cleaned 100+ per-ticker minute-level CSVs, aggregated into multi-timeframe market data, and built the pipeline that writes engineered features and model outputs back into the database.
3. **Feature engineering** — order blocks, breaker blocks, liquidity zones, fair value gaps, RSI/MACD/SMA, and trading-session flags, computed from `fact_market` and written to `fact_features`.
4. **Model development** — benchmarked Random Forest, XGBoost, LightGBM, 1D CNN, LSTM, CNN-LSTM, and Logistic Regression; selected XGBoost via cross-validation, manual/grid/random hyperparameter search, and feature-importance-based feature selection.
5. **Backtesting** — simple 80/20 split, expanding-window and rolling-window backtests, plus trade-simulation backtesting (cash size, commission, stop-loss/take-profit sweeps) to validate the model under realistic trading conditions.
6. **Deployment** — Flask REST API serving `fact_market`/`fact_signals` data, a React dashboard, and a separate desktop app (candlestick chart view), all containerized with Docker (`docker-compose` running the Flask + React services together).
7. **Engineering practices** — Poetry-managed environment, PEP8-compliant modular code (verified with `flake8`/`black`), structured logging, unit tests, and Agile delivery via a Trello board with weekly stand-ups.
8. **Legal & compliance** — a full GDPR / EU AI Act risk assessment covering the system's data handling and AI-Act risk category.

## Tech Stack

`PostgreSQL` · `SQL` · `Python` · `pandas` · `SQLAlchemy` · `scikit-learn` · `XGBoost` · `LightGBM` · `Keras` (CNN/LSTM) · `backtesting.py` · `Flask` + `Flask-SQLAlchemy` + `Flask-CORS` · `React` · `Docker` / `docker-compose` · `Poetry` · `flake8` · `black` · `pytest`

## Repository Structure

```
.
├── README.md
├── requirements.txt
├── database/
│   ├── schema.sql                  # star-schema DDL: dim_dates, dim_time_interval, dim_users, fact_market, fact_features, fact_signals
│   ├── schema_diagram.png
│   └── preprocessing.ipynb         # ETL: per-ticker CSVs -> staged -> aggregated -> star schema
├── notebooks/
│   ├── feature_engineering.ipynb
│   └── model_development_and_backtesting.ipynb
├── backend/                        # Flask API reading from the database
│   ├── run.py
│   ├── config.py
│   ├── app/
│   └── Dockerfile
├── docs/
│   ├── project_proposal.pdf
│   └── feature_engineering_notes.md
└── results/
    └── backtest_results.csv
```

## Limitations

- The model's recall on the minority "Hold" class is low (10%) — sample-weighting attempts to fix this made performance worse, so it's an open problem rather than a solved one.
- 62% accuracy is solid against the ~41% random-guess baseline but should be framed as a decision-support signal, not an autonomous trading system.
- A news-sentiment feature was scoped in the original proposal as a stretch goal but not implemented due to time constraints.
- React frontend and desktop app are full team deliverables — included here for architectural context, not as my individual contribution.

## Acknowledgments

Built for fictional client **Move Tickers** during Block D, Applied Data Science & Artificial Intelligence, Breda University of Applied Sciences, in a team of 4.
