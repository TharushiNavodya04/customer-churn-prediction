# Customer Churn Prediction

CM2604 Machine Learning – Individual Coursework (Part 01), 2026/2027

## Project Overview
Binary classification project to predict whether a telecom customer will churn
(cancel their service), using the Telco Customer Churn dataset from Kaggle.

Three models are implemented, tuned and compared:
- K-Nearest Neighbours (KNN)
- Logistic Regression
- Random Forest

## Dataset
Telco Customer Churn (Kaggle), ~7,043 customers, 21 columns.
Download the CSV from Kaggle and place it in the `data/` folder.

## Project Structure
```
customer-churn-prediction/
├── data/          Raw dataset (CSV)
├── notebooks/     Jupyter notebooks (EDA, preprocessing, models)
├── src/           Reusable Python modules (optional)
├── results/       Metrics tables, saved outputs
├── report/        Report draft and figures
├── requirements.txt
└── README.md
```

## Setup
```bash
python -m venv venv
venv\Scripts\activate          # Windows
source venv/bin/activate       # Mac / Linux
pip install -r requirements.txt
jupyter notebook
```

## Workflow
1. Exploratory Data Analysis (Task 1)
2. Data preprocessing and feature engineering
3. Model training and hyperparameter tuning (Task 2)
4. Evaluation and comparison
5. AI ethics considerations (Task 3)
6. Report, limitations and future work

## Method
- Stratified 80/20 train/test split (random state 42), done before preprocessing
- ColumnTransformer: scaling for numeric features, one-hot encoding for categorical features
- SMOTE inside an imbalanced-learn pipeline, applied to training folds only
- 5-fold stratified cross-validation, tuned on churn-class F1
- Fairness audit by gender and senior status, plus a cost-based decision threshold

## Author
P. Tharushi Navodya 
