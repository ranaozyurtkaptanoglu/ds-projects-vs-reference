# Classification with Neural Networks: Fashion-MNIST Clothing Images

This project trains neural networks to sort 28×28 black-and-white clothing images into 10 classes. The data is Fashion-MNIST: 60,000 training and 10,000 test images. Every model is measured on the same 10,000 test images, which are never used during training.

The notebook loads the data with `tf.keras.datasets.fashion_mnist.load_data()`. Where Keras' download address is unreachable, it falls back to the original `.gz` files from Zalando Research's GitHub repository.

Reference: "Classification with Neural Networks" by Aman Kharwal, from the assignment's project list.
- Model: Flatten → Dense(300, ReLU) → Dense(100, ReLU) → Dense(10, softmax).
- Training: sgd for 30 epochs, with the first 5,000 training images used for validation.
- The reference never measures test accuracy, and it predicts on unscaled test images. Its published training log stays at about 10% accuracy, i.e. chance level.

## Results (10,000 test images)

| Model | Test accuracy | Train–test gap | Parameters |
|---|---|---|---|
| Artificial neural network (Dense 64-128-256-128-64, EarlyStopping) | 86.88% | 5.0 pts | 133,386 |
| CNN, simple class model (Conv2D 12 filters) | 89.54% | 2.4 pts | 20,410 |
| CNN, two conv layers (32/64) + Dropout + EarlyStopping | **91.26%** | 2.2 pts | 225,034 |
| Reference: Dense 300-100 (sgd), scaled test images | 87.93% | 4.3 pts | 266,610 |
| Reference: Dense 300-100 (sgd), unscaled test images, as in the reference | 84.42% | – | 266,610 |

## Key findings

- Convolution layers make the difference. Even the smallest class CNN beats the reference's 13× larger Dense network.
- The two-layer CNN with Dropout is both the most accurate and the least overfitted.
- Shirt is the hardest class, with 69% recall. It is mostly confused with T-shirt, pullover and coat.
- The class CNN used `from_logits=True` with a softmax output. Keras warns about this mismatch, so the correct default is used here.

## Files

| File | Content |
|---|---|
| `Fashion_NN.ipynb` | Notebook |
| `fashion_cnn.keras` | Best model: CNN with two conv layers and Dropout |

## Tools

Python, NumPy, pandas, Matplotlib, seaborn, scikit-learn, TensorFlow/Keras
