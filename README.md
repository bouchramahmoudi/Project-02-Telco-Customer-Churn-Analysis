# Telco Customer Churn Analysis

### Exploratory Data Analysis & Machine Learning using Python

## Project Overview

This project investigates customer churn in the telecommunications industry to understand the factors associated with customer attrition and evaluate its impact on recurring revenue.

Using Python, statistical analysis, data visualization, and machine learning, the project explores customer characteristics, service subscriptions, contract types, payment methods, and billing patterns.

It also develops a Logistic Regression model to predict customer churn based on available customer information.

## Objectives

The analysis aims to answer the following questions:

- Which customer characteristics are associated with higher churn?
- Are customers with shorter tenure more likely to leave?
- How does contract type relate to customer churn?
- Which subscribed services are associated with higher or lower churn?
- How are monthly charges and payment methods related to churn?
- How much monthly revenue is associated with customers who churn?
- Can machine learning help identify customers at risk of churning?

## Dataset

**Telco Customer Churn Dataset**

- Original records: 7,043
- Variables: 21
- Target variable: `Churn`
- Industry: Telecommunications

The dataset contains customer demographics, subscribed services, contract information, payment methods, and billing details.

The original dataset is not included in this repository.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning and model evaluation |
| Joblib | Model serialization |
| Jupyter Notebook | Interactive analysis |

## Project Structure

```text
Telco-Customer-Churn-Analysis/
│
├── data/
│   └── README.md
│
├── notebooks/
│   └── telco_churn_analysis.ipynb
│
├── models/
│   ├── telco_churn_model.pkl
│   └── telco_model_config.json
│
├── reports/
│   └── Telco_Customer_Churn_Analysis_Report.pdf
│
├── images/
│   └── visualizations/
│       ├── 01_customer_churn_distribution.png
│       ├── 02_monthly_charges_by_churn.png
│       ├── 03_customer_tenure_by_churn.png
│       └── 04_model_evaluation_curves.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Methodology

The project follows these main stages:

1. **Data Inspection:** Examining dataset structure, variable types, missing values, duplicates, and statistical distributions.
2. **Data Cleaning:** Converting `TotalCharges` to numeric format and handling 11 missing values associated with customers having zero tenure.
3. **Exploratory Data Analysis:** Investigating customer demographics, tenure, contracts, services, charges, and payment methods.
4. **Revenue Analysis:** Quantifying the monthly charges associated with customers who churned.
5. **Feature Preparation:** Separating numerical and categorical features and encoding the target variable.
6. **Model Development:** Building a Logistic Regression classification pipeline using One-Hot Encoding and Standard Scaling.
7. **Model Evaluation:** Assessing classification performance using precision, recall, F1-score, confusion matrix, and ROC-AUC.
8. **Threshold Optimization:** Selecting a classification threshold using validation data to examine the trade-off between precision and recall.
9. **Model Export:** Saving the trained pipeline and model configuration for future use.

## Key Findings

- The dataset contains **7,043 customers**, with an overall churn rate of **26.54%**.
- Customers who churned had a median tenure of **10 months**, compared with **38 months** for customers who stayed.
- Month-to-month contracts had the highest churn rate at **42.71%**.
- Two-year contracts had a considerably lower churn rate of **2.83%**.
- Fiber optic customers showed a churn rate of **41.89%**.
- Electronic check users had the highest churn rate among payment methods at **45.29%**.
- Customers who churned had average monthly charges of approximately **$74.44**, compared with **$61.27** for customers who stayed.
- Monthly charges associated with churned accounts totaled approximately **$139,130.85**.

These findings describe associations within the dataset and should not be interpreted as evidence of causation.

## Machine Learning Model

A Logistic Regression classifier was developed to estimate the probability of customer churn.

**Model configuration:**

- Algorithm: Logistic Regression
- Preprocessing: One-Hot Encoding and Standard Scaling
- Class imbalance handling: Balanced class weights
- Train-test split: 80% / 20%
- Random state: 42
- Classification threshold: 0.627498

**Test set performance:**

| Metric | Result |
|---|---:|
| Accuracy | 77% |
| Precision (Churn) | 56% |
| Recall (Churn) | 68% |
| F1-score (Churn) | 61% |
| ROC-AUC | 0.842 |

The classification threshold was selected using a validation subset of the training data. The test set was kept separate for final evaluation.

## Visualizations

The project includes visualizations covering:

- Customer churn distribution.
- Monthly charges by churn status.
- Customer tenure by churn status.
- ROC and Precision-Recall model evaluation curves.

## Report

The complete analytical report is intended to be available in:

`reports/Telco_Customer_Churn_Analysis_Report.pdf`

It documents the analytical process, statistical findings, model development, evaluation results, and project limitations.

## How to Run the Project

Navigate to the project directory:

```bash
cd Telco-Customer-Churn-Analysis
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Download the dataset and place it in the `data/` directory.

Open Jupyter Notebook:

```bash
jupyter notebook
```

Run the notebook to reproduce the analysis and model development.

## Limitations

- The analysis identifies statistical associations rather than causal relationships.
- The dataset represents a specific telecommunications customer population.
- Model performance may differ when applied to other customer populations.
- The classification threshold reflects a particular precision-recall trade-off.
- The revenue analysis measures monthly charges associated with churned accounts, not confirmed lost profit.
- The model is intended for analytical and educational purposes rather than direct production deployment.

## Conclusion

This project combines exploratory data analysis, statistical investigation, revenue analysis, and machine learning to examine customer churn in the telecommunications industry.

It demonstrates how customer data can be transformed into interpretable findings and predictive insights that may support customer retention analysis.

---

**Project Category:** Data Analysis | Machine Learning | Customer Churn Prediction  
**Language:** Python  
**Dataset:** Telco Customer Churn
