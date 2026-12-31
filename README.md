# Azure Retail ETL Pipeline

## Project Overview

An industry-style retail data engineering project demonstrating full and incremental data ingestion from SQL Server into Azure Data Lake Storage Gen2 (ADLS Gen2), followed by data processing, validation and batch logging using PySpark.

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

**Outputs:** Processed records, quarantined records, data-quality reports and batch logs.

## Architecture Diagram

![Azure Retail ETL Pipeline Architecture](Azure%20Retail%20ETL%20Pipeline%20Architecture.png)

## Source Dataset

The RetailDB database contains:

- Customers
- Products
- Orders
- OrderDetails
- Payments

The Orders table contains 100,010 records.

## Implementation

### 1. Full Data Ingestion

- Configured Azure Data Factory and SHIR.
- Connected the local SQL Server database to ADF.
- Created linked services and datasets.
- Implemented a full-load Copy activity.
- Ingested Orders data into ADLS Gen2.

### 2. Incremental Data Loading

Implemented an incremental ingestion pipeline using a SQL Server watermark table.

Pipeline activities:

1. Lookup_Watermark
2. Copy_Incremental_Orders
3. Update_Watermark

The pipeline extracts records using LastModifiedDate and updates the watermark only after successful copying.

Unique, timestamp-based filenames are used to preserve individual pipeline batches.

### 3. PySpark Data Processing

Implemented data processing using PySpark:

- Loaded source CSV data.
- Identified future-dated order records.
- Separated valid and quarantined records.
- Added quarantine reasons.
- Performed duplicate and business-rule validations.
- Stored processed and quarantined outputs in ADLS Gen2.

### 4. Data Quality Results

| Metric | Result |
|---|---:|
| Total orders | 100,010 |
| Valid records | 99,466 |
| Quarantined records | 544 |
| Acceptance rate | 99.46% |
| Rejection rate | 0.54% |
| Duplicate OrderIDs in valid data | 0 |
| Future records in valid data | 0 |

*Results reflect the validation run performed on December 27, 2026.*

### 5. Batch Logging and Error Handling

Implemented batch-level logging to capture:

- Batch ID
- Execution status
- Total records
- Valid records
- Quarantined records
- Rejection percentage
- Error details

Tested both successful and simulated failed pipeline executions.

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
│   └── Orders processed output
│
└── quarantine/
    └── Orders quarantine output
```

## Key Learnings

- Full vs incremental data ingestion
- Watermark-based extraction
- Azure Data Factory pipeline development
- Self-Hosted Integration Runtime configuration
- ADLS Gen2 integration
- PySpark transformations and data validation
- Data-quality reporting
- Batch logging and error handling

## Project Scope and Implementation Note

Azure Data Factory was used for SQL Server ingestion into ADLS Gen2. PySpark transformations and data-quality processing were implemented separately in Google Colab using data stored in ADLS Gen2.

The current implementation does not claim a fully automated ADF-to-PySpark orchestration workflow.

## Project Status

Core ingestion, data processing, validation and logging implementations completed. Final integration verification and portfolio documentation are in progress.
