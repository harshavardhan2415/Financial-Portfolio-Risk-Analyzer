# Credit Risk & Loan Portfolio Analytics (Excel)

## Dashboard Preview

![Dashboard](dashboard_images/dashboard.png)

---

## Overview

Credit Risk & Loan Portfolio Analytics is an end-to-end Microsoft Excel project that analyzes loan portfolio performance, borrower characteristics, and credit risk. The project transforms raw loan data into an interactive dashboard using Power Query, Excel formulas, PivotTables, and PivotCharts, enabling stakeholders to monitor lending performance and support data-driven decision-making.

---

## Business Problem

Financial institutions manage thousands of loans and need efficient ways to monitor portfolio health, identify high-risk borrowers, and understand lending trends. Manual analysis is time-consuming and prone to errors.

This project provides an interactive Excel dashboard that helps users analyze loan performance, borrower profiles, default trends, and lending patterns through dynamic visualizations and filters.

---

## Objectives

* Clean and transform raw loan data.
* Analyze borrower demographics and loan characteristics.
* Monitor default trends across different loan segments.
* Calculate key lending KPIs.
* Develop an interactive dashboard for business users.

---

## Tools & Technologies

* Microsoft Excel
* Power Query
* Excel Tables
* PivotTables
* PivotCharts
* Slicers

---

# Data Cleaning with Power Query

The raw loan dataset was imported into Power Query and transformed before analysis.

### Transformations Performed

* Imported raw CSV dataset
* Verified and corrected data types
* Cleaned and prepared the dataset for analysis
* Loaded transformed data into an Excel Table (LoanData)





![Power Query Workflow](dashboard_images/power_query.png)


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

# 📊 PivotTables & PivotCharts

PivotTables summarize the cleaned dataset and serve as the data source for dashboard visualizations.

### Analysis Performed

* Loan Status Distribution
* Loan Grade Analysis
* Loan Purpose Analysis
* Home Ownership Analysis
* Interest Rate Analysis

![PivotTables](dashboard_images/pivottables.png)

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

---

## Business Questions Answered

* Which loan grades receive the highest number of applications?
* Which loan purposes dominate the portfolio?
* Which borrower segments have higher default rates?
* How do interest rates vary across loan grades?
* How does borrower income relate to loan amounts?

---

## Key Features

* End-to-end Excel analytics workflow
* Automated data transformation using Power Query
* Dynamic KPI calculations
* Interactive dashboard with slicers
* Business-oriented loan portfolio analysis
* Clear data visualization for decision-making

---

## Repository Structure

```text
Credit-Risk-Loan-Portfolio-Analytics/
│
├── data/
│   └── loan_dataset.csv
│
├── dashboard_images/
│   ├── dashboard.png
│   ├── power_query.png
│   ├── calculations.png
│   └── pivottables.png
│
├── AI_Credit_Risk_Loan_Portfolio_Analytics.xlsx
└── README.md
```

---

## Skills Demonstrated

* Data Cleaning & Transformation
* Power Query (ETL)
* Excel Formula Development
* KPI Design
* Data Validation
* PivotTables & PivotCharts
* Dashboard Design
* Business Analytics
* Data Visualization
* Credit Risk Analysis
* Analytical Thinking
---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.