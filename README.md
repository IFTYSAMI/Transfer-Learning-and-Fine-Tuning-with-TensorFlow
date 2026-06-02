# Transfer Learning and Fine-Tuning with TensorFlow for Image Classification

## Project Overview

This project explores the concepts of Transfer Learning and Fine-Tuning in Deep Learning using TensorFlow and Keras. A pre-trained MobileNetV2 model is utilized as the feature extraction backbone for classifying images from the Cats vs Dogs dataset.

The project demonstrates how pretrained convolutional neural networks can be reused to reduce training time, improve model performance, and achieve higher accuracy when working with limited datasets.

---

## Objectives

The main objectives of this project are:

- Understand the difference between trainable and non-trainable parameters.
- Explore layer freezing and feature extraction techniques.
- Implement transfer learning using MobileNetV2.
- Apply fine-tuning to improve model performance.
- Perform image classification on the Cats vs Dogs dataset.
- Evaluate the effectiveness of pretrained deep learning models.

---

## Dataset

Dataset Used:

- TensorFlow Datasets (TFDS)
- Cats vs Dogs Image Classification Dataset

The dataset contains thousands of labeled cat and dog images used for training, validation, and testing purposes.

---

## Technologies and Libraries

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- TensorFlow Datasets (TFDS)

---

## Methodology

### 1. Data Preparation

- Load dataset from TensorFlow Datasets.
- Split data into training, validation, and testing sets.
- Resize images according to MobileNetV2 input requirements.
- Normalize pixel values.
- Apply data augmentation techniques to improve generalization.

### 2. Transfer Learning

- Load MobileNetV2 with ImageNet pretrained weights.
- Freeze the base model layers.
- Add custom classification layers.
- Train only the newly added layers.

### 3. Fine-Tuning

- Unfreeze selected upper layers of MobileNetV2.
- Continue training with a lower learning rate.
- Improve feature adaptation for the target dataset.

### 4. Model Evaluation

- Monitor training and validation accuracy.
- Analyze loss curves.
- Compare performance before and after fine-tuning.

---

## Key Concepts Demonstrated

### Trainable Weights

Parameters that are updated during training through backpropagation.

### Non-Trainable Weights

Parameters that remain fixed and are not modified during training.

### Layer Freezing

A technique where pretrained layers are kept unchanged to preserve learned features.

### Transfer Learning

Using knowledge learned from a large dataset to solve a different but related task.

### Fine-Tuning

Unfreezing selected pretrained layers and retraining them on the target dataset for improved performance.

---

## Results

The implementation demonstrates that transfer learning significantly reduces training time while maintaining strong classification performance. Fine-tuning further improves model accuracy by adapting pretrained features to the Cats vs Dogs dataset.

---

## Educational Outcomes

Through this project, the following deep learning concepts were successfully explored:

- Convolutional Neural Networks (CNNs)
- Transfer Learning
- Feature Extraction
- Fine-Tuning Strategies
- Image Classification
- Data Augmentation
- Model Optimization

---

## Repository Structure

```
Transfer-Learning-and-Fine-Tuning-with-TensorFlow/
│
├── README.md
├── A TensorFlow and Keras project demonstrating trainable and non-trainable weights, layer freezing, transfer learning, and fine-tuning using MobileNetV2 on the Cats vs Dogs image   classification dataset.ipynb                                                                                                                                                           
└── images/
```

---

## Author

IFTY SAMI

Deep Learning and Artificial Intelligence Study Project
