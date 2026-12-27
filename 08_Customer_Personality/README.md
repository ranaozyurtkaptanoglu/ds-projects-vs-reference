# Customer Personality Analysis: Customer Segmentation

Segmenting 2,236 customers of a retail company with KMeans on seven readable features (income, spending, purchases, children, age, web visits, deal purchases), choosing the number of segments with the silhouette score, and comparing the result with a public reference solution that clusters PCA components of almost every column.

Data: Customer Personality Analysis (Kaggle).
Reference: utkuozbudak, "customer_personality_analysis" (GitHub).

## Results

| | Our solution | Reference solution |
|---|---|---|
| Information used | 7 readable features | Almost every column, 7 PCA components |
| Choosing the number of groups | Silhouette and elbow | Elbow |
| Segments | 3 | 4 |
| Silhouette (own space) | about 0.30 | 0.19 |
| Silhouette (our 7 features) | about 0.30 | 0.11 |
| Campaign response range across segments | about 8-9% – 25% | 3% – 27% |

Both solutions use the same 2,236 customers. KMeans without a fixed seed gives slightly different segment sizes on each run.

## Segments

| Segment | Customers | Income | Spending | Campaign response |
|---|---|---|---|---|
| Affluent big spenders without children | about 680–735 | about 74,000 | about 1,260 | about 25% |
| Middle-income, deal-loving families | about 475–525 | about 55,500–56,500 | about 700 | about 14–15% |
| Low-income, low-spending families | about 1,025–1,035 | about 34,600 | about 105 | about 8–9% |

## Key findings

- The affluent segment responded to the last campaign about three times as often as the low-income segment.
- The reference splits low-spenders by Recency (last purchase about 25 vs 75 days ago; response 14% vs 3%), a useful signal our features do not include.
- The reference uses the campaign response itself as a clustering input, so its segments cannot be applied to new customers before a campaign.

## Files

| File | Content |
|---|---|
| `Customer_Personality.ipynb` | Notebook |
| `marketing_campaign.csv` | Data |
| `customer_segment_model.pkl` | Trained KMeans model (3 segments) |
| `customer_scaler.pkl` | StandardScaler for the seven features |

## Tools

Python, pandas, Matplotlib, seaborn, scikit-learn
