# BookBazaar - Requirements

## 1. Background

BookBazaar is a 10-year-old online bookstore application developed using Java, Spring Boot and PostgreSQL.

Currently, all business functionalities are maintained within a single monolithic application and a single large PostgreSQL database.

As the original legacy source code is not available, this project implements a **greenfield microservices application** demonstrating the proposed target architecture — it is not a lift-and-shift of existing code.

## 2. Objective

Redesign the existing monolithic application into a Microservices Architecture to improve scalability, maintainability, reliability, fault isolation and independent deployment, while applying Domain-Driven Design and practical resiliency patterns.

## 3. Project Goals

- Build a functional end-to-end online bookstore application.
- Implement independently deployable microservices.
- Apply Domain-Driven Design principles.
- Implement database-per-service architecture.
- Demonstrate synchronous and asynchronous communication.
- Implement resiliency and distributed transaction patterns.
- Demonstrate payment service failure and automatic recovery.
- Provide a simple user interface for business demonstrations.
- Implement automated testing and CI/CD.
- Document all major architectural decisions.
- Ensure the application is easy to understand, maintain and extend.

## 4. Functional Requirements

| ID | Requirement |
|----|-------------|
| FR01 | User registration and authentication |
| FR02 | Product catalog, book search and browsing |
| FR03 | Shopping cart and checkout |
| FR04 | Inventory management |
| FR05 | Payment processing |
| FR06 | Order fulfillment and shipping |
| FR07 | Customer reviews and ratings |

Additional expected functionalities:

- Browse available books by title, author and category.
- Add, update and remove books from the shopping cart.
- Display book prices and available stock.
- Place an order.
- Reserve inventory during checkout.
- Process simulated payments.
- Track order and shipping status.
- Release reserved inventory when an order is definitively cancelled.
- Allow customers to review purchased and delivered books.

## 5. Non-Functional Requirements

| ID | Requirement | Target |
|----|-------------|--------|
| NFR01 | Total registered users | 10,000 |
| NFR02 | Concurrent users | 1,000 |
| NFR03 | Monthly orders | 2,500 |

The architecture is designed considering: Scalability, Availability, Reliability, Security, Maintainability, Observability, Fault isolation, Data consistency, Independent deployability and Extensibility.

> **Not yet finalized — requires stakeholder clarification:** specific SLAs, latency/throughput targets, RTO/RPO, and formal availability targets. The application must **not** be claimed to support 1,000 concurrent users unless validated through appropriate load testing (not performed in this MVP).

## 6. Technology Stack

| Component | Technology |
|---|---|
| Programming language | Java 21 |
| Backend framework | Spring Boot 3.x |
| Build tool | Maven |
| Architecture | Microservices |
| API Gateway | Spring Cloud Gateway |
| Synchronous communication | REST APIs |
| Asynchronous communication | Apache Kafka (KRaft mode) |
| Database | PostgreSQL |
| ORM | Spring Data JPA / Hibernate |
| Database migration | Flyway |
| API documentation | OpenAPI / Swagger |
| Security | Spring Security (JWT) |
| Resiliency | Resilience4j |
| Containerization | Docker |
| Local orchestration | Docker Compose |
| Frontend | React |
| Unit testing | JUnit 5 and Mockito |
| Integration testing | Testcontainers where practical |
| CI/CD | GitHub Actions |
| Version control | GitHub |
| Observability | Spring Boot Actuator and structured logging |
| IDE | IntelliJ IDEA |

See `docs/technology-selection.md` for justification and alternatives considered.

## 7. Microservice Architecture

| Microservice | Port | Responsibility |
|---|---:|---|
| API Gateway | 8080 | Centralized API entry point and routing |
| User Service | 8081 | Registration, authentication and customer management |
| Catalog Service | 8082 | Book catalog, categories and search |
| Cart Service | 8083 | Shopping cart management |
| Inventory Service | 8084 | Stock availability, reservation and release |
| Order Service | 8085 | Order creation and lifecycle management |
| Payment Service | 8086 | Simulated payment processing |
| Shipping Service | 8087 | Shipment creation and delivery tracking |
| Review Service | 8088 | Customer reviews and ratings |
| React Frontend | 5173 | Customer-facing application |

Each microservice has: independent Maven configuration, independent application configuration, clearly defined business responsibilities, independent database ownership, REST APIs where applicable, business service layer, repository layer, request/response DTOs, input validation, centralized exception handling, health endpoints, unit tests, Dockerfile and README. No microservice depends directly on another microservice's business implementation classes.

