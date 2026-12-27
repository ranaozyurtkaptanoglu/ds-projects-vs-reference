# Movie Recommender: Popularity, Correlation and Hybrid Recommendation

This project recommends 10 movies per user on the MovieLens 100k data (943 users, 1,682 movies, 100,000 ratings, September 1997 – April 1998). It trains on the first 80% of the ratings by time and tests on the last 20%, for the 109 users who also rated before the cut-off (7 March 1998).

Measures:
- Hit rate: the share of users for whom at least one of the 10 recommendations was watched (rated) in the test period.
- Precision@10: the share of recommendations that were watched.

Methods from class:
- Popularity: the most rated movies (value_counts), excluding movies the user already watched.
- Popularity of the last two weeks before the cut-off.
- Similar movies by correlation: pivot_table + corrwith, for movies with more than 100 ratings (example: Star Wars).

Reference: "Hybrid Recommendation System" by Aman Kharwal, from the assignment's project list.
- TF-IDF content similarity combined with Surprise SVD; the two lists are merged with set and cut to 10.
- Its fashion data is not reachable here, so the same method is applied to MovieLens. It has no evaluation.

## Results (test period)

| Method | Hit rate | Precision@10 |
|---|---|---|
| Popularity, last two weeks | **72.5%** | **0.177** |
| Popularity, whole period | 46.8% | 0.128 |
| Reference: content (TF-IDF) | 31.2% | 0.045 |
| Reference: collaborative (SVD) | 36.7% | 0.072 |
| Reference: hybrid | 36.7% | 0.057 |

## Key findings

- The movies users watch next are best predicted by what everyone was watching in the last two weeks (Titanic, Air Force One, Good Will Hunting).
- Correlation finds similar movies well (Star Wars → The Empire Strikes Back, Return of the Jedi) but recommends older catalogue movies.
- The reference's hybrid does not beat SVD alone: merging with set makes the order arbitrary.

## Files

| File | Content |
|---|---|
| `Movie_Recommender.ipynb` | Notebook |
| `u.data`, `u.item`, `u.genre` | MovieLens 100k data |
| `movie_popularity_recommender.pkl` | The 50 most popular movies of the last two weeks |

## Tools

Python, NumPy, pandas, Matplotlib, seaborn, scikit-learn, scikit-surprise
