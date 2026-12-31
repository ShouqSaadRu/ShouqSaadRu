## Hi there 👋



Software Engineering graduate passionate about building reliable data pipelines, scalable data architectures, and cloud-based data platforms.

Currently working as a Data Engineer, building and maintaining ETL/ELT workflows, data warehouse solutions, and data integrations.

---

## About Me

- B.Sc. in Software Engineering — King Saud University.
- Data Engineer at SMSA Express.
- Interested in Cloud Computing, Big Data, and Data Architecture.
- Experienced in building ETL pipelines, data migrations, and incremental data processing.
- Always exploring new technologies

---

## Featured Projects

### Flight Operations Data Platform

An API-driven flight data engineering platform built using the OpenSky Network API, designed to collect, process, and transform aviation data through a Bronze–Silver–Gold architecture.

#### Architecture

```text
             OpenSky Network API
                      |
             Apache Airflow
                      |
               Bronze Layer
             (Raw JSON Data)
                      |
               Silver Layer
          (Cleaned & Transformed)
                      |
                Gold Layer
                      |
                PostgreSQL
                      |
                 Power BI
          (Interactive Dashboards)
```


Key Features

Automated API data ingestion.

Apache Airflow workflow orchestration.

Bronze–Silver–Gold data architecture.

Data cleaning and transformation.

Analytical fact and dimension modeling.

Flight operations dashboards.

Technologies: Python, Apache Airflow, PostgreSQL, Docker, SQL, OpenSky API, Power BI.

[View Repository](https://github.com/ShouqSaadRu/flight-ops-airflow)


### GCP Banking Data Platform

A cloud-based banking data engineering platform demonstrating batch ingestion, distributed processing, analytical modeling, and event-driven streaming using Google Cloud services.

#### Architecture

```
                 Google Cloud Platform
                          |
                  Cloud Composer
                   (Apache Airflow)
                          |
              +-----------+-----------+
              |                       |
         Batch Pipeline        Streaming Pipeline
              |                       |
           Cloud SQL              Python Producer
              |                       |
       Dataflow (Beam)              Pub/Sub
              |                       |
        Cloud Storage          Dataflow (Beam)
          (Parquet)                   |
              |                   BigQuery
       Dataproc (PySpark)       (Streaming Bronze)
              |
       BigQuery Bronze
              |
       BigQuery Silver
              |
        BigQuery Gold
              |
      Analytical Datasets
```
Key Features

Batch ingestion using Apache Beam and Dataflow.

Incremental extraction using watermark metadata.

Distributed processing using PySpark and Dataproc.

Bronze–Silver–Gold analytical architecture in BigQuery.

Event-driven streaming using Pub/Sub and Dataflow.

Workflow orchestration using Cloud Composer.

Automated deployment using Cloud Build.

Technologies: Google Cloud, Python, Apache Airflow, Apache Beam, Dataflow, Dataproc, Cloud Storage, Pub/Sub, Cloud SQL, BigQuery.

[View Repository](https://github.com/ShouqSaadRu/GCP-Banking-Data-Platform)

## Power Bi Projects

### Finance Analysis Dashboard

An interactive financial analytics dashboard built using Power BI.

![Finance Analysis Demo](assets/power-bi/finance-analysis/demo.gif)

**Tools:** Power BI, DAX, Power Query
---

## Certifications

- Google Cloud Professional Data Engineer
- Databricks Certified Data Engineer Associate
- Certified Data Management Professional (CDMP)
- AI Application Engineering

---

## Let's Connect

- [LinkedIn](https://www.linkedin.com/in/shouq-alrumaiah)