## 8. Domain-Driven Design

Bounded contexts: Customer Management, Product Catalog, Shopping Cart, Inventory Management, Order Management, Payment Management, Shipping and Fulfillment, Reviews and Ratings. See `docs/domain-design.md` for entities, value objects, aggregates, domain services, domain events and business invariants. DDD is applied pragmatically — avoiding unnecessary abstraction, excessive interfaces and overengineering for a small application.

## 9. Database Architecture

Database-per-service pattern. For local development, one PostgreSQL server hosts separate logical databases: `user_db`, `catalog_db`, `cart_db`, `inventory_db`, `order_db`, `payment_db`, `shipping_db`, `review_db`, each with separate credentials where practical.

Rules: each service owns its database; no cross-service database access; no cross-service joins or cross-database foreign keys; cross-service communication only via REST or Kafka; Flyway for migrations; sample catalog/inventory data provided; `BigDecimal` for money; timestamps stored in UTC. See `docs/database-design.md` for the advantages/limitations of sharing one physical PostgreSQL server and the polyglot persistence evaluation.

## 10. Microservice Communication

**Synchronous (REST)** — used for operations requiring an immediate response: authentication, catalog browsing/search, cart operations, inventory availability checks and reservation, order status retrieval. Connection/response timeouts are configured.

**Asynchronous (Kafka)** — used for business events and eventual consistency:

| Kafka Topic | Producer | Consumer |
|---|---|---|
| order-created | Order Service | Payment Service |
| payment-completed | Payment Service | Order Service |
| payment-failed | Payment Service | Order Service |
| order-confirmed | Order Service | Shipping Service |
| order-cancelled | Order Service | Inventory Service |
| order-delivered | Shipping Service | Order Service and Review Service |

`orderId` is used as the Kafka message key. Event metadata includes: `eventId`, `eventType`, `eventVersion`, `orderId`, `correlationId`, `timestamp`, `payload`. Event processing is idempotent to tolerate duplicate messages; Kafka is **not** assumed to guarantee exactly-once business processing across multiple databases. The transactional outbox pattern is documented in `docs/communication-design.md` and implemented where time permits (P2); otherwise the database-update/event-publish consistency gap is documented explicitly.

## 11. End-to-End Business Flow

1. Customer registers and logs in.
2. Customer browses the book catalog.
3. Customer adds books to the shopping cart.
4. Customer proceeds to checkout.
5. Order Service validates the checkout request and calculates/verifies prices using trusted server-side information.
6. Inventory Service reserves the required stock.
7. Order Service creates an order with `PAYMENT_PENDING` status.
8. Order Service publishes `order-created`.
9. Payment Service consumes the event.
10. Payment Service processes the simulated payment.
11. Payment Service publishes `payment-completed` or `payment-failed`.
12. Order Service updates the order status.
13. On success, Order Service publishes `order-confirmed`.
14. Shipping Service creates a shipment.
15. Customer tracks order and shipping status.
16. After delivery, the customer can submit a review.

Order statuses: `CREATED`, `PAYMENT_PENDING`, `CONFIRMED`, `PAYMENT_FAILED`, `CANCELLED`, `SHIPPED`, `DELIVERED`. Invalid or duplicate state transitions are prevented.

## 12. Resiliency and Design Patterns

Retry (Resilience4j, max 3 attempts incl. initial, 1s initial backoff, x2 multiplier, jitter, transient failures only), Circuit Breaker (CLOSED/OPEN/HALF_OPEN, no retry on open-circuit rejection), Timeout, Saga (event-driven choreography), Idempotency (orders, payments, reservations, shipments, Kafka consumption), API Gateway (routing only, no business logic), Dead Letter handling for Kafka after bounded retries. See `docs/resiliency-design.md` for full detail, including which layer owns retry responsibility (Feign/Resilience4j vs. Kafka consumer) to avoid uncontrolled multi-layer retries.

Payment idempotency: an idempotency key prevents duplicate charges; outcomes of unknown payment status are reconciled rather than blindly retried or immediately cancelled.

## 13. Payment Service Failure Demonstration

Configurable simulated payment scenarios (local development only): `SUCCESS`, `TEMPORARY_FAILURE`, `PERMANENT_FAILURE`, `TIMEOUT`, `UNKNOWN_OUTCOME`. Demonstrated scenarios:

