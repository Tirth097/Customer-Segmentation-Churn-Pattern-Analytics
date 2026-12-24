# Customer Segmentation & Churn Pattern Analytics

A data analytics project focused on understanding customer churn behaviour, identifying high-risk customer segments, and deriving actionable retention insights using Python and interactive dashboards.

## Project Overview

Customer churn is a critical challenge in the banking industry. This project analyses customer data from a European bank to identify patterns associated with customer attrition, evaluate customer segments, and understand the factors influencing churn.

The project combines data cleaning, exploratory data analysis (EDA), key performance indicator (KPI) analysis, and an interactive Streamlit dashboard to communicate findings through data-driven visualizations.

## Key Objectives

- Analyse customer churn patterns and identify key contributing factors.
- Segment customers based on demographics, geography, age, tenure, and financial characteristics.
- Identify high-value customers and assess revenue at risk.
- Compare churn behaviour across different customer groups.
- Develop actionable recommendations to support customer retention strategies.

## Key Findings

- **Overall Churn Rate:** 20.37% of customers exited the bank.
- **Geographical Pattern:** Germany recorded the highest churn rate at 32.44%.
- **Age Group:** Customers aged 46–60 showed a significantly higher churn rate.
- **Customer Activity:** Inactive customers demonstrated a higher churn rate than active customers.
- **Revenue at Risk:** Approximately 24.26% of total deposits were associated with churned customers.

## Project Structure

```text
Customer-Segmentation-Churn-Analytics/
│
├── Dashboard/
│   ├── app.py
│   ├── data/
│   │   └── Churn_Modelling.csv
│   ├── pages/
│   │   ├── 0_Overview.py
│   │   ├── 1_Geography.py
│   │   ├── 2_Age_and_Tenure.py
│   │   ├── 3_High_Value_explorer.py
│   │   ├── 4_Customer_Segmentation.py
│   │   ├── 5_Customer_Table.py
│   │   └── 6_Insights_Recommendations.py
│   ├── utils/
│   │   ├── data_loader.py
│   │   └── styling.py
│   └── requirements.txt
│
├── data/
│   ├── European_Bank.csv
│   └── Processed/
│       └── European_bank_cleaned.csv
│
├── notebook/
│   ├── N1_Data Ingestion & Validation.ipynb
│   ├── N2_Data Cleaning & Preparation.ipynb
│   ├── N3_Exploratory Data Analysis.ipynb
│   └── N4_Key_Performance_Indicators.ipynb
│
└── requirements.txt
```

## Technologies & Tools

- **Programming:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Dashboard:** Streamlit
- **Development Environment:** Jupyter Notebook
- **Version Control:** Git & GitHub

## Analytical Workflow

1. **Data Ingestion & Validation:** Loading the dataset and checking data quality, structure, and consistency.
2. **Data Cleaning & Preparation:** Handling missing values, duplicates, and preparing data for analysis.
3. **Exploratory Data Analysis:** Investigating customer demographics, account characteristics, and churn patterns.
4. **KPI Analysis:** Calculating churn rate, customer activity metrics, and revenue-at-risk indicators.
5. **Customer Segmentation:** Identifying meaningful customer groups and high-risk segments.
6. **Dashboard Development:** Building an interactive multi-page dashboard to explore findings and recommendations.

## Interactive Dashboard

The Streamlit dashboard provides dedicated sections for:

- Overview and key performance indicators
- Geographical churn analysis
- Age and tenure analysis
- High-value customer exploration
- Customer segmentation
- Customer-level data exploration
- Insights and retention recommendations

## Installation & Usage

**1. Clone the repository**

```bash
git clone https://github.com/Tirth097/Customer-Segmentation-Churn-Analytics.git
cd Customer-Segmentation-Churn-Analytics
```

**2. Install dependencies**

```bash
pip install -r requirements.txt
```

**3. Launch the dashboard**

```bash
streamlit run Dashboard/app.py
```

## Project Objective

To transform raw banking customer data into meaningful analytical insights, identify customer churn risks, and support data-driven customer retention decisions.

## Author

**Tirth Maheshwari**  
B.Tech Computer Science & Engineering

[GitHub Profile](https://github.com/Tirth097)