# Airline Passenger Forecast: How Many Passengers Will Fly in the Next Two Years?

This project forecasts monthly international airline passengers (1949–1960, 144 months). Models learn from 1949–1958 and forecast the 24 months of 1959–1960 without seeing them. The linear regression is then retrained on all data to forecast 1961.

Data: International Airline Passengers (Kaggle).
Reference: the method of Aman Kharwal's "Bitcoin Price Prediction" solution, which is Prophet with default settings, make_future_dataframe and predict. That solution's own data is not available, so its method is applied here.

## Results (test period 1959–1960)

| Method | MAE (thousand) | RMSE (thousand) | R² |
|---|---|---|---|
| Reference: Prophet | 31.2 | 40.1 | 0.71 |
| Linear regression (trend + month, course method) | 34.6 | 47.9 | 0.59 |
| Repeat last year | 71.2 | 77.0 | -0.06 |
| SARIMAX (default) | 140.4 | 162.1 | -3.71 |

The linear regression has training R² 0.953 and test R² 0.59.

## Key findings

- The series has a steady upward trend and a summer peak (July and August about 22% above trend) that grows with the passenger count.
- Default SARIMAX learns neither trend nor seasonality.
- Both Prophet and the regression add the month effect as a fixed amount, so both underestimate the growing summer peaks: 521 and 500 thousand against an actual 622 thousand in July 1960. Prophet's more flexible trend keeps it slightly ahead.
- 1961 forecast of the regression: peak in July and August (559 thousand), lowest in November (440 thousand).

## Files

| File | Content |
|---|---|
| `Airline_Passengers.ipynb` | Notebook |
| `airline-passengers.csv` | Data |
| `airline_lr_model.pkl` | Linear regression trained on all data |

## Tools

Python, pandas, NumPy, Matplotlib, seaborn, statsmodels, scikit-learn, Prophet, joblib
