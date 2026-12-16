# Retail-Sales-Data-Cleaning# Retail Sales Data Cleaning Project

## Overview
I cleaned a retail sales dataset using **Excel** and **Power Query**, checking for duplicate orders, invalid dates and missing prices.

## Tools
- Microsoft Excel
- Power Query

## What I Did
- Trimmed and capitalized category names
- Set correct data types
- Removed duplicate rows
- Replaced invalid dates with blanks and flagged them
- Flagged missing unit prices without guessing values
- Calculated total revenue (quantity × unit price)

## Results
- Rows: **525 → 500**
- Invalid dates flagged: **10**
- Missing prices flagged: **8**
- Total revenue: **774,330** (priced orders, including returns)

## Validation

| Check | Expected | Observed | Result | Evidence |
|---|---|---|---|---|
| Duplicate order IDs | 0 | 0 | PASS | screenshots/duplicates.png |
| Invalid dates flagged | 10 | 10 | PASS | screenshots/dates.png |
| Missing prices flagged | 8 | 8 | PASS | screenshots/prices.png |

## Project Files
- `retail-sales-raw.csv`: original data
- `retail-sales-clean.csv`: cleaned data
- `retail-sales-cleaning.xlsx`: Power Query workbook
- `quality_log.csv`: record of data issues
- `screenshots/`: validation evidence

## How to Reproduce
Load the raw CSV into Power Query, apply the steps under "What I Did", then select **Close & Load**.

## Assumptions and Limitations
- Identical rows are treated as the same order.
- `returned = 1` means the order was returned.
- Missing dates and prices are unknown and were not estimated.
- Orders without a price are excluded from total revenue.

## Author
**Raphael Miracle Utibe**, Data Analyst
[Portfolio](https://miracle-utibe.lovable.app) | [GitHub](https://github.com/Raphael-387)
