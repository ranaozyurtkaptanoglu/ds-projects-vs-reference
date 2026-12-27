# Classification with Neural Networks: Fashion-MNIST Clothing Images

This project trains neural networks to sort 28×28 black-and-white clothing images into 10 classes. The data is Fashion-MNIST: 60,000 training and 10,000 test images. Every model is measured on the same 10,000 test images, which are never used during training.

The notebook loads the data with `tf.keras.datasets.fashion_mnist.load_data()`, as with MNIST in class.

Reference: "Classification with Neural Networks" by Aman Kharwal, from the assignment's project list.
- Model: Flatten → Dense(300, ReLU) → Dense(100, ReLU) → Dense(10, softmax).
- Training: sgd for 30 epochs, with the first 5,000 training images used for validation.
- The reference never measures test accuracy, and it predicts on unscaled test images. Its published training log stays at about 10% accuracy, i.e. chance level.

## Results (10,000 test images)

Results change slightly from run to run, because the weights start randomly; the second figure is from another run.

- Artificial neural network (Dense 64-128-256-128-64, EarlyStopping, 133,386 parameters): 87.12% (87.31%)
- CNN, simple class model (Conv2D 12 filters, 20,410 parameters): 89.31% (89.75%)
- CNN, two conv layers (32/64) + Dropout + EarlyStopping (225,034 parameters): 90.59% (90.79%)
- Reference: Dense 300-100 (sgd, 266,610 parameters), scaled test images: 87.80% (87.84%)
- Reference, unscaled test images as in the reference: 84.27% (84.43%)

## Key findings

- Convolution layers make the difference. Even the smallest class CNN beats the reference's 13× larger Dense network.
- The two-layer CNN with Dropout is the most accurate model.
- Shirt is the hardest class, with about 70% recall. It is mostly confused with T-shirt, pullover and coat.
- The class CNN used `from_logits=True` with a softmax output. Keras warns about this mismatch, so the correct default is used here.

## Files

| File | Content |
|---|---|
| `Fashion_NN.ipynb` | Notebook |
| `fashion_cnn.h5` | Best model: CNN with two conv layers and Dropout |

## Tools

Python, NumPy, pandas, Matplotlib, seaborn, scikit-learn, TensorFlow/Keras
