# Day 3 – Data Cleaning and Preprocessing Report

## 1. Project Information
**Project:** End-to-End Business Intelligence & Sales Forecasting System  
**Day:** 3  
**Dataset:** UCI Online Retail II  
**Notebook:** `02_data_cleaning.ipynb`

## 2. Dataset Overview

- Original records: 1,067,371
- Original columns: 8
- Records after duplicate removal: 1,033,036
- Duplicates removed: 34,335

## 3. Data Cleaning Operations

The following operations were performed:

1. Loaded and combined Excel sheets.
2. Standardized column names.
3. Analysed missing values.
4. Identified and removed exact duplicate records.
5. Converted columns to appropriate data types.
6. Identified cancellation invoices.
7. Classified negative-quantity transactions.
8. Validated numerical values.
9. Created a revenue column.

## 4. Missing Value Analysis

| Column | Missing Records |
|---|---:|
| Customer ID | 235,151 |
| Description | 4,275 |

Missing values were retained for further analysis rather than blindly deleting potentially useful transactions.

## 5. Transaction Classification

| Transaction Type | Records |
|---|---:|
| Sale | 1,010,539 |
| Cancellation | 19,104 |
| Return/Adjustment | 3,393 |

Cancellation invoices were identified using the invoice prefix `C`.

## 6. Numerical Validation

- Negative quantity records were investigated.
- Negative unit prices were identified.
- Zero-price transactions were identified.
- Revenue was calculated using:

Revenue = Quantity × Unit Price

## 7. Revenue Validation

- Minimum revenue: -168,469.60
- Maximum revenue: 168,469.60
- Median revenue: 9.92

Extreme values were retained for further investigation during EDA.

## 8. Output

Cleaned dataset:

`data/processed/online_retail_cleaned.csv.gz`

Format: Compressed CSV (gzip)

## 9. Conclusion

The Day 3 data cleaning and preprocessing stage established a structured dataset for subsequent exploratory data analysis, business KPI development and sales forecasting.

Original raw data was preserved separately from processed data.

