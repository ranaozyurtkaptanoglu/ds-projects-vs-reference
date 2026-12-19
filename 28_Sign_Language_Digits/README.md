# Sign Language Digits: CNN Accuracy on People Never Seen Before

This project classifies hand photos of sign language digits (0–9). The data is the Sign Language Digits Dataset, prepared by students of Ankara Ayrancı Anadolu High School under the Apache 2.0 license. It has 2,062 photos, about 205 per digit, from roughly 218 students.

Reference: "Sign Language Classification with Python" by Aman Kharwal, from the assignment's project list.
- A CNN with two Conv2D(32) layers and Dense(512).
- Strong augmentation: 40° rotation, shifts, zoom and horizontal flip.
- 10 epochs, with the test set used as validation during training.
- `model.evaluate` is called on unscaled (0–255) test images, although training used images divided by 255.

The reference's data, Sign Language MNIST (letters, on Kaggle), could not be reached. The same method was applied to this digit dataset, with 10 outputs instead of 26. `fit_generator` and `predict_classes` were replaced by their current equivalents.

## Method

- **Student groups:** the file numbers are sequential per student (IMG_1118 = 0, IMG_1119 = 1, …). This gives 220 groups, 190 of them with all ten digits.
- **Main evaluation, split by student:**
  - training: 140 students
  - validation: 36 students
  - test: 44 students (416 photos)
  - Test and validation hands are never seen in training.
- **Random split:** an 80/20 split by photo, as in the reference, used for comparison.
- **Candidates on validation students** (2 seeds each):
  - reference network with and without flip
  - the class CNN (day12 pattern: Conv2D 32-64, Dense 128, Dropout, EarlyStopping, 64x64 colour), with and without light augmentation (no flip)
  - frozen VGG16 transfer learning
- **Final measurement:** the selected model and the reference, each with 3 seeds, on the test students.

## Results

| Model | Validation students | Test students (mean of 3 seeds) |
|---|---|---|
| Reference CNN (flip, 10 epochs) | 51.8% | 48.0% |
| Reference CNN, no flip | 67.5% | |
| VGG16 transfer learning | 92.7% | |
| Class CNN, no augmentation | 94.2% | |
| **Class CNN, light augmentation without flip (selected)** | **98.1%** | **98.2%** |

## Key findings

- **The reference is unstable.** On the random split, three seeds give 63%, 10% and 43%; the 10% run collapses to chance. Its training accuracy (10–39%) is lower than its validation accuracy, so 10 epochs with heavy augmentation leave it under-trained.
- **Horizontal flipping hurts.** Switching it off alone raises validation from 51.8% to 67.5%. Flipping turns a right hand into a left hand.
- **The unscaled test images matter little.** Evaluating on raw pixels changes accuracy by only 2–3 points.
- **The selected CNN reaches 98.2% on unseen students.** On the random split it gets 96.8%, so photos of the same student in training did not inflate the result here.
- **4 is the hardest digit.** In the first seed's model, 6 of 42 photos of 4 were missed, and 4 of them were read as 6. The errors gather in a few students.

## Files

| File | Content |
|---|---|
| `Sign_Language_Digits.ipynb` | Notebook (English) |
| `Sign_Language_Digits_TR.ipynb` | Notebook (Turkish) |
| `sign_digits_cnn.keras` | Selected CNN (first seed), input 64x64x3 scaled to 0–1 |
| `Dataset.zip` | Unzip next to the notebook to get the `Dataset/0..9` folders (with the dataset's LICENSE and README) |

The notebook also needs `vgg16_weights_tf_dim_ordering_tf_kernels_notop.h5` (ImageNet VGG16 weights, no top) in the same folder.

## Tools

Python, NumPy, pandas, OpenCV, Matplotlib, seaborn, scikit-learn, TensorFlow/Keras
