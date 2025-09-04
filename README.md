# Cancer-Detection-Using-Histopathological-Images

# 🧠 Breast Cancer Detection using CNN & Transfer Learning  

## 📌 Project Overview  
This project implements a **basic Convolutional Neural Network (CNN)** to classify breast histopathological images into **cancerous (malignant) vs. non-cancerous (benign)**.  
We also experiment with **Transfer Learning (VGG16)** to improve performance.  

The dataset used is a subset of the **Breast Cancer Histopathological Dataset** available on [Kaggle](https://www.kaggle.com/datasets/paultimothymooney/breast-histopathology-images).  

---

## 🗂️ Dataset  
- **500 sample images** extracted from the Kaggle dataset.  
- Images are resized to **128×128**.  
- Pixel values are normalized to the range `[0,1]`.  

---

## ⚙️ Data Preprocessing  
- Image resizing → 128x128  
- Normalization → values scaled between `0–1`  
- Data split into **train (80%)** and **validation (20%)**  

---

## 🏗️ Model Architectures  

### 🔹 Basic CNN  
- 3 Convolutional layers  
- ReLU activation + MaxPooling  
