
# BookBazaar - Requirements

## 1. Background

BookBazaar is a 10-year-old online bookstore application
developed using Java, Spring Boot and PostgreSQL.

Currently, all business functionalities are maintained
within a single monolithic application and database.

## 2. Objective

Redesign the existing monolithic application into a
Microservices Architecture to improve scalability,
maintainability, independent deployment and fault isolation.

## 3. Functional Requirements

| ID | Requirement |
|----|-------------|
| FR01 | User registration and authentication |
| FR02 | Product catalog search and browsing |
| FR03 | Shopping cart and checkout |
| FR04 | Inventory management |
| FR05 | Payment processing |
| FR06 | Order fulfillment and shipping |
| FR07 | Customer reviews and ratings |

## 4. Non-Functional Requirements

| ID | Requirement | Target |
|----|-------------|--------|
| NFR01 | Total users | 10,000 |
| NFR02 | Concurrent users | 1,000 |
| NFR03 | Monthly orders | 2,500 |

## 5. Proposed Quality Attributes

- Scalability
- Availability
- Reliability
- Security
- Maintainability
- Resiliency
- Independent deployability
- Observability

## 6. Project Scope

The initial implementation will be a working MVP
demonstrating Microservices Architecture.

- Independent Spring Boot microservices
- Database-per-Service pattern
- REST-based synchronous communication
- Kafka-based asynchronous communication
- Payment failure handling
- API Gateway
- Basic user interface
- Docker-based local deployment
- CI/CD pipeline configuration

## 7. Constraints and Assumptions

- Initial implementation time: 10 hours.
- Existing Java and Spring Boot knowledge will be reused.
- One PostgreSQL server with separate logical databases.
- Payment processing will be simulated.
- Initial deployment will be on a local machine.
- Production readiness and load testing are future activities.
- Detailed performance and availability targets are yet
  to be finalized.
