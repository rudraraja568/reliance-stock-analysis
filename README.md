# Reliance Industries Stock Analysis (2020–2025)

Course project – Financial Analytics (FIN306), Chanakya University.

## Objective
Study Reliance Industries' daily share price trend and compare simple forecasting methods.

## Data
1,240 daily observations, 25 Nov 2020 – 25 Nov 2025 (Date, Price, Open, High, Low, Volume, Change %). Source: *(add source, e.g. a public historical-prices website)*.

## Tools
Excel (descriptive statistics, forecasting, regression) · Python (cleaning, time-series plots) · Tableau (dashboard)

## What was done
- Descriptive statistics: mean ₹1,209.27, median ₹1,187.28, std. dev. ₹182.10, range ₹836.12 – ₹1,600.90.
- Trend, volume, monthly and quarterly price views.
- Forecasting in Excel: Naïve, 7/15/30-day moving averages, Single Exponential Smoothing, Holt's linear trend and an average forecast.
- Tableau dashboard: price trend, volume, moving averages, candlestick chart.

## Findings
- Price rose from about ₹900 (2020) to about ₹1,540 (Nov 2025) with periodic corrections.
- Naïve one-step forecast error is small (RMSE ≈ 17) because daily prices move smoothly.
- Shorter moving averages react faster; longer ones are smoother but lag.

## Limitations and notes
- The Excel regression of price on Open/High/Low gives R² ≈ 0.999, but these variables are almost the same as the closing price, so it does not explain price movement.
- Past price patterns are not investment advice or a guarantee of future returns.
- SES and Holt's error figures in the report (RMSE 1,598 and 15,985) look inconsistent with the charts; re-checking them gives much smaller errors. Treat the naïve and moving-average results as the reliable comparison.

## Files
- `Reliance_Stock_Analysis_Report.pdf` – full project report
- `Reliance-Industries-Stock-Analysis-2020-2025.pptx` – presentation
- `Reliance_Stock_Data_Python.csv` – price data used in Python
- `Reliance_Stock_Data_For_Tableau.xlsx` – price data used in Tableau
