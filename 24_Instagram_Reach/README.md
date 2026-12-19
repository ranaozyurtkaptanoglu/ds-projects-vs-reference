# Instagram Reach Analysis: Where and Why Are Posts Seen?

This project visualises 99 Instagram posts of a data science account. For each post the data gives impression sources, likes, saves, comments, shares, profile visits and follows. It then tests how reliable the reference's impression model is.

Reference: "Instagram Reach Analysis" by Aman Kharwal, from the assignment's project list.
- **Visuals:** impression-source distributions, a source pie, caption and hashtag word clouds, and engagement-vs-impression scatter plots.
- **Model:** a `PassiveAggressiveRegressor` that predicts Impressions from Likes, Saves, Comments, Shares, Profile Visits and Follows.
- **Evaluation:** one `train_test_split(test_size=0.2, random_state=42)` with 20 test posts, reporting R² ≈ 0.94.
- **Pie chart bug:** the reference passes a 4-item list to `px.pie` alongside the 99-row table, which errors in current Plotly. It is redrawn here from the source totals.

## Key visual findings

- **Impression sources:** 49.7% come from followers' home feed, 38.1% from hashtags, 9.1% from explore and 3.0% from other sources.
- **What lifts a post above average:** home impressions are stable from post to post. Hashtag and explore reach is very skewed and makes the difference: in 24 posts, hashtags bring more impressions than home.
- **Correlation with impressions:** likes 0.90, hashtag impressions 0.89, follows 0.80, profile visits 0.77, saves 0.63, shares 0.48, comments 0.25. These are correlations, not causes; more impressions also produce more likes.
- **Profile visits to follows:** 31.2% of profile visits turn into follows.

## Model reliability (100 different train/test splits)

| Method | Median R² | Worst 10% | Lowest R² | Splits with R² < 0.8 |
|---|---|---|---|---|
| Reference: PassiveAggressive | 0.745 | 0.323 | -0.864 | 65% |
| Linear Regression | 0.845 | 0.715 | 0.579 | 31% |
| Random Forest | 0.809 | 0.699 | 0.574 | 46% |
| **Linear Regression (log)** | **0.882** | **0.796** | 0.591 | **12%** |

- **The reference's 0.94 does not hold up:** it is reproduced on its own split (0.945), but it comes from a lucky split.
- **Same split, different seed:** changing only the model seed moves R² between 0.869 and 0.945.
- **Retrospective, not a forecast:** all six features are measured after a post has been seen, so the model explains reach after the fact. It cannot forecast a new post's reach.

## Files

| File | Content |
|---|---|
| `Instagram_Reach.ipynb` | Notebook (English) |
| `Instagram_Reach_TR.ipynb` | Notebook (Turkish) |
| `instagram_impressions_model.pkl` | Log-linear regression; use `np.exp(model.predict(np.log1p(X)))` |
| `Instagram.csv` | Data |

## Tools

Python, NumPy, pandas, Matplotlib, seaborn, WordCloud, scikit-learn
