# CNN Image Classification
A deep learning project for classifying natural and urban scene images using a Convolutional Neural Network (CNN).

The project uses the Intel Image Classification dataset and covers the workflow from image preprocessing and model training to evaluation and model export into TensorFlow SavedModel, TensorFlow Lite, and TensorFlow.js formats.

## Project Overview
Image classification is a fundamental computer vision task that enables machine learning systems to automatically recognize and categorize visual information.
In this project, a CNN model was developed to classify images into six scene categories:
- Buildings
- Forest
- Glacier
- Mountain
- Sea
- Street

The project was developed as part of the **Proyek Klasifikasi Gambar** learning path at Dicoding Indonesia.

## Objectives
- Prepare an image dataset for deep learning.
- Build a CNN-based image classification model.
- Apply image augmentation during training.
- Evaluate model performance on training, validation, and test data.
- Visualize model accuracy and loss.
- Export the trained model into multiple deployment-oriented formats.

## Dataset
The project uses the **Intel Image Classification** dataset.
The dataset contains six image categories:

| Class | Description |
|---|---|
| Buildings | Images of buildings |
| Forest | Forest and woodland scenes |
| Glacier | Glacier and ice scenes |
| Mountain | Mountain scenes |
| Sea | Sea and coastal scenes |
| Street | Urban street scenes |

The dataset was divided into:
- Training set: 70%
- Validation set: 15%
- Test set: 15%

The resulting dataset contains approximately **17,034 images**.

## Methodology
### 1. Data Preparation
The image data was prepared using TensorFlow/Keras image data pipelines.
The workflow includes:

- Image loading
- Image resizing
- Data splitting
- Image augmentation
- Batch processing

The model uses an input image size of **150 × 150 pixels** with three color channels.

### 2. CNN Architecture
The classification model was developed using a Keras Sequential architecture.
The network consists of multiple convolutional blocks containing:
- Conv2D
- BatchNormalization
- MaxPooling2D

The convolutional layers are followed by fully connected layers and a six-class output layer.

### 3. Training
The model was trained using:
- Optimizer: Adam
- Loss function: categorical crossentropy
- Batch size: 32
- Maximum epochs: 15
- Early stopping
- Learning-rate reduction

### 4. Evaluation
Model performance was evaluated using:
- Training accuracy
- Validation accuracy
- Test accuracy
- Training and validation loss
- Classification report
- Confusion matrix

## Results
The recorded final performance from the notebook was:

| Metric | Result |
|---|---:|
| Training Accuracy | **85.93%** |
| Validation Accuracy | **87.23%** |
| Test Accuracy | **86.03%** |

The model achieved approximately **86% test accuracy** across the six image classes.

## Model Export
The trained model was exported into three formats:

### TensorFlow SavedModel
```text
models/saved_model/
