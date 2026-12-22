# AdventureWorks — Sales & Profitability Analytics

**Business Intelligence portfolio project | SQL Server · Power BI · DAX**

An end-to-end sales analytics project built around the AdventureWorks sample database. The project combines T-SQL analysis of customer orders with an interactive Power BI report covering sales performance, product profitability and purchasing behavior.

## Dashboard

![AdventureWorks sales and profitability dashboard](images/sales-dashboard.png)

### Results at a glance

The overview screenshot shows the report's displayed results for **May 30, 2022–June 29, 2025** (AdventureWorks sample data).

| Metric | Displayed result |
| --- | ---: |
| Product revenue | $109.85M |
| Gross profit | $9.37M |
| Gross profit margin | 8.53% |
| Sales orders | 31,465 |
| Units sold | 275K |
| Repeat customer rate | 39.07% |

### Business findings

- Mountain-200 Black, 38 leads the displayed product-variant revenue ranking.
- Product revenue rises from about $14.56M in 2022 to $43.67M in 2024; 2025 is only a partial reporting period, so it should not be compared directly with a full year.
- Product-model profitability varies: Mountain-200 has a positive gross margin (17.58%), while Road-650 (-5.64%) and Touring-3000 (-7.64%) have negative margins in the model-level preview.
- Revenue, margin, and units sold should be considered together when evaluating products.

These figures are transcribed from the included dashboard previews, not independently recalculated against the database. Filters and measure definitions in the PBIX may affect results.

### Product-model profitability

![Product model revenue and gross profit analysis](images/product-profitability.png)

## Business questions

- How does sales performance change across dates and territories?
- Which products generate the most revenue, units sold, and gross profit?
- Which product models have stronger or weaker margins?
- How do order values and order frequency differ across customers?

## Approach and skills

| Layer | Implementation |
| --- | --- |
| Data source | AdventureWorks sample relational database |
| SQL analysis | T-SQL joins, CTEs, subqueries, aggregations, CASE, RANK, DENSE_RANK, ROW_NUMBER, LAG and partitioned rankings |
| BI reporting | Power BI Desktop, DAX measures, KPI cards, trend charts, ranked bar charts, tables and date/region/model slicers |
| Interpretation | Sales trends, customer purchasing patterns, product and model profitability |

## Repository structure

```text
Adventure-Works/
├── power-bi/
│   └── adventureworks-sales-analysis.pbix
├── sql/
│   ├── README.md
│   └── sales_analysis.sql
├── images/
│   ├── sales-dashboard.png
│   ├── product-profitability.png
│   └── sales-dashboard-alternate.png
└── README.md
```

## Explore the project

1. Review the dashboard previews above.
2. Open the [SQL analysis](sql/sales_analysis.sql) and [SQL notes](sql/README.md).
3. Download the [Power BI report](power-bi/adventureworks-sales-analysis.pbix) and open it in Power BI Desktop.
4. To execute SQL or refresh the report, use a compatible AdventureWorks sample database in SQL Server and update connection settings if required.

The repository includes the report, screenshots and SQL; it does not include a SQL Server database backup. The original PBIX and SQL are preserved unchanged.

## Author

**Abdelrahman Yasser** — Business Information Systems student

[GitHub portfolio](https://github.com/Udo0)
