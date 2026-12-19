# Price Elasticity of Demand

Measuring how weekly sales respond to price for 176 items in 10 stores over 5 weeks, with a regression model compared against the reference solution's percentage-change method on amanxai.com.

Dataset: [Competition Data (amanxai.com)](https://amanxai.com/2024/08/19/price-elasticity-of-demand-analysis-with-python/)

## Results

| | Our solution | Reference solution |
|---|---|---|
| Data | 100,000 rows reduced to 8,800 weekly records (each week was repeated once per competitor price) | Raw data |
| Method | Linear regression with item, store and week dummies (best of 9 models) | Row-to-row percentage change ratio |
| Price elasticity | -0.003 | Mean -0.46, median 0 |
| R² / RMSE | 0.957 / 11.8 units | – |

## Key findings

- Weekly quantity is driven by the item itself; removing price from the model leaves R² unchanged (0.957).
- Price elasticity is close to zero: a 10% price rise lowers sales by about 0.03%.
- The reference method's mean (-0.46) is driven by extreme values: the median is 0 and half of the values are positive.

## Files

| File | Content |
|---|---|
| `Price_Elasticity.ipynb` | Notebook |
| `Competition_Data.csv` | Data |
| `price_elasticity_model.pkl` | Trained linear regression model |

## Tools

Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn, XGBoost
