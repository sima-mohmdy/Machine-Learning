# CNN on Fashion-MNIST

## Overview
This assignment implements Convolutional Neural Networks (CNNs) for image classification using the Fashion-MNIST dataset.

## Dataset
- 60,000 training images and 10,000 test images
- Grayscale images with a size of 28×28 pixels
- 10 clothing categories
- Pixel values normalized to the range [0, 1]

## Models
Two CNN architectures were implemented and compared:

- **Model 1:** Basic CNN with Conv2D, MaxPooling, Dense, and Dropout layers.
- **Model 2:** CNN with additional regularization techniques and data augmentation.

## Evaluation
Models were evaluated using:
- Accuracy
- Precision, Recall, and F1-score
- Confusion Matrix
- Misclassified Image Analysis

## Results

| Model | Test Accuracy |
|---|---:|
| Basic CNN | 91.92% |
| CNN with Regularization | 91.37% |

The Basic CNN achieved slightly better test accuracy on this dataset.

## Technologies
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Scikit-learn
