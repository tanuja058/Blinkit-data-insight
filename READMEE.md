# Blinkit Grocery Sales Analysis

## Project Overview

This project analyzes Blinkit grocery sales data using **Microsoft SQL
Server**. The goal is to understand sales performance across product
categories, fat-content groups, outlet sizes, outlet locations, outlet
types, and establishment years.

The SQL analysis includes data inspection, data standardization, KPI
calculations, grouped sales analysis, and a `PIVOT` query for comparing
fat-content sales across outlet location tiers.

## Dataset

-   **Dataset:** BlinkIT Grocery Data
-   **Records:** 8,523
-   **Columns:** 12
-   **Data grain:** Individual item/outlet records
-   **Main measures:** `Total Sales`, `Item Visibility`, `Item Weight`,
    and `Rating`

### Key fields

  Field                         Description
  ----------------------------- ---------------------------------
  `Item Identifier`             Unique product/item code
  `Item Fat Content`            Fat-content category
  `Item Type`                   Grocery product category
  `Outlet Identifier`           Outlet code
  `Outlet Establishment Year`   Year the outlet was established
  `Outlet Location Type`        Outlet location tier
  `Outlet Size`                 Outlet size classification
  `Outlet Type`                 Outlet format
  `Total Sales`                 Sales value for the record
  `Rating`                      Customer rating

## Tools and Technologies

-   **Microsoft SQL Server** -- querying and analysis
-   **SQL** -- data cleaning, aggregation, grouping, window functions,
    and pivoting
-   **CSV** -- source dataset

## Data Preparation

The SQL script standardizes inconsistent values in `Item_Fat_Content`:

-   `LF` and `low fat` are converted to `Low Fat`
-   `reg` is converted to `Regular`
-   `DISTINCT` is used to verify the resulting category values

The supplied SQL script performs this standardization directly on the
`blinkit_data` table using an `UPDATE` statement.

## Business Questions and SQL Analysis

### 1. KPI Analysis

The project calculates:

-   Total sales
-   Average sales
-   Number of item records
-   Average customer rating

It also includes a separate KPI check for outlets established in 2022.

### 2. Sales by Fat Content

Compares total sales, average sales, item count, and average rating for
each fat-content group.

### 3. Sales by Item Type

Ranks product categories by total sales and compares average sales, item
count, and average rating.

### 4. Fat Content by Outlet Location

Compares Low Fat and Regular sales across Tier 1, Tier 2, and Tier 3
outlet locations. The script includes both a grouped result and a SQL
`PIVOT` version.

### 5. Sales by Outlet Establishment Year

Evaluates total sales, average sales, item count, and average rating by
outlet establishment year.

### 6. Sales Percentage by Outlet Size

Calculates each outlet-size segment's share of overall sales using a
window function.

### 7. Sales by Outlet Location

Compares total sales, percentage contribution, average sales, item
count, and average rating across outlet location tiers.

### 8. Outlet-Type Performance

Compares total sales, average sales, item count, average rating, and
average item visibility across outlet types.

## Key Dataset Highlights

The following figures are calculated from the supplied CSV:

  Metric                             Result
  -------------------------- --------------
  Total sales                  1,201,681.48
  Average sales per record           140.99
  Item records                        8,523
  Average customer rating          3.97 / 5

### Selected findings

-   **Fruits and Vegetables** is the highest-sales item type in the
    supplied data, with sales of approximately **178,124.08**.
-   **Supermarket Type1** contributes the highest sales among outlet
    types, at approximately **787,549.89**.
-   **Tier 3** has the highest total sales by outlet location, at
    approximately **472,133.03**.
-   **Medium-sized outlets** record the highest sales by outlet size, at
    approximately **507,895.73**.

*These are descriptive results from the provided CSV, not causal
conclusions.*

## Repository Structure

``` text
Blinkit-Grocery-Sales-Analysis/
│
├── BlinkIT Grocery Data.csv
├── Blinkit_Data Query.sql
└── README.md
```

## How to Run the SQL Analysis

1.  Open Microsoft SQL Server Management Studio (SSMS).
2.  Import `BlinkIT Grocery Data.csv` into a database table named
    `blinkit_data`.
3.  Ensure the imported column names match the names referenced in the
    SQL script (for example, `Item_Fat_Content` and `Total_Sales`). If
    your import retains spaces in column names, rename the columns or
    update the SQL references.
4.  Open `Blinkit_Data Query.sql` in SSMS.
5.  Execute the script in sections, starting with the data inspection
    and cleaning statements.
6.  Review the KPI and grouped-analysis result sets.

## Skills Demonstrated

-   SQL data cleaning and standardization
-   Exploratory data analysis
-   Aggregate functions (`SUM`, `AVG`, `COUNT`)
-   `GROUP BY` and `ORDER BY`
-   `CASE` expressions
-   Window functions
-   SQL `PIVOT`
-   KPI calculation and business-oriented analysis

## Project Objective

To use SQL to examine grocery sales performance and compare product and
outlet segments, producing clear summaries that can support business
reporting and further dashboard development.
