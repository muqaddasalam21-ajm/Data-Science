# Before and after

Rows before: 200. Rows after: 200. No rows deleted.

| Column | Missing before (blank, N/A, ?) | Missing after (blank) |
|---|---|---|
| order_id | 0 | 0 |
| customer_id | 0 | 0 |
| customer_ref | 0 | 0 |
| city | 0 | 0 |
| category | 0 | 0 |
| quantity | 2 | 3 |
| unit_price | 3 | 3 |
| order_date | 5 | 5 |
| status | 1 | 1 |
| notes | 156 | 156 |

quantity goes up by 1 because `2o` was text before and is missing now.
The 'before' counts treat order 1040's absent fields as blank.

## Flag columns added

- flag_malformed_row: 2 rows
- flag_value_set_missing: 5 rows
- flag_city_standardised: 26 rows
- flag_missing_key_value: 11 rows
- flag_price_outlier: 14 rows
- flag_reasons: text explaining each change
