# Customer-Shopping-Analysis
Customer Shopping Behavior Analysis using SQL and Power BI
# Customer Shopping Analysis | SQL & Power BI

Analysis of retail transactions across shopping malls, covering product categories, mall performance, customer demographics and payment preferences. Completed as a capstone project for the DataMites Certified Data Analyst course.

## Project Objectives

- Analyse customer purchasing behaviour.
- Compare calculated revenue by product category and shopping mall.
- Understand revenue contribution by age group and gender.
- Analyse payment method preferences.
- Build an interactive dashboard to support business decisions.

## Dataset Description

Retail transaction records from customers shopping across multiple malls.

| Column | Description |
|---|---|
| Invoice Number | Transaction identifier |
| Customer ID | Customer identifier |
| Gender, Age | Customer demographics |
| Category | Product category |
| Quantity | Units purchased |
| Price | Price field (see data note) |
| Payment Method | Cash, credit card or debit card |
| Shopping Mall | Purchase location |
| Invoice Date | Transaction date |

## Tools & Technologies

- **SQL:** Data validation and preliminary analysis.
- **Microsoft Power BI:** Data preparation and dashboard development.
- **DAX:** Calculated columns for Revenue and Age Group.

## Methodology

1. Imported the dataset into SQL.
2. Checked dataset structure, record counts, distinct values, duplicates, missing values and data types using `SELECT`, `COUNT()`, `DISTINCT`, `GROUP BY` and `ORDER BY`.
3. Imported the data into Power BI and assigned appropriate data types.
4. Created Revenue and Age Group calculated columns.
5. Built KPI cards, charts, slicers and a transaction detail table.

## Revenue Calculation and Data Note

```dax
Revenue = CustomerData[Quantity] * CustomerData[Price]
```

> **Data note:** The project presentation describes `Price` as the unit price per item, but it has not been independently verified whether the field holds a unit price or a transaction-line total. The calculated revenue of 31.92M and the revenue breakdowns below should therefore be treated as provisional until the field definition is confirmed.

## Dashboard

### Page 1: Customer Shopping Analysis

KPI cards, revenue by category, shopping mall, payment method, gender and age group, quantity by category, and interactive slicers.

![Customer Shopping Analysis Dashboard](Dashboard/CustomerAnalysis_dashboard1.jpg)

### Page 2: Customer Detailed Analysis

KPI cards, revenue by category and shopping mall, payment method analysis, and a transaction-level detail table.

![Customer Detailed Analysis Dashboard](Dashboard/CustomerAnalysis_dashboard2.jpg)

## Key Performance Metrics

| Calculated Revenue (Unverified) | Customers | Quantity Sold | Average Age | Categories |
|---:|---:|---:|---:|---:|
| 31.92M | 12.583K | 38K | 43.45 | 8 |

## Key Insights

### 1. Product Category Performance

| Category | Calculated Revenue | Revenue Share |
|---|---:|---:|
| Clothing | 14.15M | 44.3% |
| Shoes | 8.66M | 27.1% |
| Technology | 7.42M | 23.2% |

- Clothing generated the highest calculated revenue.
- Shoes and Technology were the next highest revenue-generating categories.
- These three categories account for approximately 94.7% of calculated revenue.

### 2. Shopping Mall Performance

| Shopping Mall | Calculated Revenue |
|---|---:|
| Mall of Istanbul | 6.7M |
| Kanyon | 6.2M |
| Metrocity | 4.8M |
| Istinye Park | 3.3M |
| Metropol AVM | 3.2M |

- Mall of Istanbul recorded the highest calculated revenue, followed by Kanyon and Metrocity.
- Revenue performance varied across shopping locations.

### 3. Payment Method Analysis

| Payment Method | Share of Transactions | Calculated Revenue (Rounded) |
|---|---:|---:|
| Cash | 44.38% | 14M |
| Credit Card | 34.90% | 11M |
| Debit Card | 20.72% | 7M |

- Cash was the most frequently used payment method.
- Credit cards accounted for the second-highest transaction share, followed by debit cards.

### 4. Revenue Contribution by Gender

- Female customers: approximately 19M.
- Male customers: approximately 13M.

These figures represent calculated revenue contribution, not the distribution of customer counts.

### 5. Revenue Contribution by Age Group

| Age Group | Calculated Revenue |
|---|---:|
| 20–30 | 6.9M |
| 31–40 | 6.5M |
| 41–50 | 6.4M |
| 51–60 | 5.9M |
| 60+ | 5.3M |
| Below 20 | 1.1M |

- The 20–30 age group recorded the highest calculated revenue contribution.

## Business Recommendations

- **Inventory Planning:** Prioritise availability of high-performing categories such as Clothing, Shoes and Technology.
- **Location Strategy:** Compare leading shopping malls with other locations to identify opportunities for improving retail performance.
- **Marketing Strategy:** Test targeted campaigns for different age and gender segments and measure their effectiveness.
- **Payment Preferences:** Maintain efficient cash payment facilities while continuing to support card transactions.

## Learning Outcomes

- Validating and exploring transactional data using SQL.
- Creating calculated columns using DAX.
- Developing interactive Power BI dashboards.
- Analysing customer purchasing behaviour and retail performance.
- Translating analytical findings into business recommendations.
- Understanding the importance of validating field definitions before calculating business metrics.

## Proposed Future Scope

- Extend the analysis with monthly and seasonal trend analysis.
- Perform deeper customer segmentation.
- Explore product category preferences across age groups and gender.

## Repository Structure

```text
Customer-Shopping-Analysis/
│
├── Dashboard/
│   ├── README.md
│   ├── CustomerAnalysis_dashboard1.jpg
│   └── CustomerAnalysis_dashboard2.jpg
│
├── Customer-Shopping_Analysis.pptx
├── customer analysis report.docx
└── README.md
```

## Project Files

- [Dashboard Screenshots](Dashboard/)
- [Project Presentation](Customer-Shopping_Analysis.pptx)
- [Project Report](customer%20analysis%20report.docx)

## Conclusion

This project demonstrates the application of SQL and Power BI to retail transaction data, from data validation and preparation to interactive dashboard development.

The analysis explores product categories, shopping mall performance, customer demographics and payment preferences, translating transactional data into business insights while transparently documenting the revenue calculation limitation.
