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

Flight Operations Data Platform

An API-driven flight data engineering platform built using the OpenSky Network API, designed to collect, process, and transform aviation data through a Bronze–Silver–Gold architecture.

Architecture

flowchart TB
    API["OpenSky Network API<br/>Flights / States"]
    AIRFLOW["Apache Airflow<br/>Flights DAG / States DAG"]
    EXTRACT["Python API Extraction"]
    BRONZE["Bronze Layer<br/>Raw JSON"]
    SILVER["Silver Layer<br/>Cleaned & Transformed"]
    GOLD["Gold Layer<br/>Fact & Dimension Tables"]
    PG[("PostgreSQL")]
    PBI["Power BI<br/>Flight Operations Dashboards"]
    REF["Reference Data<br/>Airports / Countries / Airlines"]

    API --> EXTRACT
    AIRFLOW -. Orchestrates .-> EXTRACT
    AIRFLOW -. Schedules .-> SILVER
    EXTRACT --> BRONZE
    BRONZE --> SILVER
    SILVER --> GOLD
    REF --> GOLD
    GOLD --> PG
    PG --> PBI

    classDef source fill:#DCEBFA,stroke:#3977A8,color:#173B5E
    classDef processing fill:#DCEFE9,stroke:#39836C,color:#174B3D
    classDef storage fill:#E8E3F5,stroke:#7663A5,color:#392D5B
    classDef output fill:#FFF0D9,stroke:#C58B35,color:#664514

    class API,REF source
    class AIRFLOW,EXTRACT,BRONZE,SILVER,GOLD processing
    class PG storage
    class PBI output

Key Features

Automated API data ingestion.

Apache Airflow workflow orchestration.

Bronze–Silver–Gold data architecture.

Data cleaning and transformation.

Analytical fact and dimension modeling.

Flight operations dashboards.

Technologies: Python, Apache Airflow, PostgreSQL, Docker, SQL, OpenSky API, Power BI.

View Repository →

☁️ GCP Banking Data Platform

A cloud-based banking data engineering platform demonstrating batch ingestion, distributed processing, analytical modeling, and event-driven streaming using Google Cloud services.

Architecture

flowchart TB
    subgraph ORCH["Orchestration & Deployment"]
        COMPOSER["Cloud Composer<br/>Apache Airflow"]
        BUILD["Cloud Build"]
        BUILD -. Deploys DAGs & assets .-> COMPOSER
    end

    subgraph BATCH["Batch Data Pipeline"]
        SQL[("Cloud SQL<br/>MySQL")]
        DF["Dataflow<br/>Apache Beam"]
        GCS[("Cloud Storage<br/>Parquet")]
        DP["Dataproc<br/>PySpark"]
        BRONZE[("BigQuery<br/>Bronze")]
        SILVER["BigQuery SQL<br/>Silver"]
        GOLD[("BigQuery<br/>Gold")]

        SQL --> DF
        DF --> GCS
        GCS --> DP
        DP --> BRONZE
        BRONZE --> SILVER
        SILVER --> GOLD
    end

    subgraph STREAM["Streaming Data Pipeline"]
        PRODUCER["Python Transaction<br/>Producer"]
        PUBSUB["Pub/Sub"]
        SDF["Dataflow<br/>Apache Beam Streaming"]
        SBQ[("BigQuery<br/>Streaming Bronze")]

        PRODUCER --> PUBSUB
        PUBSUB --> SDF
        SDF --> SBQ
    end

    COMPOSER -. Orchestrates .-> DF
    COMPOSER -. Orchestrates .-> DP
    COMPOSER -. Orchestrates .-> SILVER
    COMPOSER -. Orchestrates .-> GOLD
    COMPOSER -. Launches .-> SDF

    classDef source fill:#DCEBFA,stroke:#3977A8,color:#173B5E
    classDef processing fill:#DCEFE9,stroke:#39836C,color:#174B3D
    classDef storage fill:#E8E3F5,stroke:#7663A5,color:#392D5B
    classDef orchestration fill:#FFF0D9,stroke:#C58B35,color:#664514

    class SQL,PRODUCER source
    class DF,DP,SDF,PUBSUB processing
    class GCS,BRONZE,SILVER,GOLD,SBQ storage
    class COMPOSER,BUILD orchestration

Key Features

Batch ingestion using Apache Beam and Dataflow.

Incremental extraction using watermark metadata.

Distributed processing using PySpark and Dataproc.

Bronze–Silver–Gold analytical architecture in BigQuery.

Event-driven streaming using Pub/Sub and Dataflow.

Workflow orchestration using Cloud Composer.

Automated deployment using Cloud Build.

Technologies: Google Cloud, Python, Apache Airflow, Apache Beam, Dataflow, Dataproc, Cloud Storage, Pub/Sub, Cloud SQL, BigQuery.

View Repository →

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
- Ai Application Engineering

---

## Let's Connect

- [LinkedIn](https://www.linkedin.com/in/shouq-alrumaiah)