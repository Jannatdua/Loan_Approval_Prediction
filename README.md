# Loan Approval Prediction using Machine Learning

A Machine Learning classification project that predicts whether a loan application should be approved based on applicant information. The project compares multiple classification algorithms and applies feature engineering to improve prediction performance.

---

## Project Overview

Financial institutions receive thousands of loan applications every day. Manually verifying every application is time-consuming and may introduce inconsistencies.

This project automates the loan approval prediction process using Machine Learning models trained on historical loan application data.

---

## Problem Statement

The objective is to build a classification model that predicts whether a loan application should be **Approved** or **Rejected** using applicant financial and demographic information.

---

## Dataset

The dataset contains applicant information including:

- Applicant Income
- Co-applicant Income
- Employment Status
- Age
- Marital Status
- Dependents
- Credit Score
- Existing Loans
- Debt-to-Income Ratio
- Savings
- Collateral Value
- Loan Amount
- Loan Term
- Loan Purpose
- Property Area
- Education Level
- Gender
- Employer Category

Target Variable:

- Loan Approved

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Project Workflow

1. Load Dataset
2. Data Cleaning
3. Missing Value Handling
4. Exploratory Data Analysis
5. Label Encoding
6. One-Hot Encoding
7. Feature Scaling
8. Model Training
9. Model Evaluation
10. Feature Engineering
11. Model Comparison

---

## Machine Learning Models

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Gaussian Naive Bayes

---

## Feature Engineering

Two additional features were created:

- DTI_Ratio_sq
- Credit_Score_sq

These engineered features improved the performance of Logistic Regression.

---

## Model Performance (After Feature Engineering)

| Model | Accuracy | Precision | Recall | F1 Score |
|--------|----------|-----------|--------|----------|
| Logistic Regression | **87.5%** | **0.790** | **0.803** | **0.797** |
| KNN | 75.5% | 0.620 | 0.508 | 0.559 |
| Naive Bayes | 86.5% | 0.783 | 0.770 | 0.777 |

---

## Best Performing Model

**Logistic Regression**

Accuracy: **87.5%**

Reason:
- Highest Accuracy
- Highest Recall
- Highest F1 Score
- Consistent classification performance

---

## Visualizations

The project includes:

- Loan Approval Distribution
- Applicant Income Histogram
- Boxplots
- Correlation Heatmap

---

## Results

Feature engineering improved the Logistic Regression model from:

Accuracy:

86.5%

↓

87.5%

making it the best-performing model among all the algorithms tested.

---

## How to Run

Clone the repository

```bash
git clone https://github.com/Jannatdua/Loan_Approval_Prediction.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run

```bash
python credit_wise.py
```

---

## Future Improvements

- Random Forest
- XGBoost
- Streamlit Web App
- Hyperparameter Tuning
- Cross Validation

---