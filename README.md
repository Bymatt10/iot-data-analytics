# IoT Data Analytics & Management

Este proyecto demuestra una arquitectura para ingesta masiva de datos (IoT) y análisis en tiempo real.

## Stack Tecnológico 🛠️
- **Java 17 & Spring Boot 3**
- **Apache Kafka**: Para streaming de eventos y desacoplamiento.
- **Redis**: Caché de alta velocidad para datos en tiempo real.
- **AWS Athena**: (Simulado) Para consultas analíticas sobre grandes volúmenes de datos.
- **Docker**: Contenerización de servicios.

## Arquitectura 🏗️

```mermaid
graph LR
    Sensor[IoT Sensor] -->|HTTP/MQTT| Gateway[API Ingestion]
    Gateway -->|Produces| Kafka[Kafka Topic: sensor-data]
    Kafka -->|Consumes| Analytics[Analytics Service]
    Analytics -->|Writes Hot Data| Redis[(Redis Cache)]
    Analytics -->|Writes Cold Data| S3[(AWS S3 / Data Lake)]
```

## Ejecución Local
```bash
docker-compose up -d
./mvnw spring-boot:run
```
