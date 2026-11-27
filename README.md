# Credit Card Fraud Detection using Machine Learning

## Project Overview
This project focuses on detecting fraudulent credit card transactions using Machine Learning classification algorithms.

The main objective is to identify fraudulent transactions accurately while handling an extremely imbalanced dataset.

## Dataset Information
- Total Transactions (after duplicate removal): 283,726
- Normal Transactions: 283,253
- Fraud Transactions: 473
- Total Features: 30
- Target Column: Class
  - 0 = Normal Transaction
  - 1 = Fraud Transaction

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Data Preprocessing
- Dataset inspection
- Missing value checking
- Duplicate removal
- Exploratory Data Analysis (EDA)
- Train-Test Split (80:20)
- Feature Scaling using StandardScaler
- Class imbalance handling using class weights

## Machine Learning Models
1. Logistic Regression
2. Random Forest Classifier

## Model Performance

| Model | Precision | Recall | F1 Score |
|---|---:|---:|---:|
| Logistic Regression | 0.06 | 0.87 | 0.11 |
| Random Forest | 0.97 | 0.71 | 0.82 |

## Feature Importance
Random Forest identified V14, V10, V12, V17 and V4 among the most important features.

## Conclusion
Random Forest performed better overall than Logistic Regression based on Precision and F1 Score.

This project helped me understand imbalanced datasets, fraud detection, classification algorithms and model evaluation techniques.

## Author
Darshani Sangle
