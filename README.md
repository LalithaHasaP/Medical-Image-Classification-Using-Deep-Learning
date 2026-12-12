# Medical Image Classification Using Deep Learning (Custom CNN)

## Overview

This project implements a **deep learning image classification system** to classify medical images into 21 distinct categories using a custom Convolutional Neural Network (CNN).

The model was developed and trained using **PyTorch**, with the goal of accurately identifying image classes through supervised learning. The project involved preprocessing a large medical image dataset, implementing a CNN architecture, training and validating the model, and generating predictions for an unseen test set.

This project was completed as a **group project** for **MSU CSE 404: Introduction to Machine Learning (Fall 2025)** at Michigan State University. The final model was submitted through a Kaggle competition as part of the course project.

---

## Key Features

- Custom CNN architecture implemented using **PyTorch**
- Image classification across 21 distinct classes
- Image preprocessing and normalization using Torchvision
- Data augmentation through random horizontal flipping and rotation
- Batch normalization and dropout for improved generalization
- GPU-accelerated model training using CUDA
- Model optimization using the Adam optimizer
- Training and validation performance tracking
- Automated prediction generation for unseen test images
- CSV generation formatted for Kaggle submission

---

## Model Architecture

The project uses a custom-built Convolutional Neural Network (CNN) designed to extract visual features from medical images and classify them into their respective categories.

**Architecture Details:**

- Input: RGB images resized to 128 × 128 pixels
- Convolutional Blocks: Four convolutional layers with 32, 64, 128, and 256 filters
- Batch Normalization: Applied after each convolutional layer
- Activation Function: ReLU
- Pooling: Max pooling after each convolutional block
- Global Average Pooling: Reduces spatial dimensions before classification
- Classifier: Fully connected layers with 128 hidden units
- Regularization: Dropout layers (0.5 and 0.3)
- Output: 21 class predictions

The model uses **Cross-Entropy Loss** for multi-class classification.

---

## Dataset

The dataset consists of medical images organized into three separate splits:

- **Training:** 317,002 images
- **Validation:** 67,921 images
- **Testing:** 67,952 images

The training and validation images are organized into class-specific directories, while the test images are stored in a single directory without labels.

Each image belongs to one of 21 classes represented by unique alphanumeric labels.

The dataset was provided through the course Kaggle competition and is not included in this repository.

---

## Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Deep Learning Framework | PyTorch |
| Image Processing | Torchvision, PIL |
| Data Handling | NumPy, Pandas |
| Model Training | CUDA, Adam Optimizer |
| Visualization | Matplotlib |
| Competition Platform | Kaggle |

---

## Training Details

| Parameter | Configuration |
|---|---|
| Model | Custom CNN |
| Framework | PyTorch |
| Image Size | 128 × 128 |
| Batch Size | 32 |
| Epochs | 5 |
| Optimizer | Adam |
| Learning Rate | 0.001 |
| Loss Function | Cross-Entropy Loss |
| Number of Classes | 21 |
| Hardware Acceleration | NVIDIA GPU (CUDA) |

**Image Preprocessing and Augmentation:**

Training images underwent the following transformations:

- Resizing to 128 × 128 pixels
- Random horizontal flipping
- Random rotation up to 10 degrees
- Conversion to tensors
- Normalization using ImageNet mean and standard deviation

Validation and test images underwent resizing, tensor conversion, and normalization without random augmentation.

**Training Process:**

The model was trained using mini-batch gradient descent over five epochs. After each epoch, performance was evaluated against the validation dataset using loss and classification accuracy.

The model weights associated with the highest validation accuracy were retained for generating test predictions.

---

## Results

The model achieved the following performance during training:

| Epoch | Training Accuracy | Validation Accuracy |
|---|---:|---:|
| 1 | 54.54% | 63.74% |
| 2 | 63.73% | 63.61% |
| 3 | 67.01% | 70.81% |
| 4 | 69.03% | **72.32%** |
| 5 | 70.12% | 72.23% |

**Best Validation Accuracy: 72.32%**

The trained model was subsequently used to generate predictions for all 67,952 test images.

Predictions were mapped back to their corresponding class labels and exported into a CSV file containing the required `filename` and `label` columns for Kaggle submission.

---

## Course Context

This project was completed as part of **CSE 404: Introduction to Machine Learning (Fall 2025)** at **Michigan State University**.

The project provided practical experience applying machine learning and deep learning concepts, including:

- Convolutional Neural Networks (CNNs)
- Supervised image classification
- Image preprocessing and data augmentation
- Neural network optimization and regularization
- GPU-accelerated model training
- Model validation and performance evaluation
- Collaborative machine learning development

**Project Type:** Group Project  
**Course:** CSE 404 – Introduction to Machine Learning  
**Institution:** Michigan State University
