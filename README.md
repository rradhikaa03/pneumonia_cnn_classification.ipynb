# 🩻 Pneumonia Detection using CNN

## Overview
This project implements a Convolutional Neural Network (CNN) to classify chest X-ray images as Pneumonia or Normal.

## Dataset
PneumoniaMNIST dataset (MedMNIST collection)
- 4,708 training images
- 624 test images
- Binary classification

## Model Architecture
- Conv2D + MaxPooling layers
- Fully connected dense layer
- Sigmoid output for binary classification

## Results
- Test Accuracy: 88%
- Recall (Pneumonia class): 92%
- Precision (Pneumonia class): 89%

## Tools Used
- Python
- TensorFlow / Keras
- TensorFlow Datasets
- Matplotlib
- Scikit-learn

## Conclusion
The CNN model demonstrates strong performance in detecting pneumonia cases, achieving high recall, which is critical in medical screening applications.
