# BookBazaar - Database Design

Deliverable 3: database decomposition and polyglot persistence evaluation.

## 1. Database-per-Service Decomposition

| Service | Logical DB | Key Tables (initial) |
|---|---|---|
| User Service | `user_db` | `customers` |
| Catalog Service | `catalog_db` | `books`, `categories` |
| Cart Service | `cart_db` | `carts`, `cart_items` |
| Inventory Service | `inventory_db` | `stock_items`, `reservations` |
| Order Service | `order_db` | `orders`, `order_items`, `outbox_events` (if implemented) |
| Payment Service | `payment_db` | `payments` |
| Shipping Service | `shipping_db` | `shipments` |
| Review Service | `review_db` | `reviews` |

See `diagrams/db-ownership.md` for the visual ownership diagram.

## 2. Rules Enforced

- Each service connects **only** to its own logical database using its own DB role/credentials (via Spring `spring.datasource.*` per service, values injected from `.env`/Compose secrets).
- No SQL views, foreign keys, or joins span databases.
- No service's JPA entities are shared as a library across services (that would recreate a hidden coupling even with separate schemas).
- Flyway manages each service's schema independently under `src/main/resources/db/migration` per module; migrations are versioned per service, not globally.
- Monetary values use `NUMERIC`/`BigDecimal`, never floating point.
- Timestamps use `TIMESTAMPTZ`, always written/read in UTC.

## 3. Shared PostgreSQL Server (local development) — Trade-offs

**Why one physical server for local dev:** reduces Docker Compose complexity/resource usage (one container vs. eight) and start-up time, while still preserving logical/schema-level isolation and per-service credentials — adequate for a training project on a laptop.

**Advantages:**
- Lower local resource footprint (one Postgres process/volume).
- Simpler Compose file, faster `docker compose up`.
- Still demonstrates per-service schema ownership and credential separation.

**Limitations (explicitly accepted for local/demo only):**
- A single server is a shared blast-radius / single point of failure — one Postgres outage affects all services, which defeats the fault-isolation goal of microservices at the infrastructure level (though not at the application/schema level).
- Shared compute resources mean one service's heavy query load can degrade others (noisy-neighbor effect) — not acceptable in production.
- Backup/restore, version upgrades, and scaling policies cannot be tuned per service.
- In a real deployment, each service should have its own database **server/instance** (e.g., separate Azure Database for PostgreSQL Flexible Server instances), not just a separate logical database on a shared instance. This is documented as the production target in `architecture.md` §8.

## 4. Polyglot Persistence Evaluation

| Service | Could benefit from | Rationale | MVP decision |
|---|---|---|---|
| Catalog Service | Elasticsearch/OpenSearch | Full-text/faceted search (title/author/category) scales better than LIKE queries at large catalog sizes | Use PostgreSQL (`pg_trgm`/`ILIKE` or full-text search) — catalog size is small for this demo; avoids extra infra |
| Cart Service | Redis | Carts are ephemeral, high-churn, TTL-friendly key/value data | Use PostgreSQL for simplicity/consistency with the rest of the stack; Redis is a reasonable future optimization, not required at this scale |
| Order Service | Event store (e.g., EventStoreDB) | Order lifecycle is naturally event-sourced | Use PostgreSQL with explicit status column + state machine; full event sourcing is overengineering for this MVP |
| Review Service | Document DB (MongoDB) | Reviews are semi-structured, read-heavy | Use PostgreSQL — no schema flexibility need justifies a new datastore for this scope |

**Conclusion:** Polyglot persistence is a valid future optimization per service (documented above) but PostgreSQL-for-all is used in the initial implementation to minimize operational complexity and stay within the time budget, per project constraints. This decision is captured in ADR-0002.

## 5. Sample Data

Catalog and Inventory services will be seeded via Flyway `V2__seed_data.sql` migrations with a small set (~15-20) of sample books spanning multiple categories/authors, with matching stock quantities in Inventory, to support believable catalog browsing and checkout demos.
