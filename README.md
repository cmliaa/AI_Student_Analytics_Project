# Student Burnout and GPA Prediction Using Machine Learning

## Overview

This project investigates whether students' use of generative AI tools, study habits, and academic background can be used to predict burnout risk and academic performance. It includes two machine learning tasks:

- Multiclass classification of burnout risk (Low, Medium, High)
- Regression for predicting post-semester GPA and GPA change

The project covers the complete machine learning workflow, from data preprocessing to model interpretation using SHAP.

---

## Dataset

The dataset contains information for **50,000 students**, including:

- Demographic information
- Study habits
- Weekly generative AI usage
- AI dependency
- Exam anxiety
- Pre- and post-semester GPA
- Burnout level

---

## Data Preprocessing

The data preparation process included:

- Handling missing values
- One-Hot Encoding categorical variables
- Feature scaling (when required)
- Train-test splitting
- Removing data leakage features

**Removed features**

- `Student_ID`
- `Post_Semester_GPA`
- `Skill_Retention_Score`

---

## Feature Engineering

Additional features were created to capture interactions between variables, including:

- AI-to-Study Ratio
- Total Weekly Workload
- AI Dependency × Weekly AI Hours
- Anxiety × Study Hours

---

## Models

### Classification

- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost
- Soft Voting Ensemble

### Regression

- Linear Regression
- Random Forest Regressor
- XGBoost Regressor

Hyperparameters were optimized using **GridSearchCV**.

---

## Model Evaluation

**Classification**

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix

**Regression**

- R² Score
- MAE
- RMSE

---

## Model Explainability

Model predictions were interpreted using **SHAP**, including:

- SHAP Summary Plots
- SHAP Dependence Plots
- Global Feature Importance

---

## Results

### Burnout Prediction

- Compared five classification models.
- Logistic Regression achieved the best overall performance.
- Weekly Generative AI Hours was the most influential feature.

### GPA Prediction

Two regression tasks were evaluated:

- Post-Semester GPA
- GPA Change

Predicting GPA achieved a high R² score, while predicting GPA change proved to be a more challenging and realistic task.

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

Potential improvements include:

- Evaluating additional ensemble methods
- Using real-world educational datasets
- Exploring deep learning approaches
- Incorporating additional behavioral and psychological features
