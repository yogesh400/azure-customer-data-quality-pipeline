# Azure Customer Data Pipeline – Architecture

## 1. Architecture Overview

The solution uses Azure Data Lake Storage Gen2 for data storage and Azure Data Factory for pipeline orchestration and transformation.

The architecture follows a Raw-to-Processed data flow.

## 2. Data Flow

### Layer 1 – Raw

Customer CSV files are uploaded into the raw container of ADLS Gen2.

Source path:

`raw/customers/customers.csv`

### Layer 2 – Orchestration

Azure Data Factory manages the ingestion process through the pipeline:

`PL_Customer_Copy`

Activities include:
- Get Metadata
- If Condition
- Mapping Data Flow
- Set Variable
- Copy Data
- Fail

### Layer 3 – Data Quality

Mapping Data Flow performs:
- Null validation
- Blank value validation
- Positive salary validation
- Duplicate customer identification

### Layer 4 – Processed

The pipeline separates records into three outputs:

| Output | Storage location |
|---|---|
| Valid customers | processed/customers/valid |
| Invalid customers | processed/customers/rejected |
| Duplicate customers | processed/customers/duplicates |

### Layer 5 – Audit Logging

Pipeline execution details are intended to be stored in:

`processed/audit/pipeline_logs/`

Audit fields:
- Pipeline name
- Run ID
- Execution status
- Start time
- End time
- Error message

## 3. Security

Azure Data Factory uses its system-assigned Managed Identity to access ADLS Gen2.

The Storage Blob Data Contributor role provides the required storage permissions.

## 4. Error Handling

The pipeline uses conditional execution and failure-handling activities to handle missing source files and transformation failures.

## 5. Future Enhancements

- Incremental data ingestion
- Parameterized pipelines
- Watermark-based processing
- Parquet output
- Azure Databricks integration
- Delta Lake implementation
- Azure Monitor integration
