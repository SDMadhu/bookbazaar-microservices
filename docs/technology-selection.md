# BookBazaar - Technology Selection

Deliverable 1: technology selection with justification and alternatives considered. Versions will be pinned to mutually compatible, stable releases when the Maven parent/BOM is created in Phase 4.

| Component | Chosen | Justification | Alternatives considered | Why not chosen |
|---|---|---|---|---|
| Language | Java 21 (LTS) | Long-term support, virtual threads available, modern language features (records, pattern matching) reduce boilerplate | Java 17 | Java 21 is the newer LTS and explicitly requested |
| Framework | Spring Boot 3.x | Team familiarity (existing monolith), native Jakarta EE 10 baseline, first-class Spring Cloud/Kafka/Data support | Quarkus, Micronaut | Faster startup/less memory, but less team familiarity; would increase learning curve within a 10-hour budget |
| Build tool | Maven | Declarative, well understood, wide IDE support, standard for Spring Boot multi-module repos | Gradle | Gradle is faster for large builds but adds syntax learning overhead for a training project |
| API Gateway | Spring Cloud Gateway | Reactive, integrates natively with Spring ecosystem, supports route-level resilience | Kong, NGINX, Zuul (deprecated) | Kong/NGINX require a separate non-Java runtime and config language; Zuul 1 is blocking/deprecated |
| Sync communication | REST (Spring MVC / WebClient) | Simple, ubiquitous, easy to demonstrate timeouts/retries with Resilience4j | gRPC | gRPC gives better performance/contracts but adds protobuf tooling overhead not justified for this MVP's scale |
| Async communication | Apache Kafka (KRaft mode) | Durable log semantics fit event-sourced order lifecycle; explicitly requested; KRaft removes ZooKeeper operational overhead | RabbitMQ | Explicitly excluded by project constraints; Kafka also better demonstrates replay/retention for the "service unavailable" scenario |
| Database | PostgreSQL | Mature, ACID, strong JSON/BigDecimal support, free, matches existing team skill | MySQL | No functional advantage for this project; Postgres already mandated |
| ORM | Spring Data JPA / Hibernate | Reduces repository boilerplate, integrates with Flyway-managed schemas | jOOQ, plain JDBC | More type-safe SQL control, but adds a new paradigm for a time-boxed project |
| Migrations | Flyway | Simple, SQL-first, predictable versioned migrations per service DB | Liquibase | Liquibase's XML/YAML abstraction isn't needed here; Flyway's plain SQL is easier to review |
| API docs | springdoc-openapi (Swagger UI) | Auto-generates OpenAPI from Spring annotations with minimal effort | Manual OpenAPI YAML | Manual specs drift from code; auto-generation keeps docs accurate with less effort |
| Security | Spring Security + JWT (jjwt) | Standard, well-documented, stateless tokens suit multiple independent services | Session-based auth, OAuth2/OIDC provider (Keycloak) | Keycloak adds a non-trivial extra infrastructure component not justified for this MVP's scope/time budget |
| Resiliency | Resilience4j | Lightweight, annotation/config-driven Retry/CircuitBreaker/TimeLimiter, no Netflix Hystrix (EOL) baggage | Hystrix | Hystrix is in maintenance mode / effectively deprecated |
| Containerization | Docker | Industry standard, required by project constraints | Podman | No material benefit for this project; Docker has broader tooling familiarity |
| Orchestration (local) | Docker Compose | Simple single-host orchestration sufficient for an MVP demo | Kubernetes (Minikube/Kind) | Explicitly excluded by project constraints to control scope/time |
| Frontend | React (Vite) | Fast dev server, component model suits multiple simple pages, large ecosystem | Angular, Vue | React chosen per explicit requirement; Vite over CRA for faster local dev builds |
| Unit testing | JUnit 5 + Mockito | De-facto standard for Spring Boot unit tests | TestNG | No added value; JUnit 5 has first-class Spring Boot support |
| Integration testing | Testcontainers | Spins up real Postgres/Kafka in CI/local, avoids mocking infra behavior | H2 in-memory DB, embedded Kafka | In-memory substitutes can mask real SQL/Kafka behavior differences; Testcontainers used "where practical" given time constraints |
| CI/CD | GitHub Actions | Native to the GitHub repo, free for public repos, mandated by constraints | Jenkins, Azure DevOps | Adds external infrastructure not needed for this repo-hosted MVP |
| Observability | Spring Boot Actuator + structured logs | Zero-infrastructure baseline observability sufficient for a local demo | OpenTelemetry + Grafana stack | Valuable but adds a non-trivial infra footprint; documented as a future enhancement instead (see `architecture.md` §7) |

## Version Pinning Approach

A parent/root `pom.xml` (or per-service BOM import) will pin: Spring Boot 3.3.x (latest stable at implementation time), Spring Cloud release train compatible with that Boot version, Resilience4j 2.x, springdoc-openapi 2.x, jjwt 0.12.x, Testcontainers 1.20.x. Exact versions will be confirmed against Maven Central at Phase 4 to avoid incompatible combinations.
