# Superstore Sales Analysis – Power BI Dashboard

An interactive Business Intelligence dashboard developed using Microsoft Power BI to analyze retail sales, profitability, product categories, regional performance, and customer segments.

## Project Overview

This project transforms Superstore retail data into meaningful business insights through data preparation, DAX calculations, and interactive visualizations.

## Dashboard Features

- **Sales KPI:** Tracks total revenue generated.
- **Profit KPI:** Measures overall business profitability.
- **Profit Margin:** Evaluates profitability as a percentage of sales.
- **Total Orders:** Counts unique customer orders.
- **Monthly Sales Trend:** Analyzes sales performance over time.
- **Category Analysis:** Compares Furniture, Office Supplies, and Technology.
- **Regional Analysis:** Examines sales across different geographical regions.
- **Interactive Filters:** Allows filtering by Region, Category, and Segment.
- **Product Performance:** Displays product-level sales, profit, and quantity.

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- CSV Dataset
- Data Visualization

## DAX Measures

The dashboard uses custom DAX measures, including:

**Total Sales**
```dax
Total Sales = SUM('Sample - Superstore'[Sales])
```

**Total Profit**
```dax
Total Profit = SUM('Sample - Superstore'[Profit])
```

**Profit Margin**
```dax
Profit Margin = DIVIDE([Total Profit], [Total Sales], 0)
```

**Total Orders**
```dax
Total Orders = DISTINCTCOUNT('Sample - Superstore'[Order ID])
```

## Repository Structure

```text
Superstore-Sales-Analysis/
│
├── Sample - Superstore.csv
├── Superstore_Sales_Dashboard.pbix
├── .gitignore
└── README.md
```

## How to Run

1. Clone or download this repository.
2. Install
