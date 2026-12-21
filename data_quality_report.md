# Data Quality Report

| Check                       |   Result | Interpretation                            |
|:----------------------------|---------:|:------------------------------------------|
| Total records               |    10194 | Rows in source file                       |
| Total columns               |       21 | Original source columns                   |
| Exact duplicate rows        |        0 | Expected 0; no exact duplicate rows found |
| Missing cells               |        0 | Across all original columns               |
| Unique Row IDs              |    10194 | Compared with total records               |
| Duplicate Row IDs           |        0 | Expected 0                                |
| Invalid Order Dates         |        0 | After parsing MM/DD/YYYY                  |
| Invalid Ship Dates          |        0 | After parsing MM/DD/YYYY                  |
| Ship date before order date |        0 | Chronology validation                     |
| Negative Sales records      |        0 | Review if present                         |
| Negative Profit records     |     1901 | May represent loss-making transactions    |

## Actions taken
- Parsed Order Date and Ship Date into date values.
- Added Shipping Days, Order Month, and Order Year for analysis.
- Retained all original rows and columns.
- No rows were removed because the initial checks found no exact duplicates or missing cells.
- Negative Profit records were retained as valid business outcomes requiring analysis.
