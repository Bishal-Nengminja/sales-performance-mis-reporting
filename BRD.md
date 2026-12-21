# Business Requirements Document (BRD)
## Project 01: Sales Performance & MIS Reporting

### 1. Project purpose
Develop a management reporting solution using the Sample Superstore retail dataset to monitor sales, profit, order activity, customer activity, product performance, and regional performance.

### 2. Business problem
Managers need a consistent view of commercial performance. Raw transaction-level data is difficult to interpret quickly and does not directly show which periods, categories, and regions contribute most to sales and profit.

### 3. Objectives
- Summarize sales, profit, profit margin, quantity, orders, and customers.
- Track monthly sales and profit trends.
- Compare category, sub-category, and regional performance.
- Identify top-performing products and customers.
- Document data quality checks and actionable findings.

### 4. Stakeholders
- Sales Manager
- MIS / Reporting Executive
- Operations Manager
- Business Management

### 5. Scope
**In scope**
- Import and inspect the supplied CSV.
- Validate missing values, duplicate rows, identifiers, and date fields.
- Create derived reporting fields such as order month and shipping days.
- Prepare KPI summaries and grouped analysis.
- Produce a management dashboard and written findings.

**Out of scope**
- Live connection to a retailer's ERP/POS system.
- Forecasting, causal analysis, or automated alerts.
- Verification of the source currency or real-world business context.

### 6. Key business questions
1. What are total sales, total profit, and profit margin?
2. How do sales and profit change month to month?
3. Which region and category contribute the most sales?
4. Which products and customers have the highest sales?
5. Which sub-categories generate the weakest or negative profit?

### 7. KPI definitions
| KPI | Definition |
|---|---|
| Total Sales | Sum of Sales |
| Total Profit | Sum of Profit |
| Profit Margin | Total Profit / Total Sales |
| Total Quantity | Sum of Quantity |
| Distinct Orders | Count of unique Order IDs |
| Distinct Customers | Count of unique Customer IDs |
| Average Order Value | Average of order-level sales totals |

### 8. Data requirements
The source dataset contains 10,194 rows and 21 columns. Required fields include Order ID, Order Date, Customer ID, Region, Category, Product Name, Sales, Quantity, Discount, and Profit.

### 9. Acceptance criteria
- Source data is retained and traceable.
- Quality checks and cleaning decisions are documented.
- KPI calculations are reproducible.
- Dashboard includes headline KPIs and useful comparisons.
- Findings distinguish business losses from data errors.
- Portfolio materials disclose that the dataset is a sample dataset.

### 10. Assumptions and risks
- The dataset's currency convention is not independently verified.
- Negative profit can be a valid business outcome.
- Results describe this sample dataset only and must not be presented as actual employer results.
