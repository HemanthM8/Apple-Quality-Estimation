# 🍎 Apple Quality Estimation using Neural Networks  

## 📌 Project Overview  
This project focuses on predicting the **quality of apples (fruit)** using **machine learning (deep learning)** techniques.  
The dataset contains physicochemical and sensory attributes of apples (e.g., size, weight, sweetness, crunchiness, juiciness, ripeness, acidity), and the goal is to classify apples as **"good quality"** or **"bad quality"**.  

We implement and train a **Neural Network model** that achieves an accuracy of **~93.5%**, outperforming traditional ML methods like logistic regression and decision trees.  

---

## 📂 Dataset  
- **Source**: [Apple Quality Dataset on Kaggle](https://www.kaggle.com/datasets/nelgiriyewithana/apple-quality)  
- **Features**:  
  - Size  
  - Weight  
  - Sweetness  
  - Crunchiness  
  - Juiciness  
  - Ripeness  
  - Acidity  
- **Target**:  
  - Quality (0 = Bad, 1 = Good)  

---

## ⚙️ Methodology  

1. **Data Preprocessing**  
   - Checked for missing values and handled them.  
   - Normalized/standardized features for neural network input.  
   - Train-test split.  

2. **Exploratory Data Analysis (EDA)**  
   - Distribution of features.  
   - Correlation heatmaps to study feature relationships.  
   - Visualizations for good vs. bad apple classes.  

3. **Modeling**  
   - Implemented a **Neural Network classifier** using Keras/TensorFlow.  
   - Hidden layers with ReLU activation and dropout for regularization.  
   - Output layer with sigmoid activation for binary classification.  

4. **Evaluation**  
   - Achieved **93.5% accuracy** on test data.  
   - Evaluated with precision, recall, F1-score, and confusion matrix.  

---

## 🧑‍💻 Technologies Used  
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn (visualization)  
- Scikit-learn (preprocessing, evaluation)  
- TensorFlow / Keras (neural network model)  

---

## 📊 Results  
- Neural Network classifier outperformed baseline ML models.  
- Accuracy: **93.5%**  
- Well-balanced precision and recall across both quality classes.  

---
