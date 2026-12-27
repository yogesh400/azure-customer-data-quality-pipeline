# Data Quality Rules

## 1. Project Overview

This document describes the data quality checks implemented in the Azure Customer Data Quality Pipeline.

The pipeline processes customer records stored in Azure Data Lake Storage Gen2 and separates them into valid, invalid, and duplicate records.

## 2. Data Quality Rules

| Rule | Validation | Expected Action |
|---|---|---|
| Customer ID | Must not be null | Reject invalid record |
| Customer Name | Must not be null or empty | Reject invalid record |
| City | Must not be null or empty | Reject invalid record |
| Salary | Must be greater than zero | Reject invalid record |
| Duplicate Customer ID | Customer ID must be unique | Keep one record and separate subsequent duplicates |

**Note:** Salary should also be checked for valid numeric values before conversion.

## 3. Sample Input

```csv
customer_id,customer_name,city,salary
1,Rahul,Delhi,45000
2,Amit,Mumbai,55000
3,Neha,Pune,60000
4,Priya,Bangalore,65000
5,Rohit,Hyderabad,50000
6,,Delhi,40000
7,Ankit,Mumbai,-5000
8,Ravi,,35000
9,John,Chennai,abc
1,Rahul,Delhi,45000
```

## 4. Expected Output Categories

### Valid Records
Records that satisfy all validation rules and are not duplicates.

### Invalid Records
Records that fail one or more validation rules, such as:
- Missing customer name.
- Missing city.
- Negative salary.
- Non-numeric salary.

### Duplicate Records
Records with a customer ID that has already appeared among valid records.

## 5. Illustrative Expected Results

| Category | Expected Count |
|---|---:|
| Valid | 5 |
| Invalid | 4 |
| Duplicate | 1 |
| Total | 10 |

These counts are illustrative and must be verified against the actual Data Flow execution before being presented as tested results.

## 6. Output Locations

| Output | ADLS Gen2 Location |
|---|---|
| Valid customers | `processed/customers/valid/` |
| Invalid customers | `processed/customers/rejected/` |
| Duplicate customers | `processed/customers/duplicates/` |

## 7. Validation Objective

The objective is to prevent incomplete, invalid, and duplicate customer records from entering downstream data processing while retaining rejected records for investigation.
