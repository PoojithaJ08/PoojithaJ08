# Poojitha Krishna Jonnalagadda

**Senior SAP Functional Consultant & Data Engineer** · Virginia Beach, VA
9 years of experience · H4 EAD — authorized to work for any U.S. employer, no sponsorship required

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/poojithaj11) [![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:pkj08.work@gmail.com)

---

## What I do

I work both sides of enterprise data: the SAP systems that run the business, and the pipelines that turn their data into decisions.

- **SAP (functional):** SD / MM / PP on S/4HANA — Order-to-Cash (OTC) and Procure-to-Pay (P2P), master data migration, cutover support, and integration testing across full-cycle implementations.
- **Data engineering:** SQL and Python (9 years), ETL/ELT pipelines, Snowflake, dbt, AWS, and Azure — with a specialty in data quality: validation, reconciliation, and fixing the measurement layer before analysis begins.

Most churn metrics are inflated — billing systems record plan changes as cancellations. Most migration defects surface at go-live because nobody validated the load. My projects below are about catching those problems early, with the numbers to prove it.

---

## Featured projects

### SAP & data quality

- **[SAP OTC & Master Data Migration Pack](https://github.com/PoojithaJ08/sap-otc-master-data-migration-pack)**
  End-to-end Order-to-Cash process and data-flow documentation, SQL validation checks for customer/material/pricing master data, and a phased cutover checklist — drawn from production migration work (25,000 master-data records, 35 data objects, 8 plants).
  `SAP S/4HANA` `SD/MM/PP` `SQL` `Cutover`

- **[Data Quality & ETL Validation Toolkit](https://github.com/PoojithaJ08/data-quality-etl-validation-toolkit)**
  Runnable Python toolkit that validates master-data files against configurable rules (duplicates, missing mandatory fields, format and reference checks) and produces a pass/fail report — the same validation approach I use on migration loads, plus a Jira/Splunk REST API extraction sample.
  `Python` `ETL` `Data Quality`

- **[Cloud Data Pipeline, End to End](https://github.com/PoojithaJ08/cloud-data-pipeline-end-to-end)**
  A complete cloud data pipeline that runs end to end: sample extracts → ingest → cleanse/dedupe → validate → partitioned output → reconciliation report (42 rows in, 31 clean out), in pure Python locally and in PySpark for EMR/Glue/Databricks, with Snowflake SQL, dbt models, an Airflow DAG, and AWS/Azure mappings.
  `Python` `PySpark` `Snowflake` `dbt` `Airflow` `AWS` `Azure`

- **[OTC Analytics Data Mart](https://github.com/PoojithaJ08/otc-analytics-data-mart)**
  End-to-end data mart built from sample SAP Order-to-Cash extracts: Python ETL into a SQLite star schema (dimensions + sales/delivery/billing facts), data-quality checks with explicit rejects, and KPI queries — fill rate, on-time delivery, billing accuracy, order cycle time — with Power BI-ready CSV extracts and a DAX measures doc.
  `Python` `SQL` `Data Modeling` `ETL` `Power BI (DAX)`

### Analytics engineering

- **[SaaS Churn Plan-Change Analysis](https://github.com/PoojithaJ08/saas-churn-plan-change-analysis)**
  SQL + dbt pipeline that separates true cancellations from plan changes — 37.5% of raw "churn" in the dataset was billing noise, not customer loss. Docker one-command setup, automated dbt tests, CI.
  `PostgreSQL` `dbt` `Docker` `GitHub Actions`

- **[Churn Signal SQL](https://github.com/PoojithaJ08/churn-signal-sql)**
  Pure-SQL early warning system: engagement decay scoring and behavioral signals flag at-risk SaaS accounts 30–60 days before churn — no ML required.
  `SQL` `PostgreSQL` `Python`

- **[Customer Churn Prediction](https://github.com/PoojithaJ08/customer-churn-prediction)**
  Random Forest churn model with a 60-day early-warning window — 0.81 ROC-AUC (5-fold CV), tuned for recall, with feature engineering pipeline, unit tests, CI, and a Streamlit dashboard.
  `Python` `scikit-learn` `pandas` `Streamlit`

- **[Student Placement Analytics](https://github.com/PoojithaJ08/student-placement-analytics)**
  Strategic analysis of 25,000 student placement records (44 features) in Snowflake — 8 analyses covering placement drivers, salary decomposition, and risk-adjusted placement quality, with a Power BI dashboard.
  `Snowflake` `SQL` `Power BI` `Python`

---

## Technical stack

```
SAP            │  S/4HANA · SD · MM · PP · OTC · P2P · Master Data Migration · Cutover · IDoc/EDI support
Languages      │  SQL (9 yrs) · Python (9 yrs)
Data Eng.      │  ETL/ELT pipelines · dbt · Snowflake · Data validation & reconciliation
Cloud          │  AWS · Azure · Microsoft Fabric
Tools          │  Git/GitHub · Jira & Splunk (REST API extraction) · GitLab/Jenkins (basic)
```

---

## Background

| Period | Role |
|---|---|
| Oct 2024 – present | Senior SAP Consultant — Infogain |
| May 2022 – Sep 2024 | SAP Consultant — Clorox |
| Apr 2019 – Jan 2021 | SAP Consultant — Hero MotoCorp |
| Jun 2017 – Mar 2019 | SAP Consultant — Bata India |

Education: BTech, Computer Science — JNTU (2013–2017)

---

## Contact

- **Email:** pkj08.work@gmail.com
- **LinkedIn:** [linkedin.com/in/poojithaj11](https://linkedin.com/in/poojithaj11)
- **Location:** Virginia Beach, VA — open to remote roles and relocation anywhere in the USA

*Data quality is not a technical problem. It's a trust problem — every pipeline I build is a commitment to numbers you can actually use.*
