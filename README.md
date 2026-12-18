# Poojitha Krishna Jonnalagadda

**Senior SAP Functional Consultant & Data Engineer** · Virginia Beach, VA
9 years of experience · H4 EAD — authorized to work for any U.S. employer, no sponsorship required

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/poojithaj11) [![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:pkj08.work@gmail.com)

---

## What I do

I work both sides of enterprise data: the SAP systems that run the business, and the pipelines that turn their data into decisions.

On the SAP side, I'm a functional consultant — SD / MM / PP on S/4HANA, mostly Order-to-Cash and Procure-to-Pay. A lot of my work has been master data migration, cutover, and integration testing on full-cycle implementations.

On the data side, I write SQL and Python (9 years of both) and build ETL/ELT pipelines — Snowflake, dbt, AWS, Azure. Data quality is the thread through all of it. I'd rather spend a week validating a load than a month fixing orders after go-live, and I've done enough of the second to know.

Two things I keep running into: churn numbers that are inflated because billing systems record plan changes as cancellations, and migration defects that only show up at go-live because nobody checked the load properly. Most of the projects below came out of one of those two problems.

---

## Featured projects

### SAP & data quality

- **[SAP OTC & Master Data Migration Pack](https://github.com/PoojithaJ08/sap-otc-master-data-migration-pack)**
  How I run the data side of an OTC programme, written down: process and data-flow documentation, the SQL checks I run on customer/material/pricing data before and after a load, and the cutover checklist I work to. It comes from real migration work — 25,000 master-data records, 35 data objects, 8 plants.
  `SAP S/4HANA` `SD/MM/PP` `SQL` `Cutover`

- **[Data Quality & ETL Validation Toolkit](https://github.com/PoojithaJ08/data-quality-etl-validation-toolkit)**
  A small Python toolkit I use to validate master-data files before a load — duplicates, missing mandatory fields, format and reference checks — with a pass/fail report at the end. There's also a Jira/Splunk REST extraction sample in there, for when the source data isn't sitting in a file.
  `Python` `ETL` `Data Quality`

- **[Cloud Data Pipeline, End to End](https://github.com/PoojithaJ08/cloud-data-pipeline-end-to-end)**
  The same pipeline in two forms: pure Python you can run on a laptop today (42 sample rows in, 31 clean out, everything reconciled), and PySpark for EMR/Glue/Databricks. Snowflake SQL, dbt models, an Airflow DAG, and notes on how each stage maps to AWS and Azure.
  `Python` `PySpark` `Snowflake` `dbt` `Airflow` `AWS` `Azure`

- **[OTC Analytics Data Mart](https://github.com/PoojithaJ08/otc-analytics-data-mart)**
  Sample SAP sales-order extracts turned into a star schema (SQLite, built by a Python ETL), with the KPIs I actually get asked for — fill rate, on-time delivery, billing accuracy, order cycle time. Bad rows get rejected and reported, never quietly dropped. Power BI-ready CSVs and a DAX measures doc are included.
  `Python` `SQL` `Data Modeling` `ETL` `Power BI (DAX)`

### Analytics engineering

- **[SaaS Churn Plan-Change Analysis](https://github.com/PoojithaJ08/saas-churn-plan-change-analysis)**
  A SQL + dbt pipeline that separates real cancellations from plan changes. In this dataset, 37.5% of the raw "churn" was billing noise, not customers leaving. Runs with one Docker command, with dbt tests and CI.
  `PostgreSQL` `dbt` `Docker` `GitHub Actions`

- **[Churn Signal SQL](https://github.com/PoojithaJ08/churn-signal-sql)**
  Pure SQL, no ML: engagement-decay scoring and a few behavioural signals that flag at-risk SaaS accounts 30–60 days before they churn.
  `SQL` `PostgreSQL` `Python`

- **[Customer Churn Prediction](https://github.com/PoojithaJ08/customer-churn-prediction)**
  When I do use ML, it's this kind of thing — a Random Forest churn model with a 60-day early-warning window. 0.81 ROC-AUC (5-fold CV), tuned for recall, with a feature pipeline, unit tests, CI, and a Streamlit dashboard.
  `Python` `scikit-learn` `pandas` `Streamlit`

- **[Student Placement Analytics](https://github.com/PoojithaJ08/student-placement-analytics)**
  25,000 student placement records (44 features) analysed in Snowflake — 8 analyses on what drives placements, how salary breaks down, and what "good placement" means once you adjust for risk. Power BI dashboard on top.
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
