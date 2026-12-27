# Article Recommendation: How Accurate Are Content-Based Recommendations

This project measures a content-based article recommender. The data is 34 articles from amanxai.com, each with its title and opening paragraph (38–111 words). For every article the recommender suggests 4 others by cosine similarity of the texts.

The data has no topic or click information, so each article was given one of 6 topic labels by its title: algorithm, clustering, NLP, prediction projects, book lists, Python tips. The labels are used only for evaluation. The measure is precision@4: the share of the 4 recommendations that come from the same topic as the article being read. Random recommendations score 0.159.

Reference: "Article Recommendation System with Machine Learning" by Aman Kharwal, from the assignment's project list.
- TF-IDF with English stop words removed, cosine similarity, top 4 by `argsort()[-5:-1]`.
- The reference reports no evaluation; it shows one example (Agglomerative Clustering → 4 clustering articles).
- Its `TfidfVectorizer(input=articles, ...)` argument raises an error in current scikit-learn; it had no effect in old versions, so only that argument was removed.

## Method (from class)

- **Vectorizer:** CountVectorizer from class, with English stop words removed, instead of the reference's TF-IDF.
- **Fixed recommendation step:** articles with similarity above 0.99 (the article itself and copies of the same text) are not candidates; the 4 most similar of the rest are recommended.
- The fix is also applied to the reference's TF-IDF, to separate the effect of the two changes.

## Results (precision@4, all 34 articles)

- Random recommendation: 0.159
- Reference: TF-IDF, stop words removed: 0.500
- TF-IDF with the fixed recommendation step: 0.485
- **CountVectorizer with the fixed step: 0.566**

Precision@4 by topic:

| Topic | CountVectorizer | Reference |
|---|---|---|
| Python tips | 0.75 | 0.38 |
| Clustering | 0.96 | 0.96 |
| Algorithm | 0.56 | 0.50 |
| Book lists | 0.45 | 0.50 |
| Prediction | 0.25 | 0.17 |
| NLP | 0.20 | 0.30 |

## Key findings

- **The reference recommends the article being read:** the same text appears twice (rows 2 and 5), and `argsort()[-5:-1]` then puts the article itself, or its copy, in the list. This inflates its score; fixing it lowers TF-IDF to 0.485.
- **The biggest gain is in Python tips:** "python" appears in 23 of 34 articles, so TF-IDF lowers its weight. CountVectorizer keeps the Python articles together.
- **About half of the recommendations are off-topic for both methods.** Book lists are written with the words of their field, so a deep-learning book list gets deep-learning articles; that may still be useful.
- With 34 articles, one recommendation changes the result by about 0.007; differences should be read with care.

## Limits

- The topic labels were assigned by hand from the titles.
- The texts are opening paragraphs, not full articles.
- There is no click data; a test on a real blog would show whether readers use the recommendations.

## Files

| File | Content |
|---|---|
| `Article_Recommender.ipynb` | Notebook (English) |
| `Article_Recommender_TR.ipynb` | Notebook (Turkish) |
| `article_recommender.pkl` | Fitted CountVectorizer, titles and the table of 4 recommendations per article |
| `articles.csv` | The 34 articles (from Aman Kharwal's Website-data repository) |

## Tools

Python, NumPy, pandas, Matplotlib, seaborn, scikit-learn
