# Student Dropout and Academic Success Prediction Using Machine Learning

## Project Overview

This project focuses on predicting students' academic outcomes using machine learning classification algorithms.

The main objective is to identify whether a student is likely to Dropout, remain Enrolled, or Graduate based on academic and personal information.

## Dataset

- **Source:** UCI Machine Learning Repository
- **Dataset:** Predict Students' Dropout and Academic Success
- **Total Records:** 4,424
- **Total Columns:** 37
- **Problem Type:** Multi-class Classification

**Target Classes:**
- Dropout
- Enrolled
- Graduate

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Project Workflow

1. Data Loading and Inspection
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Data Preprocessing
6. Train-Test Split
7. Model Training
8. Model Evaluation
9. Feature Importance Analysis
10. Model Saving

## Feature Engineering and Preprocessing

Two additional features were created:

- First Semester Approval Rate
- Second Semester Approval Rate

The preprocessing steps include:

- One-Hot Encoding for categorical features
- Standard Scaling for numerical features
- 80% training data and 20% testing data
- Stratified train-test splitting

## Machine Learning Algorithms

Four classification algorithms were implemented:

1. Logistic Regression
2. Decision Tree
3. Random Forest
4. Support Vector Machine (SVM)

Class weights were used to address class imbalance during training.

## Model Performance

The models were evaluated using Accuracy, Macro Precision, Macro Recall, and Macro F1-score.

| Model | Accuracy | Macro F1-score |
|---|---:|---:|
| Random Forest | 76.95% | 71.94% |
| SVM | 73.56% | 69.59% |
| Logistic Regression | 72.32% | 68.50% |
| Decision Tree | 69.94% | 65.29% |

Random Forest achieved the highest accuracy and macro F1-score among the four models.

## Best Model Evaluation

The Random Forest model was further evaluated using:

- Classification Report
- Confusion Matrix
- Class-wise Performance Analysis
- Feature Importance

Class-wise F1-scores:

| Class | F1-score |
|---|---:|
| Dropout | 0.78 |
| Enrolled | 0.52 |
| Graduate | 0.86 |

The model performed better for Dropout and Graduate students than for the Enrolled class.

## Model Saving

The trained Random Forest model and preprocessing object were saved using Joblib for future use.

- `random_forest_model.pkl`
- `preprocessor.pkl`

## Limitations

- The dataset contains an imbalanced distribution of academic outcome classes.
- Prediction performance is comparatively lower for the Enrolled class.
- The model uses semester-related academic information, so it is not designed for admission-time prediction.
- Model performance depends on the quality and characteristics of the dataset.
- Predictions identify statistical patterns and do not establish causal relationships.

## Future Scope

- Evaluate the model using additional student datasets.
- Improve prediction performance for the Enrolled class.
- Explore additional relevant academic features.
- Develop a user-friendly prediction interface.
- Explore applications in student support and academic planning.

## Dataset Reference

UCI Machine Learning Repository:

https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success

## Author

Antor Banik
