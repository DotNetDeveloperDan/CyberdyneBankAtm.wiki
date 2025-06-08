# Cyberdyne Bank ATM Functionality Summary

The Cyberdyne Bank ATM API project was developed using the **Clean Architecture** pattern in conjunction with the **CQRS** design pattern.  
Clean Architecture provides a clear and straightforward methodology to separate architectural concerns such that all layers are loosely coupled via interfaces, with dependencies going outward from a well-established and infrequently changing inner core. Within this architectural context, CQRS was utilized for further segregation of read/write operations.

## Why Clean Architectural Pattern?

Testability, scalability, and modularity.  
Putting entities that change very little or not at all in the center (Domain project) ensures they are isolated from infrastructure, framework, or library decisions inherent in the outer layers.  
This includes entities like **Account**, **Transaction**, and **User**.

## Why CQRS?

In this fictional bank ATM transactional system, CQRS allows us to segregate:

- **Reads**: balance inquiries, transaction history  
- **Writes**: deposits, transfers, withdrawals  

This separation makes the system easier to understand, maintain, and evolve.  
Reads can be optimized for fast queries (e.g., caching, denormalized views), while writes are processed with strict consistency and atomicity.

## Why Atomicity is of Utmost Importance

In banking scenarios involving transactions to, from, and between accounts, an **all-or-nothing** approach is critical for data consistency and integrity.  
For example, when transferring money between accounts, these 4 things must complete atomically:

1. Money deducted from donor account  
2. Money credited to recipient account  
3. History updated for donor account (deduction)  
4. History updated for recipient account (credit)  

If any one fails, the whole transaction must roll back to the last known consistent state.

## How Do We Handle Atomicity in This Project?

Atomicity is handled through handlers.  
Each command and query has an associated handler (a CQRS characteristic).  
Within each handler, the database context (DbContext) is injected. Since a single DbContext is used per action, EF Core treats this as a single database transaction.  
When calling `_context.SaveChangesAsync()`, the transaction commits or rolls back based on the success of each action.  

*Note:* If using multiple contexts, bulk operations, or requiring generated IDs from inserts, multiple `SaveChanges` calls wrapped in a `context.Database.Transaction` scope would be used.

## Why EF Core?

Simplicity, good CRUD support, and migration ease.  
EF Core provides a simple, unintrusive way of database access and ORM.  
Navigation properties simplify relationship mappings.  
Supports SQLite, SQL Server, and PostgreSQL.  
Offers robust error handling and rollback support, fitting this scenario well.

## Why Do You Have `TransactionCompletedDomainEvent`?

Using the Mediator pattern inherent in CQRS, this event was deliberately left in the code for future extensibility.  
Publishing these events allows other system parts to react to a completed transaction.  
In hindsight, it would have been better to create a dedicated `HistoryTransactionEventHandler` (implementing `INotificationHandler`) subscribing to `TransactionCompletedDomainEvent` instead of bundling individual writes to the history table within the transaction handler.

## What Were Some Limitations Encountered?

1. **SQLite Limitations:**  
   - Limited data types (no native date type)  
   - No concurrency support  
   - Limited database size  
   - Limited security features  
   - Limited support for complex joins  

2. **Messaging Infrastructure:**  
   - For a larger microservice ecosystem, a robust messaging infrastructure (Kafka, Azure Service Bus, or RabbitMQ) and a library like MassTransit for consumption would be preferable.

3. **No Authentication/Authorization:**  
   - For an externally facing web app, using a robust two-step OIDC provider such as Okta or Auth0 is recommended.  
   - For internal microservice messaging, Kafka supports JWT bearer tokens via OAuth2 flows.

4. **REST Utilization:**  
   - REST is sufficient for desktop browsers and kiosks with stable, high-speed internet.  
   - For mobile or low-bandwidth devices, gRPC endpoints would be better.  
   - An API gateway could route clients based on bandwidth, directing low bandwidth to gRPC and high bandwidth to REST endpoints.

---

*This document summarizes architectural decisions, rationale, and limitations in the Cyberdyne Bank ATM API project.*
