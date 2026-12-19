# Amazon Alexa Reviews: Finding Unhappy Customers

Detecting negative reviews (1–2 stars) among 3,150 Amazon Alexa reviews, where only 8% are negative. Compares the lexicon rule of the reference solution (TextBlob polarity) with models trained on customers' own ratings, including SMOTE for the imbalanced classes.

Data: Amazon Alexa Reviews (Kaggle).
Reference: the method of "ChatGPT Reviews Analysis with Python" (Aman Kharwal), applied to this data because the original data is not available.

## Results (test set: 613 reviews, 45 negative)

| | Reference: TextBlob rule | TF-IDF + SVC | TF-IDF + SMOTE + Logistic Regression |
|---|---|---|---|
| Accuracy | 0.91 | 0.94 | 0.93 |
| Negative reviews caught (recall) | 0.31 | 0.22 | 0.78 |
| Correct negative predictions (precision) | 0.36 | 1.00 | 0.51 |

## Key findings

- High accuracy is misleading here: a model that calls every review positive would be 92% accurate.
- Many complaints contain no negative word ("stopped working after a month"), so the lexicon rule misses them and also flags 25 positive reviews as negative.
- Balancing the training data with SMOTE lets Logistic Regression catch 78% of negative reviews, 2.5 times the reference rule.
- NPS is about 61; frequent phrases in negative reviews point to faults, sound quality and Prime-only features.

## Files

| File | Content |
|---|---|
| `Alexa_Reviews.ipynb` | Notebook |
| `amazon_alexa.tsv` | Data |
| `alexa_tfidf.pkl` | Fitted TF-IDF vectoriser |
| `alexa_model.pkl` | Logistic Regression model (0 = negative, 1 = positive) |

## Tools

Python, pandas, Matplotlib, seaborn, neattext, TextBlob, WordCloud, scikit-learn, imbalanced-learn
