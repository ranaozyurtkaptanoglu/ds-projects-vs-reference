# Delhi Daily Temperature Forecasting

This project forecasts Delhi's daily mean temperature, using data from 2013–2016 from the course's day10 folder.
- **Split:** 2013–2015 is training; all 366 days of 2016 are the test.
- **Validation:** model settings were chosen on a validation year (train 2013–2014, forecast 2015), never on the test.
- **Cleaning:** the last row (2017-01-01, a single reading) was dropped, and 9 impossible pressure values were interpolated.

Reference: "Weather Forecasting" by Aman Kharwal, from the assignment's project list. The course's ProphedWeather notebook follows the same example.
- Model: default `Prophet()` on all data, forecasting 365 days ahead.
- There is no test or error measure.

## Two tasks

1. **One year ahead** (the reference's task): same day last year, 31-day smoothed seasonal average, default SARIMAX (class), trend + month regression, reference Prophet, and Prophet with yearly seasonal flexibility 5 (chosen by validation).
2. **Next day:** tomorrow like today, regression (last 7 days + today's humidity, wind and pressure), the class LSTM (60 days, LSTM(50, sigmoid)), an LSTM with 4 measurements (30 days), and the LSTM + regression average (chosen by validation).

## Results (2016 test, MAE in °C)

| Task | Method | MAE | MAPE |
|---|---|---|---|
| One year | Prophet, seasonal flexibility 5 (validated) | 2.453 | 9.71% |
| One year | Reference: Prophet (default) | 2.454 | 9.81% |
| One year | Regression (trend + month) | 2.459 | 9.67% |
| One year | Seasonal average | 2.593 | 10.21% |
| One year | SARIMAX default (class) | 16.577 | 57.47% |
| Next day | **Regression (7 days + humidity, wind, pressure)** | **1.206** | 4.87% |
| Next day | LSTM (4 measurements) + regression | 1.220 | 4.92% |
| Next day | Tomorrow like today | 1.226 | 4.95% |
| Next day | LSTM (30 days, 4 measurements) | 1.245 | 5.01% |
| Next day | LSTM (60 days, class) | 1.254 | 5.24% |

## Key findings

- **Default Prophet is fragile.** Trained on two years (validation), it collapses with 33.6 °C error. A smoother yearly seasonality (flexibility 5) fixes this and was best on validation, at 1.62 °C. With three years of data, the default and the tuned Prophet are equal to a simple trend + month regression.
- **2016 was unusually warm.** It was about 2 °C warmer than 2013–2015, so all one-year forecasts run low. Prophet's 80% interval covers only about half of the actual values.
- **Next-day forecasting has a ceiling of about 1.2 °C with this data.** No method clearly beats "tomorrow like today". The LSTM + regression combination was best on validation but not on the test.
- **The class default SARIMAX has no seasonality,** so it is unusable for the long term.

## Files

| File | Content |
|---|---|
| `Delhi_Weather_Forecast.ipynb` | Notebook (English) |
| `Delhi_Weather_Forecast_TR.ipynb` | Notebook (Turkish) |
| `delhi_temp_year_model.pkl` | Trend + month regression (one year ahead) |
| `delhi_temp_nextday_model.pkl` | Next-day regression |
| `delhi_temp_nextday_lstm.keras` | Next-day LSTM with 4 measurements |
| `delhi_temp_scalers.pkl` | MinMax scalers for the LSTM |
| `DailyDelhiClimateTrain.csv` | Data |

## Tools

Python, NumPy, pandas, Matplotlib, seaborn, statsmodels, Prophet, scikit-learn, TensorFlow/Keras
