# Requirements Analysis – RetailKart Sales Analysis

## 1. Purpose

Define the business, functional, and non-functional requirements for analyzing RetailKart's sales and profitability performance.

## 2. Business Requirements

| ID | Requirement | Priority |
|---|---|---|
| BR01 | Identify trends in monthly revenue and gross profit. | High |
| BR02 | Identify products with the highest and lowest profitability. | High |
| BR03 | Evaluate the relationship between discounting and gross profit margins. | High |
| BR04 | Compare revenue and profitability across regions. | High |
| BR05 | Evaluate profitability across customer segments. | Medium |
| BR06 | Provide actionable recommendations to improve profitability. | High |

## 3. Functional Requirements

| ID | Requirement |
|---|---|
| FR01 | The analysis must calculate revenue using quantity, selling price, and discount. |
| FR02 | The analysis must calculate total cost and gross profit for each order. |
| FR03 | The analysis must calculate gross profit margin. |
| FR04 | The workbook must summarize monthly revenue and gross profit. |
| FR05 | The workbook must compare product-level revenue, gross profit, and margins. |
| FR06 | The workbook must summarize discount patterns by product. |
| FR07 | The workbook must compare regional revenue and profitability. |
| FR08 | The workbook must analyze product performance within each region. |
| FR09 | The workbook must compare profitability across customer segments. |
| FR10 | The dashboard must display key performance indicators and relevant charts. |

## 4. Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR01 | Calculations must be accurate and consistent across the workbook. |
| NFR02 | The dashboard must present information clearly and be easy to interpret. |
| NFR03 | The workbook must be organized into clearly labeled worksheets. |
| NFR04 | The analysis must be reproducible using the supplied dataset. |
| NFR05 | The workbook must allow users to review the underlying data and calculations. |

## 5. Key Performance Indicators (KPIs)

| KPI | Definition |
|---|---|
| Total Revenue | Sum of revenue from all orders. |
| Total Gross Profit | Total revenue minus total cost. |
| Gross Profit Margin | Total gross profit divided by total revenue. |
| Monthly Revenue Growth | Percentage change in revenue compared with the previous month. |
| Monthly Gross Profit Growth | Percentage change in gross profit compared with the previous month. |
| Product Gross Profit Margin | Product gross profit divided by product revenue. |
| Regional Gross Profit Margin | Regional gross profit divided by regional revenue. |

## 6. Business Rules

Revenue = Quantity × Sales Price × (1 − Discount).

Total Cost = Quantity × Cost Price.

Gross Profit = Revenue − Total Cost.

Gross Profit Margin = Gross Profit ÷ Revenue.

Discount values are treated as percentages.

Overall gross profit margin must be calculated using total gross profit divided by total revenue, not by averaging individual order margins.

## 7. Assumptions and Constraints

The dataset contains 120 simulated order records across 12 months.

Each record represents an individual order.

Sales price and cost price are assumed to be per-unit values.

Discount values are assumed to apply to the selling price.

The analysis is limited to the fields available in the dataset.

No actual customer interviews or stakeholder validation have been conducted.

## 8. Expected Deliverable

An Excel workbook containing the sales dataset, calculated metrics, analytical summaries, PivotTables, charts, and a management dashboard.
