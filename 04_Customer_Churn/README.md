# Customer Churn Prediction

Predicting which of 10,127 credit card customers will leave the bank from demographics and card usage, compared with the reference solution on thecleverprogrammer.com.

Dataset: [Credit Card Customers (Kaggle)](https://www.kaggle.com/datasets/sakshigoyal7/credit-card-customers)

## Results (same test data, leaving-customer class)

| | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Ours: Gradient Boosting | 0.97 | 0.94 | 0.85 | 0.89 |
| Ours: Gradient Boosting + SMOTE (final model) | 0.96 | 0.83 | 0.91 | 0.87 |
| Reference: one-hot + PCA + SMOTE + Random Forest | 0.96 | 0.86 | 0.88 | 0.87 |

80/20 train–test split (random_state=42); SMOTE applied to training data only.

## Approach

1. Data preparation: customer ID and the two target-leaking Naive Bayes columns dropped; target mapped to 1/0; categorical columns encoded with get_dummies.
2. Exploratory analysis: correlation with churn, transaction count and amount by churn status, churn by income group.
3. Modelling: eight classifiers compared with `algo_test`; golden-rule feature subset tested and rejected.
4. Imbalanced data: SMOTE on the training set raises recall for leavers from 0.85 to 0.91.
5. Comparison with the reference approach on the same test data.

## Key findings

- Card usage drives churn: yearly transaction count is the top feature (importance 0.51); leavers have a median of 43 transactions vs 71 for stayers.
- Demographics do not reach the top ten features.
- Columns that look weak alone (transaction amount, correlation 0.17) are strong in combination, so correlation-based selection hurts here.

## Files

| File | Content |
|---|---|
| `Customer_Churn.ipynb` | Notebook |
| `BankChurners.csv` | Data |
| `churn_model.pkl` | Trained Gradient Boosting model (with SMOTE) |

## Tools

Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn, imbalanced-learn
