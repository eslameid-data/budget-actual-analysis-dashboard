# Budget vs Actual Analysis Dashboard

## Project Overview

This project analyzes budget performance by comparing planned budgets with actual spending across departments, expense categories, regions, and time periods.

The goal is to identify budget variances, understand spending patterns, highlight overspending areas, and provide actionable business insights through an interactive Excel dashboard.

---

## Business Objectives

The analysis answers key business questions:

- How does actual spending compare with the planned budget?
- Which departments have the highest budget overruns?
- Which expense categories contribute most to overspending?
- How does budget performance change over time?
- Which areas require stronger cost control?
- Where are data quality issues affecting reporting?

---
## Dashboard Preview

![ Dashboard](Dashboard.png)

## Dataset

The dataset contains **10,010 transaction-level records** covering the period from **2021 to 2023**.

Key fields include:

- Transaction Date
- Department
- Category
- Region
- Budget
- Actual Spending

---

## Tools & Technologies

### Microsoft Excel

Used for:

- Data analysis
- Pivot Tables
- Pivot Charts
- Dashboard development
- KPI calculations
- Interactive reporting

### Power Query

Used for:

- Data cleaning
- Data transformation
- Data validation
- Handling missing and unclassified records
- Preparing the final dataset for analysis

---

## Data Preparation

The data preparation process included:

- Reviewing the original transaction-level data
- Checking data quality
- Handling missing and unclassified values
- Standardizing data fields
- Validating data types
- Preparing the cleaned dataset for analysis

The final cleaned dataset contains **10,010 transaction-level records**.

---

## Analysis

### Department Analysis

Budget and actual spending were compared across departments to identify:

- Highest budget overruns
- Lowest variance departments
- Department-level spending performance

### Category Analysis

Expense categories were analyzed to identify the main contributors to budget variance and overspending.

### Monthly Trend Analysis

Monthly budget and actual spending were analyzed to identify:

- High-variance months
- Spending trends
- Periods of stronger budget control

### Year-over-Year Analysis

Annual performance was compared across 2021, 2022, and 2023 to evaluate changes in budget variance over time.

### Region Analysis

Spending performance was analyzed across regions to provide an additional geographic dimension to the analysis.

### Department × Year Heatmap

A color-coded heatmap was created to visualize variance percentages across departments and years and identify areas with higher budget deviations.

### Data Quality Analysis

Unclassified and missing department/category records were reviewed to identify data quality issues and recommend improvements at the source.

---

# Dashboard

The interactive Excel dashboard provides a high-level view of budget performance.

## KPIs

- **Total Budget:** 796.1M
- **Total Actual Spending:** 891.2M
- **Total Variance:** 95.1M
- **Overall Variance:** 11.9%

## Visualizations

The dashboard includes:

- Budget vs Actual by Department
- Actual Spending by Category
- Monthly Budget vs Actual Trend
- Budget Variance % by Department Treemap

## Interactive Filters

The dashboard includes:

- Department Slicer
- Category Slicer
- Date Timeline

These filters allow users to explore the analysis dynamically.

---

# Key Insights

### Overall Performance

The company exceeded its planned budget by **95.1M**, representing an overall variance of **11.9%** during 2021–2023.

### Department Performance

- **Marketing** recorded the highest department variance at **15.12%**.
- **HR** and **Sales** also showed significant variances at **13.19%** and **12.36%**.
- **Finance** achieved the best budget control performance with the lowest variance at **8.39%**.

### Category Performance

- **Salaries** recorded the highest category variance at **16.2%**.
- **Utilities** and **Marketing** both recorded **12.6%** variance.
- **Travel** recorded a **10.7%** variance.

### Trend Performance

- **2021:** 12.0% variance
- **2022:** 13.7% variance — highest annual variance
- **2023:** 10.1% variance — improvement in budget control

**April 2021** recorded the highest monthly variance at **23.6%**, while **June 2021** showed the closest alignment with the planned budget at only **0.6%** variance.

---

# Business Impact

Marketing and HR together had approximately **38.1M** in budget overruns.

Reducing these combined overruns by half could save approximately **19M**, equivalent to roughly **20% of the total budget variance**.

This highlights Marketing and HR as important areas for cost-control review.

---

# Recommendations

1. Review Marketing and Salaries expenses to identify the main cost drivers.
2. Improve budget forecasting using historical spending trends.
3. Closely monitor high-variance departments and categories.
4. Investigate unusually high-variance months such as April 2021.
5. Ensure complete and accurate Department and Category classification at the point of data entry.
6. Establish regular dashboard reviews to monitor budget performance.

---

# Project Structure

```text
Budget-Actual-Analysis-Dashboard/

├── Raw_Data
├── Clean_Data
├── Pivot_Department
├── Pivot_Category
├── Pivot_Monthly_Trend
├── YoY_Comparison
├── Region_Analysis
├── Department_x_Year_Heatmap
├── Data_Quality
├── Dashboard
├── Insights
└── Budget_vs_Actual_Analysis_Dashboard.xlsx
```

---

# Conclusion

This project demonstrates an end-to-end Excel data analytics workflow, from transaction-level data preparation and Power Query transformation to exploratory analysis, KPI development, interactive visualization, and business insights.

The final dashboard provides a practical view of budget performance and helps identify areas where management can improve cost control and future budget planning.
