# 🐧 k-Nearest Neighbors (kNN) on Penguin Dataset

This project implements the k-Nearest Neighbors (kNN) algorithm **from scratch (no sklearn kNN used)** to classify penguin species.

---

## 🚀 Objective
Predict penguin species based on physical features using distance-based learning.

---

## 📊 Dataset
- Source: Seaborn Penguins Dataset  
- Cleaned by removing missing values  
- Features used:
  - bill_length_mm
  - bill_depth_mm
  - flipper_length_mm  

---

## ⚙️ How kNN Works
1. Calculate distance between points (Euclidean distance)  
2. Find the k nearest neighbors  
3. Take majority vote of nearest neighbors  
4. Assign class label  

---

## 🔢 Hyperparameter
- k = 7 (number of nearest neighbors)

---

## 🧠 Key Concept
Implemented **Euclidean Distance manually**:

\[
d = \sqrt{(x_1-x_2)^2 + (y_1-y_2)^2 + (z_1-z_2)^2}
\]

---

## 🤖 Algorithm Type
- Supervised Learning  
- Classification  
- Instance-based learning  

---

## 📈 Output
- Finds nearest penguins based on distance  
- Predicts species using majority voting  

---

## 🛠️ Libraries Used
- Python  
- Seaborn  
- Collections (Counter)  
- Math  

---

## 🔥 Key Learning
- How kNN works internally (no ML library abstraction)
- Distance-based classification
- Majority voting concept

---

## 👨‍💻 Author
Hafeez Sayed
