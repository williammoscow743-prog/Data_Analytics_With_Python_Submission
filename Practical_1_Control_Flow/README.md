# Bright Coffee Shop - Control Flow Practical

**BrightLearn · Python for Data Analytics**

A hands-on Python practical using real coffee shop sales transaction data to practise core
control flow concepts: `if / elif / else`, `for` loops, `while` loops, and functions.

## Contents

| File | Description |
|---|---|
| `Practical_1_-_control_flow_SOLVED.ipynb` | Completed notebook with working code and real output for every task |
| `Bright_Coffee_Shop_Sales.csv` | Source dataset — 149,116 transactions, Jan–Jun 2023 |

## Tasks covered

| Task | Topic | Scenario |
|---|---|---|
| Setup | Load data | Read the CSV, parse dates/times, derive `hour`, `month`, `revenue` |
| 1 | `if / elif / else` | Flag a single transaction as High / Medium / Low by revenue |
| 2 | `if / elif / else` + DataFrame | Apply the same flag to every transaction via `.apply()` |
| 3 | `for` loop | Print total revenue for each store |
| 4 | `for` + `if` | Find hours of the day with more than 3,000 transactions |
| 5 | `while` loop | Find the month cumulative revenue crosses R150,000 |
| 6 | Functions | Write a reusable `store_report()` function |
| Bonus | Functions | Extend the report with each store's top-selling category |

## Key results (full dataset, Jan–Jun 2023)

- **149,116** transactions across 3 stores: Hell's Kitchen, Astoria, Lower Manhattan
- Revenue split: **93,463 Low** · **52,182 Medium** · **3,471 High** transactions
- Store totals: Hell's Kitchen R236,511 · Astoria R232,244 · Lower Manhattan R230,057
- **14 peak hours** (06:00–19:00) exceed 3,000 transactions; busiest is 10:00 with 18,545
- Cumulative revenue crosses the **R150,000 target at month 2** (R157,823 total)
- **Coffee** is the top-selling category at every store

## Data notes

- CSV uses `;` as the field separator and `,` as the decimal separator (`sep=';', decimal=','` in `pd.read_csv`)
- Store name is `Hell's Kitchen` (with apostrophe) — matters for exact-match filtering
- All dates/times are as provided in the source file; no timezone conversion applied
