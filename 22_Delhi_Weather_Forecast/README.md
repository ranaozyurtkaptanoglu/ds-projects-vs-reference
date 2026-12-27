# Delhi Daily Temperature Forecasting

This project forecasts Delhi's daily mean temperature (Daily Delhi Climate data, 2013–2016). It trains on 2013–2015 and tests on the 366 days of 2016, with MAE and RMSE in °C. Two questions are answered: the temperature one year ahead, and tomorrow's temperature.

Data cleaning: the incomplete last row (2017-01-01) is dropped, and 9 impossible pressure values (outside 950–1050 hPa) are replaced with the median.

Reference: "Weather Forecasting" by Aman Kharwal, from the assignment's project list. It fits a default Prophet model and forecasts 365 days ahead, with no test or error measure.

## Results (2016 test, MAE °C)

One year ahead:
- Reference Prophet (default): 2.454
- Linear regression, trend + month: 2.459
- Seasonal average of the same calendar day: 2.755
- SARIMAX, default settings from class: 16.577

Next day:
- LSTM with four measurements, validation and EarlyStopping: 1.225–1.226
- Tomorrow like today: 1.226
- LSTM from class with validation and EarlyStopping: 1.232–1.236
- Linear regression on today's four measurements: 1.236

The LSTM results change slightly from run to run.

## Key findings

- The test year 2016 was about 2 °C warmer than the training years; this, not the method, is the main source of long-term error.
- The reference's Prophet is no more accurate than a simple trend + month regression, and its 80% interval covers only about 54% of the days.
- Next-day forecasts are limited to about 1.2 °C; no method clearly beats "tomorrow like today".

## Files

| File | Content |
|---|---|
| `Delhi_Weather_Forecast.ipynb` | Notebook |
| `DailyDelhiClimateTrain.csv` | Data |
| `delhi_temp_year_model.pkl` | Trend + month regression (one year ahead) |
| `delhi_temp_nextday_model.pkl` | Next-day regression |
| `delhi_temp_nextday_lstm.h5`, `delhi_temp_scaler.pkl` | Four-measurement LSTM and its scaler |

## Tools

Python, NumPy, pandas, Matplotlib, Seaborn, statsmodels, Prophet, scikit-learn, TensorFlow/Keras
