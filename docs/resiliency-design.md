# BookBazaar - Resiliency Strategy

Deliverable 5: resiliency strategy for Payment Service failure during checkout, plus the broader resiliency patterns used across the system.

## 1. Retry Pattern

Applied to **synchronous, transient-failure-prone calls only** (e.g., Order Service -> Inventory Service REST call), via Resilience4j `@Retry`:

```
maxAttempts: 3          # including the initial attempt
waitDuration: 1s         # initial wait
backoffMultiplier: 2     # exponential: 1s, 2s, 4s
jitter: enabled (+/-20%) # avoid retry storms / thundering herd
retryExceptions: transient (timeouts, 503, connection errors)
ignoreExceptions: validation errors, 4xx business errors (never retried)
```

**Not retried:** invalid requests (400), business rule violations (e.g., insufficient stock), and anything the circuit breaker has already opened for.

## 2. Circuit Breaker Pattern

Applied per downstream dependency (e.g., Order Service's client to Inventory Service), via Resilience4j `@CircuitBreaker`:

- **CLOSED** — normal operation, failures counted in a sliding window.
- **OPEN** — failure rate threshold exceeded (e.g., 50% of last 10 calls); calls fail fast immediately without attempting the network call; **no retry is attempted while OPEN** (Retry is disabled/short-circuited for calls rejected by an open breaker).
- **HALF_OPEN** — after a wait duration, a limited number of trial calls are allowed through; success closes the breaker, failure re-opens it.

State transitions are logged (`circuitBreaker.state=OPEN previousState=CLOSED target=inventory-service`) to support the demonstration requirement.

## 3. Timeout Pattern

Every synchronous client (Feign/WebClient) has an explicit connection timeout (2s) and response timeout (3-5s, see `communication-design.md` §1), enforced via Resilience4j `TimeLimiter` in addition to the HTTP client's own timeout, so a hung downstream call cannot block a caller indefinitely.

## 4. Saga Pattern (Choreography) — Payment Failure Resiliency Strategy

This is the core distributed-transaction mechanism for checkout. No central orchestrator; each service reacts to events and performs local compensating actions.

### 4.1 Happy Path
`order-created` -> Payment Service processes -> `payment-completed` -> Order Service sets `CONFIRMED` -> `order-confirmed` -> Shipping Service creates shipment.

### 4.2 Definitive Payment Failure (compensation)
`order-created` -> Payment Service exhausts retries / gets a permanent failure -> `payment-failed` -> Order Service sets `CANCELLED` -> `order-cancelled` -> Inventory Service releases the reservation. The customer sees `CANCELLED` via order status (UI requirement).

### 4.3 Unknown Payment Outcome (no premature compensation)
If the simulated payment call times out or returns an ambiguous result, Payment Service persists the attempt as `UNKNOWN` rather than guessing success/failure, and does **not** publish `payment-completed`/`payment-failed` yet. A reconciliation step (scheduled job or manual admin trigger in the MVP) re-checks/forces a resolved outcome before the order is confirmed or cancelled — this prevents the order being cancelled (and inventory released) while a charge might actually have succeeded, and prevents double-charging if it's retried blindly.

### 4.4 Order State Machine

Allowed transitions only (enforced in `OrderStateMachine`, illegal/duplicate transitions are rejected and logged, not silently ignored):

```
CREATED -> PAYMENT_PENDING
PAYMENT_PENDING -> CONFIRMED
PAYMENT_PENDING -> PAYMENT_FAILED
PAYMENT_FAILED -> CANCELLED
CONFIRMED -> SHIPPED
SHIPPED -> DELIVERED
```
Any other transition attempt (e.g., `CANCELLED -> CONFIRMED`, or a duplicate `CONFIRMED -> CONFIRMED`) is rejected; the duplicate event is logged and discarded (supports idempotent event processing).

## 5. Idempotency Pattern

| Concern | Mechanism |
|---|---|
| Duplicate orders | Checkout request includes a client-generated idempotency key (or cart-based natural key) checked before creating a new `Order` row |
| Duplicate payments | Unique DB constraint on `payments.order_id` (one payment record per order); Payment Service checks for an existing record before processing a redelivered `order-created` event |
| Duplicate inventory reservations | Unique constraint on `reservations.order_id`; a redelivered reservation request for the same order is a no-op returning the existing reservation |
| Duplicate shipments | Unique constraint on `shipments.order_id` |
| Duplicate Kafka event processing | Each consumer checks/stores processed `eventId` (or relies on the above unique business-key constraints) before applying effects — "idempotent by business key" is preferred over a generic processed-events table to avoid extra infrastructure |

## 6. Retry Ownership Matrix (avoiding compounding retries)

| Layer | Owns retry for | Does NOT retry |
|---|---|---|
| Resilience4j `@Retry` (sync REST clients) | Transient failures on direct service-to-service REST calls (e.g., Order -> Inventory) | Never wraps a Kafka listener method |
| Resilience4j `@CircuitBreaker` | Fails fast once a downstream is unhealthy; disables further attempts regardless of Retry config | — |
| Spring Kafka consumer (`DefaultErrorHandler` + `ExponentialBackOff`) | Transient failures while processing a consumed event (e.g., a brief DB unavailability during event handling) | Does not retry business-logic rejections (e.g., invalid state transition) — those go straight to the dead-letter topic |
| Dead Letter Topic (`<topic>.DLT`) | Terminal handling after the Kafka consumer's bounded retries are exhausted | No further automatic retries; requires manual/admin reprocessing |

This separation avoids a REST client's Resilience4j retry being nested inside a Kafka consumer's own retry loop, which would otherwise multiply retry attempts uncontrollably.

## 7. Payment Service Failure Demonstration — Mapping to Patterns

| Scenario | Primary pattern(s) exercised |
|---|---|
| 1. Normal payment | Happy-path saga |
| 2. Temporary failure, recovers | Retry (Resilience4j on the simulated provider call) + idempotency (no duplicate charge on retry) |
| 3. Payment Service unavailable | Kafka durability/retention (not Resilience4j Retry) — the event waits in the topic; this is explicitly **not** a retry-pattern demonstration, it is a consumer-availability demonstration |
| 4. Definitive failure | Saga compensation (order cancelled, inventory released) |
| 5. Unknown outcome | Reconciliation (no premature compensation, no duplicate charge) |

## 8. Dead Letter Handling

After the Kafka consumer's bounded retry (e.g., 3 attempts with backoff) is exhausted for a given message, it is routed to `<topic>.DLT` with the original headers plus the exception stack trace/message, retaining `correlationId`/`orderId` for troubleshooting. Reprocessing from the DLT is a manual/controlled operation (e.g., an admin-triggered republish) in the MVP — no automatic infinite retry loop.
