# Olist E-Commerce Delivery Reliability & Customer Experience Analysis

I built this Excel dashboard to understand how orders were delivered across Olist's Brazilian marketplace — where delays were more common, how delivery performance differed across states and product categories, and how delivery outcomes related to customer reviews.

## Dashboard Preview

### 1. Delivery Performance Overview

![Delivery Performance Overview](screenshots/dashboard_01.png)

### 2. Customer Experience

![Customer Experience](screenshots/dashboard_02.png)

### 3. Geographic Analysis

![Geographic Analysis](screenshots/dashboard_03.png)

### 4. Product Analysis

![Product Analysis](screenshots/dashboard_04.png)

## Key Findings

Based on the full analysis period:

- **99,441 orders** were analysed, of which 96,476 had known delivery outcomes.
- **93.23%** of eligible orders were delivered on time, while **6.77%** were late.
- Average delivery time was **12.56 days**.
- Cross-state seller routes had an **8.14%** late delivery rate, compared with **4.56%** for same-state routes.
- Late orders received a lower average review score (**2.27**) than on-time orders (**4.29**).
- Among product categories with more than 100 eligible orders, **20 categories** had late rates above the overall benchmark of 6.77%.
- **Audio** had the highest late delivery rate (11.78%), while **Office Furniture** had the longest average delivery time (20.64 days) among those categories.

The difference between same-state and cross-state delivery rates is an observed pattern in this data, not proof that route type causes delays.

## How I Measured Performance

- **Eligible Orders:** Orders classified as On Time or Late. Unknown outcomes are excluded.
- **Late Delivery Rate:** Late Orders divided by Eligible Orders.
- **Average Delivery Time:** Calculated using valid delivery-duration records.
- **Category Threshold:** More than 100 eligible orders is required for category KPIs and late-rate comparisons. The other volume rankings do not use this threshold.

An order can contain products from multiple categories, so it may appear in more than one category's results.

There are no orders for November 2016. September 2016 has only one eligible order, so its delivery rate should be interpreted cautiously.

## Tools Used

- Microsoft Excel
- Power Query
- PivotTables and Timelines
- Excel formulas and dynamic arrays
- Charts and conditional formatting
- VBA for interactive map selection, highlighting and colour updates

## Using the Workbook

The repository includes a macro-enabled Excel workbook.

1. Download `Olist_Delivery_Performance_Portfolio.xlsm`.
2. Open it using Microsoft Excel Desktop.
3. Enable macros if you trust the workbook and want to use the interactive map.
4. Use the Timelines to explore different months and the navigation controls to switch between dashboards.
5. On the Geographic Analysis page, select a state on the map. Use **All States** to reset the selection.

The workbook is protected to help prevent accidental changes to dashboard elements. The full map interaction requires Excel Desktop because VBA macros do not run in Excel for the web.

The prepared data is included in the workbook. The original CSV files are not included. Refreshing Power Query may require downloading the source files again and updating their file paths.

## Data Source

[**Brazilian E-Commerce Public Dataset by Olist — Kaggle**](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The analysis covers orders from September 2016 to October 2018.
