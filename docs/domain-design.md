# BookBazaar - Domain-Driven Design

Deliverable 2: DDD and bounded context identification. DDD is applied pragmatically: entities/value objects/aggregates are identified only where they add clarity; no repository-per-aggregate-interface abstraction layers are introduced beyond what Spring Data JPA already provides.

## 1. Bounded Contexts -> Microservices Mapping

| Bounded Context | Microservice |
|---|---|
| Customer Management | User Service |
| Product Catalog | Catalog Service |
| Shopping Cart | Cart Service |
| Inventory Management | Inventory Service |
| Order Management | Order Service |
| Payment Management | Payment Service |
| Shipping and Fulfillment | Shipping Service |
| Reviews and Ratings | Review Service |

Each context owns its own ubiquitous language and data; terms like "Order" mean different things (and hold different fields) in Order Management vs. Shipping.

## 2. Customer Management (User Service)

- **Aggregate root:** `Customer` (id, email, passwordHash, fullName, role, createdAt).
- **Value objects:** `Email` (validated format), `Role` (CUSTOMER/ADMIN enum).
- **Domain service:** `AuthenticationService` (verifies credentials, issues JWT).
- **Invariants:** email unique; password never stored/returned in plaintext; role immutable after creation (no self-promotion to ADMIN).
- **Domain events:** none published externally in MVP (no other service needs customer lifecycle events yet); `customerId` is referenced by value from other services.

## 3. Product Catalog (Catalog Service)

- **Aggregate root:** `Book` (id, title, author, category, price, description, isbn).
- **Value objects:** `Money` (BigDecimal + currency, reused conceptually across services), `Isbn`.
- **Domain service:** `BookSearchService` (search by title/author/category).
- **Invariants:** price >= 0; ISBN unique.
- **Domain events:** none required for MVP flow (inventory levels are owned by Inventory Service, not Catalog).

## 4. Shopping Cart (Cart Service)

- **Aggregate root:** `Cart` (id, customerId, items[]).
- **Entity (within aggregate):** `CartItem` (bookId, quantity, unitPriceSnapshot).
- **Invariants:** quantity > 0; one cart per customer; cart items reference `bookId` only (no cross-service joins) — price/availability are re-verified by Order/Inventory Service at checkout, the cart's snapshot price is for display only and is **never trusted** at checkout.
- **Domain events:** none published; Cart is read by Order Service via synchronous REST call during checkout.

## 5. Inventory Management (Inventory Service)

- **Aggregate root:** `StockItem` (bookId, quantityOnHand, quantityReserved).
- **Domain service:** `ReservationService` (reserve/release stock).
- **Invariants:** `quantityReserved <= quantityOnHand`; reservations are idempotent per `orderId` (a retried reservation request for the same order does not double-reserve).
- **Domain events consumed:** `order-cancelled` (release reservation).
- **Synchronous API:** reserve-stock endpoint called by Order Service during checkout (before the order is persisted as confirmed-pending-payment).

## 6. Order Management (Order Service) — core aggregate of the Saga

- **Aggregate root:** `Order` (id, customerId, items[], totalAmount, status, createdAt, updatedAt).
- **Entity:** `OrderItem` (bookId, quantity, unitPrice — server-verified at checkout, not client-supplied).
- **Value object:** `OrderStatus` (CREATED, PAYMENT_PENDING, CONFIRMED, PAYMENT_FAILED, CANCELLED, SHIPPED, DELIVERED) with an explicit allowed-transition table (see `resiliency-design.md` for the state machine).
- **Domain service:** `CheckoutService` (orchestrates: validate cart -> verify prices -> reserve inventory -> create order -> publish `order-created`), `OrderStateMachine` (enforces valid transitions, rejects duplicates/out-of-order events).
- **Invariants:** total = sum(item quantity * server-side unit price); status transitions must follow the state machine; an order cannot be confirmed twice; a cancelled order cannot be confirmed.
- **Domain events published:** `order-created`, `order-confirmed`, `order-cancelled`.
- **Domain events consumed:** `payment-completed`, `payment-failed`, `order-delivered`.

## 7. Payment Management (Payment Service)

- **Aggregate root:** `Payment` (id, orderId, idempotencyKey, amount, status, scenario, attemptCount, createdAt).
- **Value object:** `PaymentStatus` (PENDING, SUCCESS, FAILED, UNKNOWN).
- **Domain service:** `PaymentSimulator` (applies configured scenario: SUCCESS/TEMPORARY_FAILURE/PERMANENT_FAILURE/TIMEOUT/UNKNOWN_OUTCOME).
- **Invariants:** one successful `Payment` per `orderId` (idempotency key = orderId, enforced via a unique DB constraint to prevent duplicate charges even under concurrent duplicate Kafka deliveries).
- **Domain events consumed:** `order-created`.
- **Domain events published:** `payment-completed`, `payment-failed`.

## 8. Shipping and Fulfillment (Shipping Service)

- **Aggregate root:** `Shipment` (id, orderId, status, createdAt, deliveredAt).
- **Value object:** `ShipmentStatus` (CREATED, IN_TRANSIT, DELIVERED).
- **Invariants:** one shipment per `orderId` (idempotent creation on duplicate `order-confirmed` events).
- **Domain events consumed:** `order-confirmed`.
- **Domain events published:** `order-delivered`.
- *(P2 priority — implemented only if time permits; documented as incomplete otherwise.)*

## 9. Reviews and Ratings (Review Service)

- **Aggregate root:** `Review` (id, customerId, bookId, orderId, rating, comment, createdAt).
- **Invariants:** rating 1-5; a review may only be created referencing an order that reached `DELIVERED` (enforced by consuming `order-delivered` to allow/unlock review submission, not by a cross-database join).
- **Domain events consumed:** `order-delivered`.
- *(P2 priority — implemented only if time permits; documented as incomplete otherwise.)*

## 10. Cross-Context Data Ownership Rule

No service reads another service's database directly. Where a service needs data it does not own (e.g., Order Service needing book price for a cart item), it either (a) calls the owning service's REST API synchronously, or (b) consumes an event carrying the data it needs, and stores only the minimal denormalized copy required for its own invariants (e.g., `Order.unitPrice` is a point-in-time snapshot owned by Order Service, not a live reference to Catalog Service's price).
