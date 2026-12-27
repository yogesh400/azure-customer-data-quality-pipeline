# Pipeline Execution and Testing

## 1. Overview

The Azure Customer Data Quality Pipeline uses Azure Data Factory to process customer data stored in Azure Data Lake Storage Gen2.

The pipeline checks the source file, executes data quality transformations, and separates records into valid, invalid, and duplicate outputs.

## 2. Pipeline Execution Flow

1. Read the source customer CSV file from ADLS Gen2.
2. Check whether the source file exists using Get Metadata.
3. Evaluate the file condition.
4. Execute the Mapping Data Flow.
5. Validate customer records.
6. Separate valid and invalid records.
7. Identify duplicate customer IDs.
8. Write the output files to the processed container.

## 3. Test Scenarios

| Test Case | Scenario | Expected Result |
|---|---|---|
| TC01 | Valid customer records | Records written to valid output |
| TC02 | Missing customer name | Record written to invalid output |
| TC03 | Missing city | Record written to invalid output |
| TC04 | Negative salary | Record written to invalid output |
| TC05 | Non-numeric salary | Record rejected during validation |
| TC06 | Duplicate customer ID | Subsequent duplicate separated |
| TC07 | Missing source file | Pipeline follows failure path |
| TC08 | Source file restored | Pipeline can execute again |

## 4. Output Verification

Verify the following output locations in Azure Storage Browser:

- Valid: `processed/customers/valid/`
- Invalid: `processed/customers/rejected/`
- Duplicates: `processed/customers/duplicates/`

Check the contents of each output file and compare the records against the source data.

## 5. Execution Evidence

Add screenshots to the repository's `screenshots/` folder.

Recommended screenshots:

1. ADF pipeline canvas.
2. Successful pipeline run in Monitor.
3. Data Flow transformation layout.
4. Valid customer output.
5. Invalid customer output.
6. Duplicate customer output.
7. Failed pipeline test for a missing source file, if executed.

## 6. Test Results

Record actual results after executing each test.

| Test Case | Actual Result | Status |
|---|---|---|
| TC01 | Pending verification | Not tested |
| TC02 | Pending verification | Not tested |
| TC03 | Pending verification | Not tested |
| TC04 | Pending verification | Not tested |
| TC05 | Pending verification | Not tested |
| TC06 | Pending verification | Not tested |
| TC07 | Pending verification | Not tested |
| TC08 | Pending verification | Not tested |

Update this table only after verifying the corresponding pipeline execution.

## 7. Conclusion

This testing process helps verify the pipeline's data validation, duplicate handling, output generation, and failure handling capabilities.
