
# Retail Sales & Profitability Analysis | Excel Business Intelligence

![Microsoft Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=flat-square&logo=microsoft-excel&logoColor=white)
![Business Analytics](https://img.shields.io/badge/Business_Analytics-00599C?style=flat-square)
![Data Visualisation](https://img.shields.io/badge/Data_Visualisation-FF9800?style=flat-square)
![Project Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)

## Executive Summary

This project presents an end-to-end retail sales and profitability analysis of a biscuit company's transaction dataset using Microsoft Excel.

The analysis covers 12,000 sales transactions across 10 biscuit brands and 10 cities, focusing on financial performance, product profitability, customer purchasing behaviour, sales representative performance, regional performance and payment preferences.

The project transforms transaction-level data into actionable business insights through data cleaning, data enrichment, KPI development, exploratory analysis and interactive dashboard reporting.

### Key Business Metrics

| Metric | Result |
|---|---:|
| Total Revenue | ₹61,567,883 |
| Total Profit | ₹26,784,833 |
| Overall Profit Margin | 43.50% |
| Average Transaction Profit Margin | 34.65% |
| Total Transactions | 12,000 |
| Biscuit Brands | 10 |
| Cities Covered | 10 |
| Highest Revenue-Generating Product | Unibic |
| Top Product Revenue | ₹13,973,760 |
| Highest-Value Buyer Revenue | ₹658,053 |
| Analysis Period | January–December 2024 |

---

## Interactive Dashboard

![Retail Sales Performance Dashboard](images/dashboard.png)

The interactive Excel dashboard consolidates key financial and operational metrics into a single management reporting interface.

### Dashboard Features

- Five KPI cards covering revenue, profit, average profit margin, top product and top buyer.
- Interactive slicers for product, gender, age group, location and sales representative.
- Transaction date timeline for time-based analysis.
- Product revenue and customer demographic visualisations.
- Monthly revenue and profitability trends.
- Conditional formatting for product performance comparison.

[Download the complete interactive Excel workbook](excel/Retail_Sales_Analysis.xlsx)

For the full interactive experience, open the workbook in Microsoft Excel Desktop.

---

## 1. Business Problem

Retail businesses require visibility into sales performance, profitability and customer purchasing behaviour to make effective commercial and operational decisions.

The supplied dataset contained transaction records and separate product reference information that required cleaning, integration and transformation before meaningful analysis could be performed.

This project addresses the following business questions:

- Which products generate the highest revenue and profit?
- Which products offer the strongest profit margins?
- How does purchasing behaviour vary across customer segments?
- Which sales representatives contribute most to revenue and profitability?
- How does commercial performance differ across locations?
- Which payment methods are most frequently used?
- What relationships exist between product pricing, customer age and transaction performance?
- How can management monitor these metrics through an interactive dashboard?

---

## 2. Dataset Overview

The analysis uses a supplied educational retail dataset containing transaction-level sales records and product reference information.

### Transaction Data

| Data Category | Attributes |
|---|---|
| Transaction Information | Transaction date, quantity purchased |
| Customer Information | Buyer name, date of birth, gender |
| Geographic Information | City / location |
| Product Information | Product code |
| Sales Information | Sales representative |
| Payment Information | Payment method |

### Product Reference Data

| Field | Description |
|---|---|
| Product Code | Product lookup identifier |
| Biscuit Brand | Product or brand name |
| Cost Price | Cost per unit |
| Unit Price | Selling price per unit |

The product code serves as the lookup key connecting transaction records with product reference information.

---

## 3. Tools and Technical Skills

| Tool / Technique | Application |
|---|---|
| Microsoft Excel 365 | End-to-end data preparation and analysis |
| TRIM and CLEAN | Removal of unwanted spaces and non-printable characters |
| Text Standardisation | Consistent formatting of names and locations |
| XLOOKUP | Integration of transaction and product reference data |
| Excel Tables | Structured data management and formula references |
| Conditional Logic | Customer age segmentation |
| Pivot Tables | Multidimensional aggregation and KPI analysis |
| Value Filters | Identification of top-performing products and buyers |
| Percentage of Grand Total | Revenue contribution analysis |
| Conditional Formatting | Product revenue heatmap |
| Scatter Plots | Exploratory relationship analysis |
| Linear Trendlines | Assessment of linear relationships |
| Coefficient of Determination | Evaluation of linear model fit |
| Slicers and Timelines | Interactive dashboard filtering |

---

## 4. Analytical Workflow

```mermaid
flowchart TD
    A[Transaction and Product Data] --> B[Data Cleaning and Standardisation]
    B --> C[Product Data Enrichment]
    C --> D[Business Metric Calculations]
    D --> E[Pivot Table Analysis]
    E --> F[Exploratory Data Visualisation]
    F --> G[Interactive Excel Dashboard]
    G --> H[Business Insights and Recommendations]
```

### 4.1 Data Cleaning and Preparation

The transaction dataset was prepared for analysis through:

- Removal of unwanted special characters and spaces.
- Standardisation of text formatting.
- Separation of buyer names and location information into individual fields.
- Creation of full-name fields for buyers and sales representatives.
- Review of duplicate records and data consistency.
- Organisation of transaction records into a structured Excel Table.

The objective was to improve data consistency and establish a reliable foundation for subsequent calculations and reporting.

### 4.2 Data Enrichment

Product reference information was integrated into the transaction dataset using XLOOKUP.

The following attributes were retrieved using Product Code:

- Biscuit Brand
- Cost Price
- Unit Price

Example:

```excel
=XLOOKUP([@[Product Code]],TableProducts[Product Code],TableProducts[Biscuit Brand])
```

This approach reduced manual data entry and enabled transaction-level financial calculations.

### 4.3 Business Metric Development

| Metric | Calculation |
|---|---|
| Total Revenue | Quantity Purchased × Unit Price |
| Total Cost | Quantity Purchased × Cost Price |
| Profit | Total Revenue − Total Cost |
| Transaction Profit Margin | Profit ÷ Total Revenue |
| Buyer Age | Reference Year − Birth Year |
| Age Group | Conditional classification of buyer age |
| Revenue Contribution | Segment Revenue ÷ Total Revenue |

Customer ages were classified into six segments:

18–28, 29–38, 39–48, 49–58, 59–68 and 69+.

### Understanding Profit Margin

Two different profitability measures are relevant to this analysis.

**Average Transaction Profit Margin: 34.65%**

The arithmetic average of individual transaction profit margins, giving each transaction equal weight.

**Overall Profit Margin: 43.50%**

Calculated by dividing total profit by total revenue.

The overall margin is revenue-weighted and provides a more representative measure of aggregate commercial profitability.

The dashboard retains the average transaction profit margin as specified in the original project requirements.

Profit in this project represents revenue less recorded product cost, rather than net profit after operating expenses.

---

## 5. Product Performance Analysis

Product performance was evaluated using:

- Total revenue
- Total profit
- Profit margin
- Quantity sold

![Product Revenue Analysis](images/product_performance.png)

### Revenue Performance by Product

| Rank | Biscuit Brand | Revenue |
|---:|---|---:|
| 1 | Unibic | ₹13,973,760 |
| 2 | Little Hearts | ₹11,579,220 |
| 3 | Oreo | ₹8,983,660 |
| 4 | Tiger | ₹6,606,313 |
| 5 | Britannia | ₹6,562,820 |
| 6 | Malkist | ₹4,071,340 |
| 7 | Good Day | ₹3,436,081 |
| 8 | Marie Gold | ₹2,650,644 |
| 9 | Parle | ₹2,218,230 |
| 10 | Sunfeast | ₹1,485,815 |

### Key Insights

- Unibic generated approximately 22.7% of total revenue.
- The three highest revenue-generating brands contributed approximately 56.1% of total revenue.
- Sunfeast recorded the lowest revenue contribution.
- Revenue rankings alone do not establish which products are the most profitable or have the highest demand.

### Business Implications

The concentration of revenue among leading brands highlights the importance of product availability, inventory planning and product portfolio management.

Revenue, sales volume and profitability should be evaluated together before making product-level investment or inventory decisions.

---

## 6. Customer and Demographic Analysis

Customer purchasing behaviour was evaluated across gender, age groups and individual buyer profiles.

![Customer Demographic Analysis](images/customer_demographics.png)

### Revenue Contribution by Gender

| Gender | Revenue | Contribution |
|---|---:|---:|
| Male | ₹51,966,838 | 84.4% |
| Female | ₹5,844,566 | 9.5% |
| Other | ₹3,756,479 | 6.1% |

### Transaction Distribution by Age Group

| Age Group | Transactions |
|---|---:|
| 18–28 | 1,646 |
| 29–38 | 1,887 |
| 39–48 | 1,913 |
| 49–58 | 1,953 |
| 59–68 | 1,862 |
| 69+ | 2,739 |

### Key Insights

- Male buyers accounted for the largest share of recorded revenue.
- The 69+ age group recorded the highest transaction frequency, representing approximately 22.8% of transactions.
- The highest-value buyer generated ₹658,053 in recorded revenue.
- Transaction frequency should not be interpreted as the number of unique customers.

### Customer Segmentation Approach

Average purchase quantity was initially examined at the individual buyer level.

However, 29 transactions recorded the maximum purchase quantity of 500 units, and the initial top-buyer quantity ranking produced multiple tied results.

Gender-based segmentation was therefore used to compare average purchase quantity across broader customer groups.

Individual high-value buyers were separately identified using total revenue.

This approach distinguishes purchasing behaviour at the segment level from individual customer value.

---

## 7. Sales Representative Performance

Sales representative performance was evaluated using three analytical perspectives:

| Analysis | Business Purpose |
|---|---|
| Top 3 by Total Revenue | Identify leading revenue generators |
| Top 3 by Profit Margin | Evaluate profitability performance |
| Top 5 Revenue Contributors | Measure individual contribution to total revenue |

Revenue contribution was expressed as a percentage of overall revenue.

### Business Implications

A representative generating high revenue may not necessarily deliver the highest profit margin.

Evaluating revenue and profitability together provides a more balanced foundation for performance monitoring, sales coaching and incentive planning.

The detailed representative-level rankings are available in the Excel workbook.

---

## 8. Regional Performance Analysis

Sales performance was compared across 10 cities using:

- Total revenue by location.
- Quantity sold by location.
- Profit margin ranking.
- Comparative city-level performance.

### Business Implications

Regional analysis can support:

- Geographic demand assessment.
- Inventory allocation.
- Regional sales planning.
- Identification of markets requiring further investigation.

Revenue and profitability differences should be considered alongside transaction volumes before evaluating regional performance.

---

## 9. Payment Method Analysis

The analysis evaluated payment behaviour across:

- Credit Card
- Debit Card
- Cash
- Mobile Payment

The following metrics were examined:

- Revenue by payment method.
- Transaction count by payment method.
- Payment preferences by gender.
- Payment preferences by age group.

### Business Implications

Understanding payment usage can help businesses prioritise payment infrastructure, improve checkout convenience and design customer-oriented payment strategies.

Transaction frequency and revenue contribution were treated as separate measures of payment performance.

---

## 10. Monthly Revenue and Profitability Analysis

![Monthly Revenue and Profit Trend](images/monthly_sales_trend.png)

The monthly trend analysis revealed a substantial reduction in recorded revenue and profit from August onwards.

Further investigation of transaction frequency identified an important dataset characteristic.

| Period | Transactions | Average Monthly Transactions |
|---|---:|---:|
| January–July | 10,000 | 1,429 |
| August–December | 2,000 | 400 |

The average monthly transaction volume declined by approximately 72%.

Every month from August to December contained exactly 400 transaction records.

### Analytical Interpretation

The decline in recorded sales coincided with a substantial reduction in transaction volume.

The uniform number of records across the final five months suggests a possible data collection or dataset construction effect.

Therefore, the observed decline should not automatically be interpreted as a genuine deterioration in commercial performance.

Further investigation would require confirmation of data completeness and comparison of revenue per transaction, product mix and historical sales performance.

---

## 11. Exploratory Relationship Analysis

### 11.1 Unit Price vs Transaction Profit

![Unit Price and Profit Analysis](images/price_profit_analysis.png)

A scatter plot with a linear trendline was used to examine the relationship between unit selling price and transaction profit.

| Statistical Measure | Result |
|---|---:|
| Coefficient of Determination (R²) | 0.5415 |
| Approximate Pearson Correlation | +0.736 |

### Interpretation

- A moderately strong positive linear association exists between unit price and transaction profit.
- Approximately 54.15% of the observed variation in transaction profit is explained by the fitted single-variable linear model.
- Higher-priced products tend to be associated with higher transaction profit within this dataset.

However, transaction profit is also influenced by quantity purchased and product cost.

The relationship does not establish that increasing selling prices will necessarily increase profitability.

A more comprehensive pricing analysis would require consideration of demand elasticity, product costs and purchasing behaviour.

### 11.2 Buyer Age vs Transaction Revenue

![Buyer Age and Sales Analysis](images/age_sales_analysis.png)

A scatter plot was used to assess whether buyer age has a meaningful linear relationship with transaction revenue.

The fitted trendline showed a coefficient of determination close to zero.

### Interpretation

- Buyer age alone has negligible explanatory power for transaction revenue under the fitted linear model.
- Customers across different age groups exhibit a wide range of transaction values.
- Age should not be used as the sole predictor of customer spending.

Additional variables such as purchase frequency, product preference and historical customer value would support more meaningful customer segmentation.

---

## 12. Business Recommendations

| Finding | Recommended Action |
|---|---|
| Revenue is concentrated among leading biscuit brands | Monitor stock availability and service levels for high-performing products |
| Some brands generate comparatively low revenue | Investigate sales volume, margins and customer demand before implementing promotions |
| Male buyers dominate recorded revenue | Validate customer representation and investigate opportunities in other segments |
| The 69+ segment records the highest transaction frequency | Explore purchasing patterns and suitable customer engagement strategies |
| Sales representative revenue and profitability may differ | Evaluate both metrics when developing performance assessments |
| Recorded revenue declines sharply after July | Validate data completeness before initiating corrective commercial actions |
| Unit price is positively associated with transaction profit | Conduct product-level pricing and cost analysis before changing prices |
| Buyer age has negligible linear association with revenue | Use multiple behavioural variables for customer segmentation |

---

## 13. Data Limitations and Analytical Considerations

The following limitations should be considered when interpreting the results:

- The analysis is based on an educational dataset rather than verified live commercial operations.
- Monthly transaction volumes are unevenly distributed across the analysis period.
- Buyer names are used for individual buyer aggregation, which may not uniquely identify customers.
- Transaction counts do not necessarily represent unique customers.
- Buyer age is calculated using the reference year and birth year, rather than exact completed age.
- Recorded profit excludes operating expenses, taxes and other indirect costs.
- Average transaction margin and overall profit margin represent different aggregation methods.
- Scatter plot relationships demonstrate association rather than causation.
- Inventory availability, stockouts, marketing expenditure and demand elasticity data are unavailable.

These limitations distinguish descriptive findings from conclusions that would require additional commercial evidence.

---

## 14. Repository Structure

```text
retail-sales-profitability-analysis-excel/
│
├── README.md
│
├── excel/
│   └── Retail_Sales_Analysis.xlsx
│
└── images/
    ├── dashboard.png
    ├── product_performance.png
    ├── customer_demographics.png
    ├── monthly_sales_trend.png
    ├── price_profit_analysis.png
    └── age_sales_analysis.png
```

---

## 15. How to Explore This Project

1. Review the executive summary and dashboard preview.
2. Download the Excel workbook.
3. Open the Dashboard worksheet in Microsoft Excel Desktop.
4. Use the slicers and transaction date timeline to explore different business segments.
5. Review the individual analytical worksheets for detailed Pivot Tables and calculations.
6. Refer to the business recommendations and analytical limitations for interpretation.

---

## 16. Skills Demonstrated

### Technical Skills

- Data cleaning and transformation
- Structured Excel data management
- Lookup functions and conditional logic
- KPI calculation and financial analysis
- Pivot Table analysis
- Exploratory data analysis
- Statistical relationship analysis
- Interactive dashboard development
- Data visualisation and reporting

### Business and Analytical Skills

- Commercial performance analysis
- Product profitability assessment
- Customer segmentation
- Regional performance evaluation
- Sales performance monitoring
- Inventory planning support
- Data quality assessment
- Business insight communication
- Evidence-based decision-making

---

## Conclusion

This project demonstrates how Microsoft Excel can be used as an end-to-end business analytics and reporting tool.

By combining structured data preparation, financial calculations, multidimensional analysis and interactive visualisation, the project translates transaction-level retail data into meaningful commercial insights.

The analysis also highlights the importance of metric definitions, data quality, analytical limitations and responsible interpretation when supporting business decisions.

---

## Author

**Vishnu Narayanan Girishbabu**

Business Analytics | Supply Chain Analytics | Business Operations | Data Analytics

[LinkedIn](https://www.linkedin.com/in/vishnu-narayanan-girishbabu-755905194/)

---

*Project developed as part of the GUVI Business Analytics learning programme and subsequently refined for professional portfolio presentation.*
