<div align="center">
  <img src="https://capsules-render.vercel.app/api?type=waving&color=timeGradient&height=250&section=header&text=Hi%20there,%20I'm%20Nguyen%20Subin%20👋&fontSize=50&fontAlignY=35&desc=Data%20Engineer%20Intern%20|%20Building%20Batch%20&%20Streaming%20Data%20Platforms&descAlignY=55&descSize=20" alt="Subin's Header"/>
</div>

<h3 align="center">Data Engineer Intern | Batch • Streaming • Cloud</h3>

<br/>

### 👨‍💻 About Me
- 🎓 **Education:** Third-year Information Technology student at the University of Transport and Communications (UTC2), Ho Chi Minh City, specializing in Data Engineering.
- 🚀 **Mission:** Passionate about designing scalable, reliable batch & streaming data platforms using modern cloud technologies and event-driven architectures.
- ☁️ **Focus Area:** Data Infrastructure, Distributed Systems, Event Streaming, and Cloud Analytics.
- 📫 **Reach me at:** **nguyensubins1@gmail.com**

<br/>

### 💡 Why Data Engineering?
> *"I enjoy building reliable data platforms that transform raw, messy events into clean, trusted analytical datasets to drive decisions."*

My core technical interests include:
- **ETL / ELT Pipeline Design** (Multi-Cloud AWS & GCP)
- **Event Streaming & System Reliability** (Kafka, DLQ, Retries)
- **Lakehouse Architectures** (Medallion, Storage Optimization)
- **Data Quality & Observability** (dbt Validation, Prometheus Alerting)

<br/>

### 🏗️ System Architectures

Dưới đây là mô hình kiến trúc của các hệ thống Batch và Streaming tiêu biểu tôi đã thiết kế và triển khai:

```mermaid
graph TD
    subgraph Batch_Platform [Batch Pipeline: Multi-Cloud Crypto Platform]
        API_CG[CoinGecko / Reddit APIs] -->|Ingest via Python| S3_B[AWS S3 / GCS: Bronze JSONL]
        S3_B -->|Convert to Parquet / Partition Projection| ATH[AWS Athena / Glue Catalog]
        ATH -->|ELT Transformation| DBT[dbt / BigQuery: Silver & Gold]
        DBT -->|Serve Insights| SL[Streamlit / Looker Studio]
    end

    subgraph Streaming_Platform [Streaming Pipeline: Facebook Event Platform]
        FB[Facebook Graph API / Webhook] -->|Ingest Events| WH[Webhook Service]
        WH -->|Produce Raw Events| KFK[Apache Kafka Broker]
        KFK -->|Consume & AI Modulate| CORE[Core Service & Gemini AI]
        CORE -->|Idempotency Validation| SQL[(SQL Server)]
        CORE -->|Produce Commands| KFK
        KFK -->|Consume Replies| BE[Backend API & Auto-Reply]
        BE -->|If Failed| KFK
        KFK -->|Retry & DLQ Routing| RETRY[Retry Service: DLQ]
        RETRY -->|Alerting| PROM[Prometheus / Alertmanager]
    end
```

<br/>

### 🚀 Featured Projects

#### 📈 Production Crypto Platform
* **Tech Stack:** `Apache Airflow` | `dbt` | `GCP (GCS, BigQuery)` | `AWS (S3, Athena, Glue)` | `Streamlit` | `Python (PyArrow)`
* **Description:** Designed and implemented a 3-tier Medallion Architecture (Bronze -> Silver -> Gold) syncing data across AWS and GCP storage.
* **Key Results:**
  - Converted raw JSONL to partitioned, Snappy-compressed Parquet, reducing AWS Athena query costs by **85%** and storage size by **70%**.
  - Achieved dashboard load times under 2 seconds on Streamlit using PyAthena connection with asynchronous session state caching.
  - Implemented automated data quality validation using dbt schema tests and custom validation checks to catch and alert on pipeline anomalies.

#### 📨 Event-Driven Platform
* **Tech Stack:** `Apache Kafka` | `Docker` | `C#` | `Prometheus` | `Alertmanager` | `Google Gemini API`
* **Description:** Designed an event-driven architecture using Apache Kafka and Docker Compose to ingest and process real-time Facebook Webhook event streams.
* **Key Results:**
  - Built a resilient streaming pipeline with Exponential Backoff retries, Dead Letter Queue (DLQ), and idempotent message processing to prevent duplicate event handling.
  - Implemented real-time monitoring using Prometheus, Kafka Exporter, and Alertmanager to track consumer lag and automatically alert on failed messages.
  - Integrated Gemini API inside the streaming message flow for automated text classification and sentiment-based comment moderation.

#### 📰 Fake News Pipeline
* **Tech Stack:** `PySpark` | `DVC (Data Version Control)` | `Reddit API Crawler` | `Docker`
* **Description:** Built a reproducible data processing pipeline for multimodal scientific research datasets.
* **Key Results:**
  - Developed an automated Reddit crawler featuring exponential backoff and rate-limit handling to gather **100k+** records.
  - Processed and structured **10GB+** of multimodal (text & images) data streams using PySpark.
  - Optimized PySpark DataFrame operations by managing partition sizes and preventing expensive shuffle operations during text-to-image metadata joins.

<br/>

### 🛠️ Technical Skills

- 💻 **Languages:** Python | SQL | C#
- ⚙️ **Data Engineering:** Airflow | Kafka | Spark | dbt | Pandas | Storage Optimization (Parquet, PyArrow)
- ☁️ **Cloud & DevOps:** AWS | GCP | Docker | Docker Compose
- 🗄️ **Storage & DBs:** BigQuery | Athena | PostgreSQL | SQL Server
- 🚨 **Monitoring:** Prometheus | Alertmanager
- 🔄 **Workflows:** Git | GitHub Actions | DVC

<br/>

### 🌱 Currently Learning
- ❄️ **Data Lakehouse:** Apache Iceberg
- 🌊 **Stream Processing:** Apache Flink
- 🏗️ **Infrastructure as Code:** Terraform
- ☸️ **Container Orchestration:** Kubernetes

<br/>

<div align="center">
  <h3>🤝 Let's connect and build something scalable!</h3>
  <p>
    <a href="https://linkedin.com/in/nguyensubin"><b>LinkedIn</b></a> • 
    <a href="mailto:nguyensubins1@gmail.com"><b>Email</b></a>
  </p>
</div>
