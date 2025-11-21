# Fraud-Detection-Model

This project focuses on building an end-to-end **Fraud Detection** system using real financial transaction data. The goal of the project is to understand fraudulent behavior, engineer meaningful features, train high-performing machine learning models, and evaluate them using business-relevant metrics such as precision, recall, and AUC.  

The dataset used in this project is publicly available here:  
👉 **Kaggle Dataset:** https://www.kaggle.com/datasets/kartik2112/fraud-detection  

---

## 📌 Project Description

Financial fraud is a major risk for payment platforms, banks, and fintech companies. Fraudulent transactions are extremely rare compared to normal ones, making traditional classification approaches ineffective. This project builds a robust, scalable, and explainable ML pipeline to detect such rare fraud cases with high recall and low false positives.

The entire workflow is designed to simulate how real-world fraud detection teams operate — from exploring transaction patterns to deploying a predictive model.

---

## 🧠 What This Project Does

### 1. **Exploratory Data Analysis (EDA)**
We explore trends in normal vs fraudulent transactions to understand:
- High-risk merchant or user behavior  
- Time-of-day and frequency patterns  
- Amount distributions  
- Suspicious activity indicators  
- Missing values and data quality issues  

This stage helps identify which variables are meaningful for fraud detection and how to engineer them.

---

### 2. **Data Cleaning & Preprocessing**
We perform full preprocessing, including:
- Handling missing values  
- Detecting outliers  
- Normalizing skewed features  
- Converting categorical features into numerical form  
- Splitting data using *stratified* techniques to preserve fraud ratios  

---

### 3. **Feature Engineering**
Custom features are created to capture real-world fraud signals such as:
- Time since previous transaction  
- Frequency of user activity  
- Merchant-level and device-level risk indicators  
- Amount range buckets  
- Velocity features (transactions in last X minutes/hours)  

Feature engineering significantly boosts model accuracy and helps capture fraudulent behavior more effectively.

---

### 4. **Class Imbalance Handling**
Fraud is less than 1% of total transactions.  
To handle severe imbalance, we use:
- **SMOTE** (Synthetic Minority Oversampling)  
- **Class-weighted losses**  
- **Stratified K-Fold cross-validation**  

These strategies ensure the model does not get biased toward predicting everything as “non-fraud.”

---

### 5. **Model Building**
Multiple ML models are trained and compared, such as:
- Logistic Regression  
- Random Forest  
- XGBoost  
- LightGBM  

We run hyperparameter tuning to find the best configuration and evaluate based on recall, precision, F1-score, AUC, and business thresholds (e.g., recall at 95% precision).

---

### 6. **Model Interpretability**
To ensure the model is explainable and trustworthy:
- **Feature importance** is computed  
- **SHAP values** are used to understand prediction drivers  
- We analyze which features contribute most to fraud detection  

This step is critical in financial risk systems where interpretability is mandatory.

---

### 7. **Final Evaluation**
The final selected model is evaluated on:
- ROC-AUC  
- Precision-Recall curve  
- Confusion matrix  
- Precision@K  
- Recall at fixed precision thresholds  
- Real-world fraud scenarios  

This helps understand trade-offs before deploying the model.

---

## 🎯 What We Have Accomplished

- Built an end-to-end **machine learning pipeline** for fraud detection  
- Analyzed the dataset deeply to understand user and merchant fraud patterns  
- Engineered domain-inspired features to improve predictive performance  
- Applied advanced techniques to address data imbalance  
- Reviewed multiple ML algorithms and selected the strongest one  
- Provided explainability insights using SHAP  
- Delivered a high-performance fraud detection model suitable for real-world deployment  

---

## 📂 Dataset Link (Required)
Dataset used in this project:  
🔗 **https://www.kaggle.com/datasets/kartik2112/fraud-detection**

---

## 📝 Summary

This project is a complete, industry-level fraud detection workflow that combines:
- Data analysis  
- Feature engineering  
- Imbalanced learning  
- ML model development  
- Interpretability  
