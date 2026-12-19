# Article Recommendation: How Accurate Are Content-Based Recommendations

This project measures a content-based article recommender. The data is 34 articles from amanxai.com, each with its title and opening paragraph (38–111 words). For every article the recommender suggests 4 others by cosine similarity of the texts.

The data has no topic or click information, so each article was given one of 6 topic labels by its title: algorithm, clustering, NLP, prediction projects, book lists, Python tips. The labels are used only for evaluation. The measure is precision@4: the share of the 4 recommendations that come from the same topic as the article being read. Random recommendations score 0.159.

Reference: "Article Recommendation System with Machine Learning" by Aman Kharwal, from the assignment's project list.
- TF-IDF with English stop words removed, cosine similarity, top 4 by `argsort()[-5:-1]`.
- The reference reports no evaluation; it shows one example (Agglomerative Clustering → 4 clustering articles).
- Its `TfidfVectorizer(input=articles, ...)` argument raises an error in current scikit-learn; it had no effect in old versions, so only that argument was removed.

## Methods (from class)

- **Vectorizers:** CountVectorizer and TfidfVectorizer. Each was tried with and without English stop words, with single words and with 1–2 word phrases: 8 settings.
- **Fixed recommendation function:** the article itself is removed, and only the first of two identical texts is kept as a candidate.
- **Selection:** the articles were split into 17 validation and 17 test queries, keeping topic shares. The setting with the best validation result is selected; on a tie, the first in the table wins.
- **Stability:** the split and the selection were repeated with 100 different `random_state` values.
- **Final model:** the same rule applied with all 34 articles as validation. It selected CountVectorizer with stop words removed and single words.

## Results

| Method | Validation (rs=42) | Test (rs=42) | Mean test over 100 splits |
|---|---|---|---|
| Random recommendation | | | 0.159 |
| Reference: TF-IDF, stop words removed | 0.529 | 0.471 | 0.496 |
| **Setting selected on validation** | 0.603 | 0.412 | **0.547** |

Precision@4 by topic, all 34 articles (in-sample for the final model):

| Topic | Final model | Reference |
|---|---|---|
| Python tips | 0.75 | 0.38 |
| Clustering | 0.96 | 0.96 |
| Algorithm | 0.56 | 0.50 |
| Book lists | 0.45 | 0.50 |
| Prediction | 0.25 | 0.17 |
| NLP | 0.20 | 0.30 |

## Key findings

- **Selection beats the reference in 92 of 100 splits:** the mean test result is 0.547 against 0.496.
- **A single split is misleading:** at `random_state=42` the selected setting stayed below the reference. With 17 queries, one recommendation changes the result by 0.015.
- **The reference recommends the article being read:** the same text appears twice (rows 2 and 5). `argsort()[-5:-1]` then puts the article itself, or its copy, in the list. These two hits also inflate the reference's NLP score; without them it is 0.20, the same as the final model.
- **The biggest gain is in Python tips:** "python" appears in 23 of 34 articles, so TF-IDF lowers its weight. CountVectorizer keeps the Python articles together.
- **About half of the recommendations are off-topic for both methods.** Book lists are written with the words of their field, so a deep-learning book list gets deep-learning articles. That may still be a useful recommendation, which shows a limit of the labels.

## Limits

- The topic labels were assigned by hand from the titles.
- The texts are opening paragraphs, not full articles.
- There is no click data; a test on a real blog would show whether readers use the recommendations.

## Files

| File | Content |
|---|---|
| `Article_Recommender.ipynb` | Notebook (English) |
| `Article_Recommender_TR.ipynb` | Notebook (Turkish) |
| `article_recommender.pkl` | Fitted CountVectorizer, titles, 4 recommendations per article and similarity matrix |
| `articles.csv` | The 34 articles (from Aman Kharwal's Website-data repository) |

## Tools

Python, NumPy, pandas, Matplotlib, seaborn, scikit-learn
