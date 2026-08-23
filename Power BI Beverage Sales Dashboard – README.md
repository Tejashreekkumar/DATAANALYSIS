# Power BI Beverage Sales Dashboard

## 📊 Project Overview

This project is an interactive **Power BI Sales and Business Performance Dashboard** created using beverage sales data.

The dashboard provides insights into:

- Total Revenue
- Total Expenses
- Total Profit
- Units Sold
- Sales performance by beverage brand
- Sales performance by retailer
- Regional and state-wise performance
- Time-based sales trends
- Profitability analysis
- Business performance using interactive filters and visualizations

The main objective of this project is to transform raw sales data into meaningful and interactive business insights using **Microsoft Power BI and DAX**.

---

## 🎯 Project Objectives

The major objectives of this dashboard are:

1. Analyze overall sales performance.
2. Identify the best-performing beverage brands.
3. Compare revenue and expenses.
4. Calculate and analyze profit.
5. Analyze sales across different regions and states.
6. Identify high-performing retailers.
7. Understand sales trends over time.
8. Provide interactive filtering for business analysis.
9. Demonstrate the use of DAX measures and calculated columns.
10. Create a professional business intelligence dashboard.

---

## 📁 Dataset Information

### Dataset Name

`Power-BI-DAX-Data-Set(1).xlsx`

### Number of Records

**3,725 rows**

### Number of Columns

**10 columns**

### Data Sheet

`Data`

### Columns

| Column | Description |
|---|---|
| Retailer | Name of the retailer |
| Retailer ID | Unique identification number of retailer |
| Date | Date of the sales transaction |
| Region | Geographical sales region |
| State | State where the sale occurred |
| Beverage Brand | Beverage/product brand |
| Price per Unit | Selling price of one unit |
| Units Sold | Number of units sold |
| Revenue | Total revenue generated |
| Expenses | Expenses associated with the sale |

---

# 🛠️ Tools and Technologies

### Software

- Microsoft Power BI Desktop
- Microsoft Excel

### Power BI Features Used

- Power Query
- Data Transformation
- Data Modeling
- DAX
- Measures
- Calculated Columns
- Cards
- Bar Charts
- Column Charts
- Line Charts
- Pie/Donut Charts
- Maps
- Tables
- Matrices
- Slicers
- Filters
- Conditional Formatting
- Drill-down
- Interactive Visualizations

---

# 🔄 Project Workflow

The project follows the following Power BI workflow:

```text
Excel Dataset
     ↓
Power Query
     ↓
Data Cleaning
     ↓
Data Transformation
     ↓
Data Modeling
     ↓
DAX Calculations
     ↓
Visualizations
     ↓
Dashboard
     ↓
Business Insights
```

---

# 1. 📥 Data Import

The Excel dataset was imported into Power BI using:

**Home → Get Data → Excel**

The `Data` worksheet was selected and loaded into Power BI.

---

# 2. 🧹 Data Preparation

The dataset was checked for:

- Missing values
- Duplicate records
- Incorrect data types
- Incorrect date formats
- Numerical columns
- Categorical columns

Important columns such as `Date`, `Revenue`, `Expenses`, `Units Sold`, and `Price per Unit` were assigned appropriate data types.

### Recommended Data Types

| Column | Data Type |
|---|---|
| Retailer | Text |
| Retailer ID | Whole Number |
| Date | Date |
| Region | Text |
| State | Text |
| Beverage Brand | Text |
| Price per Unit | Decimal Number |
| Units Sold | Whole Number |
| Revenue | Decimal Number |
| Expenses | Decimal Number |

---

# 3. 🧮 DAX Measures

Several DAX measures can be created to analyze the business performance.

## Total Revenue

```DAX
Total Revenue = SUM(Data[Revenue])
```

This calculates the total revenue generated from all sales.

---

## Total Expenses

```DAX
Total Expenses = SUM(Data[Expenses])
```

This calculates the total expenses.

---

## Total Units Sold

```DAX
Total Units Sold = SUM(Data[Units Sold])
```

This calculates the total number of beverage units sold.

---

## Total Profit

```DAX
Total Profit = [Total Revenue] - [Total Expenses]
```

Profit is calculated by subtracting expenses from revenue.

### Formula

```text
Profit = Revenue - Expenses
```

---

## Profit Margin

```DAX
Profit Margin =
DIVIDE(
    [Total Profit],
    [Total Revenue],
    0
)
```

Profit Margin shows how much profit is generated from the revenue.

### Formula

```text
Profit Margin = Profit / Revenue × 100
```

Format this measure as **Percentage**.

---

## Average Selling Price

