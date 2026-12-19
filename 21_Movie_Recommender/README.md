# Movie Recommendation: Class Methods vs a Hybrid Recommender

This project compares recommendation methods on MovieLens 100k: 100,000 ratings by 943 users on 1,682 movies, September 1997 – April 1998. The data comes from the course's day10 folder.

The data is split by time:
- **Training:** the first 80% of ratings.
- **Test:** ratings after 7 March 1998. They come from the 109 users who also rated before that date.

Each method recommends 10 unwatched movies per user. A recommendation counts as a hit if the user rated that movie in the test period.

Reference: "Hybrid Recommendation System" by Aman Kharwal, from the assignment's project list.
- Content part: TF-IDF content similarity.
- Collaborative part: Surprise SVD.
- The two top-10 lists are merged with `set()`, so their order is arbitrary.
- The reference reports no evaluation.
- Its data (`fashion_products.csv`) was not reachable from here, so the same method is applied to MovieLens. The content text is movie ID, title and genres.

## Methods (from class)

- **Popularity:** the most rated movies over the whole training period, or over the last N days. N was chosen on a validation split inside training: 7, 14, 30 and 60 days were tried, and 14 was best.
- **Correlation:** a `pivot_table` user-movie matrix with `corr` (at least 30 common users). Candidates are movies with more than 100 ratings. Correlations with the user's 4–5 rated movies are summed.
- **Nearest neighbour:** genre cosine distance plus popularity difference.

## Results (109 test users)

| Method | Hit rate | Precision@10 | Recall@10 |
|---|---|---|---|
| **Popularity (last 14 days)** | **71.6%** | **0.174** | **0.153** |
| Popularity (whole period) | 50.5% | 0.128 | 0.063 |
| Correlation (>100 ratings) | 38.5% | 0.108 | 0.035 |
| Nearest neighbour (genre + popularity) | 31.2% | 0.077 | 0.025 |
| Reference: content (TF-IDF) | 31.2% | 0.045 | 0.033 |
| Reference: collaborative (SVD) | 36.7% | 0.072 | 0.042 |
| Reference: hybrid | 36.7% | 0.057 | 0.046 |

## Key findings

- **Recent popularity is best:** it gets about twice the hit rate and three times the recall of the reference hybrid. Users watch what everyone is watching at that time.
- **The merge adds nothing:** the hybrid's `set()` merge does not raise SVD's hit rate, and it lowers precision.
- **Personal-similarity methods pick old films:** SVD and correlation bring forward old catalogue movies, while users watch new releases.
- **The test sample is small:** with 109 test users, small differences should not be read as meaningful. The 33-point gap between recent popularity and the rest is large.

## Files

| File | Content |
|---|---|
| `Movie_Recommender.ipynb` | Notebook (English) |
| `Movie_Recommender_TR.ipynb` | Notebook (Turkish) |
| `movie_popularity_recommender.pkl` | Ranked list of last-14-days popular movies, with titles |
| `u.data`, `u.item`, `u.genre` | MovieLens 100k files |

## Tools

Python, NumPy, pandas, Matplotlib, scikit-learn, scikit-surprise
