# Healthcare Claims Analysis in Excel

My first data analysis portfolio project. I took a messy 50,000-row synthetic healthcare claims dataset, cleaned it step by step in Excel, and analysed it to answer basic questions about claim status, claim value and payment speed.

## The dataset
- Source: [sujaynadkarni/data-analyst-datasets](https://github.com/sujaynadkarni/data-analyst-datasets) (`fact_claims.csv`), shared under the MIT License. Credit to the original author.
- Synthetic data, not real patients. The statuses are split almost evenly (about 20% each), which is a sign the data was generated, so the findings are practice results, not real healthcare insight.
- 50,000 rows, 14 columns: order, patient, procedure and location IDs, service and paid dates, quantity, unit price, claim amount, discount, status, region.

## What was wrong with the data
- Exact duplicate rows
- Inconsistent IDs (for example `ORD-0001`, `ORD0002`, `P0557`, `0006`)
- Money stored as text with `$` and commas
- Dates in mixed formats, including mm/dd and dd/mm that Excel silently misread
- Blank and impossible values

## How I cleaned it
1. Imported the CSV with every column as text so Excel could not guess wrongly
2. Removed 589 exact duplicate rows (50,000 to 49,411)
3. Standardised order, patient, procedure and location IDs
4. Converted money columns to real numbers
5. Rebuilt all dates with formulas and checked them against the raw data
6. Created a one-row-per-order table by removing 859 repeated order IDs (48,552 unique orders)
7. Validated counts and totals against the original file
8. Flagged suspicious values instead of deleting them, and documented every rule in the `Cleaning_log` and `Data_checks` sheets

## Findings
| Result | Value |
|---|---|
| Unique orders | 48,552 |
| Denial rate | 19.8% (9,591 orders) |
| Average claim (positive amounts only) | 12,213.60 across 46,722 claims |
| Average days from service to payment | 15.5 days (45,145 orders with valid dates) |
| Orders paid before the service date | 481 (flagged as data errors) |

Claims by status: Paid 9,949, Completed 9,661, Appealed 9,704, Pending 9,647, Denied 9,591.

Average claim by region: Central 12,106.27, Northeast 12,174.67, South 12,508.06, West 12,061.69.

![Orders by claim status](images/status_chart.png)

## Data quality issues I flagged
- Orders paid before the service date
- Orders with missing service or paid dates (left out of the payment-speed average)
- Negative, zero and extremely large claim amounts
- Claim amounts that do not match quantity x price x (1 - discount)
- Locations that appear in more than one region

## Files
- `excel/claims_analysis.xlsx`: raw data, clean data, cleaning log, data checks and analysis sheets
- `images/status_chart.png`: orders by claim status

## Tools and skills
Excel: Text import, Remove Duplicates, Find & Replace, Text to Columns, tables, COUNTIF, COUNTIFS, AVERAGEIF, AVERAGEIFS, text and date functions, charts.

## What I would do next
Add a pivot table and dashboard, repeat the analysis in SQL, and build a Power BI report.

Built as part of the TS Academy data analysis course and the #30DaysOfTech learning challenge.
