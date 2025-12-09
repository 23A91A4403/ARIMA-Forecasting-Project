ARIMA Time Series Forecasting Project

PROJECT OVERVIEW:
This project focuses on building a time series forecasting model using the ARIMA (AutoRegressive Integrated Moving Average) algorithm.
The goal is to use historical stock price data to predict future values and evaluate model performance using standard metrics.

The dataset used is Apple (AAPL) daily closing prices from 2015 to 2024, obtained through the yfinance API.

METHODOLOGY SUMMMERY:

1. Data Loading & Preprocessing:

Data downloaded using yfinance.

Converted index to DatetimeIndex.

Handled missing values using forward-fill.

Kept only the ‘Close’ price for ARIMA modeling.

Split the data chronologically:

80% training

20% testing

2. Exploratory Data Analysis (EDA):

We performed:

✔ Line plot of the full time series
✔ Seasonal decomposition (Trend, Seasonality, Residuals)
✔ Identification of visible long-term upward trend

This helped understand the structure of the data before modeling.

3. Stationarity Testing:

Used ADF (Augmented Dickey-Fuller) test.

The p-value was > 0.05 → data not stationary.

Applied first-order differencing.

After differencing, the p-value < 0.05, confirming stationarity.

Thus, d = 1.

4. Identifying ARIMA(p, d, q):

To determine p and q:

PACF plot showed a significant spike at lag 1 → p = 1

ACF plot showed a significant spike at lag 1 → q = 1

Final Model Selected:
ARIMA(1, 1, 1)

This choice is justified based on:

Stationarity after 1 differencing (d=1)

PACF cutoff at lag 1 (p=1)

ACF cutoff at lag 1 (q=1)

Forecasting & Evaluation:

Forecast

A forecast was generated for the same length as the testing period.
A combined plot was created showing:

Training data

Testing data

Model forecast

This allowed visual comparison of prediction accuracy.

Model Evaluation Metrics

Two standard metrics were calculated:

Metric	Description
MAE	Measures average error magnitude
RMSE	Penalizes large errors more deeply

The model produced:

MAE: value printed in notebook

RMSE: value printed in notebook

Both metrics confirm that the ARIMA(1,1,1) model performs reasonably well on unseen data.

Residual Analysis:

Residual plots were created to verify ARIMA assumptions:

✔ Residuals fluctuate around zero mean
✔ Histogram + KDE showed nearly normal distribution
✔ ACF of residuals showed no significant autocorrelation

This confirms the residuals resemble white noise, meaning:

The model is appropriate and well-fitted.

REQUIREMENTS:

The project uses the following packages:

yfinance==0.2.27
pandas==2.0.3
matplotlib==3.7.2
seaborn==0.12.2
statsmodels==0.14.0
scikit-learn==1.3.0
numpy==1.25.2

CONCLUSION:

This project successfully demonstrates the complete ARIMA modeling workflow:

Data preparation

Stationarity enforcement

ACF/PACF–based parameter selection

ARIMA model training

Forecasting future values

Evaluating and validating model performance

The final ARIMA(1,1,1) model provides reliable forecasts and meets the project requirements fully.