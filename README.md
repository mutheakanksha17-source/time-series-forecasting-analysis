# Time Series Forecasting Analysis

A forecasting and time series analysis project focused on modelling weekly aggregated time series data using statistical, regression, and neural network forecasting approaches.

This project combined collaborative exploratory analysis with individual forecasting model evaluation.

---

## Project Overview

The project investigated multiple time series with varying:
- trend behaviour
- seasonality
- structural breaks
- autocorrelation patterns
- stationarity properties

The objective was to identify suitable forecasting approaches for different time series structures and compare model performance using forecasting accuracy metrics.

---

## Objectives

- Analyse trend and seasonal patterns in multiple time series
- Detect structural breaks and stationarity behaviour
- Evaluate ACF and PACF characteristics
- Compare statistical and machine learning forecasting models
- Identify the most accurate forecasting approach using forecasting error metrics

---

## Methodology

### Exploratory Time Series Analysis

The analysis included:
- additive and multiplicative decomposition
- structural break detection
- stationarity testing using the Augmented Dickey-Fuller (ADF) test
- autocorrelation (ACF) analysis
- partial autocorrelation (PACF) analysis

Weekly and monthly aggregation techniques were also explored to reduce noise and better understand seasonal behaviour.

### Forecasting Models

The following forecasting models were developed and compared:
- ETS (Error, Trend, Seasonality)
- ARIMA
- regression-based forecasting
- neural network forecasting models

### Evaluation Metrics

Models were evaluated using:
- SMAPE (Symmetric Mean Absolute Percentage Error)
- MASE (Mean Absolute Scaled Error)

Trend-seasonality regression models achieved the strongest forecasting performance across the evaluated series.

---

## Key Findings

- Weekly aggregation significantly reduced noise and improved interpretability.
- Structural breaks were identified across several time series.
- Some series required differencing and transformation to achieve stationarity.
- Trend-seasonality regression models produced the best forecasting accuracy based on SMAPE and MASE metrics.
- Different time series exhibited distinct autocorrelation and seasonality behaviours, requiring different modelling approaches.

---

## Technologies Used

- R
- Python
- forecast package
- statsmodels
- pandas
- NumPy
- Matplotlib

---

## Team and Individual Work

This project included both collaborative and individual components.

### Collaborative Components
- exploratory data analysis
- decomposition analysis
- stationarity testing
- structural break analysis
- report preparation

### Individual Components
- forecasting model implementation
- model comparison
- forecasting evaluation
- interpretation of forecasting performance metrics

---

time-series-forecasting-analysis/
│
├── README.md
│
├── reports/
│   ├── group_report.pdf
│   └── individual_report.pdf
│
└── images/

---

## Confidentiality Notice

This repository contains project summaries and reports only.

The original datasets and implementation files are not publicly shared.

---

## Reports

- [Group Report](reports/group_report.pdf)
- [Individual Report](reports/individual_report.pdf)
