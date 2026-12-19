# Dynamic Pricing Strategy

Computing a dynamic ride fare from demand (riders) and supply (drivers) for 1,000 rides of a ride-hailing service, and predicting it from ride information. The project compares a solution built with the course workflow against the reference solution on amanxai.com.

Dataset: [Dynamic Pricing dataset (amanxai.com)](https://amanxai.com/2023/06/26/dynamic-pricing-strategy-using-python/)

## Results

| | Our solution | Reference solution |
|---|---|---|
| Features | Historical fare, expected duration, drivers, riders | Riders, drivers, vehicle type, expected duration |
| Model | Gradient Boosting (best of 9 models) | Random Forest |
| R² | 0.96 | 0.86 |
| RMSE | 92 | 177 |
| MAE | 61 | 122 |

Same 80/20 train–test split (random_state=42) for both solutions.

## Approach

1. Data preparation: checks for missing values and category counts.
2. Dynamic price: demand and supply multipliers from the 25th and 75th percentiles of riders and drivers, applied to the historical fare with a floor of 0.8.
3. Profitability: 826 of 1,000 rides are priced above the historical fare.
4. Feature selection: golden rule on correlation, plus riders kept on domain grounds because their effect is threshold-based.
5. Modelling: nine regression models compared with `algo_test`; Gradient Boosting chosen and saved with joblib.
6. Comparison with the reference solution on the same test data.

## Key findings

- The historical fare is the most important input; the reference solution leaves it out, which explains most of the gap.
- Riders have almost zero correlation with price but matter in the model: correlation misses threshold effects.
- Linear models stop at R² 0.64 because the price jumps at thresholds.

## Files

| File | Content |
|---|---|
| `Dynamic_Pricing.ipynb` | Notebook |
| `dynamic_pricing.csv` | Data |
| `dynamic_pricing_model.pkl` | Trained Gradient Boosting model |

## Tools

Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn, XGBoost
