# 🏥 Patient Management System

A production-ready **Patient Management System** built with a microservices architecture using Java Spring Boot, deployed on AWS. This project demonstrates real-world backend engineering patterns including inter-service communication via gRPC, event-driven messaging with Kafka, API gateway routing, and infrastructure-as-code with LocalStack.

---

## 📐 Architecture Overview

```
Client
  └── API Gateway (Spring Cloud Gateway)
        ├── Patient Service      (REST API → PostgreSQL)
        ├── Billing Service      (gRPC Server)
        └── Analytics Service    (Kafka Consumer)

Infrastructure:
  Kafka (Event Streaming) ─── LocalStack (AWS Emulation)
```

---

## 🧩 Microservices

| Service | Description | Port |
|---|---|---|
| `api-gateway` | Routes incoming HTTP requests to appropriate services | `4504` |
| `patient-service` | Handles CRUD operations for patient data | `4505` |
| `billing-service` | Manages billing accounts via gRPC | `9001` |
| `analytics-service` | Consumes Kafka events for analytics | — |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 3.x |
| API Communication | REST (HTTP), gRPC (Protobuf) |
| Event Streaming | Apache Kafka |
| Database | PostgreSQL |
| ORM | Spring Data JPA |
| Cloud Emulation | LocalStack (AWS) |
| Infrastructure | AWS (ECS, ECR, RDS, MSK, VPC) |
| Containerization | Docker / Docker Compose |
| Build Tool | Maven |

---

## 📁 Project Structure

```
patient-management/
├── api-gateway/
│   └── src/
├── patient-service/
│   └── src/
│       ├── controller/
│       ├── service/
│       ├── repository/
│       ├── mapper/
│       ├── dto/
│       └── exception/
├── billing-service/
│   └── src/
├── analytics-service/
│   └── src/
├── infrastructure/          # LocalStack / AWS CDK configs
├── proto/                   # Protobuf definitions
└── docker-compose.yml
```

---

## 🚀 Getting Started

### Prerequisites

- Java 21+
- Maven 3.8+
- Docker & Docker Compose
- AWS CLI (for LocalStack)

### Run Locally

**1. Clone the repository**

```bash
git clone https://github.com/NILAVABEPARI/PatientManagementService.git
cd PatientManagementService
```

**2. Start infrastructure (Kafka, PostgreSQL, LocalStack)**

```bash
docker-compose up -d
```

**3. Build all services**

```bash
mvn clean install
```

**4. Run each service**

```bash
# In separate terminals:
cd patient-service   && mvn spring-boot:run
cd billing-service   && mvn spring-boot:run
cd analytics-service && mvn spring-boot:run
cd api-gateway       && mvn spring-boot:run
```

The API Gateway will be available at `http://localhost:4504`

---

## 📡 API Endpoints

All requests go through the **API Gateway** at `http://localhost:4504`.

### Patients

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/patients` | Get all patients |
| `GET` | `/api/patients/{id}` | Get patient by ID |
| `POST` | `/api/patients` | Create a new patient |
| `PUT` | `/api/patients/{id}` | Update a patient |
| `DELETE` | `/api/patients/{id}` | Delete a patient |

### Sample Request — Create Patient

```json
POST /api/patients
{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "address": "123 Main St",
  "dateOfBirth": "1990-01-15"
}
```

---

## ⚙️ Inter-Service Communication

### gRPC — Patient ↔ Billing Service

When a new patient is created, the `patient-service` makes a **gRPC call** to the `billing-service` to create a corresponding billing account. Communication is defined via `.proto` files and compiled to Java stubs.

### Kafka — Event Streaming to Analytics

Patient creation events are published to a Kafka topic (`patient-events`). The `analytics-service` consumes these events asynchronously for processing and analytics.

---

## 🌐 AWS Deployment

The system is designed to be deployed on AWS using the following services:

| AWS Service | Usage |
|---|---|
| ECS (Fargate) | Running microservice containers |
| ECR | Docker image registry |
| RDS (PostgreSQL) | Managed database |
| MSK | Managed Kafka |
| API Gateway | Public-facing routing |
| VPC | Network isolation |

**LocalStack** is used to emulate AWS services locally during development.

---
<!-- 
## 🤝 Credits

Built by following the tutorial series **"Build & Deploy a Production-Ready Patient Management System with Microservices"** by [Chris Blakely](https://www.youtube.com/@ChrisBlakely).

--- -->

## 📄 License

This project is for educational purposes. Feel free to use it as a reference for learning microservices architecture with Java Spring Boot.
