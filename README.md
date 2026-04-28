# SmartDelivery

SmartDelivery is a microservices-based delivery management platform built with Spring Boot. It includes user authentication, order processing, notification delivery, service discovery, and centralized API routing.

## Overview

The system is split into independent services that communicate through HTTP and RabbitMQ. Eureka provides service registration/discovery, and API Gateway is the public entry point.

Main capabilities:
- JWT-based authentication and authorization
- User profile and role management
- Order creation and retrieval
- Asynchronous notifications through RabbitMQ
- Local containerized startup using Docker Compose

## Architecture

```text
Client
  |
API Gateway (8080)
  |
  +-- Auth Service (8762)
  +-- User Service (8763)
  +-- Order Service (8765) ----+
  +-- Notification Service (8764)
  |
Eureka Server (8761)

Order Service <----> RabbitMQ <----> Notification Service
Services <----> PostgreSQL
```

## Services

| Service | Port | Responsibility |
|---------|------|----------------|
| API Gateway | 8080 | Routing and token validation |
| Eureka Server | 8761 | Service registry and discovery |
| Auth Service | 8762 | Registration, login, JWT issuing |
| User Service | 8763 | User profiles and roles |
| Notification Service | 8764 | Notification processing and history |
| Order Service | 8765 | Order management and event publishing |

## Technology Stack

- Java 17
- Spring Boot 3.4
- Spring Cloud (Gateway, Eureka)
- Spring Security + JWT
- Spring Data JPA + PostgreSQL
- RabbitMQ
- Maven
- Docker / Docker Compose

## Project Structure

```text
SmartDelivery/
  api-gateway/
  auth-service/
  eureka-service/
  notification-service/
  order-service/
  user-service/
  docs/
  pom.xml
  docker-compose.yml
```

## Quick Start

### Prerequisites

- Java 17 or higher
- Maven 3.8 or higher
- Docker and Docker Compose

### 1) Clone repository

```bash
git clone https://github.com/your-username/SmartDelivery.git
cd SmartDelivery
```

### 2) Build project

```bash
mvn clean install -DskipTests
```

### 3) Start infrastructure

```bash
docker-compose up -d postgres rabbitmq
```

### 4) Start microservices

Run services in separate terminals in this order:

```bash
cd eureka-service && mvn spring-boot:run
cd api-gateway && mvn spring-boot:run
cd auth-service && mvn spring-boot:run
cd user-service && mvn spring-boot:run
cd order-service && mvn spring-boot:run
cd notification-service && mvn spring-boot:run
```

### 5) Verify startup

- Eureka dashboard: `http://localhost:8761`
- API gateway: `http://localhost:8080`
- RabbitMQ management: `http://localhost:15672`

## Configuration

Use environment variables for local and production setup.

Example `.env` file:

```env
DB_HOST=localhost
DB_PORT=5433
DB_NAME=SmartDelivery
DB_USERNAME=postgres
DB_PASSWORD=change-me

JWT_SECRET=change-me
JWT_LIFETIME=10m

RABBITMQ_HOST=localhost
RABBITMQ_PORT=5672
RABBITMQ_USERNAME=guest
RABBITMQ_PASSWORD=guest
```

Each microservice also has service-specific options in its own `application.yml`.

## API Examples

```bash
# Register
curl -X POST http://localhost:8080/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser","password":"password123","role":"USER"}'

# Login
curl -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser","password":"password123"}'

# Create order
curl -X POST http://localhost:8080/orders/create \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{"product":"Laptop","quantity":1,"price":999.99,"customerName":"John Doe"}'
```

## Docker Usage

```bash
docker-compose up -d
docker-compose ps
docker-compose logs -f
```

## Testing

```bash
mvn test
```

## Documentation

- `QUICK_START.md`
- `PROJECT_INFO.md`
- `docs/architecture.md`
- `docs/api-documentation.md`
- `docs/deployment.md`

## Contributing

1. Create a branch from `main`.
2. Commit in small logical increments.
3. Open a pull request with clear description and test notes.
