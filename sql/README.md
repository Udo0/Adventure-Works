# SQL analysis

[sales_analysis.sql](sales_analysis.sql) contains the original exploratory T-SQL queries for the AdventureWorks sample database.

## Prerequisites

- Microsoft SQL Server and SQL Server Management Studio (SSMS) or another SQL client.
- An AdventureWorks OLTP database containing `Sales.Customer`, `Sales.SalesOrderHeader`, and `Production.Product`.
- Select the correct database before running statements.

## Query groups

| Topic | Techniques |
| --- | --- |
| Global and customer-specific order rankings | JOIN, RANK, DENSE_RANK, PARTITION BY |
| Top orders and customers with three orders | CTE, HAVING, ROW_NUMBER |
| Order-value comparisons | LAG, subquery, AVG |
| Customer order activity and order categories | IN, EXISTS, GROUP BY, CASE |
| Exploration and formatting | COALESCE, DATEDIFF, UPPER, LEN, LEFT, RIGHT |

Run individual queries in SSMS as exploratory statements. The original script is preserved without rewriting its analytical logic. In particular, the LAG example orders by descending value rather than chronological date, and the COALESCE example uses a demonstration fallback value, not an inferred customer identity. The SQL file is not a full reproduction of every Power BI measure. Dashboard results are documented separately in the root README.
