# Student Burnout and GPA Prediction Using Machine Learning

## Overview

This project investigates the relationship between students' use of generative AI tools and their academic outcomes. The objective is to determine whether students' study habits, AI usage patterns, and academic background can be used to predict burnout risk and academic performance.

The project applies supervised machine learning techniques to two prediction tasks:

- Multiclass classification of student burnout risk.
- Regression for predicting post-semester GPA and GPA change.

A complete machine learning workflow was implemented, including data preprocessing, feature engineering, model training, hyperparameter tuning, model evaluation, and explainability using SHAP.

---

## Dataset

The analysis uses a dataset containing information for **50,000 students**.

### Features include:

- Student demographics
- Academic level
- Weekly Generative AI usage
- Traditional study hours
- AI dependency score
- Exam anxiety level
- Pre-semester GPA
- Burnout risk level
- Post-semester GPA

---

## Data Preprocessing

The following preprocessing steps were performed before model training:

- Removed duplicate and unnecessary features
- Handled missing values
- Encoded categorical variables using One-Hot Encoding
- Split the dataset into training and testing sets
- Removed variables that could introduce data leakage
- Scaled numerical features when required by the model

### Data Leakage Prevention

The following variables were excluded because they contain information unavailable at prediction time:

- `Student_ID`
- `Post_Semester_GPA`
- `Skill_Retention_Score`

---

## Feature Engineering

Several additional features were created to capture relationships between the original variables.

Examples include:

- AI-to-Study Ratio
- Total Weekly Workload
- AI Dependency × Weekly AI Hours
- Anxiety × Study Hours

These engineered features were used to improve the predictive power of the models.

---

## Models

### Classification Models

- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost
- Soft Voting Ensemble

### Regression Models

- Linear Regression
- Random Forest Regressor
- XGBoost Regressor

Hyperparameter tuning was performed using GridSearchCV.

---

## Model Evaluation

### Classification Metrics

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix

### Regression Metrics

- R² Score
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

---

## Model Explainability

To better understand the predictions made by the models, SHAP (SHapley Additive Explanations) was used.

The following visualizations were generated:

- SHAP Summary Plots
- SHAP Dependence Plots
- Global Feature Importance

These analyses explain both the importance of each feature and its effect on model predictions.

---

## Results

### Burnout Prediction

- Compared five classification models.
- Logistic Regression achieved the best overall performance.
- Weekly Generative AI Hours was the most influential feature.
- SHAP analysis provided explanations for individual and global predictions.

### GPA Prediction

Two regression tasks were performed:

1. Predicting Post-Semester GPA
2. Predicting GPA Change

Predicting GPA achieved a high R² score, largely because pre-semester GPA strongly predicts future performance. Predicting GPA change proved to be a more challenging and realistic task, providing a better assessment of factors associated with academic improvement or decline.

---

## Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- SHAP
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Future Work

Possible extensions of this project include:

- Testing additional ensemble methods
- Applying deep learning models
- Using real-world educational datasets
- Investigating longitudinal student performance
- Including additional psychological and behavioral variables

