# Azure Retail ETL Pipeline

## Project Overview

An end-to-end retail data engineering project demonstrating full and incremental data ingestion from SQL Server into Azure Data Lake Storage Gen2 (ADLS Gen2), followed by data processing, data-quality validation, quarantine handling and batch logging using PySpark.

## Project Highlights

- Implemented full and incremental ingestion using Azure Data Factory.
- Used SHIR to connect on-premises SQL Server with Azure.
- Implemented watermark-based incremental extraction.
- Processed 100,010 records using PySpark.
- Achieved 99.46% valid-record acceptance.
- Implemented quarantine handling and batch execution logging.
  
## Technology Stack

- Microsoft SQL Server
- SQL Server Management Studio (SSMS)
- Azure Data Factory (ADF)
- Self-Hosted Integration Runtime (SHIR)
- Azure Data Lake Storage Gen2
- Python
- PySpark
- Google Colab

## Architecture

**Source:** SQL Server – RetailDB

**Ingestion:** Azure Data Factory with Self-Hosted Integration Runtime

**Storage:** Azure Data Lake Storage Gen2

**Processing:** PySpark in Google Colab

**Outputs:** Processed records, quarantined records, data-quality reports and batch execution logs.

## Architecture Diagram

![Azure Retail ETL Pipeline Architecture](Azure%20Retail%20ETL%20Pipeline%20Architecture.png)

## Source Dataset

The RetailDB database contains the following tables:

- Customers
- Products
- Orders
- OrderDetails
- Payments

The Orders table contains 100,010 records.

## Implementation

### 1. Full Data Ingestion

- Configured Azure Data Factory and Self-Hosted Integration Runtime.
- Connected the local SQL Server database to Azure Data Factory.
- Created linked services and datasets.
- Implemented a full-load Copy activity for the Orders table.
- Ingested the data into ADLS Gen2.

### 2. Incremental Data Loading

Implemented an incremental ingestion pipeline using a SQL Server watermark table.

**Pipeline activities:**

1. Lookup_Watermark
2. Copy_Incremental_Orders
3. Update_Watermark

The pipeline extracts records using `LastModifiedDate` and updates the watermark only after successful copying.

Unique, timestamp-based filenames are generated for incremental batches to preserve individual outputs.

Tested both incremental extraction with new records and execution when no new records were available.

### 3. PySpark Data Processing

Implemented data processing using PySpark:

- Loaded source CSV data.
- Identified future-dated order records.
- Separated valid and quarantined records.
- Added quarantine reasons.
- Performed duplicate and business-rule validations.
- Stored processed and quarantined outputs in ADLS Gen2.
### 4. Data Quality Results.
### Gold Layer — Business Analytics

The validated Silver dataset is transformed into three business-ready analytical datasets using PySpark.

**1. Monthly Sales Summary**
- Monthly total revenue from completed orders.
- Number of completed orders.
- Average order value.

**2. Order Status Summary**
- Total orders by status.
- Total order value by status.
- Average order value by status.

**3. Customer Sales Summary**
- Completed orders per customer.
- Total revenue per customer.
- Average order value per customer.

All three Gold datasets are stored in Azure Data Lake Storage Gen2:

`processed/retail/gold/`

| Gold Dataset | Records |
|---|---:|
| Monthly Sales | 24 |
| Order Status | 4 |
| Customer Sales | 5,006 |

All uploaded datasets were downloaded and validated successfully against their expected record counts.
### 5. Data Quality Results

| Metric | Result |
|---|---:|
| Total orders | 100,010 |
| Valid records | 99,466 |
| Quarantined records | 544 |
| Acceptance rate | 99.46% |
| Rejection rate | 0.54% |
| Duplicate OrderIDs in valid data | 0 |
| Future records in valid data | 0 |
| Record reconciliation | Passed |

*Results reflect the validation run performed on December 27, 2026.*

### 6. Batch Logging and Error Handling

Implemented batch-level logging to capture:

- Batch ID
- Execution timestamp
- Execution status
- Total records
- Valid records
- Quarantined records
- Rejection percentage
- Error details

Tested successful execution and simulated failure scenarios to verify error capture and execution logging.

## ADLS Gen2 Storage Structure

```text
ADLS Gen2
│
├── raw/
│   ├── Customers.csv
│   ├── Products.csv
│   ├── Orders.csv
│   ├── Payments.csv
│   └── retail/
│       └── incremental/
│
├── processed/
│   └── Orders_Processed_*.csv
│
└── quarantine/
    └── Orders_Quarantine_*.csv
```

## Reports

Project validation and execution reports are available in the `reports/` directory:

- `data_quality_report.csv`
- `pipeline_batch_log.csv`
- `final_validation_log.csv`

## Key Learnings

- Full and incremental data ingestion
- Watermark-based extraction
- Azure Data Factory pipeline development
- Self-Hosted Integration Runtime configuration
- ADLS Gen2 integration
- PySpark transformations and data validation
- Data-quality reporting
- Batch logging and error handling

## Project Scope and Implementation Note

Azure Data Factory was used for SQL Server ingestion into ADLS Gen2. PySpark transformations and data-quality processing were implemented separately in Google Colab using data stored in ADLS Gen2.

The current implementation does not include automated ADF-to-PySpark orchestration.

## Project Status

Core implementation and verification completed, including full and incremental ingestion, PySpark data processing, data-quality validation, batch logging, error handling and GitHub documentation.

## PySpark Implementation

The complete PySpark ETL implementation is available below:

[View Azure Retail ETL PySpark Pipeline Notebook](./Azure_Retail_ETL_PySpark_Pipeline_ipynb.ipynb)
