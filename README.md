# Supermarket Sales Performance Dashboard (2024)

A comprehensive view of supermarket sales performance, business trends and customer insights in 2024, based on 5,053 sales records from three branches (Brooklyn, Queens and Manhattan).

## Dashboard

![Supermarket Sales Performance Dashboard](dashboard.png)

## Dashboard Features

**Filters:** Date range, Product line and Branch.

**KPI cards:** Total Sales, Sales Records, Units Sold, Average Sales and Average Rating.

**Charts:**
- Total Sales by Product line (bar chart)
- Total Sales by Month (line chart)
- Total Sales by Branch, Payment, Gender and Customer type (donut charts)

## Business Questions

- Which branch and product line generate the most total sales?
- How do total sales change from month to month?
- How are total sales split by customer type, gender and payment method?
- How satisfied are customers?

## Tools

- Python (Pandas) for data analysis
- Power BI for the dashboard

## Dataset

The cleaned data has these columns: Date, Branch, Customer type, Gender, Product line, Unit price, Quantity, Payment and Rating. Total Sales is calculated as `Unit price × Quantity`.

## Key Metrics

| Metric | Value |
|---|---|
| Total Sales | 942.54K |
| Sales Records | 5,053 |
| Units Sold | 23,211 |
| Average Sales (per record) | 186.53 |
| Average Rating | 6.88 / 10 |

## Key Insights

1. **Home & Lifestyle leads the product lines** (197K). Fashion & Accs is the lowest (102K).
2. **April is the best month** (132K) and August the weakest (19K).
3. **Sales recover late in the year**, reaching 118K in December.
4. **Branches are balanced:** Brooklyn 33.92%, Queens 33.19% and Manhattan 32.89%.
5. **Payment methods are evenly used:** Ewallet 34.66%, Credit card 33.02% and Cash 32.32%.
6. **Female customers account for 52%** of total sales and male customers for 48%.
7. **Normal customers contribute 53.7%** of total sales and Members 46.3%. Members spend more per record (209.29 against 170.54).

## Recommendations

- Investigate the June to August drop before planning promotions.
- Encourage Normal customers to join the membership programme, then measure whether their spending changes.
- Review the Fashion & Accs range to understand why it trails the other product lines.

## Repository Files

| File | Description |
|---|---|
| `Analysis.ipynb` | Pandas analysis notebook |
| `Supermarket sales Dashboard.pbix` | Power BI dashboard |
| `Supermarket_Sales_Cleaned.csv` | Cleaned dataset |
| `dashboard.png` | Dashboard screenshot |

## How to Run

1. Clone this repository.
2. Install Pandas and Jupyter: `pip install pandas notebook`
3. Open `Analysis.ipynb` with Jupyter and run the cells.
4. Open `Supermarket sales Dashboard.pbix` in Power BI Desktop.

## Author

**SIR LIM**, GitHub: [SIRLIM-SMS](https://github.com/SIRLIM-SMS)