1. **Normal payment** — order placed, payment succeeds, order confirmed, shipment created.
2. **Temporary payment failure** — payment initially fails, controlled retry triggers, payment succeeds, order confirmed without duplicate charging.
3. **Payment Service unavailable** — order remains `PAYMENT_PENDING`; Kafka retains the unprocessed event per its retention policy; processing resumes when the service recovers; other services keep functioning.
4. **Definitive payment failure** — payment fails permanently; order cancelled; reserved inventory released.
5. **Unknown payment outcome** — order remains pending; payment status reconciled; duplicate charging prevented.

No real payment gateway or credentials are used; failure simulation controls are restricted to local development profiles.

## 14. Security Requirements

Basic registration/authentication with secure password hashing; JWT-based authentication; `CUSTOMER` and `ADMIN` roles; authorization enforced on protected APIs; customers restricted to their own orders/carts; all incoming requests validated; client-provided prices/customer identifiers are never trusted without server-side validation; no secrets hardcoded or logged; `.env.example` provided with placeholders; real `.env` files excluded from Git. Known security limitations of this demonstration application are documented explicitly (see `docs/resiliency-design.md` and `docs/architecture.md`).

## 15. Frontend Requirements

A simple, professional React frontend with pages for login/registration, catalog, book details, cart, checkout, payment/order status, order history, shipping status, and reviews. All requests go through the API Gateway. The UI clearly reflects order status transitions (pending, processing, confirmed, failed, cancelled, shipped, delivered). Functionality is prioritized over visual polish.

## 16. Observability

Structured logs, correlation IDs propagated across service calls, order ID in business logs, Kafka event-processing logs, retry-attempt logs, circuit-breaker state-change logs, Spring Boot Actuator health endpoints, and basic operational metrics. No sensitive customer/payment data is logged. Future introduction of OpenTelemetry and centralized monitoring is documented as a proposed enhancement.

## 17. Testing Strategy

JUnit 5, Mockito, and Testcontainers-based integration testing where practical, covering successful operations, invalid input, insufficient inventory, duplicate requests, payment success/temporary failure/permanent failure/unknown outcome, inventory release on cancellation, Kafka event processing (including duplicates), authorization failures, and order state transitions. Sample API requests and an end-to-end smoke test are provided. Test results are reported only after actual execution — never assumed.

## 18. Docker and Infrastructure

Docker Compose provides PostgreSQL, Apache Kafka (KRaft mode), the API Gateway, all implemented microservices, and the React frontend (Kafka UI optional). Includes database/topic initialization, health checks, environment variables, persistent volumes, startup dependencies, and clear startup/shutdown instructions. Runs entirely locally without paid cloud services. Supports both (a) infrastructure in Docker with services run from IntelliJ, and (b) the complete application running via Docker Compose.

## 19. CI/CD

GitHub Actions workflows for Maven compilation, unit tests, integration tests where feasible, frontend build, and Docker image build validation, enabling automatic PR validation. No deployment to a paid cloud environment without explicit approval. A future Azure deployment approach (Azure Container Apps, Azure Database for PostgreSQL, a Kafka-compatible managed messaging service) is documented, not implemented.

## 20. Project Scope (MVP)

- Independent Spring Boot microservices
- Database-per-Service pattern
- REST-based synchronous communication
- Kafka-based asynchronous communication
- Payment failure handling
- API Gateway
- Basic user interface
- Docker-based local deployment
- CI/CD pipeline configuration

## 21. Constraints and Assumptions

- Initial implementation time: approximately 10 hours; this is an architecture training/learning project, prioritizing a working MVP over production-level completeness.
- Existing Java and Spring Boot knowledge will be reused.
- One PostgreSQL server with separate logical databases.
- Payment processing will be simulated; no real payment gateway integration.
- Initial deployment will be on a local machine via Docker Compose.
- No Kubernetes, Temporal, or service discovery in the initial MVP.
- No paid services, organizational credentials, proprietary code or confidential information.
- Production readiness, load testing and formal SLA/RTO/RPO targets are future activities — detailed performance and availability targets are not yet finalized and require stakeholder clarification.
- All eight microservices remain part of the target architecture; any functionality not completed within the time budget is documented as incomplete/future work rather than represented as done.

## 22. Implementation Priority

**P0 — Mandatory:** Architecture documentation, Docker infrastructure, Catalog Service, Inventory Service, Order Service, Payment Service, Kafka communication, checkout flow, Retry Pattern demonstration, payment failure handling, inventory compensation, basic testing.

**P1 — Next priority:** API Gateway, User Service, Cart Service, basic frontend, CI/CD workflow.

**P2 — Remaining scope:** Shipping Service, Review Service, advanced security, advanced observability, comprehensive integration testing, transactional outbox, load testing.
