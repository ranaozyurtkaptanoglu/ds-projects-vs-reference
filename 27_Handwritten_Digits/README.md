# Handwritten Digit Recognition: From Naive Bayes to CNN

This project classifies handwritten digits from scikit-learn's built-in digits dataset. It has 1,797 images of 8x8 pixels, with pixel values from 0 to 16 and 174–183 images per digit.

Reference: "Data Science Project on – Handwritten Digits" by Aman Kharwal, from the assignment's project list.
- Gaussian Naive Bayes with default settings.
- `train_test_split(x, y, random_state=0)`: 450 test images.
- The reported accuracy is 83.3%, and this was reproduced exactly.

## Method

- **Same test split as the reference:** 450 images. 20% of the training data (270 images) was kept as validation, so the model could be selected without looking at the test.
- **Classifiers from class, default settings:** GaussianNB, BernoulliNB, MultinomialNB, LogisticRegression, KNN, DecisionTree, RandomForest, GradientBoosting, AdaBoost and SVC.
- **Neural networks:** an ANN and a CNN, with pixels scaled by dividing by 16, Dropout and EarlyStopping. Each was trained with 3 seeds and compared by its mean.
- **Selection:** the model with the best validation accuracy was retrained on all training data and measured once on the test.

## Results

| Model | Validation | Test | Test errors |
|---|---|---|---|
| Reference: GaussianNB | 86.7% | 83.3% | 75 |
| LogisticRegression | 97.0% | 95.1% | |
| RandomForest | 98.2% | 97.8% | |
| KNN | 99.3% | 98.0% | |
| CNN (mean of 3 seeds) | 99.4% | 98.7% | |
| **SVC (selected)** | **99.6%** | **99.1%** | **4** |

## Key findings

- **The selected SVC cuts test errors from 75 to 4.** Its training (99.5%) and validation (99.6%) accuracies are almost equal, so it does not memorise.
- **Naive Bayes does not fit images:** it assumes independent, normally distributed pixels. Neighbouring pixels move together, and 49% of all pixel values are exactly 0. The reference's most frequent error is reading 2 as 8 (15 times); SVC never makes it.
- **CNN is close but not better here:** on tiny 8x8 images it reaches 99.4% on validation. The gap to SVC is less than one validation error.
- **Most of SVC's 4 errors are ambiguous:** for example, a 9 with an open loop that looks like a 5.
- **A naming error in the reference:** it calls the method "unsupervised learning", but training on labels makes it supervised classification.

## Files

| File | Content |
|---|---|
| `Handwritten_Digits.ipynb` | Notebook (English) |
| `Handwritten_Digits_TR.ipynb` | Notebook (Turkish) |
| `digits_model.pkl` | Selected SVC model, trained on the full training split |

The data loads from scikit-learn (`load_digits`), so no data file is needed.

## Tools

Python, NumPy, pandas, Matplotlib, seaborn, scikit-learn, TensorFlow/Keras
