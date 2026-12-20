# FlySmart – Modernisation & Refactoring Roadmap

## Overview

This roadmap outlines the phased modernisation of FlySmart, focusing on database reliability, transaction safety, security, clean architecture, API development, and production readiness.

The goal is to evolve FlySmart from a traditional Spring Boot and JSP-based application into a robust, secure, maintainable, and production-ready flight booking system.

The work will be carried out incrementally, with each improvement tracked through GitHub Issues and Pull Requests.

---

# Phase 0: Safety Net

**Objective:** Establish a reliable testing and database migration foundation before making architectural changes.

Refactoring without tests against the actual database engine introduces unnecessary risk. This phase ensures that existing functionality is documented and protected.

### 0.1 Database Migrations with Flyway
- [ ] Convert the current production database schema into `V1__baseline.sql`.
- [ ] Configure Flyway for database version management.
- [ ] Ensure all subsequent schema changes are introduced through versioned migrations.
- [ ] Remove manual schema modification from the development workflow.

### 0.2 Integration Testing with Testcontainers
- [ ] Introduce Testcontainers with MySQL.
- [ ] Replace H2-based integration testing with a real MySQL instance.
- [ ] Configure integration tests to run against the same database engine used in production.
- [ ] Add tests covering database-specific behaviour and SQL compatibility.

### 0.3 Main Booking Flow Tests
- [ ] Write integration tests for the complete booking lifecycle:
  - Flight search
  - Flight selection
  - Booking creation
  - Payment processing
- [ ] Validate the existing application behaviour before refactoring.
- [ ] Cover important failure scenarios.

### 0.4 CI Improvements
- [ ] Configure CI to execute automated tests.
- [ ] Publish test execution reports.
- [ ] Publish code coverage reports.
- [ ] Integrate Dependabot for automated dependency updates.

---

# Phase 1: Fix Critical Bugs

**Objective:** Address critical correctness, security, and data consistency issues before introducing new architecture.

### 1.1 Transaction Management
- [ ] Move the complete booking workflow into a single `@Transactional` service method.
- [ ] Standardise repository operations around `JdbcTemplate` or `JdbcClient`.
- [ ] Ensure all database operations participate in the same transaction.
- [ ] Remove manual transaction handling where Spring transaction management can be used.
- [ ] Write an integration test that forces a failure midway through booking.
- [ ] Verify that failed transactions leave no partial database writes.

### 1.2 Server-Side Pricing
- [ ] Remove client-side price acceptance from booking requests.
- [ ] Calculate booking prices on the server using:

  `flight_seats.price × number_of_seats`

- [ ] Validate seat availability before confirming the booking.
- [ ] Ensure the final amount cannot be manipulated through frontend requests.

### 1.3 Atomic Seat Decrement
- [ ] Implement atomic seat availability updates.
- [ ] Use a conditional SQL update:

  ```sql
  UPDATE flight_seats
  SET available = available - ?
  WHERE flight_id = ?
    AND seat_class = ?
    AND available >= ?;
  ```

- [ ] Check the number of affected rows.
- [ ] Reject bookings when insufficient seats are available.
- [ ] Add a concurrency integration test with multiple threads attempting to book the last available seat.
- [ ] Verify that overbooking is impossible.

### 1.4 Payment Gateway Integration
- [ ] Introduce a `PaymentGateway` interface.
- [ ] Implement a mock payment gateway for automated testing.
- [ ] Add Stripe test-mode integration as an optional implementation.
- [ ] Store only payment references/tokens, the last four digits, and payment status.
- [ ] Never store complete card details or CVV information.
- [ ] Create a Flyway migration to remove existing card-detail columns.
- [ ] Test successful and failed payment scenarios.

### 1.5 Spring Security Implementation
- [ ] Replace manually implemented session checks with Spring Security.
- [ ] Implement form-based authentication.
- [ ] Integrate BCrypt password encoding.
- [ ] Enable CSRF protection.
- [ ] Configure role-based route access.
- [ ] Implement automatic migration of existing SHA-256 password hashes to BCrypt upon successful login.
- [ ] Verify access restrictions for Passenger, Manager, and Owner roles.

