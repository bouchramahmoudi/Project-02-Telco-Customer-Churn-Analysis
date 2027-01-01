



# Telco Customer Churn & Revenue Retention Analysis

## Project Overview

This project analyzes customer churn in a telecommunications company dataset to identify factors associated with customer attrition and understand its impact on recurring monthly charges.

It also develops a Machine Learning classification model to predict whether a customer is likely to churn.

## Research Question

**What factors are associated with customer churn, and how does customer churn affect the company's recurring revenue?**

### Specific Questions

1. Which customer characteristics are associated with higher churn?
2. Are customers with shorter tenure more likely to churn?
3. How does contract type relate to customer churn?
4. Which subscribed services are associated with higher or lower churn?
5. How are monthly charges and payment methods related to churn?
6. How much monthly recurring revenue is associated with churned customers?
7. Can we predict customer churn using available customer information?

## Dataset

- **Records:** 7,043 customers
- **Features:** 21 columns
- **Target variable:** `Churn`
- **Target classes:** Yes / No

The dataset contains customer demographics, subscribed services, contract information, payment methods, and billing information.

## Data Cleaning & Preparation

The following steps were performed:

- Inspected dataset dimensions, data types, and column values.
- Identified 11 blank values in `TotalCharges`.
- Converted `TotalCharges` from text to numeric.
- Replaced the 11 missing values with 0 because they belonged to customers with zero tenure.
- Checked for duplicate records.
- Verified that no missing values remained.
- Examined categorical and numerical variables.

**Final result:** 7,043 records, no duplicate rows, and no missing values.

## Exploratory Data Analysis (EDA)

The analysis examined customer profiles, tenure, contracts, subscribed services, charges, and payment methods.

### Key Findings

| Factor | Finding |
|---|---:|
| Overall churn rate | 26.54% |
| Month-to-month contract churn | 42.71% |
| One-year contract churn | 11.27% |
| Two-year contract churn | 2.83% |
| Fiber optic churn | 41.89% |
| Electronic check churn | 45.29% |
| Median tenure of churned customers | 10 months |
| Median tenure of retained customers | 38 months |

### Revenue Impact

The sum of `MonthlyCharges` for customers who churned was **$139