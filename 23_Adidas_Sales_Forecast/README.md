# Adidas Quarterly Revenue Forecasting

This project forecasts Adidas' quarterly sales revenue (million euros, 2000Q1–2021Q4, 88 quarters) one year ahead. The data comes from the course's day10 folder.

Methods are compared with a rolling-origin test:
- Training ends in turn at 2013Q4, 2014Q4, …, 2018Q4.
- After each end point, the next 4 quarters are forecast. This gives 24 test quarters across 2014–2019.
- The COVID period, 2020–2021, is evaluated separately.

Reference: "Business Forecasting" by Aman Kharwal, from the assignment's project list. The course's TimeSeriesAnalysis notebook follows the same example.
- Decomposition: `seasonal_decompose` with period 30.
- Model: SARIMAX(5,1,2)x(5,1,2,12) on quarterly data, so the season length is 12.
- Forecast: 8 quarters ahead, with no test or error measure.

## Methods

- **Same quarter last year:** the simple baseline.
- **Default SARIMAX:** the model as built in class.
- **Seasonal SARIMA:** d=1, D=1, season = 4. p, q, P and Q (each 0 or 1) are chosen by AIC on the training data only.
- **Linear regression:** log revenue on trend, quarter dummies and the value from 4 quarters earlier, forecast recursively.
- **Reference SARIMAX(5,1,2)x(5,1,2,12)**.

## Results (MAPE)

| Method | 2014–2019 (rolling) | 2020–2021 (COVID) |
|---|---|---|
| **SARIMA season=4 (AIC choice)** | **4.34%** | 33.59% |
| Reference SARIMAX(5,1,2)x(5,1,2,12) | 5.03% | 34.30% |
| Regression (trend + quarter + lag) | 5.31% | 39.20% |
| Same quarter last year | 8.57% | 21.59% |
| SARIMAX default (class) | 13.01% | 17.83% |

## Key findings

- **Best model:** the correct season length (4) with a small AIC-chosen model gives the lowest error.
- **Why the reference still does well:** its season of 12 quarters is a multiple of 4, so it compares the same quarter. It is still over-parameterised and was never tested.
- **The class default has no seasonality:** the default SARIMAX has no seasonal component and ends up worse than "same quarter last year".
- **COVID cannot be forecast from history:** no method foresees the 2020 decline. The default SARIMAX's lower COVID error comes from not expecting growth, not from skill.
- **Final model:** SARIMA(1,1,1)x(0,1,1,4) on all data. It forecasts 2022 quarters of 5.0–6.1 billion euros.

## Files

| File | Content |
|---|---|
| `Adidas_Sales_Forecast.ipynb` | Notebook (English) |
| `Adidas_Sales_Forecast_TR.ipynb` | Notebook (Turkish) |
| `adidas_sarima_model.pkl` | Final SARIMA model, fitted on 2000–2021 |
| `adidas-quarterly-sales.csv` | Data |

## Tools

Python, NumPy, pandas, Matplotlib, statsmodels, scikit-learn