### 1.6 Password Reset and Rate Limiting
- [ ] Integrate Spring Mail.
- [ ] Configure Mailpit for local email testing.
- [ ] Implement password reset through email.
- [ ] Generate single-use reset tokens.
- [ ] Implement token expiration.
- [ ] Store hashed reset tokens rather than plaintext tokens.
- [ ] Introduce rate limiting for login attempts.
- [ ] Introduce rate limiting for password reset requests.
- [ ] Test token expiration, reuse prevention, and invalid token scenarios.

---

# Phase 2: Clean Architecture

**Objective:** Improve maintainability, separation of concerns, type safety, and consistency across the application.

### 2.1 Package by Feature

Restructure the application around business features rather than technical layers.

Proposed package structure:

```text
com.flysmart
│
├── booking
│   ├── controller
│   ├── service
│   ├── repository
│   └── dto
│
├── flight
│   ├── controller
│   ├── service
│   ├── repository
│   └── dto
│
├── auth
│   ├── controller
│   ├── service
│   ├── repository
│   └── dto
│
├── payment
│   ├── controller
│   ├── service
│   ├── repository
│   └── dto
│
├── config
├── common
└── FlySmartApplication.java
```

Tasks:

- [ ] Organise application code by business feature.
- [ ] Keep controllers thin.
- [ ] Move business logic into service classes.
- [ ] Keep database operations inside repositories.
- [ ] Ensure controllers never interact directly with `DataSource`.
- [ ] Separate request and response DTOs from database entities.

### 2.2 Standardise Data Access

**Recommended approach: Spring Data JDBC + JdbcClient**

- [ ] Introduce Spring Data JDBC for straightforward CRUD operations.
- [ ] Use `JdbcClient` for custom SQL queries and flight searches.
- [ ] Remove repetitive manual connection and resource-closing code.
- [ ] Keep SQL queries explicit and readable.
- [ ] Ensure transaction management remains consistent across repositories.

Alternative: JPA/Hibernate can be considered if the project requires more complex entity relationships or ORM functionality.

### 2.3 Type Safety and Validation
- [ ] Replace conventional DTO classes with Java records wherever appropriate.
- [ ] Introduce Bean Validation using `@Valid`.
- [ ] Use `BigDecimal` for all monetary calculations.
- [ ] Replace string-based booking statuses with enums.
- [ ] Replace string-based payment statuses with enums.
- [ ] Add consistent validation and error handling.

### 2.4 Booking Draft Management
- [ ] Replace untyped session attributes used for in-progress bookings.
- [ ] Introduce a dedicated booking draft model.
- [ ] Evaluate integration with the seat-hold mechanism planned in Phase 5.

### 2.5 Dependency and Framework Upgrades
- [ ] Remove conflicting dependency version overrides.
- [ ] Standardise dependency management through Spring Boot.
- [ ] Upgrade the Java runtime to Java 21 or a newer supported LTS release.
- [ ] Upgrade Spring Boot to a compatible stable release.
- [ ] Verify compatibility across all dependencies.
- [ ] Run the complete integration test suite after upgrading.

---

# Phase 3: REST API Development

**Objective:** Introduce a versioned REST API while retaining the existing JSP frontend.

### 3.1 REST Endpoints

Implement REST endpoints alongside the existing JSP pages.

Proposed endpoint structure:

```text
/api/v1
│
├── /flights
│   ├── GET /
│   └── GET /{id}
│
├── /bookings
│   ├── POST /
│   ├── GET /
│   └── GET /{id}
│
└── /payments
    ├── POST /
    └── GET /{id}
```

Tasks:

- [ ] Implement flight search endpoints.
- [ ] Implement booking creation and retrieval endpoints.
- [ ] Implement payment processing endpoints.
- [ ] Introduce consistent request and response DTOs.
- [ ] Maintain backward compatibility with existing JSP functionality.

### 3.2 API Documentation
- [ ] Integrate springdoc OpenAPI.
- [ ] Generate Swagger UI documentation.
- [ ] Document request and response structures.
- [ ] Document authentication requirements.
- [ ] Document API error responses.

