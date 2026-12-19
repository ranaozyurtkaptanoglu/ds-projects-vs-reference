# Flipkart Reviews: What Do Customers Really Think?

Three-class sentiment (positive / neutral / negative, from star ratings) for 2,304 Flipkart reviews of 231 electronics products. Compares the reference solution's VADER approach with TextBlob and with models trained on customers' own ratings.

Data: Flipkart Reviews (Kaggle).
Reference: "Flipkart Reviews Sentiment Analysis using Python" (Aman Kharwal), used because the data of the listed "App Reviews Sentiment Analysis" project is not available.

## Results (test set: 461 reviews; 394 positive, 43 negative, 24 neutral)

| Method | Accuracy | Macro F1 | Negative caught | Neutral caught |
|---|---|---|---|---|
| Reference: VADER (cleaned, stemmed text) | 0.83 | 0.52 | 0.49 | 0.17 |
| VADER (raw text) | 0.90 | 0.64 | 0.84 | 0.17 |
| TextBlob | 0.86 | 0.55 | 0.47 | 0.17 |
| TF-IDF + SVC | 0.93 | 0.73 | 0.65 | 0.29 |
| TF-IDF + SMOTE + Logistic Regression | 0.91 | 0.77 | 0.93 | 0.67 |

## Key findings

- The reference sums VADER scores over all reviews and concludes "neutral", while 84% of customers gave 4–5 stars: VADER's neutral score counts sentiment-free words, so its sum always dominates.
- Stemming and stopword removal weaken VADER ("amazing" → "amaz", "not good" → "good"): negative recall drops from 0.84 on raw text to 0.49.
- Balancing the training data with SMOTE lets Logistic Regression catch 93% of negative and 67% of neutral reviews.
- The most frequent complaint is camera quality.

## Files

| File | Content |
|---|---|
| `Flipkart_Reviews.ipynb` | Notebook |
| `flipkart_reviews.csv` | Data |
| `flipkart_tfidf.pkl` | Fitted TF-IDF vectoriser |
| `flipkart_model.pkl` | Logistic Regression model (Positive / Neutral / Negative) |

## Tools

Python, pandas, Matplotlib, seaborn, neattext, TextBlob, WordCloud, vaderSentiment, NLTK (SnowballStemmer), scikit-learn, imbalanced-learn
