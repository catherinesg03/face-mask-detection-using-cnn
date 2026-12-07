# Face Mask Detection using CNN

## Overview

This project implements a Convolutional Neural Network (CNN) to classify face images into two categories: **With Mask** and **Without Mask**.

The model uses deep learning techniques to learn image features and perform binary image classification.

## Dataset

The dataset contains two categories:
- With Mask
- Without Mask

- Training Images: 3,150
- Testing Images: 102
- Image Size: 150 × 150

**Dataset Link:** 

Training dataset: https://drive.google.com/drive/folders/1ITAsNudC03S5I2sOMfl_YujoZ_TZ24uK?usp=sharing
Testing dataset: https://drive.google.com/drive/folders/1by21bHauktDylbgmLz3OzhAZ4KVSk13S?usp=sharing

## Project Workflow

1. Loaded and prepared the face mask image dataset.
2. Resized images to 150 × 150 pixels.
3. Built a CNN architecture using convolutional and max-pooling layers.
4. Trained the model using the Adam optimizer and Sparse Categorical Crossentropy loss.
5. Evaluated the model using test data.
6. Tested predictions on sample images.

## Model Architecture

- Conv2D Layer (32 filters)
- MaxPooling2D
- Flatten Layer
- Dense Layer (100 neurons)
- Dense Layer (50 neurons)
- Output Layer (2 neurons with Softmax activation)

## Model Performance

**Test Accuracy: 96.08%**

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Google Colab

## Key Learning Outcomes

- Understanding CNN architecture for image classification.
- Working with image datasets and preprocessing.
- Training and evaluating deep learning models.
- Applying CNNs to a real-world classification problem.
