# Hi there 👋



Software Engineering graduate passionate about building reliable data pipelines, scalable data architectures, and cloud-based data platforms.

Currently working as a Data Engineer, building and maintaining ETL/ELT workflows, data warehouse solutions, and data integrations.

## Featured Projects

### Flight Operations Data Platform

An API-driven flight data engineering platform built using the OpenSky Network API, designed to collect, process, and transform aviation data through a Bronze–Silver–Gold architecture.

#### Architecture

```text
OpenSky API → Apache Airflow → Bronze Layer → Silver Layer → Gold Layer → PostgreSQL → Power BI
      (Orchestration)   (Raw JSON)    (Cleaned &       (Analytics)              (Dashboards)
                                        Transformed)
```

Technologies: Python, Apache Airflow, PostgreSQL, Docker, SQL, OpenSky API, Power BI.

[View Repository](https://github.com/ShouqSaadRu/flight-ops-airflow)


### GCP Banking Data Platform

A cloud-based banking data engineering platform demonstrating batch ingestion, distributed processing, analytical modeling, and event-driven streaming using Google Cloud services.

#### Architecture

```
Cloud Composer (Airflow)
|
-→ BATCH: Cloud SQL → Dataflow (Beam) → Cloud Storage → Dataproc (PySpark) → BigQuery Bronze → Silver → Gold
|
-→ STREAMING: Python Producer → Pub/Sub → Dataflow (Beam) → BigQuery Bronze
```

Technologies: Google Cloud, Python, Apache Airflow, Apache Beam, Dataflow, Dataproc, Cloud Storage, Pub/Sub, Cloud SQL, BigQuery.

[View Repository](https://github.com/ShouqSaadRu/GCP-Banking-Data-Platform)

## Power Bi Projects

### Finance Analysis Dashboard

An interactive financial analytics dashboard built using Power BI.

![Finance Analysis Demo](assets/power-bi/finance-analysis/demo.gif)

Tools: Power BI, DAX, Power Query

---

## Certifications

- [Google Cloud Professional Data Engineer](https://www.credly.com/badges/dcdd707d-3a2d-4e4b-ad20-f2bcab5763e2/public_url) 
- [Databricks Certified Data Engineer Associate](https://credentials.databricks.com/73490a82-cafe-4868-8f34-6760c27daf59#acc.cYMCLifU)
- [Certified Data Management Professional (CDMP)](https://certificates.cdmp.info/f13e0d45-f11b-4c3e-be61-04950dc8f8fa#acc.idWRpY5H)
- AI Application Engineering

---

## Let's Connect

- [LinkedIn](https://www.linkedin.com/in/shouq-alrumaiah)
