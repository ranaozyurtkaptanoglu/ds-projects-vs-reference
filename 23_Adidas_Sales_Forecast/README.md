# Adidas Quarterly Revenue Forecast

This project forecasts Adidas' quarterly revenue (million euros, 2000Q1–2021Q4, 88 quarters) 8 quarters ahead. Models are trained on 2000–2017 and tested on the 8 quarters of 2018–2019, before COVID, with MAE and RMSE.

Reference: "Business Forecasting" by Aman Kharwal, from the assignment's project list.
- seasonal_decompose with period=30, although the data is quarterly.
- SARIMAX(5,1,2)x(5,1,2,12), with a season length of 12 for quarterly data.
- Trained on all data and forecasting 8 quarters; no test or error measure.

## Results (2018–2019 test, MAE in million euros)

- Reference SARIMAX(5,1,2)x(5,1,2,12): **157.6**
- Linear regression on log revenue, trend + quarter (from class): 195.4
- Same quarter last year: 364.8
- SARIMAX, default settings from class: 860.0

Quarterly revenue in the test period is 5,234–6,410 million euros, so the best errors are about 3–3.5% of revenue.

## Key findings

- The reference model works because 12 is a multiple of 4, but it is larger than needed and never tested.
- A simple log trend + quarter regression from class comes close to it.
- The default SARIMAX has no seasonality and fails.
- The 2020 COVID drop cannot be learned from past sales; the 2022–2023 forecast is uncertain.

## Files

| File | Content |
|---|---|
| `Adidas_Sales_Forecast.ipynb` | Notebook |
| `adidas-quarterly-sales.csv` | Data |
| `adidas_sarima_model.pkl` | Reference SARIMAX fitted on all data, used for the 2022–2023 forecast |

## Tools

Python, NumPy, pandas, Matplotlib, statsmodels, scikit-learn
