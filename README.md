# Heart Disease Classification

Machine learning project for predicting the presence of heart disease from clinical attributes using **Python and scikit-learn**.

## Overview

The project explores different classification algorithms to predict whether a patient has heart disease based on clinical measurements.

### What was done

* **Data Exploration**: Analysis of 303 observations and 13 clinical features.
* **Data Preparation**: Train/test splitting and feature preparation.
* **Classification Models**: Logistic Regression, K-Nearest Neighbors and Random Forest.
* **Model Evaluation**: Accuracy, precision, recall, F1-score, confusion matrix and ROC/AUC.
* **Cross-Validation**: Evaluation of model performance using cross-validation.
* **Hyperparameter Tuning**: Randomized and grid search to optimize model parameters.
* **Feature Analysis**: Interpretation of Logistic Regression coefficients.

## Best Model

Logistic Regression was further optimized using **GridSearchCV with 5-fold cross-validation**, selecting:

```text
C = 0.2043
solver = liblinear
```

The final model was then evaluated using a confusion matrix and ROC curve.

## Tech Stack

**Python · Pandas · NumPy · Scikit-learn · Matplotlib · Seaborn · Jupyter Notebook**

## Project Structure

```text
Heart-Classification-Project/
├── heart-disease-classification.ipynb
└── README.md
```

## Dataset

The dataset comes from the **UCI Heart Disease dataset** and contains clinical attributes such as age, sex, chest pain type, blood pressure, cholesterol and maximum heart rate.
