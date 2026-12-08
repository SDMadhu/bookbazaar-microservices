# BookBazaar - Communication Design

Deliverable 4: synchronous and asynchronous communication design.

## 1. Synchronous Communication (REST)

Used where the caller needs an immediate response to proceed:

| Caller | Callee | Purpose |
|---|---|---|
| Frontend -> Gateway -> User Service | Login/register | Immediate auth result |
| Frontend -> Gateway -> Catalog Service | Browse/search books | Immediate catalog data |
| Frontend -> Gateway -> Cart Service | Add/update/remove cart items | Immediate cart state |
| Order Service -> Cart Service | Read cart at checkout | Needed synchronously to build the order |
| Order Service -> Catalog Service | Verify current price | Prevents trusting client-supplied prices |
| Order Service -> Inventory Service | Reserve stock | Must succeed/fail before the order is created |
| Frontend -> Gateway -> Order Service | Get order/shipping status | Immediate status read |

**Timeouts (initial defaults, tunable per client):**
- Connection timeout: 2s.
- Response (read) timeout: 3s for intra-cluster calls (Order -> Cart/Catalog/Inventory), 5s for Gateway -> service from the browser.
- All synchronous inter-service clients (Feign or WebClient) are wrapped with Resilience4j `TimeLimiter` + `Retry` + `CircuitBreaker` (see `resiliency-design.md`).

## 2. Asynchronous Communication (Kafka)

| Kafka Topic | Producer | Consumer(s) | Triggers |
|---|---|---|---|
| `order-created` | Order Service | Payment Service | Order persisted as `PAYMENT_PENDING` |
| `payment-completed` | Payment Service | Order Service | Simulated payment succeeded |
| `payment-failed` | Payment Service | Order Service | Simulated payment failed (temporary exhausted or permanent) |
| `order-confirmed` | Order Service | Shipping Service | Order moved to `CONFIRMED` after payment success |
| `order-cancelled` | Order Service | Inventory Service | Order moved to `CANCELLED` after definitive payment failure |
| `order-delivered` | Shipping Service | Order Service, Review Service | Shipment marked delivered |

- **Partitioning/key:** all events use `orderId` as the Kafka message key, guaranteeing per-order ordering within a partition.
- **Topic config (local dev):** 3 partitions, replication factor 1 (single broker), retention 7 days (long enough to demonstrate "Payment Service unavailable, resumes later" without manual intervention within a dev session).

### 2.1 Event Envelope (all topics)

```json
{
  "eventId": "b2b physical UUID",
  "eventType": "OrderCreated",
  "eventVersion": 1,
  "orderId": "UUID",
  "correlationId": "UUID (propagated from the originating HTTP request)",
  "timestamp": "2026-01-01T00:00:00Z",
  "payload": { "...event-specific fields..." }
}
```

- `eventVersion` allows schema evolution (consumers branch on version if the payload shape changes).
- `correlationId` is propagated end-to-end: HTTP header `X-Correlation-Id` -> included in the event envelope -> re-attached to any subsequent HTTP/Kafka hop a consumer makes, enabling full request tracing across the choreography without a tracing backend.

### 2.2 Idempotent Consumption

Each consumer records processed `eventId`s (or relies on a natural idempotency key such as `orderId` + `eventType` with a unique DB constraint) before applying business effects, so redelivery (at-least-once Kafka semantics) does not cause duplicate orders, payments, reservations, or shipments. See `resiliency-design.md` §5.

### 2.3 Kafka Guarantee Boundaries

Kafka guarantees at-least-once delivery to a consumer group; it does **not** guarantee that a consumer's database write and its own downstream event publish happen atomically. This "dual-write problem" is the reason the **transactional outbox pattern** is evaluated below.

## 3. Transactional Outbox Pattern

**Problem:** When Order Service updates the `orders` table status and then publishes a Kafka event in two separate steps, a crash between them leaves the DB and the event stream inconsistent (DB says "cancelled", but no `order-cancelled` event was ever published, so Inventory never releases stock — or vice versa).

**Pattern:** Write the event to an `outbox_events` table in the *same local transaction* as the business state change; a separate poller/relay (e.g., Debezium CDC, or a simple scheduled poller reading unpublished outbox rows) publishes to Kafka asynchronously and marks rows as sent, guaranteeing at-least-once delivery that is atomic with the DB write.

**MVP decision:** Implemented for **Order Service only** (the central saga coordinator, where the gap matters most) if time permits within the P0/P1 budget, using a simple scheduled-poller outbox (not Debezium, to avoid extra infrastructure). All other services publish directly after their local transaction commits, accepting the documented gap below.

**Documented gap (if outbox is not completed in time):** A crash between a service's local DB commit and its Kafka publish can cause a missed event. For this MVP's scope (local demo, not production), this is mitigated by: (a) keeping the business-write-then-publish code path short and performing the publish immediately after commit, and (b) the Saga being resumable — e.g., Order Service can be queried/reconciled against Payment Service state. This gap is explicitly called out as a known limitation, not hidden.

## 4. Retry Ownership (avoiding uncontrolled multi-layer retries)

See `resiliency-design.md` §6 for the full matrix of which layer (Feign/WebClient + Resilience4j vs. Kafka consumer retry/DLT) owns retries for each call path, to avoid compounding retries across layers (e.g., a Resilience4j retry wrapping a REST call nested inside a Kafka listener that Spring Kafka itself also retries).
