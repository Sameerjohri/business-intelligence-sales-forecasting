
# Data Dictionary

| Column | Data Type | Description |
|---|---|---|
| Invoice | Object | Transaction invoice identifier |
| StockCode | Object | Product identifier |
| Description | Object | Product description |
| Quantity | Integer | Number of units purchased or adjusted |
| InvoiceDate | Datetime | Date and time of transaction |
| Price | Float | Unit price in GBP |
| Customer ID | Float | Customer identifier; missing values present |
| Country | String | Customer country |

## Derived Columns

| Column | Description |
|---|---|
| Is_Cancellation | Boolean indicator based on C invoice prefix |
| Invoice_Prefix | First character of invoice identifier |

## Important Notes

- Customer ID is an identifier, not a numerical measurement.
- InvoiceDate is stored as datetime.
- Negative quantities require transaction classification.
- Negative prices require separate financial investigation.
- Raw dataset records must remain unchanged.
