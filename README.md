# Telecom Customer Churn Analysis | Python & Power BI

**Project topics:** `data-analysis` · `customer-churn` · `telecom` · `python` · `pandas` · `power-bi` · `business-intelligence` · `dashboard` · `customer-retention` · `exploratory-data-analysis`

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black) ![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## Project Overview

An end-to-end data analytics and business intelligence project designed to understand telecom customer churn, identify customer segments with elevated churn rates, and translate analytical findings into actionable customer retention strategies. The project combines Python-based exploratory data analysis with Power BI reporting to support business decision-making.

## Business Problem

Customer churn affects recurring revenue and long-term customer relationships. This project investigates how contract type, customer tenure, monthly charges, internet services, payment methods and technical support relate to customer churn.

## Key Performance Indicators

| Metric | Result |
|---|---:|
| Total customers | 7,043 |
| Original dataset features | 21 |
| Churned customers | 1,869 |
| Retained customers | 5,174 |
| Overall churn rate | 26.54% |
| Retention rate | 73.46% |

## Tools & Technologies

- Python, Pandas, Matplotlib and Seaborn — data preparation, analysis and visualization
- Jupyter Notebook — reproducible analytical workflow
- Microsoft Power BI — business intelligence and reporting
- CSV — source data and analytical exports

## Dataset & Methodology

The notebook uses `Telco-Customer-Churn.csv`, containing 7,043 customer records and 21 original columns, including demographics, subscription services, tenure, billing information and churn status.

1. **Data quality:** inspected data types, missing values, duplicate records and negative numeric values. No duplicate rows or customer IDs were found.
2. **Data cleaning:** trimmed text fields, converted `TotalCharges` to numeric and flagged missing charge values rather than silently imputing them.
3. **Feature engineering:** created `ChurnFlag`, `TenureGroup`, `SeniorCitizenLabel` and `TotalChargesMissing`.
4. **Exploratory analysis:** compared churn across contract types, tenure groups, monthly charges, internet services, payment methods and technical support.
5. **Reporting:** exported cleaned data and summary tables for business intelligence reporting.

## Key Business Insights

| Analysis | Finding | Business implication |
|---|---|---|
| Contract type | Month-to-month: 42.71% churn; two-year: 2.83% | Prioritize flexible-contract customers for retention outreach. |
| Customer tenure | 0–12 months: 47.44%; 49–72 months: 9.51% | Strengthen onboarding and first-year engagement. |
| Monthly charges | Churned: 74.44; retained: 61.27 (average) | Review pricing and perceived service value. |
| Internet service | Fiber optic: 41.89% churn | Investigate service experience and customer satisfaction. |
| Payment method | Electronic check: 45.29% churn | Investigate billing friction and payment alternatives. |

These findings are descriptive associations, not proof of causation or predictions of individual customer churn.

## Power BI Dashboards

The Power BI project is intended to communicate customer KPIs, churn patterns and retention opportunities through interactive reporting. Suggested preview sections for the five dashboard pages are:

1. Executive Overview
2. Customer Demographics
3. Churn Analysis
4. Revenue and Billing Analysis
5. Customer Retention Analysis

<!-- Add actual dashboard screenshots here after uploading them to GitHub. Update the page names to match the report. -->

## Business Recommendations

- Offer suitable long-term contract incentives to month-to-month customers.
- Establish a structured first-year customer onboarding and engagement program.
- Review high-charge plans and test targeted value-based retention offers.
- Investigate fiber optic service complaints and technical support experiences.
- Evaluate electronic-check billing friction and encourage convenient payment options where appropriate.
- Monitor churn and retention KPIs by customer segment to evaluate the impact of interventions.

## Project Files

| File | Purpose |
|---|---|
| `TELCOM_CUSTOMER_CHURN(2).ipynb` | Python data cleaning, EDA and findings |
| `TELCOM_CUSTOMER_CHURN(1).pbip` | Power BI project entry point |
| `Telco.Report/` | Required Power BI report folder referenced by the project |
| `Telco-Customer-Churn.csv` | Source dataset required by the notebook |
| `telco_cleaned.csv` | Cleaned dataset exported by the notebook |
| `descriptive_statistics.csv` | Descriptive statistics export |
| `churn_by_contract.csv` | Contract-level churn summary |
| `churn_by_tenure.csv` | Tenure-level churn summary |
| `churn_by_internet_service.csv` | Internet service churn summary |
| `churn_by_payment_method.csv` | Payment method churn summary |

## How to Run the Project

1. Clone or download the repository.
2. Install the Python dependencies:

   ```bash
   pip install pandas matplotlib seaborn jupyter
   ```

3. Place `Telco-Customer-Churn.csv` alongside the notebook and open the notebook in Jupyter.
4. Run all cells to reproduce the analysis and generate the CSV exports.
5. Open the `.pbip` file in Power BI Desktop after obtaining the complete associated report folder and any required semantic model files. Update data source paths if necessary.

## Conclusion

The analysis identifies early-tenure and month-to-month customers as important segments for retention initiatives. By combining exploratory data analysis, business intelligence and practical recommendations, the project provides a foundation for data-driven customer retention decisions.

## Author

**Siva Subramanian A** — Data Science & AI/ML Portfolio Project
