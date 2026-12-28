# Retail Sales Analysis (Google Sheets + MySQL)

End-to-end retail sales analysis on the **Sample Superstore** dataset (`10,193` orders).

## Key Metrics
- **Total Sales:** ₹2,326,496.95
- **Total Profit:** ₹292,284.37

## Business Insights (Google Sheets Summary & Pivot Tables)
- **Highest Sales Region:** West (₹739,813.61)
- **Highest Profit Category:** Technology (₹146,543.38)
- **Highest Revenue Segment:** Consumer (₹1,170,622.38)
- **Highest Sales Month:** November (₹352,665.99)

## Notes
- Data re-imported into MySQL (`retail_analysis.sales`) via Python (`pandas` + `sqlalchemy` + `pymysql`) so totals match Google Sheets.
- `retail_analysis.mysql-notebook` contains the SQL analysis queries.
