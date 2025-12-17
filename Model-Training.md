# Model training

## Overview

The model training stage focuses on learning letter-level handwriting error patterns from digitized Minnesota Handwriting Assessment (MHA) samples. A convolutional neural network (CNN) was trained to perform multi-label classification, predicting the presence or absence of five predefined handwriting error types (Error_1 to Error_5) for each handwritten letter image.

The training pipeline was designed to be lightweight and computationally efficient, enabling feasibility under limited hardware resources and future integration into a real-time user interface.

## Input Data

Training data consisted of cropped handwritten letter images generated from instance-segmentation annotations. Although annotations were originally created using polygon-based instance segmentation, bounding boxes derived from these masks were used for the current training stage to simplify preprocessing and reduce computational overhead.

Each input image was:

Cropped at the letter level

Resized to 64 × 64 pixels

Represented using three RGB color channels

Normalized to a [0, 1] range

Corresponding labels were stored in a CSV file, where each row contained five binary values indicating the presence (1) or absence (0) of each handwriting error type.

## Model Architecture

A custom convolutional neural network was implemented using TensorFlow/Keras. The architecture consists of:

An input layer accepting 64 × 64 × 3 images

Two convolutional layers (32 and 64 filters, 3 × 3 kernel) with ReLU activation for feature extraction

Max-pooling layers to reduce spatial dimensions and retain salient features

A flattening layer to convert feature maps into a one-dimensional representation

A fully connected dense layer with 128 neurons and ReLU activation

An output layer with five neurons and sigmoid activation

Sigmoid activation enables independent probability estimation for each handwriting error, supporting multi-label classification where multiple errors may co-occur in a single letter.

## Training Configuration

The model was trained using:

Adam optimizer

Binary cross-entropy loss function

Accuracy as a training metric

The dataset was randomly shuffled and split into training and validation sets using an 80:20 ratio. Training was conducted for 20 epochs with a batch size of 16. Validation data were used to monitor generalization performance during training.

## Model Output

For each input letter image, the model produces a five-dimensional output vector representing the predicted probability of each handwriting error. These values are thresholded to generate binary outputs, which are displayed to users as individual error indicators.
[iWrite_Model_Training.ipynb](https://github.com/user-attachments/files/24202874/iWrite_Model_Training.ipynb)
