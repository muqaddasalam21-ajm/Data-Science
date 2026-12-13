# Decision log

| # | Problem (dimension) | Evidence | Decision | Reason and rejected alternative |
|---|---|---|---|---|
| 1 | Short row (completeness, validity) | Order 1040 has 7 fields, header has 10 | Keep; order_date, status, notes left missing; flagged | Its first 7 values fit their columns. Rejected deleting it, which would lose a usable quantity and price. |
| 2 | Long row (validity) | Order 1121 has 11 fields; the extra one is "unexpected" | Keep the first 10; record the extra text in flag_reasons | The first 10 values fit their columns. Rejected adding an 11th column for one unexplained value. |
| 3 | Text in quantity (validity) | Order 1054 has "2o" | Set to missing | It may be 2 or 20. Rejected correcting it, because that would be a guess. |
| 4 | N/A in quantity (completeness, consistency) | Orders 1031 and 1088 | Set to blank | One way of writing missing. Rejected filling with 1 (most common value), which would invent sales. |
| 5 | Unreadable or blank unit_price (completeness, consistency) | Orders 1023 and 1140 have "?"; order 1077 is blank | Set all to blank | True price unknown. Rejected the category mean or median, which would change revenue with made-up numbers. |
| 6 | Blank order_date (completeness) | Orders 1012, 1099, 1150, 1171 (and 1040) | Leave blank | No source for the date. Rejected inferring it from order_id order, which is not proven to follow dates. |
| 7 | City spellings (consistency) | KHI in 16 rows, karachi in 10 | Change to Karachi; flagged | KHI is the usual code for Karachi. Rejected leaving them, which splits city totals. |
| 8 | Repeated column (uniqueness) | customer_ref equals customer_id in all 200 rows | Keep both | The owner may use customer_ref elsewhere. Rejected dropping it before asking. |
| 9 | Constant column (completeness) | status is "completed" in 199 rows, absent in 1040 | Keep; do not fill 1040 | Rejected filling "completed", which assumes the order was not cancelled or returned. |
| 10 | Possible duplicates (uniqueness) | No repeated order_id; no repeated rows even ignoring order_id | Delete nothing | Rejected removing similar-looking orders, since customers can order again. |
| 11 | High unit_price (accuracy) | 14 Electronics orders (7150 to 8850) are outside the 1.5 x IQR range | Keep; set flag_price_outlier | Electronics can cost more than other items. Rejected deleting or capping them, which would reduce real revenue if they are correct. |
