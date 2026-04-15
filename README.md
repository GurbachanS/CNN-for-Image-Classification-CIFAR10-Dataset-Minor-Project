
# 🖼️ CIFAR-10 Image Classification using CNN

## 📌 Overview

This project builds a **Convolutional Neural Network (CNN)** using PyTorch to classify images from the CIFAR-10 dataset into 10 categories.
It covers the complete pipeline including data loading, preprocessing, model building, training, and evaluation.

---

## 📊 Dataset

* Dataset: CIFAR-10
* Total images: 60,000

  * Training: 50,000
  * Testing: 10,000
* Image size: 32 × 32 (RGB)
* Classes: 10

### Categories:

* Airplane
* Automobile
* Bird
* Cat
* Deer
* Dog
* Frog
* Horse
* Ship
* Truck

---

## ⚙️ Tech Stack

* Python
* PyTorch
* Torchvision
* NumPy

---

## 🔄 Workflow

### 1. Data Preprocessing

* Converted images to tensors
* Normalized pixel values using:

  * Mean = (0.5, 0.5, 0.5)
  * Std = (0.5, 0.5, 0.5)
* Loaded dataset using DataLoader (batch size = 64)

---

### 2. Model Architecture

#### Convolutional Layers:

* Conv2D (3 → 32) + ReLU + MaxPool
* Conv2D (32 → 64) + ReLU + MaxPool
* Conv2D (64 → 128) + ReLU + MaxPool

#### Fully Connected Layers:

* Flatten Layer
* Linear (2048 → 256) + ReLU
* Linear (256 → 10)

---

### 3. Training

* Loss Function: CrossEntropyLoss
* Optimizer: Adam
* Epochs: 10

---

### 4. Evaluation

* Model evaluated on test dataset using accuracy metric

---

## 🤖 Model Used

* Convolutional Neural Network (CNN)

---

## 📈 Results

### Training Loss:

| Epoch | Loss   |
| ----- | ------ |
| 1     | 0.7556 |
| 2     | 0.6321 |
| 3     | 0.5293 |
| 4     | 0.4282 |
| 5     | 0.3469 |
| 6     | 0.2791 |
| 7     | 0.2118 |
| 8     | 0.1725 |
| 9     | 0.1350 |
| 10    | 0.1135 |

---

## 🚀 Final Performance

* **Test Accuracy: ⭐ 74.71%**

---

## 🏆 Key Insights

* Loss consistently decreased → model learned effectively
* CNN captures spatial features well for image classification
* More epochs or advanced models can improve accuracy further

---

## ▶️ How to Run

```bash
git clone <repo-link>
cd cifar10-cnn
pip install torch torchvision
python app.py
```

---

## 📌 Future Improvements

* Apply Data Augmentation
* Add Dropout layers
* Increase epochs
* Try advanced models (ResNet, VGG)
* Hyperparameter tuning

---

## 👤 Author

**Gurbachan Singh**

---
