# ARIMA Time Series Forecasting

An academic time-series forecasting project using ARIMA/SARIMA models to
forecast monthly average nominal wages in the Russian Federation.

## Overview

This project analyzes monthly wage data from 1993 onward and builds a
seasonal ARIMA forecasting model using statistical time-series techniques.

The notebook covers:

- Time-series visualization and decomposition
- Stationarity testing with the Augmented Dickey-Fuller test
- Box-Cox transformation
- Seasonal and first-order differencing
- ACF and PACF analysis
- SARIMA parameter selection using AIC
- Residual diagnostics
- Model evaluation using MAPE
- Multi-year wage forecasting

## Dataset

The project uses monthly average nominal wage data for the Russian Federation
stored in `WAG_C_M.csv`.

The dataset contains 280 monthly observations.

## Model

A SARIMA model is selected by comparing candidate parameter combinations
according to the Akaike Information Criterion (AIC).

The final model achieves an in-sample MAPE of approximately **1.86%** and is
used to generate a multi-year forecast.

## Technologies

- Python
- pandas
- NumPy
- SciPy
- Statsmodels
- Matplotlib
- Jupyter Notebook

## Project Structure

```text
arima-time-series-forecasting/
├── arima-time-series-forecasting.ipynb
├── WAG_C_M.csv
└── README.md

