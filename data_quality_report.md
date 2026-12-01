
# Customer Churn - Data Quality Report

## 1. Project Overview
This project focuses on auditing, cleaning and
analysing customer churn data using Python.

## 2. Dataset Information
- Total Records: 15
- Total Columns: 11
- Dataset: Customer Churn Sample

## 3. Data Quality Assessment
- Missing Values: 0
- Duplicate Rows: 0
- Duplicate Customer IDs: 0
- IQR Outliers: 0 detected in numerical columns

## 4. Data Cleaning
- Created a backup of the original dataset.
- Removed unwanted spaces from text values.
- Checked column names and data types.
- Validated gender, subscription and churn values.
- Checked total charges calculation.
- No customer records were unnecessarily deleted.

## 5. Exploratory Data Analysis
- Customer churn distribution
- Subscription type distribution
- Contract type vs churn
- Monthly charges distribution
- Gender-wise churn analysis

## 6. Key Findings
- Churn Yes: 7 customers (46.67%)
- Churn No: 8 customers (53.33%)
- Basic subscription: 7 customers
- Pro subscription: 4 customers
- Enterprise subscription: 4 customers
- Credit Card is the most common payment method.

## 7. Limitations
The dataset contains only 15 records.
The findings are preliminary and should not be
generalized to a larger customer population.

## 8. Conclusion
The customer churn dataset was inspected,
cleaned and validated successfully.
Exploratory analysis was performed to understand
initial customer patterns.
