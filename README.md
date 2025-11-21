\# OCI Healthcare Data Lake – Portfolio Project



This repository showcases an end-to-end healthcare data lake architecture designed on Oracle Cloud Infrastructure (OCI).  

The goal is to centralize clinical and administrative data from a fictional hospital (\*\*GlobalCare Hospital\*\*) and enable analytics, governance, and secure data sharing.



\## Business Context



GlobalCare Hospital needs to consolidate data from multiple systems:

\- Electronic Health Records (EHR)

\- Scheduling and appointments

\- Medications and prescriptions

\- Lab results

\- Basic billing information



The objective is to build a robust, production-ready data platform that supports:

\- Trusted clinical and operational reporting

\- Data governance and access control

\- Future advanced analytics and data science use cases



\## High-Level Architecture



\- Transient, Raw, Trusted, Refined and Archive layers

\- OCI Object Storage for landing and historical data

\- Autonomous Data Warehouse (ADW) for curated and analytical models

\- Python-based ingestion pipelines

\- Strong focus on security, IAM, secrets management, and auditability



\## Repository Structure



oci-healthcare-datalake/

├─ README.md

├─ docs/

│  ├─ architecture\_overview.md

│  ├─ data\_modeling.md

│  ├─ governance\_and\_security.md

│  ├─ operations\_and\_monitoring.md

│  └─ img/

│     ├─ high\_level\_architecture.png

│     ├─ data\_flow.png

│     ├─ layer\_model.png

├─ infra/

│  ├─ oci\_policies\_examples.md

│  └─ (opcional) terraform\_placeholders.md

├─ data/

│  ├─ raw\_samples/

│  └─ synthetic\_data\_generation.ipynb

├─ pipelines/

│  ├─ ingest/

│  │  ├─ ingest\_patients.py

│  │  ├─ ingest\_appointments.py

│  ├─ transform/

│  │  ├─ build\_trusted\_tables.sql

│  │  ├─ build\_refined\_models.sql

│  └─ common/

│     ├─ db\_connection.py

│     ├─ config\_example.yaml

├─ governance/

│  ├─ access\_matrix.xlsx (ou .md)

│  ├─ data\_classification.md

│  └─ audit\_strategy.md

└─ dashboards/

&nbsp;  └─ sql\_examples.md



