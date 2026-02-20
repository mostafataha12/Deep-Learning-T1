# 🌸 Flower Classification using Transfer Learning (MobileNetV2)

## 📌 Project Overview

This project implements a deep learning model for **multi-class flower image classification** using Transfer Learning.

A pre-trained Convolutional Neural Network (MobileNetV2) was fine-tuned to classify images into **14 different flower categories**. The model was trained and evaluated using a Kaggle Notebook environment.

---

## 📂 Dataset Description

The dataset contains:

- **14 flower classes**
- **13,618 training images**
- **98 validation images**
- **Total dataset size: 202MB**

### 🌼 Flower Categories

- Carnation  
- Iris  
- Bluebells  
- Golden English  
- Roses  
- Fallen Nephews  
- Tulips  
- Marigolds  
- Dandelions  
- Chrysanthemums  
- Black-eyed Daisies  
- Water Lilies  
- Sunflowers  
- Daisies  

---

## 🧠 Model Architecture

### 🔹 Base Model
- **MobileNetV2**
- Pre-trained on **ImageNet**
- `include_top=False`
- Input size: **224x224x3**

### 🔹 Custom Classification Head
- GlobalAveragePooling2D
- Dropout (0.4)
- Dense Layer (Softmax activation, 14 outputs)

---

## 🔄 Training Strategy

Training was performed in two phases:

### 1️⃣ Feature Extraction Phase
- Base model layers frozen
- Only classification head trained
- Learning rate: `0.001`
- Epochs: `5`

### 2️⃣ Fine-Tuning Phase
- Base model partially unfrozen
- First 100 layers frozen
- Remaining layers fine-tuned
- Learning rate reduced to `1e-5`
- Epochs: `5`

---

## 📊 Model Performance

Final Results:

- **Training Accuracy:** ~99.5%
- **Validation Accuracy:** ~99.7% – 99.8%
- **Validation Loss:** Decreased consistently across epochs

The model shows strong convergence and excellent generalization performance with no significant signs of overfitting.

---

## 🛠 Technologies Used

- Python
- TensorFlow / Keras
- MobileNetV2
- Kaggle Notebook
- Matplotlib

---
