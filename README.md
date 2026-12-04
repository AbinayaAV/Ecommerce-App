E-Commerce SpringBoot application

A Spring Boot microservices backend for an e-commerce store featuring four business services, Spring Cloud infrastructure, OAuth2/JWT security with Keycloak, event-driven messaging with Kafka, and an observability stack.

#Architecture
```mermaid
flowchart LR
Client["Client"] --> Gateway["API Gateway (:8080)"]
Gateway --- Keycloak["Keycloak (OAuth2 / JWT)"]
Gateway --- Redis["Redis (Rate Limiting)"]

    Gateway --> UserSvc["User Service"]
    Gateway --> ProductSvc["Product Service"]
    Gateway --> OrderSvc["Order Service"]

    UserSvc --- Mongo["MongoDB"]
    ProductSvc --- PgProduct["PostgreSQL"]
    OrderSvc --- PgOrder["PostgreSQL"]

    OrderSvc --> Kafka["Kafka"] --> NotifSvc["Notification Service"]

    Eureka["Eureka (Service Discovery)"] -.-> Gateway
    Eureka -.-> UserSvc
    Eureka -.-> ProductSvc
    Eureka -.-> OrderSvc
    Eureka -.-> NotifSvc
    Config["Config Server"] -.-> Gateway
    Config -.-> UserSvc
    Config -.-> ProductSvc
    Config -.-> OrderSvc
    Config -.-> NotifSvc
```

   Eureka (service discovery)  ·  Config Server (central configuration)
Services
Service	Type	Purpose
user	Business	User profiles and Keycloak user management (MongoDB)
product	Business	Product catalogue, CRUD, and search (PostgreSQL)
order	Business	Cart and order placement; publishes order events (PostgreSQL)
notification	Business	Consumes order events from Kafka
gateway	Infrastructure	Single entry point, JWT validation, routing, rate limiting, circuit breakers
eureka	Infrastructure	Service discovery
configserver	Infrastructure	Centralised configuration for all services
Key Features
Database per service: PostgreSQL for product and order; MongoDB for user.

Security: OAuth2/JWT via Keycloak, validated at the API Gateway with client roles mapped to Spring Security authorities.

Resilience: Resilience4j circuit breakers, retries, and rate limiters on service calls, plus Redis-backed rate limiting at the gateway.

Event-driven messaging: order publishes OrderCreated events to Kafka via Spring Cloud Stream; notification consumes them.

Observability: Micrometer metrics in Prometheus and Grafana, distributed tracing with Zipkin, and centralized logs in Loki.

Tech Stack
Java 21 · Spring Boot · Spring Cloud (Gateway, Eureka, Config Server, Stream, Bus) · Spring Security · Spring Data JPA · Keycloak · Resilience4j · PostgreSQL · MongoDB · Redis · Kafka · RabbitMQ · Docker · Docker Compose · Maven · Micrometer · Prometheus · Grafana · Zipkin · Loki

Getting Started
Prerequisites
Java 21

Docker and Docker Compose

1. Start Infrastructure
Bash
cd deploy/docker
docker compose up -d
2. Start Services (in order)
Run from each service directory:

Bash
./mvnw spring-boot:run   # 1. configserver
./mvnw spring-boot:run   # 2. eureka
./mvnw spring-boot:run   # 3. user, product, order, notification
./mvnw spring-boot:run   # 4. gateway
Useful Local URLs
Tool	URL
API Gateway	http://localhost:8080
Eureka Dashboard	http://localhost:8761
Config Server	http://localhost:8888
Keycloak	http://localhost:8443
Zipkin	http://localhost:9411
Prometheus	http://localhost:9090
Grafana	http://localhost:3000
RabbitMQ UI	http://localhost:15672
API Overview
All requests route through the API Gateway and require a valid JWT. A Postman collection is included in the root directory.

Endpoint	Description
/api/users/**	User profiles
/api/products/**	Product CRUD and search (/search)
/api/cart/**	Cart management
/api/orders/**	Order placement