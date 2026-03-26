# Architecture Documentation

This platform simulates a real-time IoT data pipeline using microservices.

## Components

### 1. Sensor Service
Simulates IoT devices generating telemetry.

### 2. Broker Service
Kafka acts as the ingestion layer for real-time messages.

### 3. Spark Streaming
Processes data in real time using PySpark Structured Streaming.

### 4. Storage Layer
Processed data is stored in Parquet/Delta format.

### 5. API Service
Exposes processed data through REST endpoints.

### 6. Streamlit Dashboard
Visualizes real-time metrics and system status.

## Data Flow

