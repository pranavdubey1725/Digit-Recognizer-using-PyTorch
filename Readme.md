# Digit Recognizer using CNN (PyTorch)

## Overview
This project implements a Convolutional Neural Network (CNN) from scratch in PyTorch
to classify handwritten digits from the MNIST dataset.

The goal is to understand low-level deep learning concepts such as tensors,
manual training loops, optimizers, and model persistence.

## Dataset
- MNIST handwritten digits dataset
- 60,000 training images, 10,000 test images
- Image size: 28×28 grayscale

## Model Architecture
- Conv2D (32 filters) + ReLU + MaxPooling
- Conv2D (64 filters) + ReLU + MaxPooling
- Fully Connected layer (128 units)
- Dropout for regularization
- Output layer (10 classes)

## Training Details
- Framework: PyTorch
- Optimizer: Adam (with weight decay)
- Loss Function: CrossEntropyLoss
- Epochs: 5
- Batch Size: 64

## Results
- Final Test Accuracy: ~98–99%
- Stable convergence with weight decay
- Strong generalization on unseen data

## Key Learnings
- Difference between Keras and PyTorch workflows
- Manual training loops and gradient handling
- Optimizer tuning and regularization
- Saving and loading trained models

## Tech Stack
- Python
- PyTorch
- NumPy
- Matplotlib

## Author
Pranav Dubey
