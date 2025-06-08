# Cyberdyne Bank ATM Functionality Summary

## Overview

The **Cyberdyne Bank ATM API** project uses **Clean Architecture** combined with the **CQRS** design pattern.

- **Clean Architecture** separates concerns with loosely coupled layers, dependencies flow outward from a stable inner core.
- **CQRS** segregates read and write operations for clarity and performance.

---

## Why Clean Architecture?

- Improves **testability**, **scalability**, and **modularity**.
- Core domain entities (e.g., **Account**, **Transaction**, **User**) live in the domain layer, isolated from infrastructure or frameworks.
- Ensures domain logic remains stable and easy to evolve.

---

## Why CQRS?

- Separates:

  - **Reads**: balance inquiries, transaction history.
  - **Writes**: deposits, transfers, withdrawals.

- Allows reads to be optimized (caching, denormalized views) while writes maintain strict **consistency** and **atomicity**.

---

## Importance of Atomicity

In banking transactions, all steps must complete or none:

1. Deduct money from donor account  
2. Credit money to recipient account  
3. Update donor account transaction history  
4. Update recipient account transaction history  

If any step fails, rollback ensures data integrity.

---

## How Atomicity Is Implemented

- Each **command/query** has a handler (CQRS).
- Handlers use a single EF Core **DbContext** instance.
- Calling `_context.SaveChangesAsync()` commits or rolls back transaction atomically.
- For complex cases (multiple contexts, bulk ops), explicit transaction scopes would be used.

---

## Why EF Core?

- Simple, effective CRUD and migration support.
- Supports SQLite, SQL Server, PostgreSQL out of the box.
- Navigation properties simplify relationships.
- Built-in transaction and error handling fits well here.

---

## Purpose of `TransactionCompletedDomainEvent`

- Supports future extensibility using the Mediator pattern.
- Published after a transaction completes, allowing subscribers to react.
- Would improve separation to handle history updates in dedicated event handlers.

---

## Limitations Faced

1. **SQLite**:  
   - Limited data types (no date), concurrency, DB size, security, complex joins support.

2. **Messaging Infrastructure**:  
   - Would need Kafka, Azure Service Bus, or RabbitMQ plus MassTransit in microservice setups.

3. **Auth/Authorization**:  
   - Not implemented; Okta/Auth0 recommended for OIDC if scaling externally.  
   - Kafka supports OAuth2 JWT for internal service auth.

4. **REST API Usage**:  
   - REST works for desktops and kiosks with good internet.  
   - For mobile/low bandwidth, gRPC endpoints + API gateway routing recommended.

---

*This document summarizes architectural decisions, benefits, and trade-offs for the Cyberdyne Bank ATM API.*
