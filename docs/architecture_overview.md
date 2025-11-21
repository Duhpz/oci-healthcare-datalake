# Architecture Overview

## Layers

- **Transient**: Temporary landing area for newly arrived files.
- **Raw**: Immutable copy of source data, partitioned by source and ingestion date.
- **Trusted**: Cleaned and standardized data with basic business rules applied.
- **Refined**: Analytical models (star schema) optimized for reporting.
- **Archive**: Cold storage for historical data and compliance.

## Data Sources

- `ehr_patients`
- `ehr_appointments`
- `ehr_medications`
- `ehr_lab_results`
- `billing_invoices`

## OCI Components

- Object Storage
- Autonomous Data Warehouse
- IAM
- Vault
- Logging / Audit