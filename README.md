# Azure Customer Data Quality Pipeline

## Project Overview

This project demonstrates an end-to-end customer data ingestion and data quality pipeline using Azure Data Factory (ADF) and Azure Data Lake Storage Gen2 (ADLS Gen2).

The pipeline ingests customer CSV files, validates records, identifies duplicates, separates valid and invalid data, and maintains pipeline execution audit information.

## Architecture

```text
Customer CSV
     |
     v
ADLS Gen2 - Raw Container
     |
     v
Azure Data Factory
     |
     v
Get Metadata
     |
     v
If Condition
     |
     v
Mapping Data Flow
     |
     +------------------+
     |                  |
     v                  v
Data Validation    Invalid Records
     |
     v
Duplicate Detection
     |
     +------------------+
     |                  |
     v                  v
Valid Records     Duplicate Records
     |                  |
     +---------+--------+
               |
               v
       ADLS Gen2 - Processed
               |
               v
          Audit Logging
```

## Technologies Used

- Azure Data Factory
- Azure Data Lake Storage Gen2
- ADF Mapping Data Flow
- Azure Managed Identity
- CSV
- GitHub

## Data Quality Rules

| Rule | Description |
|---|---|
| Customer Name | Cannot be null or blank |
| City | Cannot be null or blank |
| Salary | Must be positive and numeric |
| Customer ID | Used for duplicate identification |

## Storage Structure

```text
storage-account/
|
+-- raw/
|   +-- customers/
|       +-- customers.csv
|
+-- processed/
    +-- customers/
    |   +-- valid/
    |   +-- rejected/
    |   +-- duplicates/
    |
    +-- audit/
        +-- pipeline_logs/
```

## Pipeline Features

1. Source file validation.
2. Customer data quality checks.
3. Invalid record separation.
4. Duplicate identification.
5. Pipeline success and failure handling.
6. Execution audit logging.

## Testing Scenarios

- Successful customer ingestion.
- Invalid customer records.
- Duplicate customer records.
- Missing source file.
- Pipeline recovery after failure.

Actual execution results and screenshots will be added after end-to-end testing.

## Learning Outcomes

- Azure Data Factory pipeline development.
- ADLS Gen2 integration.
- Data quality implementation.
- Data pipeline orchestration.
- Error handling and audit logging.
- Practical Azure Data Engineering concepts.
