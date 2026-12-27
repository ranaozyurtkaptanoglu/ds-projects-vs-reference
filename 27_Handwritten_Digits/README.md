# Handwritten Digit Recognition: From Naive Bayes to CNN

This project classifies handwritten digits from scikit-learn's built-in digits dataset. It has 1,797 images of 8x8 pixels, with pixel values from 0 to 16 and 174–183 images per digit.

Reference: "Data Science Project on – Handwritten Digits" by Aman Kharwal, from the assignment's project list.
- Gaussian Naive Bayes with default settings.
- `train_test_split(x, y, random_state=0)`: 450 test images.
- The reported accuracy is 83.3%, and this was reproduced exactly.

## Method

- **Same test split as the reference:** 450 images; all models are trained on the same training data and measured on the same test images.
- **Classifiers from class, default settings,** in the `algo_test` style of a model list and a loop: GaussianNB, BernoulliNB, LogisticRegression, KNN, DecisionTree, RandomForest, GradientBoosting and SVC.
- **Neural networks:** an ANN and the MNIST CNN from class, with pixels divided by 16, a 10% validation split, Dropout and EarlyStopping.

## Results (test accuracy, 450 images)

- **SVC: 99.1% (4 errors)**
- KNN: 98.0%
- RandomForest: 97.8%
- ANN and CNN: 97.3–97.8% (they change slightly from run to run)
- GradientBoosting: 95.3%
- LogisticRegression: 95.1%
- BernoulliNB: 85.1%
- DecisionTree: 84.0% (100% in training: it memorises)
- Reference GaussianNB: 83.3% (75 errors)

## Key findings

- **SVC cuts test errors from 75 to 4.** Its training (99.5%) and test (99.1%) accuracies are almost equal, so it does not memorise.
- **Naive Bayes does not fit images:** it assumes independent, normally distributed pixels. The reference's most frequent error is reading 2 as 8; SVC never makes it.
- **The CNN is close but not better here:** on tiny 8x8 images it stays below SVC.
- **Most of SVC's 4 errors are ambiguous:** for example, a 9 with an open loop that looks like a 5.
- Because all models are compared on the same test data, picking the best is a little optimistic; the 16-point gap to Naive Bayes is still very large.
- **A naming error in the reference:** it calls the method "unsupervised learning", but training on labels makes it supervised classification.

## Files

| File | Content |
|---|---|
| `Handwritten_Digits.ipynb` | Notebook (English) |
| `Handwritten_Digits_TR.ipynb` | Notebook (Turkish) |
| `digits_model.pkl` | SVC model, trained on the training split |

The data loads from scikit-learn (`load_digits`), so no data file is needed.

## Tools

Python, NumPy, pandas, Matplotlib, seaborn, scikit-learn, TensorFlow/Keras
