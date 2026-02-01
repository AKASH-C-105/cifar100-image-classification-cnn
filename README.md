# CIFAR-100 Image Classification using CNN

Image classification on the CIFAR-100 dataset using a Convolutional Neural Network built with TensorFlow/Keras.

## Dataset

CIFAR-100 contains 60,000 32x32 color images across 100 classes:
- 50,000 training images
- 10,000 test images

## Model Architecture

- Conv2D (32 filters) → MaxPooling2D
- Conv2D (64 filters) → MaxPooling2D  
- Conv2D (128 filters)
- Flatten → Dense (128) → Dense (100, softmax)

## Results

- **Test Accuracy:** ~37%
- **Epochs:** 30

## Requirements
tensorflow matplotlib numpy

## Sample Predictions
The notebook includes visualization of sample predictions with original vs predicted labels.
