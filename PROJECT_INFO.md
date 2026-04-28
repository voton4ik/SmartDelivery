# SmartDelivery - Project Information

## Project Overview

SmartDelivery is a multi-module microservices project focused on delivery/order workflows. It demonstrates common production architecture patterns using Spring Boot and Spring Cloud.

## Architecture Highlights

- Microservices separation by domain responsibility
- Service discovery with Eureka
- API Gateway for centralized routing
- JWT-based authentication flow
- Asynchronous communication via RabbitMQ
- PostgreSQL persistence with Spring Data JPA

## Services

| Service | Port | Responsibility |
|---------|------|----------------|
| Eureka Server | 8761 | Service registry and discovery |
| API Gateway | 8080 | Request routing and auth forwarding |
| Auth Service | 8762 | Registration, login, token issuing |
| User Service | 8763 | User profiles and role management |
| Notification Service | 8764 | Notification processing and history |
| Order Service | 8765 | Order lifecycle and business logic |

## Technology Stack

- Java 17
- Spring Boot 3.4
- Spring Cloud (Gateway, Eureka)
- Spring Security + JWT
- Spring Data JPA + PostgreSQL
- RabbitMQ
- Maven
- Docker / Docker Compose

## Key Features

- User authentication and authorization
- Role-based endpoint protection
- Order creation and retrieval
- Event-driven notification flow
- Containerized local deployment

## Scalability and Reliability Notes

- Services are stateless and can be scaled horizontally
- RabbitMQ decouples order and notification processing
- Gateway provides centralized request entry
- Service discovery enables dynamic service instances

## Testing and Quality

- Unit/integration test modules in each service
- Maven multi-module build
- Standardized project structure and configuration files

## Deployment Options

- Local service-by-service startup with Maven
- Full local stack with Docker Compose
- Production-style setup documented in `docs/deployment.md`

## Documentation Index

- `README.md`: full setup and usage
- `QUICK_START.md`: short startup instructions
- `docs/architecture.md`: architecture details
- `docs/api-documentation.md`: API contracts and examples
- `docs/deployment.md`: deployment guidance
