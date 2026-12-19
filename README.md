# Olist E-Commerce Delivery Reliability & Customer Experience Analysis

An interactive Excel dashboard project exploring delivery reliability and customer experience using the Brazilian E-Commerce Public Dataset by Olist.

The analysis focuses on where delivery delays occur, how delivery performance differs across customer states and product categories, and how delivery outcomes relate to customer reviews.

## Dashboard Preview

### 1. Delivery Performance Overview
![Delivery Performance Overview](screenshots/dashboard-overview.png)

### 2. Customer Experience
![Customer Experience](screenshots/customer-experience.png)

### 3. Geographic Analysis
![Geographic Analysis](screenshots/geographic-analysis.png)

### 4. Product Analysis
![Product Analysis](screenshots/product-analysis.png)

## Project Highlights

- **99,441** orders analysed
- **93.23%** on-time delivery rate
- **6.77%** late delivery rate
- **12.56 days** average delivery time
- **96,476** eligible delivery outcomes used for on-time / late rate calculations

These are full-period results. Timeline selections can change the displayed metrics.

## Dashboard Pages

| Page | Focus | What it explores |
|---|---|---|
| Delivery Performance Overview | Overall delivery performance | Order volume, monthly late delivery rate, average delivery time, and delivery-stage durations |
| Customer Experience | Customer reviews | Review score trends, rating distribution, and review scores by delivery status |
| Geographic Analysis | Delivery geography | State-level delivery performance, same-state vs cross-state seller routes, and state order volume vs late rate |
| Product Analysis | Product categories | Categories with the most late orders, highest late delivery rates, and highest eligible order volumes |

## Key Findings

- Overall, **6.77%** of eligible orders were delivered late.
- Cross-state seller routes had an **8.14%** late delivery rate, compared with **4.56%** for same-state routes (about **1.79x** higher in this dataset). This is an observed association, not evidence that route type alone causes delays.
- In the product analysis, **20 categories** with more than 100 eligible orders were above the overall late delivery benchmark of 6.77%.
- **Audio** had the highest late delivery rate among categories meeting the minimum-volume rule (**11.78%**).
- **Office Furniture** had the longest average delivery time (**20.64 days**) among categories meeting that rule.

## Methodology & Definitions

- **Eligible delivery outcomes:** Orders classified as *On Time* or *Late*. Unknown delivery outcomes are excluded from on-time and late-rate denominators.
- **Late delivery rate:** Late Orders ÷ Eligible Orders.
- **Average delivery time:** Calculated from valid delivery-duration records. Stage averages can use different valid record counts.
- **Product-category threshold:** Category KPIs and late-rate rankings use categories with **more than 100 eligible orders** in the selected period. The eligible-order volume table does not use this threshold.
- **Category-level counts:** An order containing items from multiple categories can be represented in more than one category. Category totals therefore should not be added together to reproduce the overall order count.
- **Data coverage:** The source data has no orders for November 2016. That Timeline selection represents a period with no records, not a 0% delivery rate. September 2016 contains very few orders, so its percentages should be interpreted cautiously.

## Tools & Techniques

- Microsoft Excel
- Power Query for data preparation and transformation
- PivotTables, PivotTable Calculated Fields, and Timelines
- Excel formulas and dynamic-array formulas
- Charts, conditional formatting, and dashboard layout design
- VBA for interactive state selection, map highlighting, and map colour updates

## Files in This Repository

- `Olist_Delivery_Performance_Portfolio.xlsm` — protected, macro-enabled interactive Excel workbook.
- `screenshots/` — static previews of the four dashboard pages.

The raw CSV files are not uploaded separately. The workbook contains the prepared/loaded data needed by its existing dashboards and PivotTables. Refreshing Power Query may require downloading the original dataset and updating the source-file paths on the computer opening the workbook.

## How to Use the Workbook

1. Download `Olist_Delivery_Performance_Portfolio.xlsm` from this repository.
2. Open it using the **Microsoft Excel desktop application** for the full experience.
3. Enable macros only if you trust the workbook and want to use the interactive geographic map features.
4. Use the month Timelines to filter the dashboards. Use the navigation controls to move between the four pages. On the Geographic Analysis page, select a state on the map and use **All States** to reset the selection.

The workbook is protected to reduce accidental changes to dashboard objects and supporting worksheet structure. The protection is intended to prevent accidental edits; it is not a security mechanism for confidential data. VBA macros do not run in Excel for the web, so the full map interaction requires desktop Excel.

## Dataset Source & Attribution

Olist & Sionek, A. (2018). *Brazilian E-Commerce Public Dataset by Olist* [Data set]. Kaggle.

Source: <https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce>

The Kaggle dataset page identifies the dataset licence as **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)**. Please consult the original dataset page for the licence terms before reusing or redistributing the dataset or derivatives.

---

Created as a data analytics portfolio project using the Olist public e-commerce dataset.
