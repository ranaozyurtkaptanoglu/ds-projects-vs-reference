# Real Estate Price Prediction

Predicting the price per unit area of 414 houses from distance to the nearest metro station, number of nearby convenience stores, house age and location. The project compares a solution built with the course workflow against the reference solution on amanxai.com.

Dataset: [Real Estate dataset (amanxai.com)](https://amanxai.com/2023/12/11/real-estate-price-prediction-using-python/)

## Results

| | Our solution | Reference solution |
|---|---|---|
| Features | Distance to metro, number of stores | Distance to metro, stores, latitude, longitude |
| Model | ElasticNet (best of 9 models) | Linear regression |
| R² | 0.557 | 0.550 |
| RMSE | 11.08 | 11.16 |
| MAE | 9.67 | 9.52 |

Same 80/20 train–test split (random_state=42) for both solutions.

## Approach

1. Data preparation: shorter column names, checks for missing values, zero prices and outliers.
2. Exploratory analysis: correlation heatmap, price distribution, price against distance to metro and number of stores.
3. Feature selection: columns with a correlation between 0.20 and 0.90 with price; month and year of sale tested and dropped.
4. Modelling: nine regression models compared with `algo_test`; ElasticNet chosen and saved with joblib.
5. Comparison with the reference solution on the same test data.

## Key findings

- Distance to the metro is the strongest driver of price (correlation -0.64); each extra 100 m lowers the price by about 0.84 per unit area.
- Latitude, longitude, house age and sale date add nothing to the model.
- Linear models outperform tree-based models on this small dataset.

## Files

| File | Content |
|---|---|
| `Real_Estate_Price.ipynb` | Notebook |
| `Real_Estate.csv` | Data |
| `real_estate_model.pkl` | Trained ElasticNet model |

## Tools

Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn, XGBoost
