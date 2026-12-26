
# Data Quality Assessment Report

## Project
End-to-End Business Intelligence & Sales Forecasting System

## Dataset
UCI Online Retail II

## 1. Dataset Overview

- Total records: 1,067,371
- Original columns: 8
- Unique customers: 5,942
- Dataset period: December 2009 – December 2011
- Source: UCI Machine Learning Repository

## 2. Missing Value Analysis

| Column | Missing Records | Percentage |
|---|---:|---:|
| Description | 4,382 | 0.4105% |
| Customer ID | 243,007 | 22.7669% |

All other original columns have zero missing values.

## 3. Duplicate Analysis

- Duplicate records detected: 34,335
- Duplicate percentage: approximately 3.22%

Duplicates will be investigated before removal.

## 4. Transaction Anomaly Analysis

- Negative quantity records: 22,950
- Cancellation-prefixed records: 19,494
- Negative quantity with C prefix: 19,493
- Negative quantity without C prefix: 3,457
- Negative price records: 5

## 5. Important Observations

- Customer IDs have significant missing values.
- Some product descriptions are missing.
- Negative quantities occur in cancellation and non-cancellation records.
- Negative prices are associated with "Adjust bad debt".
- Non-cancellation negative quantity records have zero prices.
- Some transaction descriptions indicate damaged or lost inventory.

## 6. Initial Data Quality Decisions

- Preserve the original raw dataset.
- Do not automatically delete duplicate records.
- Investigate missing customer identifiers.
- Investigate missing product descriptions.
- Separate cancellation and operational adjustment records.
- Investigate negative prices separately.
- Document all cleaning decisions.

## 7. Conclusion

The dataset contains useful transactional information
but requires structured data cleaning and preprocessing
before reliable business analytics and sales forecasting.

Status: Dataset profiling completed.
