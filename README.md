# Global Sales Dashboard — Power BI

An interactive Power BI dashboard built on the Global Superstore dataset, designed to provide actionable insights into worldwide sales performance, customer behavior, and product profitability.

---

## Dashboard Overview

The dashboard enables business users to explore sales data across multiple dimensions — time, geography, customer segment, and product category — through a single interactive page. Clicking any visual instantly cross-filters the entire report, allowing drill-down analysis without any technical knowledge.

---

## Key Metrics Tracked

| KPI | Description |
|---|---|
| Total Sales | Revenue generated across all markets and segments |
| Total Quantity | Units sold across all product categories |
| Avg. Delivery Days | Average time from order to delivery |
| Return Orders | Total number of returned orders |

---

## Visuals & Features

- **Year Slicer** — Filter all visuals by year (2012–2015) with a single click
- **Sales by Segment** — Donut chart breaking down Consumer, Corporate, and Home Office revenue share
- **Sales by Market** — Donut chart showing revenue distribution across Asia Pacific, Europe, USCA, and LATAM
- **Sales by Region (Map)** — Interactive world map with bubble sizes representing sales volume by region
- **TOP 10 Customers** — Bar chart identifying highest-value customers by revenue
- **TOP 6 Profit Products** — Bar chart highlighting the most profitable products
- **TOP 6 Loss Products** — Bar chart exposing products generating losses — critical for margin improvement decisions

---

## Dataset

**Source:** [Global Superstore 2016 — Kaggle](https://www.kaggle.com/datasets/tahir1413/global-superstore-2016)

The Global Superstore dataset contains ~51,000 orders placed between 2012 and 2015 across 147 countries. It includes:

- **Orders** — Order details including sales, profit, quantity, shipping mode, and delivery dates
- **People** — Regional sales representatives mapped to their territories
- **Returns** — Records of returned orders by market

The dataset covers 3 customer segments (Consumer, Corporate, Home Office), 4 global markets, and hundreds of product subcategories across Furniture, Office Supplies, and Technology.

---

## Data Preparation

- **ETL** performed in Power Query — removed nulls, corrected data types, standardized date formats
- **DAX measures** created for Sales, Quantity, Avg. Delivery Days, Return Orders, Profit, and Loss calculations
- **Top N filtering** applied to customer and product visuals to surface the highest and lowest performers

---

## Tools Used

- Microsoft Power BI Desktop
- Power Query (M language)
- DAX (Data Analysis Expressions)
- Microsoft Excel (data inspection)

---

## How to Open

1. Download `Global Sales Dashboard Project.pbix`
2. Open with [Power BI Desktop](https://powerbi.microsoft.com/desktop) (free)
3. No database connection required — data is embedded in the file

---

## Author

**Sakshi Vora**
[GitHub](https://github.com/chillipotati24)
