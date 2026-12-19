# Delivery Zones: Geospatial Clustering

Clustering the delivery addresses of 45,593 food orders in India into delivery zones with KMeans, choosing the number of zones with the silhouette score, and comparing the result with a reference solution that fixes 3 clusters without a criterion.

Data: Food Delivery Dataset (Kaggle, Gaurav Malik), cleaned version used in the reference article "Geospatial Clustering with Python" (Aman Kharwal, thecleverprogrammer.com).

## Results

| | Our solution | Reference solution |
|---|---|---|
| Faulty addresses (3,640 rows near 0,0) | Found and removed first | Became a separate KMeans cluster, then deleted |
| Choosing the number of groups | Silhouette score and elbow method (2–25) | No criterion, 3 chosen |
| Zones | 22 (one per city) | 2 |
| Silhouette | 0.95 | 0.51 |
| Average distance to zone centre | about 6.4 km | about 417 km |
| Largest distance to zone centre | about 45 km | about 1,349 km |

Both solutions are measured on the same 41,953 clean rows. Distances use 1 degree ≈ 111 km.

## Key findings

- 8% of orders have coordinates near 0,0 (in the Atlantic Ocean), and 431 restaurants have a negative latitude: location data needs cleaning first.
- The silhouette score peaks at 22 groups; each zone matches one of the 22 cities in the data.
- Average delivery time is 26–27.4 minutes in every zone, so location does not explain delivery time.
- DBSCAN with default settings merges nearby cities into 12 groups.

## Files

| File | Content |
|---|---|
| `Geospatial_Clustering.ipynb` | Notebook |
| `deliverytime.txt` | Data |
| `geo_cluster_model.pkl` | Trained KMeans model (22 zones) |

## Tools

Python, pandas, Matplotlib, seaborn, scikit-learn
