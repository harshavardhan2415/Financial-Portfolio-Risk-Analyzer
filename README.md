# Credit Risk & Loan Portfolio Analytics with AI (Excel + Machine Learning)

## Dashboard Preview

![Dashboard](dashboard_images/dashboard.png)

---

## Overview

Credit Risk & Loan Portfolio Analytics with AI is an end-to-end analytics project that combines Microsoft Excel and Machine Learning to analyze loan portfolio performance, borrower characteristics, and credit risk. The project integrates Excel-based business analytics with an XGBoost credit risk prediction model to support data-driven lending decisions.

The workflow begins with data cleaning and transformation in Power Query, followed by interactive dashboard development in Excel. Machine learning is then used to estimate the probability of loan default, providing predictive insights that complement traditional portfolio analysis.

---

## Business Problem

Financial institutions manage thousands of loans and need efficient ways to monitor portfolio health, identify high-risk borrowers, and make informed lending decisions. Traditional dashboards explain historical portfolio performance but cannot estimate future default risk.

This project combines interactive Excel analytics with machine learning to help users analyze lending performance, understand borrower behavior, and identify borrowers with a high predicted probability of default.

---

## Objectives

* Clean and transform raw loan data.
* Analyze borrower demographics and loan characteristics.
* Monitor default trends across different loan segments.
* Calculate key lending KPIs.
* Build an interactive Excel dashboard.
* Predict loan default risk using Machine Learning.
* Identify borrowers with the highest predicted default probability.

---

## Tools & Technologies

### Business Analytics

* Microsoft Excel
* Power Query
* Excel Tables
* PivotTables
* PivotCharts
* Slicers

### Machine Learning

* Python
* Pandas
* NumPy
* Scikit-learn
* XGBoost
* SHAP
* Joblib
* Jupyter Notebook

---

# Data Cleaning with Power Query

The raw loan dataset was imported into Power Query and transformed before analysis.

### Transformations Performed

* Imported raw CSV dataset
* Verified and corrected data types
* Cleaned and prepared the dataset for analysis
* Loaded transformed data into an Excel Table (LoanData)

![Power Query Workflow](dashboard_images/power_query.png)

---

# 📐 Excel Formula Implementation

The **Calculations** sheet was used to build dynamic KPIs using Excel formulas.

### Functions Used

| Function        | Purpose                                                          |
| --------------- | ---------------------------------------------------------------- |
| COUNTIFS        | Count total loans and default loans                              |
| AVERAGEIFS      | Calculate average loan amount, interest rate and borrower income |
| IF              | KPI logic and conditional calculations                           |
| Named Ranges    | Improve formula readability                                      |
| Data Validation | Interactive dropdown filters                                     |

![Excel Formulas](dashboard_images/calculations.png)

---

# PivotTables & PivotCharts

PivotTables summarize the cleaned dataset and serve as the data source for dashboard visualizations.

### Analysis Performed

* Loan Status Distribution
* Loan Grade Analysis
* Loan Purpose Analysis
* Home Ownership Analysis
* Interest Rate Analysis

![PivotTables](dashboard_images/pivottables.png)

---

# Machine Learning Pipeline

The project extends traditional Excel analytics by incorporating an end-to-end machine learning workflow for credit risk prediction.

### Workflow

* AI Data Preprocessing
* Feature Engineering
* XGBoost Model Training
* Model Evaluation
* SHAP Explainability
* Default Probability Prediction

### Model Output

* Predicted Loan Status
* Default Probability Score
* High-Risk Borrower Identification

---

# Interactive Dashboard

The dashboard provides an interactive view of the loan portfolio using PivotCharts and slicers.

### KPIs

* Total Loans
* Total Loan Amount
* Average Loan Amount
* Average Interest Rate
* Default Rate
* Average Income

### Dashboard Features

* Loan Status Distribution
* Loan Amount by Grade
* Loan Purpose Analysis
* Interest Rate by Grade
* Income vs Loan Amount
* Interactive Slicers
* Business Insights

### AI Dashboard Features

* Default Probability Distribution
* Top High-Risk Borrowers
* Predicted Credit Risk Insights
![AI DASHBOARD](dashboard_images/Ai_dashboard.png)
---

## Business Questions Answered

### Portfolio Analytics

* Which loan grades receive the highest number of applications?
* Which loan purposes dominate the portfolio?
* Which borrower segments have higher default rates?
* How do interest rates vary across loan grades?
* How does borrower income relate to loan amounts?

### Predictive Analytics

* Which borrowers have the highest predicted default probability?
* Which loan applications should be prioritized for review?
* How is predicted default risk distributed across the loan portfolio?

---

## Project Workflow

1. Data Cleaning using Power Query
2. Excel Data Modeling
3. KPI Calculation using Excel Functions
4. PivotTable & PivotChart Analysis
5. Interactive Dashboard Development
6. Machine Learning Data Preparation
7. XGBoost Credit Risk Prediction
8. Model Evaluation
9. Explainable AI using SHAP

---

## Key Features

* End-to-end Excel analytics workflow
* Automated ETL using Power Query
* Interactive KPI dashboard
* Business-oriented loan portfolio analysis
* Machine learning-based credit risk prediction
* Borrower default probability estimation
* Explainable AI using SHAP
* Business-focused decision support

---

## Repository Structure

```text
Credit-Risk-Loan-Portfolio-Analytics/
│
├── data/
│   ├── loan_dataset.csv
│   ├── processed/
│   └── predictions.csv
│
├── notebooks/
│   ├── 01_ai_data_preprocessing.ipynb
│   ├── 02_feature_engineering.ipynb
│   ├── 03_xgboost_training.ipynb
│   ├── 04_model_evaluation.ipynb
│   └── 05_shap_explainability.ipynb
│
├── models/
│   └── xgboost_model.pkl
│
├── dashboard_images/
│   ├── dashboard.png
│   ├── power_query.png
│   ├── calculations.png
│   └── pivottables.png
│
├── AI_Credit_Risk_Loan_Portfolio_Analytics.xlsx
├── README.md
└── requirements.txt
```

---

## Skills Demonstrated

### Excel & Analytics

* Data Cleaning & Transformation
* Power Query (ETL)
* Excel Formula Development
* KPI Design
* Data Validation
* PivotTables & PivotCharts
* Dashboard Design
* Business Analytics
* Data Visualization

### Machine Learning

* Feature Engineering
* Classification Modeling
* XGBoost
* Credit Risk Prediction
* Model Evaluation
* SHAP Explainability
* Predictive Analytics

---

## License

This project is licensed under the MIT License. See the **LICENSE** file for details.
