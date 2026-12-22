# Data Requirements and Analysis Plan – RetailKart Sales Analysis

## 1. Purpose

Define the data required to analyze RetailKart's sales performance and profitability, along with the methods used to validate and analyze the dataset.

## 2. Data Requirements

The analysis uses a simulated dataset containing 120 order records across 12 months in 2026.

Each record represents an individual order.

### Required Data Fields

| Field | Description | Data Type |
|---|---|---|
| Order_ID | Unique identifier for each order | Text |
| Order_Date | Date the order was placed | Date |
| Region | Region where the order was recorded | Text |
| Customer_Segment | Customer classification | Text |
| Product_Category | Product category | Text |
| Product | Name of the product sold | Text |
| Quantity | Number of units sold | Number |
| Sales_Price | Selling price per unit before discount | Currency |
| Discount | Discount applied to the selling price | Percentage |
| Cost_Price | Cost per unit | Currency |
| Revenue | Sales value after discount | Calculated |
| Total_Cost | Total product cost | Calculated |
| Gross_Profit | Revenue minus total cost | Calculated |
| Gross_Profit_Margin | Gross profit divided by revenue | Calculated |

## 3. Data Quality Checks

The following checks are required before analysis:

| Check | Validation Method |
|---|---|
| Missing Values | Check for blank values in required fields. |
| Duplicate Orders | Verify that Order_ID values are unique. |
| Data Types | Confirm dates, numbers, percentages, and currency fields use appropriate formats. |
| Invalid Values | Check for negative quantities, prices, or costs. |
| Discount Range | Confirm discount values are between 0% and 100%. |
| Formula Accuracy | Verify revenue, total cost, gross profit, and margin calculations. |
| Category Consistency | Check for inconsistent region, product, and customer segment names. |

## 4. Data Calculations

The following calculations will be used:

- Revenue = Quantity × Sales Price × (1 − Discount)
- Total Cost = Quantity × Cost Price
- Gross Profit = Revenue − Total Cost
- Gross Profit Margin = Gross Profit ÷ Revenue

For overall profitability, gross profit margin will be calculated using total gross profit divided by total revenue.

## 5. Analysis Plan

| Analysis Area | Method | Business Purpose |
|---|---|---|
| Monthly Performance | Monthly summaries and trend charts | Identify changes in revenue and gross profit. |
| Product Performance | Product-level PivotTables | Identify high- and low-performing products. |
| Discount Analysis | Compare average discounts and profitability | Understand discount patterns and their relationship with margins. |
| Regional Performance | Regional summaries | Compare revenue and profitability across regions. |
| Regional Product Analysis | Cross-tabulation of region and product | Examine how product mix differs across regions. |
| Laptop Discount Comparison | Hypothetical discount scenario | Estimate the potential impact of a lower average discount, assuming other factors remain constant. |
| Customer Segment Analysis | Segment-level summaries | Compare revenue and profitability by customer segment. |

## 6. Validation Approach

The analysis will be validated by:

- Comparing summary totals with the underlying dataset.
- Checking that revenue, cost, and gross profit calculations are consistent.
- Verifying that regional and product-level summaries reconcile with overall totals.
- Reviewing formulas and PivotTable outputs.
- Checking that dashboard KPIs match the underlying analysis.

## 7. Assumptions and Limitations

- The dataset is simulated and contains 120 records.
- Each record represents an individual order.
- Selling price and cost price are assumed to be per-unit values.
- Discounts are assumed to apply to the selling price.
- The analysis does not include operating expenses, taxes, returns, or other costs outside the dataset.
- Gross profit is not the same as net profit.
- The hypothetical discount comparison assumes sales volume, selling price, and unit cost remain unchanged.
- Findings demonstrate analytical methods and should not be treated as verified real-world business outcomes.

## 8. Expected Outcome

A validated Excel analysis containing calculated metrics, summary tables, PivotTables, charts, and a dashboard to support management's review of sales performance and profitability.
