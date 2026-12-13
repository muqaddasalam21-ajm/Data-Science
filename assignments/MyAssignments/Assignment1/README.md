# Assignment 1: Data Detective

Checks whether the shop's `orders.csv` can be trusted for next month's report, and cleans what can be cleaned without guessing.

## How to run

1. Open `Assignment1.ipynb` in Google Colab or Jupyter.
2. Choose **Run all**.
3. In Colab, upload `orders.csv` if it asks for it.

## Files

| File | What it contains |
|---|---|
| `Assignment1.ipynb` | Profile, cleaning, tests and results |
| `data/raw/orders.csv` | Original file, never changed |
| `data/processed/orders_clean.csv` | Cleaned file with flag columns |
| `profile.md` | Problems by quality dimension |
| `decision_log.md` | Problem, evidence, decision and reason |
| `summary.md` | Before and after numbers |
| `questions_for_owner.md` | What the file cannot answer |
| `prompt_log.md` | AI use |

## Tests (all run on the cleaned file)

- 200 rows, the same order_id values as the raw file, and no repeated order_id
- quantity is missing or from 1 to 10
- unit_price is missing or from 1 to 10000
- category is one of the four known categories
- city is Karachi, Lahore or Islamabad
- order_date is missing or between 2026-03-01 and 2026-06-29
- status is completed or missing
- unreadable values stayed missing
- the raw file is unchanged

## Known limits

- Accuracy of prices and quantities cannot be checked from the file alone.
- Some quantities, prices and dates are missing and were not filled in.
- The orders end on 29 June 2026, so they may be too old for next month's report.
