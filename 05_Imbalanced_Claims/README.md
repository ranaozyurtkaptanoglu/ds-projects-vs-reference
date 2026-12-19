# Classification on Highly Imbalanced Data: Insurance Claims

Predicting which of 58,592 car insurance policies will have a claim (6.4% positives), and showing that the reference solution's near-perfect scores come from data leakage.

Dataset: [Insurance Claims Data (amanxai.com)](https://amanxai.com/2024/04/01/classification-on-imbalanced-data-using-python/)

## Results (claim class)

| | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Ours: SMOTE (train only) + Logistic Regression | 0.55 | 0.08 | 0.57 | 0.14 |
| Reference: oversampling before the split + Random Forest | 0.98 | 0.96 | 1.00 | 0.98 |
| Reference without leakage (oversampling train only) | 0.91 | 0.09 | 0.04 | 0.06 |

## Key findings

- Data leakage: in the reference method all 16,333 claim rows in the test set are copies of rows in the training set, because the 3,748 real claim policies were oversampled before splitting.
- Accuracy is misleading: four of eight models in `algo_test` predicted no claims at all and still scored 93.6%.
- The data holds little signal: no numeric column has a correlation above 0.08 with claims; an honest model can only flag risky policies roughly.

## Approach

1. Data preparation: policy ID dropped, categorical columns encoded with get_dummies, 80/20 split (random_state=42).
2. Eight classifiers compared with `algo_test`; accuracy-based ranking shown to fail.
3. SMOTE on the training data only; Logistic Regression, Random Forest and Gradient Boosting compared on the claim class.
4. Reference method reproduced as published, leakage measured, and rerun without leakage.

## Files

| File | Content |
|---|---|
| `Imbalanced_Claims.ipynb` | Notebook |
| `Insurance claims data.csv` | Data |
| `claims_model.pkl` | Trained Logistic Regression model (with SMOTE) |

## Tools

Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn, imbalanced-learn
