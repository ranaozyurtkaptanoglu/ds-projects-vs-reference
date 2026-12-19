# Hate Speech Detection: Telling Offensive Language Apart from Hate

Three-class classification of 24,783 tweets (hate speech / offensive language / neither, by annotator majority). The reference solution's CountVectorizer + Decision Tree approach is compared with models built only from course methods, on the same stratified test set.

Data: Hate Speech and Offensive Language (Davidson et al., 2017), Kaggle.
Reference: "Hate Speech Detection using Python" (Aman Kharwal). It is used because the listed "Next Word Prediction" project is a language-model task and its data is not available.

Note: the data contains real tweets with heavy abuse. The notebook shows no example texts or word clouds of the hate and offensive classes.

## Results (test set: 4,957 tweets; 286 hate)

| Method | Train acc. | Test acc. | Macro F1 | Hate caught | Hate predictions correct |
|---|---|---|---|---|---|
| Reference: CountVectorizer + Decision Tree | 0.999 | 0.875 | 0.70 | 0.34 | 0.36 |
| CountVectorizer + Random Forest | 0.997 | 0.897 | 0.70 | 0.24 | 0.49 |
| TF-IDF + SMOTE + Logistic Regression | 0.923 | 0.867 | 0.73 | 0.53 | 0.33 |

Figures are from the English notebook. Random Forest and Decision Tree have no fixed seed, so they shift by a few points between runs.

## Key findings

- Hate speech is only 6% of tweets, and all annotators agree on just 18% of hate-labelled tweets (75% for offensive).
- Accuracy is misleading here: labelling every tweet "offensive" already gives 77%. The reference reports only accuracy and memorises the training data.
- SMOTE + Logistic Regression memorises less and catches about twice as many hate tweets as Random Forest. It also raises more false alarms, so it fits as a screening step before human review.
- Words from hate lexicons ("monkey", "colored", "oreo", "yankee") also appear often in harmless tweets, so context matters more than word lists.

## Files

| File | Content |
|---|---|
| `Hate_Speech.ipynb` | Notebook |
| `twitter.csv` | Data |
| `hate_tfidf.pkl` | Fitted TF-IDF vectoriser |
| `hate_model.pkl` | Logistic Regression model (Hate / Offensive / Neither) |

## Tools

Python, pandas, Matplotlib, seaborn, neattext, WordCloud, NLTK (SnowballStemmer), scikit-learn, imbalanced-learn
