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

The two solutions are built in different data spaces, so their silhouette scores cannot be compared directly. They are compared on segment sizes and on the segment medians of the same behaviour columns.

- Segment sizes: ours 17%–30% each; the reference has one segment with 60% of the customers and one with 0.3% (24 customers).
- What separates the segments: our segments differ by how the card is used (cash advance, instalments, purchases, purchase frequency) while their credit limits stay close (2,000–6,000). The reference's segments differ mostly by credit limit (2,000 to 17,000); it partly separates cash advance users, and its 24-customer segment consists only of extreme spenders (median purchases 26,009).

## Key findings

- The reference mostly answers "how much limit do they have"; our segmentation answers "how do they use the card".
- **Unscaled amounts:** Without scaling, 24 extreme spenders form a reference segment of their own.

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
