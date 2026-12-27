# Azure Customer Data Quality Pipeline

An end-to-end customer data quality pipeline built using Azure Data Factory and Azure Data Lake Storage Gen2.

The project demonstrates how to ingest customer data, validate records, identify duplicates, separate rejected records, and maintain pipeline execution audit logs.

## 1. Technologies Used

- Azure Data Factory (ADF)
- Azure Data Lake Storage Gen2 (ADLS Gen2)
- Azure Data Factory Mapping Data Flows
- Azure Managed Identity
- GitHub

## 2. Project Architecture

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
Source File Validation
     |
     v
Mapping Data Flow
     |
     v
Data Quality Validation
     |
     +--------------------+
     |                    |
     v                    v
Valid Records        Invalid Records
     |
     v
Duplicate Detection
     |
     +--------------------+
     |                    |
     v                    v
Unique Records       Duplicate Records
     |
     v
ADLS Gen2 - Processed Container
     |
     v
Pipeline Audit Logs
```

## 3. Data Quality Rules

| Field | Validation |
|---|---|
| customer_id | Must not be null |
| customer_name | Must not be null or empty |
| city | Must not be null or empty |
| salary | Must be numeric and greater than zero |
| customer_id | Duplicate records identified |

## 4. Storage Structure

```text
raw/
  customers/
    customers.csv

processed/
  customers/
    valid/
    rejected/
    duplicates/
  audit/
    pipeline_logs/
```

## 5. Pipeline Components

| Component | Purpose |
|---|---|
| LS_ADLS_GEN2 | Connects ADF to ADLS Gen2 |
| DS_Customers_Raw | Reads source customer data |
| DF_Customer_Data_Quality | Performs data quality transformations |
| PL_Customer_Copy | Orchestrates pipeline execution |
| DS_Pipeline_Audit | Stores execution audit information |

## 6. Documentation

- [Architecture](architecture/architecture.md)
- [Data Quality Rules](documentation/data_quality_rules.md)
- [Pipeline Execution and Testing](documentation/pipeline_execution_and_testing.md)
- [Deployment Guide](documentation/deployment_guide.md)
- [Limitations and Future Enhancements](documentation/limitations_and_future_enhancements.md)

## 7. Screenshots

Screenshots of the Azure resources, pipeline configuration, execution results, and output files are available in the [screenshots](screenshots/) folder.

## 8. Key Learning Outcomes

- Building ETL workflows using Azure Data Factory.
- Working with Azure Data Lake Storage Gen2.
- Configuring Managed Identity and storage permissions.
- Implementing data validation and duplicate detection.
- Using Mapping Data Flows.
- Implementing pipeline execution audit logging.
- Troubleshooting pipeline execution failures.
- Documenting cloud data engineering projects.

## 9. Future Enhancements

- Incremental data processing.
- Bronze, Silver, and Gold architecture.
- Slowly Changing Dimensions (SCD Type 1 and Type 2).
- Azure Monitor and Log Analytics integration.
- Automated failure notifications.
- CI/CD deployment using GitHub.

## 10. Author

Data Engineering project developed as a practical learning implementation using Microsoft Azure services.
