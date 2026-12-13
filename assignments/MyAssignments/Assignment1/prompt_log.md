# Prompt log

Tools: Gemini in Colab (first draft), Claude (review and rewrite of the code, tests and documents).

## Colab prompt

```text
You are helping me with a data cleaning assignment (Introduction to Data Science).
I uploaded orders.csv. The owner of a small online shop asks: "Can I trust this
file for next month's report?" Work step by step in this notebook, explain each
step in simple English, and show the output so I can check it.

SETUP
- Create data/raw/ and data/processed/. Copy orders.csv to data/raw/orders.csv.
  Never modify it. Save a SHA-256 hash at the start and assert at the end that
  it has not changed.
- Read it with Python's csv module as text first, because some rows have the
  wrong number of fields. Do not let pandas silently skip or pad them.

RULES
- Never guess or impute a value. If the true value cannot be known, set it to
  missing and record that in the log.
- Do not delete any row without a recorded reason.
- Flag unusual values instead of deleting them, unless they are impossible.
- All changes must be made in code. The notebook must run from top to bottom
  after a restart.

PART 1: PROFILE (before any cleaning)
Show shape, field count per row, missing values per column, distinct values,
odd values and formats. Name each problem using the six quality dimensions:
completeness, validity, consistency, uniqueness, accuracy, timeliness. Say what
you checked for any dimension where you found no problem.
I expect these, but verify them and look for more:
- order 1040 has too few fields; order 1121 has an extra field
- quantity contains "N/A" and "2o"
- unit_price contains "?"
- order_date has blank values
- city is written as Karachi, karachi and KHI
- status appears to have only one value
- customer_ref appears to duplicate customer_id
- check duplicate order_id, duplicate rows (with and without order_id), price
  and quantity outliers, and the date range

PART 2: CLEANING
Write clean.py that reads data/raw/orders.csv and writes
data/processed/orders_clean.csv, and run it from the notebook.
- Add flag columns for every row you changed or find suspicious.
- Do not turn "2o" into 20 or 2. Set it to missing.
- Keep quantity as a nullable integer.
- For any column you drop or keep, record why.

PART 3: decision_log.md
A table with at least 8 rows: Problem | Evidence (order_id and counts) |
Decision | Reason. Each reason must name the alternative that was rejected and
say why. "Because it was wrong" is not acceptable.

PART 4: TESTS
At least 6 meaningful assert statements run on the cleaned file, all passing.
Include a range check (quantity and price), a category check, a city check,
unique order_id, row count, date format and range, and raw file unchanged.
Missing values are allowed where the log says so.

PART 5: SUMMARY
Before and after: row count, missing values per column, and flag columns added.
Calculate these from the data. Count blanks, "N/A" and "?" consistently, and
explain if missing values went up after cleaning.

PART 6: questions.md
About half a page of specific questions for the shop owner about things the
file cannot answer. Mention order_id numbers. Include timeliness (is this data
recent enough for next month's report?). End with a short, honest answer to
"Can I trust it?"

ALSO
- Add a README.md explaining how to run everything.
- Zip the script, notebook, raw and processed data, decision_log.md,
  questions.md and README.md, keeping the folder structure.
```
