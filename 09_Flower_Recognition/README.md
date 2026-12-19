# Flower Recognition: CNN and Transfer Learning

Classifying 4,317 flower photos (daisy, dandelion, rose, sunflower, tulip) with a CNN trained from scratch and with transfer learning on VGG16, with measures against overfitting, and comparing them with the reference solution's larger CNN.

Data: Flowers Recognition (Kaggle, Alexander Mamaev).
Reference: "Flower Recognition with Python" (Aman Kharwal, thecleverprogrammer.com).

## Results

| | Our CNN | Our VGG16 | Reference CNN |
|---|---|---|---|
| Method | Small CNN + BatchNorm, Dropout, augmentation, early stopping | Pre-trained VGG16 features + small classifier (GAP, l2, Dropout, early stopping) | Larger CNN with augmentation |
| Test accuracy | about 43–57% (unstable between runs) | about 78% (stable) | about 60–64% after 10 epochs |
| Train – test gap | 2–4 points | about 9 points | about 3 points |
| Training time (CPU) | 7–17 min | about 3–4 min | about 20 min |

All three use the same train / validation / test photos. The reference trains for 64 epochs; on a CPU we trained it for 10.

## Key findings

- Without regularisation the small CNN memorised the photos (train 99%, test 59%); BatchNorm, Dropout, augmentation and early stopping removed the gap but left accuracy low and unstable.
- Transfer learning gives the best and most stable accuracy and trains fastest.
- Rose–tulip and dandelion–daisy are confused most.

## Files

| File | Content |
|---|---|
| `Flower_Recognition.ipynb` | Notebook |
| `flower_model.keras` | VGG16 + classifier, takes a 128x128 image scaled to 0–1 |

The image data (about 240 MB) and the VGG16 weights file are not included; download them from Kaggle and from Keras applications.

## Tools

Python, OpenCV, NumPy, pandas, Matplotlib, seaborn, scikit-learn, TensorFlow/Keras
