# Insurance Claims Analytics & Fraud Risk Assessment | Power BI

An interactive, three-page Power BI dashboard designed to analyze insurance claims, identify potential fraud patterns, evaluate policy coverage, and explore customer and vehicle-related claim trends.

## Dashboard Preview

### 1. Insurance Claims Overview

![Insurance Claims Overview](https://github.com/devilapurv/Insurance-Claims-Analytics-PowerBI/raw/main/page-1.png)

### 2. Fraud Analysis & Risk Assessment

![Fraud Analysis](https://github.com/devilapurv/Insurance-Claims-Analytics-PowerBI/raw/main/page-2.png)

### 3. Customer & Vehicle Claim Analysis

![Customer and Vehicle Analysis](https://github.com/devilapurv/Insurance-Claims-Analytics-PowerBI/raw/main/page-3.png)

---

## Project Overview

This project analyzes **1,000 insurance claim records** with a combined claim amount of approximately **52.76 million**.

The dashboard provides insights into claim distribution, fraud patterns, policy coverage, customer demographics, incident severity, and vehicle manufacturers.

The objective is to transform raw insurance data into meaningful business insights through interactive visualizations and analytical reporting.

## Tools & Technologies

- **Power BI Desktop** – Dashboard development and visualization.
- **DAX** – Calculated measures, KPIs, and business metrics.
- **Power Query** – Data cleaning and transformation.
- **Microsoft Excel** – Dataset inspection and preparation.
- **Data Analytics** – Exploratory analysis and business insights.

## Dashboard Pages

| Dashboard Page | Description |
|---|---|
| Claims Overview | Total claims, total claim amount, average claim amount, fraud rate, monthly trends, and policy coverage analysis. |
| Fraud Analysis | Fraud distribution, fraud rates by incident type, incident severity, and policy coverage. |
| Customer & Vehicle Analysis | Average claim amount by age group, claims by gender and education, and vehicle manufacturer analysis. |

## Key Performance Indicators (KPIs)

- Total Claims: **1,000**
- Total Claim Amount: **52,761,940**
- Fraudulent Claims: **247**
- Fraud Rate: **24.7%**

## Key Business Insights

1. **Fraud Detection:** Approximately 24.7% of the reported insurance claims were classified as fraudulent.
2. **Monthly Trends:** Claim volume decreased from 516 in January to 472 in February, representing an approximately 8.5% decline.
3. **Policy Coverage:** The 100/300 policy coverage category recorded the highest total claim amount of approximately 19.29 million.
4. **High-Risk Incidents:** Major Damage incidents under 250/500 policy coverage showed a fraud rate of approximately 64.9%.
5. **Customer Analysis:** Customers in the 60–69 age group recorded the highest displayed average claim amount of approximately 63K.
6. **Vehicle Analysis:** Ford recorded the highest displayed average vehicle claim amount of approximately 41K.

## Interactive Features

The dashboard includes interactive slicers to explore data across different dimensions:

- Month
- Gender
- Policy Coverage
- Fraud Status

Users can dynamically filter the report and analyze how different factors influence insurance claim patterns.

## Data Cleaning & Preparation

The dataset was prepared separately for this portfolio project using Power Query and data-cleaning operations.

The following transformations were performed:

- Preserved all 1,000 original claim records and 39 source columns.
- Removed leading and trailing whitespace from text fields.
- Replaced `?` placeholders and blank categorical values with `Unknown`.
- Standardized incident dates and policy binding dates into `YYYY-MM-DD` format.
- Retained original numeric measurements, claim amounts, and fraud flags without artificial imputation.
- Validated that the total claim amount (52,761,940) and fraudulent claim count (247) remained unchanged.

**Note:** The separately cleaned dataset is not a verified export of the exact Power Query transformation history embedded in the Power BI report.

## Repository Structure

```text
Insurance-Claims-Analytics-PowerBI/
│
├── Insurance_Claims_Analytics.pbix
├── Insurance_Claims_Dashboard.pdf
│
├── page-1.png
├── page-2.png
├── page-3.png
│
├── screenshots/
│
├── data/
│   ├── original_dataset.csv
│   ├── original_dataset.xlsx
│   ├── cleaned_dataset.csv
│   └── cleaned_dataset.xlsx
│
└── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Install Microsoft Power BI Desktop.
3. Open `Insurance_Claims_Analytics.pbix`.
4. If required, update the dataset source path in Power Query.
5. Apply changes and refresh the report.
6. Explore all three dashboard pages using the available slicers.

## Project Files

| File | Description |
|---|---|
| `Insurance_Claims_Analytics.pbix` | Interactive Power BI dashboard |
| `Insurance_Claims_Dashboard.pdf` | Static PDF dashboard preview |
| `data/` | Original and cleaned datasets |
| `screenshots/` | Dashboard page screenshots |

## Dataset Attribution

The original dataset was supplied as part of a Power BI training examination through an LMS.

Redistribution permissions should be reviewed before publicly sharing the dataset.

## Disclaimer

This is a portfolio and learning project. All figures and insights are based on the provided dataset and should not be interpreted as actual insurance industry statistics or verified fraud findings.
