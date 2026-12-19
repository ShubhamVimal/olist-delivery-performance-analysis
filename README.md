# Olist E-Commerce Delivery Reliability & Customer Experience Analysis

I built this Excel project to understand how reliably orders were delivered across Olist's Brazilian e-commerce marketplace, where delays were more common, and how delivery outcomes related to customer reviews.

The analysis uses the **Brazilian E-Commerce Public Dataset by Olist** and covers the period from **September 2016 to October 2018**.

## Dashboard Preview

### 1. Delivery Performance Overview

![Delivery Performance Overview](screenshots/dashboard-overview.png)

### 2. Customer Experience

![Customer Experience](screenshots/customer-experience.png)

### 3. Geographic Analysis

![Geographic Analysis](screenshots/geographic-analysis.png)

### 4. Product Analysis

![Product Analysis](screenshots/product-analysis.png)

## What I looked at

- **Overall delivery:** order volume, on-time and late delivery rates, and delivery time.
- **Customer experience:** review trends, rating distribution, and review scores by delivery status.
- **Geography:** delivery performance by customer state and comparison of same-state and cross-state seller routes.
- **Product categories:** categories with the most late orders, the highest late delivery rates, and the most eligible orders.

## A few findings

These figures use the full dataset unless noted otherwise.

- **99,441 orders** are included in the analysis.
- **93.23%** of eligible orders were delivered on time; **6.77%** were late.
- Average delivery time was **12.56 days**.
- Cross-state seller routes had an **8.14%** late delivery rate, compared with **4.56%** for same-state routes. This is an observed difference in the data, not proof that route type causes delays.
- Among product categories with more than 100 eligible orders, **20** had a late delivery rate above the overall 6.77% benchmark. **Audio** had the highest rate at **11.78%**.
- **Office Furniture** had the longest average delivery time among categories meeting that order threshold: **20.64 days**.
- Orders delivered late had a lower average review score (**2.27**) than orders delivered on time (**4.29**).

## How the measures are defined

| Measure | Definition |
|---|---|
| Eligible orders | Orders classified as **On Time** or **Late**. Unknown outcomes are excluded. |
| Late delivery rate | Late orders divided by eligible orders. |
| Average delivery time | Average of valid delivery-duration records. Different delivery stages can have different numbers of valid records. |
| Product-category threshold | Category KPIs and late-rate ranking use categories with **more than 100 eligible orders** in the selected period. The eligible-order table does not use this threshold. |

An order can contain products from more than one category, so it may appear in more than one category's results. Category counts should not be added together to reproduce the overall order count.

The source data has **no orders for November 2016**. September 2016 has very few orders, so percentages for that month should be read with caution.

## Built with

- **Microsoft Excel** — dashboards, charts, KPIs and formatting
- **Power Query** — data preparation and transformation
- **PivotTables and Timelines** — summaries and month-based filtering
- **Excel formulas** — calculations and dynamic dashboard outputs
- **VBA** — state selection, map highlighting and map colour updates

## Using the workbook

The repository includes `Olist_Delivery_Performance_Portfolio.xlsm`.

1. Download the workbook and open it in **Microsoft Excel desktop**.
2. Enable macros to use the interactive state selection and map highlighting. Only enable macros for a workbook you trust.
3. Use the Timelines to filter by month and the dashboard navigation to move between pages.
4. On the Geographic Analysis page, select a state on the map. Use **All States** to clear the selection.

The workbook is protected to help prevent accidental changes to dashboard objects and workbook structure. This is protection against accidental edits, not a security feature. Excel for the web does not run the VBA map features, so use desktop Excel for the full experience.

The prepared data is included in the workbook. The original CSV files are not included in this repository. Refreshing the Power Query steps may require downloading the Olist dataset and updating the source-file paths.

## Repository contents

- `Olist_Delivery_Performance_Portfolio.xlsm` — the macro-enabled Excel workbook
- `screenshots/` — images of the four dashboard pages
- `README.md` — project overview, findings and usage notes

## Dataset

**Brazilian E-Commerce Public Dataset by Olist** — available on [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).

Please refer to the original dataset page for its licence and reuse terms.
