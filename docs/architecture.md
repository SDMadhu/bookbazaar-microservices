# BookBazaar - Architecture Overview

## 1. Purpose

This document describes the target microservices architecture for BookBazaar: an architecture-training greenfield re-implementation of a monolithic bookstore. It links to the other architecture documents that provide depth on specific concerns.

| Document | Covers |
|---|---|
| `requirements.md` | Full functional/non-functional requirements |
| `technology-selection.md` | Stack justification and alternatives |
| `domain-design.md` | DDD bounded contexts, aggregates, domain events |
| `database-design.md` | Database-per-service decomposition, polyglot evaluation |
| `communication-design.md` | REST + Kafka design, event schema, outbox |
| `resiliency-design.md` | Retry, circuit breaker, timeout, saga, idempotency, DLT |
| `testing-strategy.md` | Test levels and coverage |
| `deployment-guide.md` | How to run locally (filled in during Phase 4+) |
| `demo-guide.md` | Reproducible demo scripts (filled in during Phase 10) |
| `adr/` | Architecture Decision Records |
| `diagrams/` | C4 and sequence diagrams (Mermaid) |

## 2. Architecture Style

- **Pattern:** Microservices, one bounded context per service, database-per-service.
- **Communication:** REST for synchronous, low-latency reads/validations; Kafka for asynchronous business events and eventual consistency between services.
- **Transaction model:** No distributed (2PC) transactions. Cross-service consistency is handled via the **Saga pattern (choreography)** — each service reacts to events and performs local transactions plus compensating actions on failure.
- **Entry point:** Spring Cloud Gateway is the single entry point for the frontend; it performs routing only (no business logic).
- **Resiliency:** Resilience4j wraps synchronous inter-service calls (Retry, Circuit Breaker, TimeLimiter); Kafka consumers implement bounded retry + dead-letter handling independently (see `resiliency-design.md` for the ownership split).

## 3. System Context (C4 Level 1)

See `diagrams/c4-context.md`. Actors: **Customer** (browses, orders, reviews) and **Administrator** (manages catalog/inventory, future scope). The system boundary is BookBazaar; external dependents are none (payment is simulated in-process, not an external gateway).

## 4. Containers (C4 Level 2)

See `diagrams/c4-container.md`. Containers: React Frontend, API Gateway, 8 microservices (User, Catalog, Cart, Inventory, Order, Payment, Shipping, Review), 1 PostgreSQL server (8 logical databases), 1 Kafka cluster (KRaft, single broker for local dev).

## 5. Key Architectural Decisions

Full rationale is in `adr/`. Summary:

| ADR | Decision |
|---|---|
| ADR-0001 | Adopt microservices architecture for BookBazaar |
| ADR-0002 | Database-per-service, one shared PostgreSQL *server* for local dev only |
| ADR-0003 | Apache Kafka (KRaft) for asynchronous communication instead of RabbitMQ |
| ADR-0004 | Saga via event choreography instead of a central orchestrator |
| ADR-0005 | JWT-based stateless authentication issued by User Service, validated at Gateway/services |
| ADR-0006 | Transactional outbox deferred to P2; documented consistency gap accepted for MVP |
| ADR-0007 | Resilience4j for Retry/CircuitBreaker/Timeout; Kafka consumer retry handled independently of Resilience4j |

## 6. Security Posture and Known Limitations (MVP)

- JWT secret is a shared symmetric key read from environment variables (`.env`), acceptable for a local training demo but **not** suitable for production multi-tenant deployment (would require asymmetric keys/rotation, e.g. via a secrets manager).
- No rate limiting, WAF, or mTLS between services in the MVP.
- Passwords hashed with BCrypt; no password complexity policy, account lockout, or MFA.
- Gateway does not currently terminate TLS for external traffic in local Docker Compose (HTTP only); production deployment would require TLS termination.
- Admin role exists in the data model but admin-only endpoints (catalog/inventory management) have minimal authorization hardening in the MVP — documented as a P2 gap if not completed.
These limitations are acceptable for an educational/demo project and are called out so they are not mistaken for production guidance.

## 7. Observability Approach

- Structured JSON logs (one line per event) via Logback, including `correlationId` and, where applicable, `orderId`.
- Correlation ID generated at the Gateway (or on first REST ingress) and propagated via an HTTP header (`X-Correlation-Id`) and in Kafka event metadata.
- Spring Boot Actuator `/actuator/health`, `/actuator/info`, `/actuator/metrics` exposed per service.
- Future enhancement (not implemented in MVP): OpenTelemetry auto-instrumentation + an OTel Collector + Grafana/Tempo/Loki stack, or Azure Monitor/Application Insights in a future Azure deployment.

## 8. Future Azure Deployment (documented only, not implemented)

- **Compute:** Azure Container Apps (one Container App per microservice + Gateway + frontend), scaling rules based on HTTP concurrency/Kafka consumer lag.
- **Database:** Azure Database for PostgreSQL – Flexible Server, one logical database per service (or separate servers per service for stronger isolation).
- **Messaging:** Azure Event Hubs (Kafka-compatible endpoint) or a managed Kafka offering, as a drop-in replacement for self-hosted Kafka.
- **Secrets:** Azure Key Vault for JWT signing keys and DB credentials, referenced via managed identities.
- **Observability:** Azure Monitor + Application Insights, replacing local Actuator-only observability.
- No deployment to Azure will be performed without explicit approval; this is a forward-looking design note only.
