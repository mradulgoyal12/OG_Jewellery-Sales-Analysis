# Jewellery Sales Performance Analysis

## Dashboard Preview

<img width="1755" height="1241" alt="OG_Jewellery Sales Analysis" src="https://github.com/user-attachments/assets/ef5c5d77-35ad-4ff7-af92-72a5d90854de" />


## About the Project

This is my end-to-end Data Analytics project based on a jewellery business scenario. I wanted to understand how sales data can help a business track its performance and identify areas for improvement.

I used SQL Server to explore and analyse the data, and Microsoft Excel to create an interactive dashboard to present the results.

## Project Objectives

- Understand overall sales and business performance.
- Analyse monthly revenue and profit trends.
- Find the best-selling jewellery designs.
- Compare sales across categories and metal types.
- Analyse office-wise and collection-wise performance.
- Compare festive-season sales with regular months.

## Tools Used

- **SQL Server** – Data exploration, joins, views and SQL analysis.
- **Microsoft Excel** – PivotTables, PivotCharts, KPI indicators and slicers.

## Dataset

I worked with six CSV files containing simulated jewellery business data.

| Dataset | Records |
|---|---:|
| Orders | 900 |
| Products | 48 |
| Customers | 250 |
| Offices | 4 |
| Metals | Reference data |
| Collections | Reference data |

For the sales analysis, I considered completed orders and kept returned and cancelled orders in the original dataset.

## SQL Analysis

Using SQL Server, I worked on:

- Combining six tables using INNER JOINs.
- Creating a master view named `vw_JewellerySales`.
- Calculating revenue, profit, profit margin and AOV.
- Analysing monthly sales and product performance.
- Finding top 10 jewellery designs.
- Comparing category, metal, collection and office performance.
- Using CTEs and window functions for ranking, monthly comparisons and running totals.

### KPI Indicators

| KPI | Result |
|---|---:|
| Total Revenue | $44.24M |
| Total Profit | $17.16M |
| Total Orders | 830 |
| Average Order Value | $53,297.89 |
| Profit Margin | 38.79% |

### Dashboard Charts

- Monthly Revenue Trend
- Revenue by Category
- Sales by Metal Type
- Top 10 Jewellery Designs
- Collection-wise Revenue
- Office-wise Revenue Performance
- Festive Season vs Regular Months

## Key Business Insights

After analysing the data, I found that:

- November recorded the highest monthly revenue.
- Gold generated the highest revenue among the three metal types.
- New York had the highest revenue among the four offices.
- Bridal Dreams was the top revenue-generating collection.
- Jewellery Sets and Necklaces were among the strong-performing categories.
- Sales performance varied across months, showing opportunities to improve during slower periods.

## What I Learned

Working on this project helped me improve my SQL and Excel skills. I got practical experience in joining multiple tables, creating views, using CTEs and window functions, building PivotTables and creating an interactive dashboard.

It also helped me understand how to turn data into useful business insights.

