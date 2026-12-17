# customer_churn_project
In customer churn project using Python and Machine Learning, focusing on data cleaning, missing value handling, categorical encoding, data leakage prevention, train-test validation. 
# Customer Churn Prediction Project

## 1. Project Overview

The Customer Churn Prediction project focuses on analyzing customer information and identifying customers who are likely to leave a service.

The main objective of this project is to understand customer behavior, perform data cleaning and preprocessing, and prepare the dataset for machine learning-based churn prediction.

This project uses Python and its data science libraries to perform data analysis and preprocessing.

## 2. Project Objectives

- Load and understand the customer dataset.
- Perform Exploratory Data Analysis (EDA).
- Identify and handle missing values.
- Analyze customer contract types.
- Encode categorical variables into numerical values.
- Prevent data leakage during preprocessing.
- Prepare training and testing datasets.
- Build a machine learning model for customer churn prediction.
- Evaluate model performance.

## 3. Dataset Information

The dataset contains 160 customer records and the following six columns:

| Column Name    | Description                                        |
| -------------- | -------------------------------------------------- |
| customer_id    | Unique customer identification                     |
| tenure_months  | Number of months the customer has used the service |
| monthly_charge | Monthly amount paid by the customer                |
| tickets        | Number of customer support tickets                 |
| contract       | Customer contract type                             |
| churn          | Indicates whether the customer left the service    |

**Contract Categories:**

- Monthly
- Annual
- Quarterly

**Target Variable:** `churn`

**Input Features:**

- tenure_months
- monthly_charge
- tickets
- contract

The `customer_id` column is excluded from model training because it is an identification column.

## 4. Technologies and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook / VS Code

## 5. Project Workflow

### Step 1: Import Libraries

Imported the required Python libraries for data analysis, visualization, preprocessing, and machine learning.

### Step 2: Load Dataset

Loaded the customer churn dataset using Pandas and displayed the dataset for initial understanding.

### Step 3: Data Understanding

Checked:

- Number of rows and columns.
- Column names.
- Data types.
- Statistical summary.
- Dataset structure.

### Step 4: Missing Value Analysis

Identified missing values in the dataset and calculated their counts and percentages.

### Step 5: Categorical Variable Analysis

Inspected the `contract` column and identified its unique categories.

### Step 6: Train-Test Split

Separated the input features and target variable.

Split the dataset into:

- 80% Training Data
- 20% Testing Data

Used stratified splitting to maintain the target class distribution.

### Step 7: Data Preprocessing

Handled missing values using:

- Median imputation for numerical columns.
- Most frequent value imputation for categorical columns.

### Step 8: Encoding and Data Transformation

Applied One-Hot Encoding to the categorical `contract` column.

Used `handle_unknown="ignore"` to handle previously unseen categories.

The preprocessing steps were fitted only on the training data and then applied to the testing data to prevent data leakage.

### Step 9: Cleaned Dataset and Model Preparation

Prepared the processed data for machine learning.

Saved the cleaned customer dataset as:

`clean_customer_data.csv`

The processed training and testing data can be used for machine learning model training, customer churn prediction, and model evaluation.

## 6. Data Leakage Prevention

Data leakage occurs when information from the testing dataset influences the training process.

To prevent data leakage in this project:

- Split the dataset before fitting preprocessing techniques.
- Fitted imputers and encoders only on training data.
- Applied the fitted transformations to testing data.
- Excluded the customer ID column from model input features.

## 7. Expected Results

The project is expected to produce:

- A clear understanding of the customer dataset.
- Identification of missing values.
- Properly handled missing data.
- Encoded categorical variables.
- Training and testing datasets.
- A cleaned dataset ready for machine learning.
- Model predictions and evaluation results when model training is completed.

## 8. Project Validation

The project can be validated using the following checks:

| Validation              | Expected Result                                                 |
| ----------------------- | --------------------------------------------------------------- |
| Dataset loading         | 160 rows and 6 columns                                          |
| Train-test split        | 128 training records and 32 testing records                     |
| Customer ID exclusion   | customer_id should not be included in model features            |
| Missing value handling  | Missing values should be handled                                |
| Contract encoding       | Contract categories should be converted into numerical features |
| Data leakage prevention | Preprocessing should be fitted only on training data            |

Actual observed results and screenshots are provided as supporting evidence.

## 9. Conclusion

This project demonstrates the important steps involved in preparing customer data for a machine learning classification problem.

It includes dataset understanding, missing value analysis, categorical encoding, train-test splitting, and data leakage prevention.

The prepared dataset provides a foundation for developing a customer churn prediction model and evaluating its performance.

## 10. Author

**Project Name:** Customer Churn Prediction

**Domain:** Data Science and Machine Learning

**Programming Language:** Python
