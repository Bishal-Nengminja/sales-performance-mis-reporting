# Project Report: Sales Performance & MIS Reporting

## Executive summary
This portfolio case study analyzes a Sample Superstore retail dataset to demonstrate data preparation, MIS reporting, KPI calculation, and business interpretation.

## Dataset profile
- Records: 10,194
- Columns: 21
- Missing cells: 0
- Exact duplicate rows: 0
- Unique orders: 5,111
- Unique customers: 804

## KPI results
| KPI | Result |
|---|---:|
| Total Sales | $2,326,534.35 |
| Total Profit | $292,296.81 |
| Profit Margin | 12.56% |
| Total Quantity | 38,654 |
| Distinct Orders | 5,111 |
| Distinct Customers | 804 |
| Average Order Value | $455.20 |

## Key observations
- Highest-sales region: West.
- Highest-sales category: Technology.
- Month with the most order records: 2026-12.
- Negative profit values should be retained and investigated as potential loss-making transactions, not automatically removed as errors.

## Data quality and method
The analysis checks missing cells, exact duplicate rows, unique identifiers, date parsing, and business-value plausibility. Date fields are parsed for time-based reporting. Derived fields support monthly and shipping-time analysis.

## Recommendations
1. Review profit by sub-category and discount level to identify loss-making areas.
2. Compare regional sales with profit, not sales alone.
3. Monitor monthly trends to identify seasonal patterns.
4. Review top customers and products for account and assortment planning.
5. Maintain a repeatable monthly MIS reporting template.

## Limitations
- The dataset is a public sample, not a live company's operational database.
- Currency is not independently verified.
- Findings are descriptive and do not establish causation.
- This report is a portfolio demonstration, not professional work performed for an employer.

## Completion note
The report and analysis documentation are prepared from the supplied CSV. Any dashboard or SQL execution should be described accurately according to what has actually been run in the relevant environment.
