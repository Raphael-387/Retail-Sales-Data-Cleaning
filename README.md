# Retail-Sales-Data-Cleaning

Cleaning a retail sales dataset with **Microsoft Excel** and **Power Query**, with a focus on duplicate order IDs, invalid dates and missing prices.

## Results

| Measure | Raw | Cleaned |
|---|---|---|
| Rows | 525 | 500 |
| Exact duplicate rows (extra copies) | 25 | 0 |
| Rows with `invalid-date` | 12 | 0 (10 blank and flagged) |
| Rows with missing unit price | 10 | 8 (flagged) |

Total revenue after cleaning: **774,330** (priced orders, including returns).

## Files

| File | Description |
|---|---|
| [retail-sales-raw.csv](retail-sales-raw.csv) | Input data, unchanged |
| [retail-sales-clean.csv](retail-sales-clean.csv) | Cleaned output |
| [quality_log.csv](quality_log.csv) | Issues, actions and affected order IDs |
| [retail-sales-cleaning.xlsx](retail-sales-cleaning.xlsx) | Excel workbook with the Power Query steps |
| [screenshots/](screenshots) | Validation evidence |

## Cleaning Process

1. Imported the raw CSV into Power Query (**Data > From Text/CSV**).
2. Trimmed spaces and capitalized the `category` values.
3. Set data types for dates and numbers.
4. Replaced invalid dates with null.
5. Added `date_issue` and `unit_price_issue` flags.
6. Calculated `total_revenue` as `quantity × unit_price`.
7. Removed exact duplicate rows.
8. Loaded the result to Excel and exported it as CSV.

## Validation

| Case | Expected | Observed | Result | Evidence |
|---|---|---|---|---|
| Duplicate order IDs | 0 | 0 | PASS | [screenshot](screenshots/duplicates.png) |
| Invalid dates flagged | 10 | 10 | PASS | [screenshot](screenshots/dates.png) |
| Missing prices flagged | 8 | 8 | PASS | [screenshot](screenshots/prices.png) |

## How to Reproduce

1. Download `retail-sales-raw.csv`.
2. In Excel, load it with **Data > From Text/CSV > Transform Data**.
3. Remove the automatic `Changed Type` step, then follow the cleaning process above (use English (United States) locale for dates and decimals).
4. Select **Close & Load** and run the validation checks.

## Assumptions

- Rows identical after category cleaning are the same order.
- Dates use the `YYYY-MM-DD` format.
- `returned = 1` means the order was returned.

## Limitations

- The true values of the 10 missing dates and 8 missing prices are unknown and were not estimated.
- Orders without a price are excluded from total revenue.
- Orders without a date should be left out of time-based analysis.
- The data does not state a currency.

## Author

**Raphael Miracle Utibe**, entry-level data analyst
[Portfolio](https://miracle-utibe.lovable.app) · [GitHub](https://github.com/Raphael-387)
