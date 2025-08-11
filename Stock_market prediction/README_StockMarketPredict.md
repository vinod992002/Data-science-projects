**Project title : Stock Market Prediction using ARIMA**



Project Overview:



This project implements time series forecasting for stock market prices using ARIMA and SARIMA models.

The goal is to predict future stock closing prices based on historical trends, seasonality, and patterns.



Dataset:



The stock market data is fetched using the Yahoo Finance API (yfinance library).

Only the Date and Closing Price columns are used for the prediction.





Methodology:



1\. Data Loading – Fetch historical stock price data using yfinance.

2\. Data Preprocessing – Keep only Date and Close columns.

3\. Exploratory Data Analysis – Visualize trends and check stationarity.

4\. Stationarity Tests – Use the Augmented Dickey-Fuller (ADF) test.

5\. Model Parameter Selection – Use ACF and PACF plots to determine p and q values.

6\. Model Training – Fit ARIMA and SARIMA models.

7\. Forecasting – Predict future prices for a given number of days.

8\. Visualization – Plot actual vs. predicted values.





Key Learnings:



* Understanding time series components (trend, seasonality, noise).
* Using ARIMA/SARIMA for forecasting.
* Evaluating model performance visually and statistically.



