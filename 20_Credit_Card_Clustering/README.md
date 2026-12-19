# Credit Card Customer Clustering

This project segments credit card customers by how they use their cards. The data is CC GENERAL: 6 months of usage behaviour for 8,950 card holders, with 17 numeric features. After the rows with missing values are dropped, as in the reference, 8,636 customers remain.

Reference: "Credit Card Clustering" by Aman Kharwal, from the assignment's project list.
- Columns: only three, BALANCE, PURCHASES and CREDIT_LIMIT.
- Scaling: `for i in clustering_data.columns: MinMaxScaler(i)`. This line never applies the scaler to the data, so the columns stay unscaled.
- Model: KMeans(n_clusters=5), with no reason given for 5 and no random_state.
- Output: a 3D chart only, with no profiles, scores or interpretation.

## Method

1. Apply `np.log1p` to all 17 features to reduce the strong skew in the money columns, then scale them with StandardScaler.
2. Choose the number of groups with the elbow method and the silhouette score (k = 2–10). Scores at 4, 5 and 6 groups are almost equal (0.223–0.227), so 4 segments were chosen for interpretability.
3. Fit KMeans(4), and check it against Agglomerative Clustering (silhouette 0.168 vs 0.223).

## Segments (medians)

| Segment | Customers | Profile |
|---|---|---|
| Cash advance users | 2,614 | No purchases, cash advance 1,410, balance 1,701 |
| Instalment buyers | 2,002 | Instalment purchases 401, purchase frequency 0.91 |
| Active shoppers | 2,573 | Purchases 1,695, limit 6,000, payments 1,907 |
| Light users | 1,447 | Purchases 238, purchase frequency 0.17 |

## Comparison

The two solutions are built in different data spaces, so their silhouette scores cannot be compared directly. They are compared on two other measures instead:
- Stability: the mean Adjusted Rand Index between solutions from 10 random seeds.
- Behaviour separation: the share of each of the 17 behaviours' variance explained by the segments, averaged over the 17. It is computed on the same log + StandardScaler scale for both solutions.

| Solution | Segments | Smallest segment | Stability (ARI) | Behaviour separation |
|---|---|---|---|---|
| Our KMeans (17 features, log + StandardScaler) | 4 | 16.8% | 0.815 | **0.441** |
| Reference KMeans (3 raw columns) | 5 | 0.3% (24 customers) | 0.790 | 0.152 |

## Key findings

- **Stability:** The two solutions are about equally stable.
- **What separates the segments:** The reference's segments are mostly credit-limit bands: they explain 72% of the variance in credit limit, but only 5% in purchase frequency and 15% in cash advance. Our segments separate how the card is used: purchase frequency 79%, purchases 68%, instalments 63% and cash advance 53%.
- **Unscaled amounts:** Without scaling, 24 extreme spenders (mean purchases 27,691) form a reference segment of their own.

## Files

| File | Content |
|---|---|
| `Credit_Card_Clustering.ipynb` | Notebook (English) |
| `Credit_Card_Clustering_TR.ipynb` | Notebook (Turkish) |
| `credit_card_scaler.pkl` | StandardScaler, fitted on `np.log1p` features |
| `credit_card_kmeans.pkl` | KMeans model with 4 segments |
| `CC GENERAL.csv` | Data |

To segment a new customer, apply `np.log1p`, then `scaler.transform`, then `model.predict`.

## Tools

Python, NumPy, pandas, Matplotlib, seaborn, scikit-learn
