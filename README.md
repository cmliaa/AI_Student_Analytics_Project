# Student Burnout and GPA Prediction Using Machine Learning

## Overview

The increasing use of generative AI tools such as ChatGPT has changed the way many students study, complete assignments, and prepare for exams. While these tools can improve learning efficiency, concerns have also been raised about their potential impact on students' academic performance and mental well-being. This project explores whether patterns of AI usage, together with academic and behavioral factors, can be used to predict student burnout and academic performance.

The project is based on a dataset containing information for 50,000 students, including demographic information, study habits, weekly generative AI usage, perceived AI dependency, academic performance, and burnout levels. Before building the models, the dataset was cleaned and preprocessed by handling missing values, encoding categorical variables, engineering additional features, and removing variables that could introduce data leakage.

Two prediction tasks were performed:

- **Burnout Risk Classification:** Predicting whether a student belongs to the Low, Medium, or High burnout category.
- **Academic Performance Prediction:** Predicting both the student's post-semester GPA and the change in GPA over the semester.

Several machine learning algorithms were trained and compared, including Logistic Regression, Decision Tree, Random Forest, XGBoost, and a Soft Voting Ensemble for classification, along with regression models for GPA prediction. Model performance was evaluated using appropriate metrics such as Accuracy, Precision, Recall, F1-score, ROC-AUC, R², MAE, and RMSE.

To improve the interpretability of the models, SHAP (SHapley Additive exPlanations) was used to analyze feature importance and explain how different variables influenced each prediction. This made it possible to identify which factors had the greatest impact on burnout risk and academic performance.

The results show that weekly generative AI usage and perceived AI dependency are among the most influential factors in predicting burnout risk. The project also compares the performance of different machine learning models and discusses the challenges of predicting academic outcomes using behavioral and educational data.