```DAX
Average Price =
AVERAGE(Data[Price per Unit])
```

This calculates the average price per unit.

---

## Average Revenue

```DAX
Average Revenue =
AVERAGE(Data[Revenue])
```

This calculates the average revenue per transaction.

---

## Number of Retailers

```DAX
Total Retailers =
DISTINCTCOUNT(Data[Retailer ID])
```

This calculates the number of unique retailers.

---

# 4. 📊 Dashboard KPI Cards

The dashboard can contain KPI cards for the most important business metrics.

### Recommended Cards

**Card 1 – Total Revenue**

```text
Total Revenue
```

**Card 2 – Total Expenses**

```text
Total Expenses
```

**Card 3 – Total Profit**

```text
Total Profit
```

**Card 4 – Units Sold**

```text
Total Units Sold
```

**Card 5 – Profit Margin**

```text
Profit Margin %
```

These KPIs allow management to understand the overall business performance immediately.

---

# 5. 📈 Revenue Trend Analysis

### Visualization

**Line Chart**

### Fields

**X-Axis**

```text
Date
```

**Y-Axis**

```text
Total Revenue
```

### Purpose

The line chart shows how revenue changes over time.

It can help identify:

- Increasing sales
- Declining sales
- Seasonal patterns
- High-sales periods
- Low-sales periods

---

# 6. 🥤 Beverage Brand Analysis

### Visualization

**Clustered Column Chart**

### Fields

**X-Axis**

```text
Beverage Brand
```

**Y-Axis**

```text
Total Revenue
```

### Purpose

This visualization identifies which beverage brands generate the highest revenue.

It can answer:

> Which beverage brand is the best revenue generator?

---

# 7. 📦 Units Sold by Beverage Brand

### Visualization

**Bar Chart**

### Fields

**Y-Axis**

```text
Beverage Brand
```

**X-Axis**

```text
Total Units Sold
```

### Purpose

This visualization identifies the most popular beverages based on sales volume.

A brand may have:

- High revenue but lower volume
- High volume but lower revenue

This helps distinguish **sales volume from financial performance**.

---

# 8. 🏪 Retailer Performance

### Visualization

**Bar Chart**

### Fields

**Y-Axis**

```text
Retailer
```

**X-Axis**

```text
Total Revenue
```

### Purpose

This visualization compares retailers based on revenue.

It answers:

> Which retailer contributes the most revenue?

---

# 9. 🌎 Regional Analysis

### Visualization

**Column Chart / Bar Chart**

### Fields

**Axis**

```text
Region
```

**Values**

```text
Total Revenue
```

### Purpose

This allows comparison of revenue between different regions.

Example:

```text
Northeast
Southeast
Midwest
West
```

The business can identify its strongest and weakest geographical markets.

---

# 10. 🗺️ State-wise Analysis

### Visualization

**Map**

### Location

```text
State
```

### Size / Bubble

```text
Total Revenue
```

### Purpose

The map provides geographical insight into sales.

It helps identify:

- High-revenue states
- Low-revenue states
- Strong geographical markets
- Potential expansion opportunities

---

# 11. 💰 Revenue vs Expenses

### Visualization

**Clustered Column Chart**

### Axis

```text
Region
```

### Values

```text
Total Revenue
Total Expenses
```

### Purpose

This comparison helps determine whether a region generates enough revenue relative to its expenses.

---

# 12. 💵 Profit by Beverage Brand

### Visualization

**Bar Chart**

### Axis

```text
Beverage Brand
```

### Values

```text
Total Profit
```

### Purpose

This identifies the most profitable beverage brands.

This is important because the brand with the highest revenue is not necessarily the brand with the highest profit.

---

# 13. 📋 Detailed Sales Table

A table can be created to provide transaction-level information.

### Fields

- Retailer
- Date
- Region
- State
- Beverage Brand
- Price per Unit
- Units Sold
- Revenue
- Expenses
- Profit

A calculated column can be created for individual transaction profit:

```DAX
Profit = Data[Revenue] - Data[Expenses]
```

---

# 14. 📊 Matrix Visualization

A matrix can be used to compare performance across multiple dimensions.

### Rows

```text
Region
```

### Columns

```text
Beverage Brand
```

### Values

```text
Total Revenue
Total Profit
```

This provides a cross-analysis of:

```text
Region × Beverage Brand
```

---

# 15. 🎨 Conditional Formatting

Conditional formatting can be applied to:

- Revenue
- Expenses
- Profit
- Units Sold
- Profit Margin

For example, in a Profit table:

```text
High Profit     → Positive indication
Low Profit      → Warning indication
```

This allows users to identify important values quickly.

---