### 3.3 Error Handling
- [ ] Implement RFC 7807-compatible `ProblemDetail` responses.
- [ ] Introduce centralised exception handling.
- [ ] Standardise HTTP status codes.
- [ ] Provide meaningful validation and business error messages.

### 3.4 Pagination
- [ ] Introduce pagination for flight listings.
- [ ] Introduce pagination for booking history.
- [ ] Support sorting and filtering where appropriate.

### 3.5 Idempotency
- [ ] Implement idempotency keys for booking endpoints.
- [ ] Implement idempotency keys for payment endpoints.
- [ ] Prevent duplicate bookings caused by repeated requests.
- [ ] Prevent duplicate payment processing during retries.
- [ ] Add integration tests for duplicate requests.

---

# Phase 4: Production Readiness

**Objective:** Introduce monitoring, observability, containerisation, and deployment-oriented improvements.

### 4.1 Application Monitoring
- [ ] Integrate Spring Boot Actuator.
- [ ] Configure application health checks.
- [ ] Integrate Micrometer.
- [ ] Export application metrics to Prometheus.
- [ ] Configure Grafana dashboards.

Important metrics to monitor:

- Booking creation rate.
- Payment success and failure rates.
- API response latency.
- Database connection pool utilisation.
- Application health and availability.

### 4.2 Logging and Observability
- [ ] Introduce structured JSON logging.
- [ ] Implement request and correlation IDs.
- [ ] Replace `System.out.println()` with SLF4J.
- [ ] Standardise logging across controllers, services, and repositories.
- [ ] Ensure sensitive information is never written to logs.

### 4.3 Docker and Local Development
- [ ] Create a multi-stage Dockerfile.
- [ ] Configure Docker Compose.
- [ ] Containerise the Spring Boot application.
- [ ] Configure MySQL as a service.
- [ ] Configure Mailpit for email testing.
- [ ] Configure Grafana for monitoring.

Proposed local development stack:

```text
Docker Compose
│
├── FlySmart Application
├── MySQL
├── Mailpit
└── Grafana
```

- [ ] Ensure the entire application stack can be started with a single command:

  ```bash
  docker compose up --build
  ```

### 4.4 CI/CD Improvements
- [ ] Integrate Docker image builds into CI.
- [ ] Introduce automated image vulnerability scanning.
- [ ] Publish build and test reports.
- [ ] Configure a minimum code coverage threshold.
- [ ] Fail CI when the coverage gate is not satisfied.
- [ ] Validate the Docker build before merging changes.

---

# Phase 5: Advanced Engineering Features

**Objective:** Introduce one or two advanced capabilities that demonstrate practical system design and backend engineering skills.

These features are optional and can be prioritised based on implementation complexity and learning objectives.

### 5.1 Seat Holds with Expiration

**Priority: High**

Introduce a temporary seat reservation mechanism during checkout.

Expected behaviour:

1. A customer selects a flight and seat class.
2. The system temporarily reserves the requested seats.
3. A seat hold is created with a 10-minute expiration.
4. The customer proceeds with payment.
5. On successful payment, the hold is converted into a confirmed booking.
6. If payment is not completed, the hold expires.
7. A scheduled job releases expired holds and makes seats available again.

Tasks:

- [ ] Design the seat-hold database schema.
- [ ] Implement seat reservation logic.
- [ ] Introduce a 10-minute expiration mechanism.
- [ ] Implement scheduled cleanup of expired holds.
- [ ] Handle concurrent reservation requests.
- [ ] Ensure payment and seat confirmation are transactionally consistent.
- [ ] Add integration tests for expiration and concurrent booking scenarios.

### 5.2 Event-Driven Booking Confirmation

Introduce asynchronous booking confirmation using a transactional outbox pattern.

- [ ] Publish a `BookingConfirmed` event after successful booking.
- [ ] Implement a transactional outbox table.
- [ ] Ensure events are persisted within the booking transaction.
- [ ] Process events asynchronously.
- [ ] Trigger booking confirmation emails.
- [ ] Evaluate RabbitMQ or Kafka for message delivery.
- [ ] Implement retry and failure handling.
- [ ] Prevent duplicate email delivery where possible.

### 5.3 Redis Flight Search Caching

