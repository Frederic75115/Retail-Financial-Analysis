# Retail Financial Performance Dashboard

An interactive Power BI report analyzing retail sales, profitability, and regional performance for January–December 2025.

## Dashboard Preview

![Retail Financial Performance Dashboard](Dashboard_Preview.png.jpeg)

## Project Objective

Analyze retail transactions to identify revenue trends, compare product profitability, evaluate regional performance, and provide actionable insights for management.

## Dataset

The project uses a synthetic retail sales dataset containing 603 original records and 600 unique transactions after cleaning. It includes transaction dates, regions, products, categories, sales channels, quantities, unit prices, unit costs, and discount rates.

## Tools and Skills

- **Power BI Desktop:** Interactive cards, charts, slicers, tooltips, and report design
- **Power Query:** Data cleaning, transformation, and custom columns
- **DAX:** Aggregate measures and dynamic profit margin calculations
- **Power BI Service:** Report publishing

## Methodology

1. Removed duplicate transactions using the sale identifier.
2. Corrected data types, trimmed whitespace, and standardized region capitalization.
3. Replaced missing discount rates with zero, consistent with the dataset's business rule.
4. Created transaction-level revenue, total cost, and gross profit columns.
5. Developed DAX measures to calculate financial metrics dynamically across report filters.
6. Built an interactive dashboard with monthly revenue trends, product-level gross profit, regional revenue, and slicers for region, product category, and sales channel.

### Key DAX Measures

```dax
Total Revenue = SUM(Sales[Revenue])

Total Cost = SUM(Sales[Total_Cost])

Total Gross Profit = SUM(Sales[Gross_Profit])

Gross Profit Margin = DIVIDE([Total Gross Profit], [Total Revenue])

Total Units Sold = SUM(Sales[Units_Sold])
```

## Key Results

| Metric | Result |
|---|---:|
| Total revenue | $1,086,902.50 |
| Total gross profit | $295,830.50 |
| Gross profit margin | 27.22% |
| Total units sold | 3,727 |
| Highest revenue month | December ($142,930.50) |
| Highest gross profit product | Laptop ($118,205.00) |
| Highest revenue region | South ($344,517.75) |
| Highest regional profit margin | East (28.23%) |

## Business Insights

- Fourth-quarter revenue reached $378,288, approximately 64% higher than the third quarter, with December recording the highest monthly revenue.
- Laptops generated approximately 40% of total gross profit, making them the largest contributor to product profitability.
- The South led revenue generation, while the East had the highest gross profit margin. Management could investigate differences in sales mix, costs, and discounts to understand regional profitability.

## Repository Contents

- Power BI report (.pbix): Completed interactive report and data model
- `Retail_Financial_Sales.csv`: Original synthetic sales dataset
- `Retail_Financial_Layout_Theme.json`: Custom Power BI report theme
- `Dashboard_Preview.png`: Screenshot of the completed dashboard

## How to Use

Download the Power BI report and open it in Power BI Desktop. Use the slicers to explore financial performance by region, product category, or sales channel. To refresh the report from the original CSV, update the data source path in Power Query to your local copy.


