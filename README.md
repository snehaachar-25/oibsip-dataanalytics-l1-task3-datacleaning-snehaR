# oibsip-dataanalytics-l1-task3-datacleaning-snehaR
Cleaning a deliberately messy cafe sales dataset with pandas: missing values, duplicates, standardisation, outliers and data type fixes, with a before/after summary. Oasis Infobyte Data Analytics Internship, Level 1 Task 3.
# Data Cleaning: Cafe Sales (Dirty Data)

**Internship:** Oasis Infobyte (OIBSIP) | **Track:** Data Analytics | **Level 1, Task 3**
**Author:** Sneha R

## Objective
Take a deliberately messy dataset and turn it into a clean, analysis-ready one,
documenting every cleaning decision.

## Dataset
- **Name:** Cafe Sales: Dirty Data for Cleaning Training (Kaggle)
- **Link:** https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training
- **Content:** 10,000 cafe transactions with 8 columns: Transaction ID, Item,
  Quantity, Price Per Unit, Total Spent, Payment Method, Location, Transaction Date
- **License:** [check the license shown on the Kaggle page]
- **Problems found:** missing values stored as both blanks and the text
  "ERROR" / "UNKNOWN", numeric columns stored as text, and dates stored as text

## Tech Stack
Python, pandas, numpy, matplotlib, seaborn, Jupyter Notebook (Google Colab)

## Data Quality Report (raw data)

| Column | Missing (NaN) | ERROR/UNKNOWN | Total missing-like | % |
|---|---|---|---|---|
| Transaction ID | 0 | 0 | 0 | 0.0% |
| Item | 333 | 636 | 969 | 9.7% |
| Quantity | 138 | 341 | 479 | 4.8% |
| Price Per Unit | 179 | 354 | 533 | 5.3% |
| Total Spent | 173 | 329 | 502 | 5.0% |
| Payment Method | 2,579 | 599 | 3,178 | 31.8% |
| Location | 3,265 | 696 | 3,961 | 39.6% |
| Transaction Date | 159 | 301 | 460 | 4.6% |

Other findings: 0 duplicate rows, 0 duplicate Transaction IDs, no negative
values, and Quantity, Price Per Unit, Total Spent and Transaction Date were all
stored as text because of the ERROR/UNKNOWN strings.

## Cleaning Steps
1. **Standardisation:** trimmed whitespace, fixed casing, converted
   ERROR/UNKNOWN/blank to real missing values, converted numbers with
   `to_numeric` and dates with `to_datetime`.
2. **Duplicates:** checked full rows and Transaction IDs. 0 duplicates were
   found, so none were removed.
3. **Missing data**, with a different strategy per column:

| Column | Strategy | Reason |
|---|---|---|
| Price Per Unit | Filled from the item's most common price | Each menu item has a fixed price |
| Quantity | Total Spent / Price Per Unit | The three numbers are linked, so the value is recalculated, not guessed |
| Total Spent | Quantity x Price Per Unit | Same reason |
| Item | Inferred from price only if the price matches exactly one item, else "Unknown" | Some prices are shared by two items |
| Payment Method, Location | Labelled "Unknown" | Cannot be derived from other columns, and filling with the most common value would invent data |
| Transaction Date | Kept as missing (460 rows) | Inventing dates would distort time trends |
| Rows with 2+ missing numbers | Deleted (26 rows) | Cannot be rebuilt reliably |

4. **Consistency check:** 0 rows where Total Spent differed from Quantity x Price.
5. **Outliers (IQR method):**
   - Quantity and Price Per Unit: 0 outliers.
   - Total Spent: 268 outliers (2.69%, above the upper bound of 24). These are
     valid high-value orders (a large quantity of a high-priced item, up to a
     maximum of 25), not errors, so they were **retained**.
6. **Data types corrected:** Transaction ID as string, Item / Payment Method /
   Location as category, Quantity as int, prices as float, Transaction Date as
   datetime.

## Before vs After

| Metric | Before | After |
|---|---|---|
| Row count | 10,000 | 9,974 |
| Duplicate rows | 0 | 0 |
| Null values (NaN) | 6,826 | 460 |
| ERROR/UNKNOWN/blank values | 3,256 | 0 |
| Columns with correct dtype (of 8) | 4 | 8 |

The 460 remaining nulls are missing transaction dates, kept on purpose.

## Files
- `DataAnalytics_L1_Task3_DataCleaning.ipynb`: full cleaning notebook
- `dirty_cafe_sales.csv`: original dataset
- `cleaned_cafe_sales.csv`: cleaned output (9,974 rows)

## How to Run
1. Open the notebook in Google Colab or Jupyter
2. Upload `dirty_cafe_sales.csv` next to it
3. Run all cells in order
