# Which Streaming Service Is Better? A Visual Analysis of Netflix, Hulu, Prime Video and Disney+ Movie Catalogues

A visual comparison of the movie catalogues of four streaming services: 16,744 movies, 17,381 movie–platform rows. It covers catalogue size, IMDb and Rotten Tomatoes scores, recency, age ratings and genres.

Data: Movies on Netflix, Prime Video, Hulu and Disney+ (Kaggle).
Reference: "Best Streaming Service Analysis" in Aman Kharwal's data repository. That analysis uses the TV-show version of this data, which is not available, so its code is applied to the movie data, which has the same columns.

## Platform scorecard

| Platform | Movies | Median IMDb | Movies IMDb 7+ | Share IMDb 7+ | Median year | Rated "all" |
|---|---|---|---|---|---|---|
| Netflix | 3,560 | 6.3 | 1,011 | 28% | 2016 | 4% |
| Hulu | 903 | 6.2 | 234 | 26% | 2016 | 6% |
| Prime Video | 12,354 | 5.9 | 2,529 | 20% | 2010 | 3% |
| Disney+ | 564 | 6.5 | 181 | 32% | 2003 | 49% |

## Key findings

- There is no single best platform:
  - Prime Video has the most movies and the most good movies, but the lowest average quality.
  - Disney+ is small, older and family-oriented, with the highest median score.
  - Netflix and Hulu focus on recent movies.
- Rotten Tomatoes scores are missing for 69% of the movies. The age rating is missing for more than half.
- The reference has three problems:
  - Its filter line has a missing bracket, so only movies with an odd Rotten Tomatoes score enter its charts: 2,508 rows instead of 5,484.
  - It sets missing scores to 0, which collapses the platform means. For Prime Video, the Rotten Tomatoes mean drops from 64.3 to 16.0.
  - It ranks platforms by count alone.

## Files

| File | Content |
|---|---|
| `Streaming_Services.ipynb` | Notebook |
| `MoviesOnStreamingPlatforms_updated.csv` | Data |

## Tools

Python, pandas, NumPy, Matplotlib, seaborn