# 16. 🎛️ Interactive Slicers

Slicers make the dashboard interactive.

Recommended slicers:

### Region

```text
Region
```

### State

```text
State
```

### Beverage Brand

```text
Beverage Brand
```

### Retailer

```text
Retailer
```

### Date

```text
Date
```

Users can select a particular region, brand, retailer, or date range and all connected visuals will update automatically.

---

# 17. 📌 Dashboard Layout

A recommended dashboard structure is:

```text
---------------------------------------------------------
|                BEVERAGE SALES DASHBOARD               |
---------------------------------------------------------

| Revenue | Expenses | Profit | Units Sold | Margin % |
---------------------------------------------------------

| Revenue Trend              | Revenue by Brand        |
|                            |                         |
---------------------------------------------------------

| Revenue by Region           | Profit by Brand         |
|                            |                         |
---------------------------------------------------------

| State-wise Sales Map        | Retailer Performance    |
|                            |                         |
---------------------------------------------------------

|                 Detailed Sales Table                  |
---------------------------------------------------------

| Region | State | Brand | Retailer | Date | Revenue |
---------------------------------------------------------
```

---

# 18. 🔍 Business Questions Answered

The dashboard should help answer questions such as:

### Sales

- What is the total revenue?
- How many units were sold?
- Which beverage brand has the highest sales?
- Which retailer generates the highest revenue?

### Profitability

- What is the total profit?
- What is the profit margin?
- Which brand is most profitable?
- Which region generates the highest profit?

### Geography

- Which region performs best?
- Which states generate the highest revenue?
- Which states have lower sales?

### Retailers

- Which retailer contributes the most revenue?
- Which retailers sell the highest number of units?

### Time

- How does revenue change over time?
- Which periods have the highest sales?
- Are there noticeable sales trends?

---

# 19. 💡 Key Business Insights

The dashboard can be used by management to:

- Identify high-performing products.
- Identify profitable regions.
- Compare retailers.
- Monitor expenses.
- Analyze sales trends.
- Identify underperforming markets.
- Improve product strategy.
- Optimize retailer performance.
- Make data-driven business decisions.

---

# 20. 📚 Power BI Concepts Demonstrated

This project demonstrates practical knowledge of:

- Power BI Desktop
- Power Query
- Data Cleaning
- Data Transformation
- Data Modeling
- DAX
- Calculated Columns
- Measures
- Aggregation Functions
- `SUM()`
- `AVERAGE()`
- `DISTINCTCOUNT()`
- `DIVIDE()`
- KPI Cards
- Bar Charts
- Column Charts
- Line Charts
- Maps
- Tables
- Matrices
- Slicers
- Filters
- Conditional Formatting
- Interactive Dashboards

---

# 🚀 How to Use the Project

1. Open the Power BI `.pbix` file.
2. Refresh the dataset if required.
3. Use the slicers to filter the dashboard.
4. Select different regions, states, retailers, or beverage brands.
5. Observe how the KPI cards and charts change.
6. Use the detailed table for transaction-level analysis.
7. Use the dashboard to derive business insights.

---

# 📂 Project Structure

```text
Power-BI-Beverage-Sales/
│
├── Power-BI-DAX-Data-Set(1).xlsx
│
├── Beverage-Sales-Dashboard.pbix
│
└── README.md
```

---

# 🎓 Learning Outcome

After completing this project, a learner should be able to:

- Import Excel data into Power BI.
- Clean and transform data using Power Query.
- Create calculated columns.
- Create DAX measures.
- Calculate revenue, expenses, profit, and profit margin.
- Build interactive visualizations.
- Create dashboards.
- Apply filters and slicers.
- Analyze geographical and product-level performance.
- Extract meaningful business insights from raw data.

---

# 👩‍💻 Project Type

**Business Intelligence / Data Visualization Project**

### Domain

**Retail & Beverage Sales Analytics**

### Technology

**Microsoft Power BI**

### Dataset

**Beverage Sales Dataset**

### Primary Focus

**Sales, Revenue, Expenses, Profitability and Business Performance Analysis**

---

# ⭐ Conclusion

The Beverage Sales Power BI Dashboard converts raw transaction data into an interactive business intelligence solution.

By combining **Power Query, DAX, data modeling, and interactive visualizations**, the dashboard provides a complete view of sales and profitability performance.

The project demonstrates how Power BI can be used to move from:

```text
Raw Data
    ↓
Data Preparation
    ↓
DAX Analysis
    ↓
Visualization
    ↓
Dashboard
    ↓
Business Insights
```

This makes the project suitable for **Power BI learning, portfolio demonstration, classroom practical sessions, and business analytics case studies**.