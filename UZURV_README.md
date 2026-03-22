# UZURV Ride Demand Forecasting

A time series forecasting project for **UZURV**, a non-emergency medical transportation (NEMT) platform. This project builds and compares machine learning models to predict daily ride demand across multiple organizations and ride types, enabling better driver allocation and operational planning.

---

## The Problem

UZURV needed accurate ride demand forecasts across multiple partner organizations and ride types (Scheduled vs. On Demand) to optimize driver supply and reduce service gaps.

---

## Solution

A hybrid forecasting pipeline that:
- Compares **XGBoost** (ML) vs **SARIMA** (statistical) models
- Forecasts daily ride counts 30 days ahead per organization and ride segment
- Incorporates calendar features, lag variables, and driver load metrics
- Generates driver projection plots and health band visualizations

---

## How It Works

```
Raw Ride Data (.xls)
       │
       ▼
Preprocessing & Daily Aggregation
       │
       ▼
Feature Engineering
(lags, rolling means, calendar features, holidays)
       │
       ├──────────────────┬─────────────────────
       ▼                  ▼
  XGBoost Model      SARIMA Baseline
  (ML + features)    (trend + seasonality)
       │                  │
       └────────┬─────────┘
                ▼
    Metrics Comparison (RMSE, MAE, MAPE)
                │
                ▼
    Forecast + Driver Projections
```

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| Language | Python |
| ML Model | XGBoost (XGBRegressor) |
| Statistical Baseline | SARIMA / Auto-ARIMA (pmdarima) |
| Feature Engineering | Lag variables, rolling means, holiday flags |
| Evaluation | RMSE, MAE, MAPE |
| Visualization | Matplotlib, LOWESS smoothing |
| Data | Excel (.xls) ride-level records |

---

## Features

- **Multi-org forecasting** — models built for BWICAR, GDAADA, and CCAOD
- **Ride type segmentation** — separate models for Scheduled and On Demand rides
- **Autocorrelation diagnostics** — Ljung-Box test, ACF/PACF plots to validate time structure
- **Health band visualization** — flags when ride demand falls outside expected ranges
- **Driver projection plots** — forecasts driver supply needs alongside ride demand
- **XGBoost vs SARIMA comparison** — quantified improvement from ML over statistical baseline

---

## Key Features Engineered

- Lag features: 1, 2, 3, 7, 14, 21, 28 days
- Rolling averages: 7-day, 14-day windows
- Calendar features: day of week, month, holidays
- Ride-per-driver (RPD) load ratio
- NDI, P2P, and pairing metrics

---

## Organizations Analyzed

| Org | Ride Types |
|-----|------------|
| BWICAR | Scheduled, On Demand |
| GDAADA | Scheduled, On Demand |
| CCAOD | Scheduled, On Demand |

---

## Project Context

Practicum project completed as part of the M.S. in Decision Analytics at Virginia Commonwealth University (December 2025).

---

## Usage

```bash
# Install dependencies
pip install pandas numpy xgboost scikit-learn statsmodels pmdarima matplotlib joblib holidays

# Run the notebook
jupyter notebook XGBoost_forecast_model.ipynb
```

---

## Skills Demonstrated

- Time series forecasting (SARIMA, XGBoost)
- Feature engineering for temporal data
- Model evaluation and comparison (RMSE, MAE, MAPE)
- Operational analytics for transportation/logistics
- Data visualization and diagnostic analysis
