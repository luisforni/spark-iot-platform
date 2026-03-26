# Spark IoT Platform

A modular real-time IoT data processing platform built with microservices.  
This monorepo orchestrates all services using Git submodules and Docker Compose.

## 📦 Architecture Overview

```text
sensor-service → broker-service → spark-streaming → storage → api-service → streamlit-dashboard
```

Each service lives in its own repository and is included here as a Git submodule.

## 📁 Repository Structure

```text
spark-iot-platform/
│
├── services/
│   ├── sensor-service/          (submodule)
│   ├── broker-service/          (submodule)
│   ├── spark-streaming/         (submodule)
│   ├── api-service/             (submodule)
│   └── streamlit-dashboard/     (submodule)
│
├── docker/
│   ├── docker-compose.yml
│   └── configs/
│
├── docs/
│   ├── arquitectura.md
│   ├── diagrama.png
│   └── presentacion.md
│
└── README.md
```


## 🚀 Running the Platform

```bash
docker-compose -f docker/docker-compose.yml up --build
```

🔗 Submodules
To initialize submodules:

```bash
git submodule update --init --recursive
```

To pull updates:

```bash
git submodule update --remote
```