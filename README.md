# Loan Prediction Using Machine Learning

## Project Overview

This project applies machine learning classification techniques to a
financial loan dataset to predict **loan status**. The notebook includes
data inspection, exploratory data analysis (EDA), categorical feature
encoding, model training, hyperparameter search, and model evaluation.

Several classification algorithms are explored and compared, including
K-Nearest Neighbours, Logistic Regression, Decision Tree, AdaBoost,
XGBoost, and Random Forest. The notebook also saves the trained XGBoost
model as a pickle file.

## Dataset

The notebook loads an Excel dataset named `financial_loan.xlsx`.

After removing selected columns, the working dataset contains **38,576
records and 18 columns**. The columns removed are:

-   `issue_date`
-   `last_credit_pull_date`
-   `last_payment_date`
-   `next_payment_date`
-   `emp_title`
-   `member_id`

The remaining fields include:

  Feature                 Description
  ----------------------- ----------------------------
  `id`                    Loan record identifier
  `address_state`         Borrower's state
  `application_type`      Application type
  `emp_length`            Employment length
  `grade`                 Loan grade
  `home_ownership`        Home ownership category
  `loan_status`           Target variable
  `purpose`               Loan purpose
  `sub_grade`             Loan sub-grade
  `term`                  Loan term
  `verification_status`   Income verification status
  `annual_income`         Borrower's annual income
  `dti`                   Debt-to-income ratio
  `installment`           Loan installment amount
  `int_rate`              Interest rate
  `loan_amount`           Loan amount
  `total_acc`             Total credit accounts
  `total_payment`         Total payment

The notebook's initial null-value check reports no missing values in the
retained columns.

> **Dataset requirement:** The Excel file is loaded from a local Windows
> path in the notebook. Add `financial_loan.xlsx` to your local project
> folder (if you have permission to share it) and update the path in the
> data-loading cell before running the notebook.

## Technologies & Libraries

-   **Python** -- programming language
-   **Pandas** -- data loading and manipulation
-   **NumPy** -- numerical operations
-   **Matplotlib** -- data visualization
-   **Seaborn** -- statistical visualization
-   **Scikit-learn** -- preprocessing, model training, tuning, and
    evaluation
-   **XGBoost** -- gradient-boosted classification
-   **Joblib / Pickle** -- model persistence
-   **Jupyter Notebook** -- development environment

## Project Workflow

### 1. Data Loading and Cleaning

-   Imported the Excel dataset using Pandas.
-   Removed date-related and other selected columns that were not used
    in the modelling dataset.
-   Inspected data types, dataset structure, and missing values.

### 2. Exploratory Data Analysis (EDA)

The notebook explores loan data through charts and statistical analysis,
including:

-   Loan status distribution.
-   Distribution and outliers of the debt-to-income (`dti`) ratio.
-   Relationship between loan amount and installment.
-   Log-transformed loan amount distribution.
-   Loan amount across loan grades.
-   Distribution of loan purposes.
-   Correlation analysis for annual income, DTI, installment, loan
    amount, total accounts, and total payment.

### 3. Data Preprocessing

-   Converted selected categorical features into numeric category codes.
-   Separated the independent variables (`X`) from the target variable
    (`y = loan_status`).
-   Split the data into training and testing sets. The notebook uses a
    75:25 split for KNN and Logistic Regression, and an 80:20 split for
    the later Decision Tree and ensemble model sections.

### 4. Model Building and Hyperparameter Search

The notebook explores the following classification algorithms:

-   **K-Nearest Neighbours (KNN):** Grid search over neighbour counts
    and weighting methods.
-   **Logistic Regression:** Grid search over regularization strength
    (`C`) and solver.
-   **Decision Tree Classifier:** Grid search over tree depth and
    splitting criterion.
-   **AdaBoost Classifier**
-   **XGBoost Classifier**
-   **Random Forest Classifier:** A parameter grid is defined in the
    notebook.

### 5. Model Evaluation

The models are evaluated using classification metrics:

-   Accuracy
-   Weighted precision
-   Weighted recall
-   Weighted F1-score
-   Confusion matrix
-   Classification report
-   Cross-validation accuracy (for KNN and Logistic Regression)

## Model Results

The following values are taken from the notebook's saved outputs.

  Model                      Accuracy   Weighted Precision   Weighted Recall
  ---------------------- ------------ -------------------- -----------------
  K-Nearest Neighbours         86.17%               84.24%            86.17%
  Logistic Regression          91.47%               89.61%            91.47%
  Decision Tree                94.08%               92.97%            94.08%
  AdaBoost                     89.13%               87.75%            89.13%
  XGBoost                  **94.54%**           **93.60%**        **94.54%**
  Random Forest                89.66%               88.15%            89.66%

Based on the recorded test results, **XGBoost achieved the highest
accuracy (94.54%)** among the evaluated models. Its classification
report also shows that performance differs across loan-status classes;
the least represented class has substantially lower recall. Therefore,
accuracy alone should not be treated as a complete measure of model
quality.

## Saved Model

The notebook saves the trained XGBoost classifier to:

``` text
xgboost.pkl
```

The model is saved using Python's `pickle` module and can be loaded in a
compatible Python environment.


## Repository Structure

``` text
Loan-Prediction/
│
├── Loan Prediction_Project.ipynb
├── README.md
├── xgboost.pkl                 # Generated when the notebook is run
└── financial_loan.xlsx         # Dataset; include only if sharing is permitted
```

## Future Improvements

-   Use one-hot encoding or other suitable encoding methods for
    categorical variables.
-   Apply feature scaling where appropriate, particularly for
    distance-based models such as KNN.
-   Address class imbalance and evaluate per-class precision, recall,
    and F1-score.
-   Use stratified train-test splitting and cross-validation for more
    consistent evaluation.
-   Compare models using macro as well as weighted metrics.
-   Tune XGBoost and Random Forest hyperparameters systematically.
-   Build and validate a user-facing prediction interface.

## Author

**Aish Joon**

M.Sc. Statistics \| Data Analytics \| Python \| SQL \| Power BI \|
Machine Learning

------------------------------------------------------------------------

*This project demonstrates an end-to-end machine learning classification
workflow, from exploratory data analysis and preprocessing to model
comparison and evaluation.*
