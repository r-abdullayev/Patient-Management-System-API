# Patient Management System API

## About

Patient Management System API is a microservices-based backend for managing patient records, billing, and authentication in a healthcare context. The system is composed of independently deployable services communicating over REST and gRPC, with an API gateway handling request routing and an analytics service consuming domain events.

---

## Architecture

- **api-gateway** — routes incoming requests to the appropriate downstream service
- **authen-service** — handles user authentication and issues access tokens
- **patient-service** — manages patient records and core patient data
- **billing-service** — handles billing accounts, communicating with patient-service over gRPC
- **analytics-service** — consumes domain events for reporting and analytics

---

## Technologies

- Java, Spring Boot
- Spring Cloud Gateway
- PostgreSQL
- gRPC (inter-service communication)
- Docker
- Maven

---

## Features

- Service-to-service communication via gRPC between patient-service and billing-service
- Centralized request routing through an API gateway
- Token-based authentication via a dedicated auth service
- Event-driven analytics service for downstream reporting
- Independent, per-service Dockerfiles for containerized deployment
- Modular, service-oriented codebase with clear domain boundaries

---

## How to Run Locally

### 1. Clone the repository

```
git clone https://github.com/r-abdullayev/Patient-Management-System-API.git
cd Patient-Management-System-API
```

### 2. Set environment variables

Each service reads its own configuration. Set the following per service, either via `.env` files or `application.yml`:

```
SPRING_DATASOURCE_URL=jdbc:postgresql://<host>:<port>/<database>
SPRING_DATASOURCE_USERNAME=<db_username>
SPRING_DATASOURCE_PASSWORD=<db_password>

JWT_SECRET=<jwt_secret_key>

GRPC_BILLING_SERVICE_HOST=<billing_service_host>
GRPC_BILLING_SERVICE_PORT=<billing_service_port>
```

### 3. Build each service

From each service directory:

```
./mvnw clean install
```

### 4. Run with Docker

From each service directory:

```
docker build -t <service-name> .
docker run --env-file .env -p <host_port>:<container_port> <service-name>
```

### 5. Access the services

Once running, requests are routed through the API gateway:

```
http://localhost:8080
```

---

## Author

Ramazan Abdullayev  
GitHub: https://github.com/r-abdullayev  
Telegram: https://t.me/ramazan_abdullayev  
LinkedIn: https://www.linkedin.com/in/ramazanabdu11ayev
