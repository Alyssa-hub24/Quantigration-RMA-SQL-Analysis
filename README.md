# Quantigration-RMA-SQL-Analysis
A SQL database analysis project evaluating customer orders, product returns (RMAs), and regional sales trends.

- **[View Full Stakeholder Report & Query Output (PDF)](./Quantigration%20RMA%20SQL%20Analysis.pdf)**

**Project Summary**

This project analyzes customer order and Return Merchandise Authorization (RMA) data for Quantigration to help product leadership identify high-return items, regional trends, and potential data gaps. Using SQL queries across relational tables (Orders, Customers, and RMA), I compiled key metrics and analyzed their impact on future transactions. I translated the technical findings into an executive stakeholder report to support inventory optimization and product redesign decisions.

**Implementation of the Queries**

To evaluate regional return volume and product-level return percentages, I wrote SQL queries joining the Orders, Customers, and RMA tables using primary and foreign keys, applying aggregation (COUNT), grouping (GROUP BY), ordering (ORDER BY DESC), and percentage calculations. The analysis revealed key operational insights, such as Massachusetts having the highest return volume (972 returns). In contrast, South Carolina had the lowest (702), Alaska and Virginia were absent from the return dataset (highlighting a potential collection issue), and product BAS-48-1 C accounted for 22.05% of total returns compared to 0.09% for BAS-24-1 C.

**Transferable Skills & Maintainability**

Conducting this analysis strengthened my ability to query relational databases, validate data integrity, and translate raw SQL outputs into clear, non-technical recommendations for product managers and stakeholders. Documenting queries alongside structured stakeholder summaries ensures the analysis is clear, easy to implement, and user-friendly for cross-functional teams.
