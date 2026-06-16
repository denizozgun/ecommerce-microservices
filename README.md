
 
## 📦 Project Structure
 
```
core/
├── auth-service/           # Authentication and user management
├── inventory-service/      # Product and stock management
├── notification-service/   # Notification service (gRPC)
├── parent/                 # Shared dependencies and configurations
└── compose/                # Docker Compose files
```
 
---
 
## ⚙️ Technologies Used
 
- Java 21
- Spring Boot 3
- PostgreSQL
- Redis
- gRPC
- Docker
- Flyway
- JWT Authentication
---
 
## 🏗️ Microservices
 
| Service | Description | Technologies |
| :--- | :--- | :--- |
| **auth-service** | User registration, login, JWT validation | Spring Security, JWT, gRPC Client |
| **inventory-service** | Product creation, listing, stock management | PostgreSQL, Redis, gRPC Client |
| **notification-service** | Notification delivery (orders, registration, etc.) | gRPC Server |


> **gRPC Flow:** `auth-service` and `inventory-service` connect to `notification-service` (gRPC server) as gRPC clients. This connection triggers notifications on user registration and stock/order events.
 
---
 
## 🛠️ Getting Started
 
### Requirements
- Java 21
- Maven 
- Docker & Docker Compose
### Run
```bash
docker-compose up --build
```
Alternatively:
```bash
cd auth-service
./mvnw spring-boot:run
```
 
---
 
## 📢 Features
- Microservice-based architecture
- Each service scales independently
- High-performance communication via gRPC
- Fast data access with Redis
- Secure authentication with JWT
- Automated database migrations with Flyway
- Easy orchestration with Docker
---
