# Sign Language Digits: CNN Accuracy on People Never Seen Before

This project classifies hand photos of sign language digits (0–9). The data is the Sign Language Digits Dataset, prepared by students of Ankara Ayrancı Anadolu High School under the Apache 2.0 license. It has 2,062 photos, about 205 per digit, from roughly 218 students.

Reference: "Sign Language Classification with Python" by Aman Kharwal, from the assignment's project list.
- A CNN with two Conv2D(32) layers and Dense(512).
- Strong augmentation: 40° rotation, shifts, zoom and horizontal flip.
- 10 epochs, with the test set used as validation during training.

The reference's data, Sign Language MNIST (letters, on Kaggle), could not be reached. The same method was applied to this digit dataset, with 10 outputs instead of 26. `fit_generator` was replaced by `fit`.

## Method

- **Student groups:** the file numbers are sequential per student (IMG_1118 = 0, IMG_1119 = 1, …). This gives 220 groups, 190 of them with all ten digits.
- **Split by student:** 176 training students and 44 test students (416 photos). Test hands are never seen in training.
- **Reference:** its CNN as it is (28x28 grey, flip, 10 epochs), on the same test students.
- **CNN from class:** the day12 skin cancer pattern (Conv2D 32-64, Dense 128) with Dropout(0.5), a 10% validation split and EarlyStopping, 64x64 colour images, no augmentation.
- **VGG16 transfer learning from class:** frozen ImageNet VGG16 + Flatten + Dense(1024).

## Results (test students, 416 photos; two runs)

- Reference CNN: 64.2% / 64.9%
- CNN from class: 92.5% / 88.9%
- **VGG16 transfer learning from class: 93.0% / 93.8%**

Results change from run to run because the weights start randomly.

## Key findings

- **The reference is under-trained:** its training accuracy is only about 40% after 10 epochs with heavy augmentation, and the horizontal flip turns a right hand into a left hand.
- **The methods from class are 24–29 points ahead** on students never seen in training; VGG16 is the most stable.
- **The hardest digits** are those whose signs differ by a single finger (6, 7, 8, 9).
- In an earlier version, light augmentation without flipping took the CNN to 98%; augmentation was not used in class, so it is not in this version.

## Files

| File | Content |
|---|---|
| `Sign_Language_Digits.ipynb` | Notebook (English) |
| `Sign_Language_Digits_TR.ipynb` | Notebook (Turkish) |
| `sign_digits_cnn.h5` | CNN from class, input 64x64x3 scaled to 0–1 |
| `Dataset.zip` | Unzip next to the notebook to get the `Dataset/0..9` folders (with the dataset's LICENSE and README) |

The notebook also needs `vgg16_weights_tf_dim_ordering_tf_kernels_notop.h5` (ImageNet VGG16 weights, no top) in the parent folder (`../`).

## Tools

Python, NumPy, pandas, OpenCV, Matplotlib, seaborn, scikit-learn, TensorFlow/Keras
