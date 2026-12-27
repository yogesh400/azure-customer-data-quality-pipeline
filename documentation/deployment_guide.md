# Deployment Guide

## 1. Project Overview

This project implements a customer data quality pipeline using Azure Data Factory and Azure Data Lake Storage Gen2.

The pipeline validates incoming customer data, identifies duplicates, and stores the results in separate output locations.

## 2. Prerequisites

The following Azure resources are required:

- Azure Subscription
- Azure Data Factory
- Azure Data Lake Storage Gen2
- Storage account with Hierarchical Namespace enabled
- Managed Identity permissions for Azure Data Factory

## 3. Storage Structure

Create the following containers and folders:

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

## 4. Identity and Access Configuration

1. Enable the system-assigned Managed Identity for Azure Data Factory.
2. Open the storage account's Access Control (IAM).
3. Assign the Storage Blob Data Contributor role to the Data Factory Managed Identity.
4. Verify that the linked service can connect to ADLS Gen2.

## 5. Data Factory Configuration

Configure the following components:

- Linked Service: `LS_ADLS_GEN2`
- Source Dataset: `DS_Customers_Raw`
- Valid Output Dataset
- Invalid Output Dataset
- Duplicate Output Dataset
- Audit Dataset: `DS_Pipeline_Audit`
- Data Flow: `DF_Customer_Data_Quality`
- Pipeline: `PL_Customer_Copy`

## 6. Execution

1. Upload the source customer CSV to the raw container.
2. Open the pipeline in Azure Data Factory Studio.
3. Validate the pipeline.
4. Publish the changes.
5. Execute the pipeline using Debug or a configured trigger.
6. Check execution details in the Monitor section.

## 7. Output Verification

Verify the following locations:

| Output | Location |
|---|---|
| Valid records | `processed/customers/valid/` |
| Invalid records | `processed/customers/rejected/` |
| Duplicate records | `processed/customers/duplicates/` |
| Audit logs | `processed/customers/audit/pipeline_logs/` |

Verify that the output files contain the expected records and that the audit log reflects the actual execution.

## 8. Deployment Considerations

- Configure permissions using Managed Identity rather than hardcoding credentials.
- Validate datasets and linked services before execution.
- Check pipeline activity errors in the Monitor section.
- Verify output files after every test run.
- Avoid overwriting previous audit logs by using a unique filename for each run.
- Review Azure Data Factory Data Flow compute usage to control costs.
