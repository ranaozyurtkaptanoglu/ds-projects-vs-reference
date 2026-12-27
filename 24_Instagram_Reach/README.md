# Instagram Reach Analysis: Where and Why Are Posts Seen?

This project visualises 99 Instagram posts of a data science account. For each post the data gives impression sources, likes, saves, comments, shares, profile visits and follows. It then compares the reference's impression model with the regression methods from class.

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

## Model reliability

On the reference's own split (random_state=42), R²: reference PassiveAggressive 0.945, Linear Regression (log) 0.869, Linear Regression 0.802, Random Forest 0.735.

On five other splits (random_state 0–4), R² ranges:
- Reference PassiveAggressive: 0.17–0.944
- **Linear Regression (log): 0.80–0.90**
- Linear Regression: 0.76–0.87
- Random Forest: 0.71–0.89

- **The reference's 0.94 does not hold up:** it is reproduced on its own split, but other splits drop it as low as 0.17.
- **Same split, different seed:** changing only the model seed moves R² between 0.869 and 0.945.
- **Retrospective, not a forecast:** all six features are measured after a post has been seen, so the model explains reach after the fact. It cannot forecast a new post's reach.
- `PassiveAggressiveRegressor` was removed in scikit-learn 1.10, so the notebook was run with scikit-learn 1.8.

## Files

| File | Content |
|---|---|
| `Instagram_Reach.ipynb` | Notebook (English) |
| `Instagram_Reach_TR.ipynb` | Notebook (Turkish) |
| `instagram_impressions_model.pkl` | Log-linear regression; use `np.exp(model.predict(np.log1p(X)))` |
| `Instagram.csv` | Data |

## Tools

Python, NumPy, pandas, Matplotlib, seaborn, WordCloud, scikit-learn
