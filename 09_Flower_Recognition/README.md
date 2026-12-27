# Flower Recognition: CNN and Transfer Learning

Classifying 4,317 flower photos (daisy, dandelion, rose, sunflower, tulip) with a CNN trained from scratch and with transfer learning on VGG16, and comparing them with the reference solution's larger CNN.

Data: Flowers Recognition (Kaggle, Alexander Mamaev).
Reference: "Flower Recognition with Python" (Aman Kharwal, thecleverprogrammer.com).

## Results

| | Our CNN | Our VGG16 | Reference CNN |
|---|---|---|---|
| Method | Small CNN + BatchNorm, Dropout, early stopping | Pre-trained VGG16 (frozen) + Flatten + Dense(1024), as in class | Larger CNN with augmentation |
| Test accuracy | about 47–55% (unstable between runs) | 79% (stable) | about 59–62% after 10 epochs |
| Train – test gap | about 7–12 points | about 11–15 points | about 3–4 points |

All three use the same train / validation / test photos. The reference trains for 64 epochs; on a CPU we trained it for 10.

## Key findings

- The small CNN trained from scratch stays low and unstable; the reference's larger network with augmentation does a little better.
- Transfer learning with VGG16 gives the best and most stable accuracy.
- Dandelions are recognised best; daisies and sunflowers are the hardest classes.

## Files

| File | Content |
|---|---|
| `Flower_Recognition.ipynb` | Notebook |
| `flower_model.h5` | VGG16 + classifier, takes a 128x128 image scaled to 0–1 (about 160 MB) |

The image data (about 240 MB) and the VGG16 weights file are not included; download them from Kaggle and from Keras applications.

## Tools

Python, OpenCV, NumPy, pandas, Matplotlib, seaborn, scikit-learn, TensorFlow/Keras