- [ ] Introduce Redis for flight search caching.
- [ ] Cache frequently requested flight search results.
- [ ] Define cache expiration policies.
- [ ] Implement cache invalidation when flight information changes.
- [ ] Measure database load and search latency before and after caching.

### 5.4 Performance and Load Testing

- [ ] Introduce k6 or Gatling for load testing.
- [ ] Create realistic flight search workloads.
- [ ] Simulate concurrent booking requests.
- [ ] Measure response times and throughput.
- [ ] Identify database bottlenecks.
- [ ] Record baseline performance metrics.
- [ ] Document before-and-after performance improvements.

---

# Engineering Practices and Project Documentation

## GitHub Issues and Pull Requests

Each task should be tracked independently wherever practical.

- [ ] Create GitHub Issues for individual improvements.
- [ ] Implement changes through dedicated branches.
- [ ] Submit one PR per logical improvement.
- [ ] Reference and close the relevant issue using `Closes #<issue-number>`.
- [ ] Require automated tests to pass before merging.
- [ ] Keep PRs focused and reviewable.

## Architecture Decision Records (ADRs)

Document major architectural decisions in:

```text
docs/
└── adr/
    ├── 001-data-access-strategy.md
    ├── 002-transaction-management.md
    ├── 003-authentication-strategy.md
    ├── 004-seat-hold-design.md
    └── 005-event-driven-confirmation.md
```

Each ADR should document:

- Context and problem.
- Options considered.
- Decision taken.
- Reasoning behind the decision.
- Consequences and trade-offs.

## README Improvements

Update the project README to include:

- [ ] Project overview and key features.
- [ ] Technology stack.
- [ ] High-level architecture diagram.
- [ ] Database schema overview.
- [ ] Local setup instructions.
- [ ] One-command Docker setup.
- [ ] API documentation link.
- [ ] Testing and CI instructions.
- [ ] Problems identified and fixed.
- [ ] Architectural decisions and trade-offs.
- [ ] Performance benchmarks, where available.

---

# Architectural Decisions Before Implementation

The following decisions should be finalised before beginning the modernisation work.

## 1. Frontend Strategy

**Option A – Retain JSP + Introduce REST API (Recommended)**

- Keep existing JSP pages.
- Introduce REST endpoints alongside the existing application.
- Gradually separate frontend presentation from backend business logic.
- Avoid unnecessary frontend migration work.

**Option B – API-Only Backend + Separate SPA**

- Convert the backend into a REST-only application.
- Introduce a separate React frontend.
- Move all frontend interactions to REST APIs.
- Requires additional migration and development effort.

**Current Recommendation:** Option A. The primary objective is to demonstrate backend engineering and system design capabilities.

## 2. Data Access Strategy

**Option A – Spring Data JDBC + JdbcClient (Recommended)**

- Simple CRUD through Spring Data JDBC.
- Custom SQL and search queries through JdbcClient.
- Explicit SQL and predictable database interactions.
- Less boilerplate than manual JDBC.

**Option B – JPA/Hibernate**

- More conventional ORM approach.
- Supports entity relationships and ORM abstractions.
- Larger migration effort from the existing JDBC implementation.

**Current Recommendation:** Option A, unless the application develops requirements that justify a full ORM.

## 3. Implementation Scope

**Option A – Complete All Phases in Sequence**

Implement Phases 0–5 sequentially, covering the complete modernisation roadmap.

**Option B – Phases 0–2 First (Recommended)**

Prioritise:

1. Testing and database safety.
2. Critical bug fixes.
3. Clean architecture and dependency upgrades.

Evaluate the application after Phase 2 before committing to REST API development, production infrastructure, and advanced system design features.

**Current Recommendation:** Option B. Establish a reliable backend foundation first, then expand based on the project's requirements.

---

# Definition of Done

A phase is considered complete when:

- All associated GitHub Issues are closed.
- Relevant automated tests pass.
- Database changes are version-controlled through Flyway.
- No regressions are introduced in existing functionality.
- Code changes are reviewed and merged.
- Relevant documentation is updated.

The overall objective is to transform FlySmart into a reliable, secure, scalable, and well-documented backend engineering project that demonstrates practical experience with database transactions, concurrency, API design, security, observability, and distributed systems.