## Ensemble Learning, Model Optimization & Real-World ML Pipeline

## Project Overview

In this project, I developed and evaluated multiple Machine Learning classification models using the **Breast Cancer Wisconsin Dataset**.

The project focuses on comparing different classification algorithms, optimizing model performance using GridSearchCV, and identifying important features that contribute to predictions.

## Dataset

- **Dataset:** Breast Cancer Wisconsin Dataset
- **Source:** Scikit-learn built-in dataset
- **Total Samples:** 569
- **Total Features:** 30
- **Classification Classes:**
  - Malignant (0)
  - Benign (1)

## Technologies & Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Machine Learning Models Implemented

1. Logistic Regression
2. Random Forest Classifier
3. Gradient Boosting Classifier
4. Optimized Random Forest Classifier

## Project Workflow

1. Importing Required Libraries
2. Loading the Breast Cancer Dataset
3. Exploratory Data Analysis (EDA)
4. Data Preprocessing
5. Train-Test Split
6. Feature Scaling
7. Logistic Regression Model Training
8. Random Forest Model Training
9. Gradient Boosting Model Training
10. Hyperparameter Tuning using GridSearchCV
11. Model Performance Comparison
12. Final Model Selection
13. Feature Importance Analysis
14. End-to-End Machine Learning Pipeline
15. Conclusion

## Model Evaluation Metrics

The models were evaluated using the following metrics:

- **Accuracy:** Measures the overall correctness of predictions.
- **Precision:** Measures the correctness of positive predictions.
- **Recall:** Measures the ability to identify actual positive cases.
- **F1-Score:** Represents the balance between Precision and Recall.
- **Confusion Matrix:** Provides a detailed comparison of actual and predicted classes.

## Hyperparameter Optimization

GridSearchCV was used to optimize the Random Forest Classifier.

The following hyperparameters were tuned:

- `n_estimators`
- `max_depth`
- `min_samples_split`

5-Fold Cross-Validation was used to identify the best parameter combination.

## Feature Importance

Random Forest Feature Importance was used to identify the most influential features in the classification process.

The top 10 important features were visualized using a bar chart.

## End-to-End ML Pipeline

A Scikit-learn Pipeline was developed by combining:

- StandardScaler
- Logistic Regression

This pipeline performs feature scaling and classification in a single workflow.

## Repository Structure

```text
AI-ML-Task-5/
│
├── AI_ML_Task5_Ensemble_Learning.ipynb
│
└── README.md
```

## Key Learnings

Through this project, I gained practical experience in:

- Understanding Ensemble Learning techniques.
- Implementing Random Forest and Gradient Boosting.
- Performing hyperparameter tuning using GridSearchCV.
- Applying 5-Fold Cross-Validation.
- Comparing Machine Learning classification models.
- Evaluating models using multiple performance metrics.
- Analyzing feature importance.
- Building an end-to-end Machine Learning pipeline.

## Conclusion

This project provided hands-on experience in Ensemble Learning, model optimization, classification evaluation, and Machine Learning pipeline development.

It helped strengthen my understanding of practical Machine Learning workflows and model selection techniques.
