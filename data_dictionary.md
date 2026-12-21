# Data Dictionary — Sample Superstore

## Source
User-provided file: `sample_-_superstore.csv`

## Grain
Each row represents an individual order line / product line item.

## Original columns
| Column | Description |
|---|---|
| Row ID | Unique row identifier |
| Order ID | Sales order identifier |
| Order Date | Date the order was placed |
| Ship Date | Date the order was shipped |
| Ship Mode | Shipping service level |
| Customer ID | Customer identifier |
| Customer Name | Customer name |
| Segment | Customer segment |
| Country/Region | Country or region label |
| City | Customer/order city |
| State/Province | State or province |
| Postal Code | Postal/ZIP code |
| Region | Sales region |
| Product ID | Product identifier |
| Category | Product category |
| Sub-Category | Product sub-category |
| Product Name | Product name |
| Sales | Sales amount |
| Quantity | Units sold |
| Discount | Discount rate |
| Profit | Profit amount |

## Derived columns
| Column | Description |
|---|---|
| Shipping Days | Difference between Ship Date and Order Date |
| Order Month | Year-month derived from Order Date |
| Order Year | Year derived from Order Date |

## Notes
Currency is assumed to follow the dataset's source convention; no currency conversion was performed.
Negative Profit values are retained because they can represent valid loss-making transactions.
