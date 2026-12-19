# Water Quality: Is This Water Safe to Drink?

Predicting whether 3,276 water samples are safe to drink from nine chemical measurements, and comparing two ways of handling missing values: filling them (ours) versus deleting incomplete rows (the reference solution on amanxai.com).

Dataset: [Water Potability (amanxai.com)](https://amanxai.com/2021/08/19/water-quality-analysis/)

## Results

| | Our solution | Reference solution |
|---|---|---|
| Missing values | Filled with the median, all rows kept | Incomplete rows deleted (39%) |
| Model | Random Forest (best of 8 in `algo_test`) | Random Forest (chosen with PyCaret) |
| Test samples it can predict | 656 / 656 | 413 / 656 |
| Accuracy on complete test rows | 0.68 – 0.70 | 0.71 |
| F1 (safe class) on complete test rows | 0.49 – 0.53 | 0.55 |

Same 80/20 train–test rows (random_state=42) for both approaches. Random Forest results vary slightly between runs.

## Key findings

- No measurement has a correlation above 0.04 with potability; the safe and unsafe groups overlap on every measurement.
- Deleting incomplete rows gives a slightly more accurate model on fully measured samples but cannot predict for 37% of test samples.
- Two models (BernoulliNB, Logistic Regression) predict "unsafe" for every sample and still score 63% accuracy.

## Files

| File | Content |
|---|---|
| `Water_Quality.ipynb` | Notebook |
| `water_potability.csv` | Data |
| `water_quality_model.pkl` | Trained Random Forest model |

## Tools

Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn
