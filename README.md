# Inventory Analytics Dashboard

An Excel-based inventory analytics dashboard built to monitor stock
levels, inventory valuation, purchasing, sales performance, and
warehouse/supplier activity. The workbook combines a structured
inventory dataset, pivot-table summaries, and an interactive dashboard
with charts.

## Project Overview

This project analyzes **500 inventory records** covering **January 1,
2025 to May 15, 2026**. It includes product, category, warehouse,
supplier, stock-status, purchase, sales, and inventory-value
information.

The dashboard is designed to help answer questions such as:

-   How much inventory value is currently represented in the dataset?
-   How do sales value and purchase value compare?
-   Which product categories contribute the most inventory value?
-   Which products have the highest value above their reorder levels?
-   How is stock distributed across stock statuses and warehouses?
-   How much purchase value is associated with each supplier?

## Dashboard Preview

> Add a screenshot of the **Dashboard** worksheet here after uploading
> it to your repository. For example:
>
> `![Inventory Analytics Dashboard](images/dashboard.png)`

## Key Metrics

The following figures are calculated from the workbook's **Inventory
Data** table:

  Metric                               Value
  ------------------------ -----------------
  Inventory records                      500
  Total quantity on hand              63,128
  Total inventory value      ₹128,081,210.00
  Total sales value           ₹15,956,040.82
  Total purchase value        ₹17,883,586.51
  Total sales quantity                 7,991
  Products represented                    20
  Product categories                       5
  Warehouses                               6
  Suppliers                                7

### Stock Status

  Stock status     Records   Share
  -------------- --------- -------
  In Stock             343   68.6%
  Out of Stock         114   22.8%
  Low Stock             43    8.6%

### Inventory Value by Category

  Category            Inventory value
  ----------------- -----------------
  Electronics             ₹65,867,500
  Home Appliances         ₹27,027,800
  Office Supplies         ₹14,734,410
  Others                  ₹10,790,500
  Furniture                ₹9,661,000

Electronics is the largest category by inventory value in this dataset.

## Workbook Structure

The Excel workbook contains four worksheets:

### 1. `Dashboard`

The main visualization page. It contains seven charts:

-   Monthly Sales Vs Purchase
-   Inventory Value by Category
-   Top 10 Products Above Reorder Level
-   Inventory Turnover by Category
-   Stock Status Breakdown
-   Purchase Value by Supplier
-   Stock Quantity by Warehouse

Use this sheet for a visual overview of inventory and operational
performance.

### 2. `Inventory Data`

The main source dataset, stored as an Excel table named `Table1`
(`A3:Q503`). It contains 500 records and 17 columns:

  -----------------------------------------------------------------------
  Column                              Description
  ----------------------------------- -----------------------------------
  Date                                Inventory record date

  Product                             Product name

  Category                            Product category

  Warehouse                           Warehouse or hub

  Supplier                            Supplier name

  Quantity                            Quantity on hand

  Reorder Level                       Reorder threshold

  Stock Status                        In Stock, Low Stock, or Out of
                                      Stock

  Unit Price (₹)                      Unit price in rupees

  Purchase Value (₹)                  Recorded purchase value

  Sales Qty                           Quantity sold

  Sales Value (₹)                     Recorded sales value

  Month                               Month abbreviation derived for
                                      reporting

  Inventory Value                     Quantity multiplied by unit price

  Reorder QTY                         Positive quantity shortfall against
                                      reorder level

  Above Reorder QTY                   Positive quantity exceeding reorder
                                      level

  Above Reorder Inventory Value       Above-reorder quantity multiplied
                                      by unit price
  -----------------------------------------------------------------------

The workbook uses table formulas for the calculated fields:

-   **Inventory Value** = `Quantity × Unit Price`
-   **Reorder QTY** = `MAX(0, Reorder Level − Quantity)`
-   **Above Reorder QTY** = `MAX(0, Quantity − Reorder Level)`
-   **Above Reorder Inventory Value** = `Above Reorder QTY × Unit Price`

### 3. `Pivot`

Contains pivot-style summary tables used to support the dashboard,
including:

-   Stock-status summaries and KPI values
-   Monthly sales and purchase totals
-   Inventory value by category
-   Top 10 products by above-reorder inventory value
-   Additional category summary data

### 4. `Detail1`

Contains a detail extract for **Electronics** (125 records), titled
"Details for Sum of Sales Qty - Category: Electronics". It provides
record-level detail for that category.

## Insights from the Dataset

-   **Electronics** accounts for the highest inventory value:
    ₹65,867,500.
-   The dataset contains 114 records marked **Out of Stock** and 43
    marked **Low Stock**. These records may warrant review as part of
    replenishment planning.
-   The total recorded purchase value (₹17,883,586.51) is higher than
    the total recorded sales value (₹15,956,040.82) over the dataset.
-   The top-10 product summary in the Pivot worksheet ranks products by
    **Above Reorder Inventory Value**, rather than by sales.
-   The records cover parts of 2025 and 2026. The monthly sales/purchase
    summary uses month abbreviations (Jan--Dec); it groups by month
    name, so the same month across different years is combined rather
    than shown as a separate year-month trend.

## Tools and Excel Features

This is an Excel workbook project. The file uses:

-   Excel Tables for the source data
-   Structured-reference formulas for calculated inventory fields
-   Pivot-style summaries for aggregation
-   Excel charts for dashboard visualizations

No external programming language, database, or BI platform is required
to open the workbook.

## How to Use

1.  Download or clone this repository.
2.  Open `Inventory Analytics Dashboard(1).xlsx` in Microsoft Excel.
3.  Select the **Dashboard** worksheet to view the charts.
4.  Use **Inventory Data** to inspect the underlying records and
    calculated fields.
5.  Review **Pivot** for the supporting summaries and **Detail1** for
    the Electronics extract.

### Updating the Workbook

If you add or change inventory records:

1.  Add the records to the `Inventory Data` Excel table.
2.  Check that calculated columns and formulas extend to the new rows.
3.  Refresh the relevant pivot tables and charts in Excel.
4.  Verify the dashboard figures after refreshing.

The workbook is built with Excel features; compatibility and refresh
behavior may vary in other spreadsheet applications.

## Repository Contents

Suggested repository layout:

``` text
inventory-analytics-dashboard/
├── Inventory Analytics Dashboard(1).xlsx
├── README.md
└── images/
    └── dashboard.png
```

The `images/dashboard.png` file is an optional screenshot that you can
add to make the GitHub project page more visual.

## Notes and Data Scope

-   Currency values are expressed in **Indian Rupees (₹)**.
-   The source data contains 500 records dated from **2025-01-01 through
    2026-05-15**.
-   Summary values in this README are based on the workbook's
    `Inventory Data` records.
-   The workbook's dashboard and pivot summaries are Excel artifacts;
    refresh them in Excel after changing the source data.
-   This is a descriptive analytics workbook. The figures describe the
    supplied dataset and should not be interpreted as live
    inventory-system data.

## Author

**Your Name**

Add your name, LinkedIn profile, or portfolio link here.
