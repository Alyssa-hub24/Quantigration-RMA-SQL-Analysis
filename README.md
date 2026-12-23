# Quantigration-RMA-SQL-Analysis
A SQL database analysis project evaluating customer orders, product returns (RMAs), and regional sales trends.

- **[View Full Stakeholder Report & Query Output (PDF)](./Quantigration%20RMA%20SQL%20Analysis.pdf)**

**Project Summary**

This project analyzes customer order and Return Merchandise Authorization (RMA) data for Quantigration to help product leadership identify high-return items, regional trends, and potential data gaps. Using SQL queries across relational tables (Orders, Customers, and RMA), I compiled key metrics and analyzed their impact on future transactions. I translated the technical findings into an executive stakeholder report to support inventory optimization and product redesign decisions.

**Implementation of the Queries**

To evaluate regional return volume and product-level return percentages, I wrote SQL queries joining the Orders, Customers, and RMA tables using primary and foreign keys, applying aggregation (COUNT), grouping (GROUP BY), ordering (ORDER BY DESC), and percentage calculations. The analysis revealed key operational insights, such as Massachusetts having the highest return volume (972 returns). In contrast, South Carolina had the lowest (702), Alaska and Virginia were absent from the return dataset (highlighting a potential collection issue), and product BAS-48-1 C accounted for 22.05% of total returns compared to 0.09% for BAS-24-1 C.

**Transferable Skills & Maintainability**

Conducting this analysis strengthened my ability to query relational databases, validate data integrity, and translate raw SQL outputs into clear, non-technical recommendations for product managers and stakeholders. Documenting queries alongside structured stakeholder summaries ensures the analysis is clear, easy to implement, and user-friendly for cross-functional teams.


**Main SQL Code Used for the Stakeholder Report**

- Joins Customers, Orders, and RMA tables together to return the count of U.S. states in descending order:

```sql
SELECT Customers.State, COUNT(*) AS total_returns
FROM Customers
JOIN Orders ON Customers.CustomerID = Orders.CustomerID
JOIN RMA ON Orders.OrderID = RMA.OrderID
GROUP BY Customers.State
ORDER BY total_returns DESC;
```

- Calculates total return volume and percentage of each share of the total company returns by SKU:

```sql
SELECT Orders.SKU,
       Orders.Description,
       COUNT(RMA.RMAID) AS total_returned,
       (COUNT(RMA.RMAID) * 100.0 / (SELECT COUNT(*) FROM RMA)) AS ProductPercentage
FROM Orders
JOIN RMA ON Orders.OrderID = RMA.OrderID
GROUP BY Orders.SKU, Orders.Description
ORDER BY ProductPercentage DESC;
```
