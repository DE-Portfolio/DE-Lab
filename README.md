# DE-Lab 🧪

A fully Dockerized local development environment for Data Engineering workflows. Spin up a complete data stack — ingestion, storage, processing, orchestration, and observability — with a single command.

---

## 🏗️ Stack Overview

| Service | Image | Purpose |
|---|---|---|
| **PostgreSQL** | `postgres:15` | Relational database / Airflow metadata store |
| **MinIO** | `quay.io/minio/minio:latest` | S3-compatible object storage (data lake) |
| **Redis** | `redis:7-alpine` | Caching & message brokering |
| **Kafka** | `apache/kafka:3.7.0` | Event streaming (KRaft mode — no Zookeeper) |
| **Spark** | `bitnami/spark:3.5` | Distributed data processing |
| **Airflow** | `apache/airflow:2.8.1` | Workflow orchestration |
| **Jupyter** | `quay.io/jupyter/pyspark-notebook:latest` | Interactive notebooks with PySpark |
| **Metabase** | `metabase/metabase:latest` | BI dashboards & data exploration |
| **OTel Collector** | `otel/opentelemetry-collector-contrib:latest` | Observability — metrics, traces & logs → SigNoz |

---

## 📋 Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (v24+) or Docker Engine + Compose plugin
- At least **8 GB RAM** allocated to Docker (16 GB recommended for full stack)

---

## 🚀 Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/DE-Portfolio/DE-Lab.git
cd DE-Lab
```

### 2. Configure environment variables

```bash
cp .env.example .env
```

Edit `.env` and set secure values for passwords and tokens before proceeding.

### 3. Start all services

```bash
docker compose up -d
```

### 4. Verify all containers are healthy

```bash
docker compose ps
```

---

## 🌐 Service URLs

| Service | URL | Default Credentials |
|---|---|---|
| **Airflow UI** | http://localhost:8088 | `admin` / `admin` |
| **Spark UI** | http://localhost:8085 | — |
| **Jupyter Lab** | http://localhost:8888 | Token: `delab` |
| **Metabase** | http://localhost:3032 | Set on first login |
| **MinIO Console** | http://localhost:9001 | `minio` / `miniopass` |
| **MinIO API** | http://localhost:9000 | — |
| **PostgreSQL** | `localhost:5432` | `deuser` / `dbpass` |
| **Redis** | `localhost:6379` | — |
| **Kafka Broker** | `localhost:9092` | — |

> All default values are defined in `.env.example`. Override them in your `.env` file.

---

## ⚙️ Configuration

### Environment Variables (`.env`)

| Variable | Default | Description |
|---|---|---|
| `POSTGRES_USER` | `deuser` | PostgreSQL username |
| `POSTGRES_PASSWORD` | `dbpass` | PostgreSQL password |
| `POSTGRES_DB` | `de_lab_db` | Default database name |
| `POSTGRES_PORT` | `5432` | Host-mapped port |
| `MINIO_ROOT_USER` | `minio` | MinIO admin username |
| `MINIO_ROOT_PASSWORD` | `miniopass` | MinIO admin password |
| `MINIO_API_PORT` | `9000` | MinIO S3 API port |
| `MINIO_CONSOLE_PORT` | `9001` | MinIO web console port |
| `REDIS_PORT` | `6379` | Redis port |
| `KAFKA_BROKER_PORT` | `9092` | Kafka external broker port |
| `KAFKA_NODE_ID` | `1` | Kafka KRaft node ID |
| `SPARK_UI_PORT` | `8085` | Spark master UI port |
| `AIRFLOW_UI_PORT` | `8088` | Airflow webserver port |
| `JUPYTER_PORT` | `8888` | JupyterLab port |
| `JUPYTER_TOKEN` | `delab` | JupyterLab access token |
| `METABASE_PORT` | `3032` | Metabase UI port |
| `AIRFLOW_ADMIN_USER` | `admin` | Airflow admin username |
| `AIRFLOW_ADMIN_PASSWORD` | `admin` | Airflow admin password |

---

## 📡 Observability (OpenTelemetry)

The OTel Collector is pre-configured to collect and forward telemetry to [SigNoz](https://signoz.io/) (expected to be running as a separate stack on the host).

**What it collects:**
- **Host metrics** — CPU, memory, disk, network (every 30s)
- **Docker container metrics** — via Docker socket
- **OTLP traces & logs** — from instrumented Python pipelines

**Ingestion endpoints (from the host):**

| Protocol | Endpoint | Use |
|---|---|---|
| gRPC | `localhost:4317` | Python pipelines (`opentelemetry-sdk`) |
| HTTP | `localhost:4318` | HTTP-based OTLP clients |
| Prometheus | `localhost:8888` | Collector self-metrics |

**Sending traces from Python:**

```python
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

exporter = OTLPSpanExporter(endpoint="http://localhost:4317", insecure=True)
```

---

## 📁 Project Structure

```
DE-Lab/
├── docker-compose.yml          # All service definitions
├── otel-collector-config.yaml  # OpenTelemetry Collector pipeline config
├── .env.example                # Environment variable template
├── .env                        # Your local config (git-ignored)
└── README.md
```

---

## 🛠️ Useful Commands

```bash
# Start all services in the background
docker compose up -d

# Stop all services (preserves volumes)
docker compose down

# Stop and remove all volumes (full reset)
docker compose down -v

# View logs for a specific service
docker compose logs -f airflow

# Restart a single service
docker compose restart kafka

# Check resource usage
docker stats
```

---

## 🔧 Notes

- **Kafka** runs in **KRaft mode** (no Zookeeper). It exposes two listeners:
  - `PLAINTEXT://localhost:9092` — for host access
  - `PLAINTEXT_INTERNAL://de_kafka:29092` — for container-to-container communication
- **Airflow** runs in `standalone` mode (webserver + scheduler in one container), suitable for local development only.
- **Jupyter** uses the `pyspark-notebook` image, which includes PySpark pre-configured to work with the Spark master at `de_spark:7077`.
- All services communicate over the isolated `de_network` bridge network.

---

## 📄 License

[Apache 2.0](LICENSE)
