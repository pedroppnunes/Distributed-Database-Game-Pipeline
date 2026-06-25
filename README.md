# Distributed Cloud Database Game Pipeline (University Project)

![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker)
![PHP](https://img.shields.io/badge/PHP-7.4%2B-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Databases](https://img.shields.io/badge/Databases-MongoDB%20%7C%20MySQL%20%7C%20Cloud%20SQL-47A248?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

> **University Project**: Information Systems Integration & Databases (PISID) course. Collaborative engineering milestone focused on enterprise database synchronization, heterogeneous message queues, and cloud data replication.

## 📌 Executive Summary

This repository contains a full-stack **Distributed Database Integration Architecture** connecting an interactive web game (`Maze/`, `web/`) to Google Cloud SQL. 

The primary engineering goal is demonstrating interoperability across disparate database engines: routing transactional game telemetry through an asynchronous local **MongoDB** document store, transforming and synchronizing records into a relational **MySQL** database, and replicating state up to a remote **Cloud SQL** instance.

---

## 🚀 Key Technical Highlights

- **Multi-Tier Database Pipeline**:
  - **Ingestion**: PHP microservices capture real-time maze game events and log high-throughput JSON documents to MongoDB.
  - **Transformation & Routing (`scripts/`)**: Background daemon scripts audit MongoDB document queues, extract message payloads, format SQL statements, and commit transactions to MySQL.
  - **Cloud Sync**: Replicating relational tables (`sql/message.txt`) to external cloud storage providers.
- **Containerized Infrastructure (`docker-compose.yaml`)**: Fully orchestrated local staging environment spinning up web servers (`Dockerfile.php`), database daemons, and networking bridges.

---

## 🛠️ Repository Structure

```text
├── Maze/                 # Interactive game client codebase
├── graficos/             # Visualized data metrics and pipeline benchmarks
├── scripts/              # Synchronization daemons (Mongo -> MySQL -> Cloud)
├── sql/                  # Relational table DDL schemas (message.txt)
├── web/                  # PHP backend ingestion endpoints
├── docker-compose.yaml   # Infrastructure orchestration manifest
└── Dockerfile.php        # PHP runtime container build instructions
```

---

## 💻 Setup & Deployment

### 1. Launch Staging Infrastructure

Start the container stack using Docker Compose:

```bash
docker-compose up -d --build
```

### 2. Database Initialization (Original Notes)

1. Create a MySQL database configured with `utf32_general_ci` collation.
2. Execute the DDL schema script located in `sql/message.txt` to initialize target relational tables.
