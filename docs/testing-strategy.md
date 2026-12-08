# BookBazaar - Testing Strategy

Covers the testing approach to be executed in later implementation phases. No test results are reported here until actually executed (see `architecture.md` and phase reports for real pass/fail outcomes).

## 1. Test Levels

| Level | Tooling | Scope |
|---|---|---|
| Unit | JUnit 5 + Mockito | Service-layer business logic, domain invariants, state machine transitions, DTO mapping — per microservice, no Spring context where avoidable |
| Slice/Web | `@WebMvcTest` | Controller validation, error responses, auth/authorization filters |
| Integration | Testcontainers (Postgres, Kafka) | Repository behavior against real Postgres; Kafka producer/consumer round-trip; Flyway migrations applied against a real DB |
| End-to-end smoke | Manual/scripted REST calls (Postman/curl collection) via Docker Compose | Full checkout flow across all running services |

Testcontainers integration tests are implemented "where practical" per the project's time budget — prioritized for Order, Payment, and Inventory services (the saga core) first.

## 2. Required Coverage (per requirements §16)

- Successful business operations (catalog search, add-to-cart, checkout, payment success, shipment creation).
- Invalid input validation (missing/invalid fields, negative quantities, malformed JSON).
- Insufficient inventory (reservation rejected, order not created).
- Duplicate requests (duplicate checkout, duplicate `order-created` Kafka delivery, duplicate payment attempt).
- Order creation (price verification against Catalog, not client-supplied).
- Payment success / temporary failure+retry / permanent failure / unknown outcome (all 5 scenarios from `resiliency-design.md` §7).
- Inventory release after cancellation.
- Kafka event processing, including duplicate-event idempotency.
- Authorization failures (customer accessing another customer's order/cart, missing/invalid JWT).
- Order state transitions (valid transitions accepted; invalid/duplicate transitions rejected).

## 3. Sample API Requests and Smoke Test

A `docs/demo-guide.md` (produced in Phase 10) will contain a runnable curl/Postman collection for: register -> login -> browse catalog -> add to cart -> checkout -> poll order status through each of the 5 payment scenarios -> (if implemented) track shipment -> submit review.

## 4. Reporting Discipline

Every phase report states exactly which tests were run, the actual command used, and the actual pass/fail output — tests are never described as "passing" without being executed in this session.
