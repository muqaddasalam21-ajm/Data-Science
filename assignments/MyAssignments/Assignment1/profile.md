# Profile of the raw file

Shape: 200 rows, 10 columns

| Column | Missing (blank, N/A, ?) | Distinct values | Examples of values |
|---|---|---|---|
| order_id | 0 | 200 | 1001, 1002, 1003, 1004, 1005 |
| customer_id | 0 | 59 | C001, C002, C003, C004, C005 |
| customer_ref | 0 | 59 | C001, C002, C003, C004, C005 |
| city | 0 | 5 | Islamabad, KHI, Karachi, Lahore, karachi |
| category | 0 | 4 | Electronics, Fashion, Grocery, Home |
| quantity | 2 | 6 | 1, 2, 2o, 3, 4, N/A |
| unit_price | 3 | 102 | (blank), 100, 1000, 1050, 1100 |
| order_date | 5 | 102 | (blank), 2026-03-01, 2026-03-02, 2026-03-03, 2026-03-05 |
| status | 1 | 2 | (blank), completed |
| notes | 156 | 4 | (blank), call before delivery, fragile, gift wrap |

## Problems by quality dimension

- Completeness: blank order_date, order 1040 is cut short, `N/A` and `?` stand for missing.
- Validity: quantity `2o` is not a number; rows 1040 and 1121 have the wrong number of fields.
- Consistency: Karachi is written as Karachi, karachi and KHI; missing values are written in different ways.
- Uniqueness: no repeated order_id and no repeated rows (even ignoring order_id). customer_ref repeats customer_id. status has only one value.
- Accuracy: cannot be checked from the file alone (no source to compare prices and quantities with).
- Timeliness: orders run from 2026-03-01 to 2026-06-29.
