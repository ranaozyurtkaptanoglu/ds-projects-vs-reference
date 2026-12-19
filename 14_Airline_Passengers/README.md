# Airline Passenger Forecast: How Many Passengers Will Fly in the Next Two Years?

This project forecasts monthly international airline passengers (1949–1960, 144 months). Models learn from 1949–1958 and forecast the 24 months of 1959–1960 without seeing them. The chosen model is then retrained on all data to forecast 1961.

Data: International Airline Passengers (Kaggle).
Reference: the method of Aman Kharwal's "Bitcoin Price Prediction" solution, which is Prophet with default settings, make_future_dataframe and predict. That solution's own data is not available, so its method is applied here.

## Results (test period 1959–1960)

| Method | MAE (thousand) | RMSE (thousand) | MAPE |
|---|---|---|---|
| Linear regression (trend + month + last year) | 22.6 | 27.6 | 4.7% |
| Reference: Prophet | 31.2 | 40.1 | 6.5% |
| Repeat last year | 71.2 | 77.0 | 15.5% |
| SARIMAX (default) | 140.4 | 162.1 | 29.1% |

The linear regression has training R² 0.977 and test R² 0.863. In 1960 it forecasts from its own 1959 forecasts, not from the actual 1959 values.

## Key findings

- The series has a steady upward trend and a summer peak (July and August about 22% above trend) that grows with the passenger count.
- Default SARIMAX learns neither trend nor seasonality.
- Prophet's default additive seasonality underestimates the growing summer peaks: 521 thousand against an actual 622 thousand in July 1960. The last-year variable in the regression carries this growth.
- 1961 forecast: peak in July (660 thousand), lowest in February and November (432 thousand).

## Files

| File | Content |
|---|---|
| `Airline_Passengers.ipynb` | Notebook |
| `airline-passengers.csv` | Data |
| `airline_lr_model.pkl` | Linear regression trained on all data |

## Tools

Python, pandas, NumPy, Matplotlib, seaborn, statsmodels, scikit-learn, Prophet, joblib
