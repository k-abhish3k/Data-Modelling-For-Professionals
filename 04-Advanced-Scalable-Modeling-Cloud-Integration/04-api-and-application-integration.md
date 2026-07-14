# Chapter 4: API and Application Integration

## Why This Matters

This chapter maps most directly onto the JD requirement: "ability to work with cross-functional teams to integrate data models with application design and architecture." A Data Modeler who only thinks in terms of a warehouse schema will be sidelined in design discussions with application architects. Interviewers use this topic to check whether you understand how the *logical data model* underlying an application's database relates to its *API contracts*, how *events* propagate state changes across systems, and how *operational (OLTP)* data needs coexist with *analytical* needs — because in real engagements, you will sit in rooms with application architects, API designers, and platform engineers, and need a shared vocabulary with all of them.

## 1. API Contracts and Logical Data Models

An API contract (REST/OpenAPI schema, GraphQL SDL, gRPC/protobuf definition) is, in effect, a **published, versioned view of part of a logical data model** — exposed for other systems to consume, with the crucial difference that it deliberately hides internal implementation.

### 1.1 The Relationship

| Data model layer | API layer equivalent |
|---|---|
| Entity | Resource (REST) / Type (GraphQL) |
| Attribute | Field |
| Relationship (1:N, M:N) | Nested resource, `$ref`/linked resource, or resolver (GraphQL) |
| Primary key | Resource identifier (e.g., `/orders/{id}`) |
| Normalization | Often deliberately **denormalized** in the API response to reduce round trips (embedding a customer's name in an order response rather than forcing a second call) |
| Schema constraint (NOT NULL, type) | Required field / type in the API schema (OpenAPI/JSON Schema) |

**Key distinction for interviews:** the API's data shape is optimized for the *consumer's* needs (fewer round trips, task-oriented shape) while the underlying logical/physical data model is optimized for *storage integrity and query flexibility*. A good API design almost never mirrors the database schema 1:1 — and a Data Modeler who insists the API "should just expose the tables" is a red flag in an interview, not a green one.

### 1.2 Worked Example

An `Order` entity is normalized in the database as `ORDER_HEADER`, `ORDER_LINE_ITEM`, `CUSTOMER`, `PRODUCT`. The `GET /orders/{id}` API response denormalizes this into a single nested JSON document:

```json
{
  "orderId": "ORD-10293",
  "orderDate": "2026-07-01",
  "customer": { "id": "CUST-552", "name": "Aria Chen" },
  "lineItems": [
    { "product": { "id": "SKU-889", "name": "Wireless Mouse" }, "quantity": 2, "unitPrice": 24.99 }
  ],
  "totalAmount": 49.98
}
```

The data modeler's job here isn't to design the JSON directly (that's the API/application team's call), but to:
- Ensure the underlying model can efficiently produce this shape (are the right foreign keys and indexes in place to assemble this without excessive joins at request time?).
- Flag where the API's implied business rules (e.g., `totalAmount` = sum of line items) match the aggregate/consistency boundary defined in the data model (Chapter 3's aggregate concept) so the API doesn't expose a value that can drift from the source of truth.
- Participate in **contract-first design**: agreeing on the OpenAPI/JSON Schema *before* implementation, so both the application team (owns the OLTP schema) and the data/analytics team (needs to consume the same entities downstream) build against a shared, versioned definition.

### 1.3 API Versioning and Its Parallel to Schema Evolution

API contracts face the exact same backward-compatibility problem as database schemas (Chapter 1), and the same principles apply:

| Change | Safe in an API? | Data model parallel |
|---|---|---|
| Add an optional field | Yes | Add nullable column |
| Remove/rename a field | No — breaking | Drop/rename column |
| Change a field's type or meaning | No — breaking, often silent | Semantic drift on a column |
| Add a new endpoint/resource | Yes | Add a new table |

This parallel is worth stating explicitly in an interview — it signals you see API design and data modeling as the same discipline applied at different layers, not unrelated skills.

## 2. Event-Driven Architecture and Event Schemas

### 2.1 Why Events Matter to a Data Modeler

In modern application architectures (especially microservices), state changes propagate between systems via **events** on a message bus/broker (Kafka, Azure Event Hubs, AWS Kinesis/EventBridge) rather than (or in addition to) direct database access or synchronous API calls. The Data Modeler's role expands to include designing the **event schema** — the structure of the message itself — because that schema becomes the de facto interdependent contract between the producing application and every downstream consumer, including analytics.

### 2.2 Event Schema Design Principles

| Principle | Explanation |
|---|---|
| **Model the event as a fact, not a command** | An event should describe *what happened* (`OrderShipped`) not *what to do* (`ShipOrder`) — this keeps producers and consumers decoupled; the producer doesn't need to know who reacts to the event or how |
| **Include enough context to be self-describing** | A downstream consumer shouldn't need to call back to the source system to make sense of the event — include denormalized key attributes (e.g., `customerId` and `customerTier` at time of event) alongside the primary keys |
| **Version explicitly** | Use a schema registry (Confluent Schema Registry, AWS Glue Schema Registry) with Avro/Protobuf/JSON Schema, and follow the same additive-first, N-1 compatibility principles as Chapter 1 |
| **Distinguish event types** | Domain events (`OrderShipped`) vs. CDC/state-change events (see below) vs. integration/command events — mixing these paradigms in one topic creates ambiguity |

### 2.3 Event Types Comparison

| Event style | Structure | Example | Use case |
|---|---|---|---|
| **Domain/business event** | Describes a meaningful business occurrence with business-level attributes | `OrderShipped { orderId, shippedDate, carrier }` | Cross-service business process coordination |
| **CDC/state-change event** | Mirrors a row-level change (before/after image) from a source table | `{ op: "UPDATE", table: "orders", before: {...}, after: {...} }` | Data replication, keeping downstream copies/warehouses in sync |
| **Integration/command event** | Requests an action | `ShipOrderCommand { orderId }` | Point-to-point orchestration (used carefully — creates coupling) |

A senior modeler distinguishes these because a common anti-pattern is using raw CDC events as if they were domain events — CDC events are tightly coupled to the *internal* physical schema of the source system, so any internal refactor of that schema breaks every downstream consumer. **Domain events should be modeled as an intentional, decoupled public contract**, even when they are technically implemented via CDC underneath.

## 3. Change Data Capture (CDC) Patterns

### 3.1 What CDC Is and Why It's Used

CDC captures row-level insert/update/delete operations from a source database (often by reading its transaction log — e.g., Debezium reading MySQL binlog or Postgres WAL) and publishes them as a stream of change events, without requiring application code changes or expensive polling queries against the source.

### 3.2 CDC Patterns Comparison

| Pattern | How it works | Pros | Cons |
|---|---|---|---|
| **Log-based CDC** | Reads the database's transaction log directly (Debezium, Oracle GoldenGate) | Low latency, low source impact, captures deletes | Requires log access/permissions; tightly coupled to source schema |
| **Trigger-based CDC** | Database triggers write changes to a shadow/audit table | Works on any DB with trigger support | Adds write overhead to the source system; maintenance burden |
| **Timestamp/polling-based CDC** | Periodic query for rows where `updated_at > last_run` | Simple to implement | Misses hard deletes (no `updated_at` to detect them); polling latency; extra load on source |
| **Outbox pattern** | Application writes both its state change and an explicit event record to an "outbox" table in the same transaction; a separate process publishes from the outbox | Guarantees the event accurately reflects committed application state (avoids dual-write inconsistency); lets the application define the *event* schema explicitly rather than exposing raw table structure | Requires application-level discipline; extra table and publishing process |

**Interview-relevant nuance:** log-based CDC is the most common *implementation* mechanism, but the **outbox pattern** is often the better *architectural* choice when the goal is a clean, decoupled domain event contract, because it lets the producing application explicitly define what the event looks like rather than downstream consumers depending on the internal database schema shape (which is fragile — see Section 2.3).

### 3.3 CDC and Downstream Consumer Table Reconstruction

Downstream systems (a data warehouse, a search index, a cache) consume the change event stream and replay it to reconstruct current state — typically via an **upsert/merge pattern**: apply inserts and updates by key, apply deletes by marking records as removed (hard delete) or tombstoned (soft delete, often preferred in analytics so history isn't silently lost). This exact mechanic — a source table, a generated change-event log, and a downstream consumer table rebuilt by replaying that log — is implemented hands-on in the accompanying notebook `02-cdc_event_driven_modeling.ipynb`.

## 4. Designing Data Models That Serve Both OLTP and Analytics

A recurring integration challenge: the same underlying business entities need to serve **low-latency, high-concurrency transactional application needs (OLTP)** and **complex, large-scan analytical needs (OLAP)** — and a single physical model rarely serves both well.

| Requirement | OLTP-optimized design | OLAP-optimized design |
|---|---|---|
| Primary goal | Fast single-row reads/writes, consistency | Fast large-scan aggregations |
| Normalization | Highly normalized (3NF) — minimizes update anomalies, keeps writes cheap | Denormalized/dimensional (star schema) — minimizes joins for large scans |
| Schema stability | Changes frequently with application features | Changes more slowly; insulated via views/marts |
| Typical query | `SELECT * FROM orders WHERE order_id = ?` | `SELECT SUM(amount) FROM orders GROUP BY region, month` |

**The integration pattern:** don't force one physical model to serve both. Instead:
1. The application's OLTP database is modeled normalized, optimized for the application's transactional needs, and owned by the application team.
2. A CDC or event-driven pipeline propagates changes into the analytics layer.
3. The analytics layer re-models the same entities in a denormalized/dimensional form optimized for reporting (this is precisely the medallion/staging-mart layering from Chapters 2 and 6).

This is the concrete mechanism by which "integrating data models with application design and architecture" actually happens day to day: the Data Modeler designs *both* ends of this pipeline (or at least the analytics-facing end, in close partnership with the application architects who own the OLTP end) and the CDC/event contract that connects them.

## 5. Worked End-to-End Scenario

**Scenario:** An e-commerce platform's `Order Service` (owns a normalized OLTP Postgres schema) needs to feed both a `Fulfillment Service` (needs near-real-time order state) and a central analytics warehouse (needs historical order/line-item facts for reporting).

1. **API contract:** `Order Service` publishes an OpenAPI-documented `GET /orders/{id}` and `POST /orders` contract for synchronous needs (e.g., a customer support tool looking up one order) — denormalized response shape, versioned, contract-first agreed with consuming teams.
2. **Domain events via outbox:** `Order Service` writes an `OrderPlaced`, `OrderShipped`, `OrderCancelled` event to an outbox table in the same transaction as the state change, decoupled from its internal schema. `Fulfillment Service` subscribes to these events — it never queries `Order Service`'s database directly, preserving bounded-context autonomy (Chapter 3).
3. **CDC to the warehouse:** a separate, lower-level CDC stream (log-based, via Debezium) captures raw row changes from the OLTP tables and lands them in the bronze/staging layer of the analytics platform, preserving full fidelity for reprocessing.
4. **Analytics re-modeling:** the analytics team transforms bronze CDC data through silver (cleansed, deduplicated, conformed to the shared `Customer`/`Product` identifiers from Chapter 3) into a gold-layer dimensional model (`ORDER_FACT`, `CUSTOMER_DIM`, `PRODUCT_DIM`) optimized for BI tools.
5. **Schema evolution coordination:** when `Order Service` adds a new `fulfillment_type` field, it's added as an optional field in the API contract and an additive column in the outbox event schema (version bumped, N-1 compatible) — the CDC stream and the analytics gold layer absorb it as an additive change per Chapter 1's principles, without breaking existing dashboards.

This scenario is exactly the kind of walkthrough to have ready for a behavioral/scenario-based interview question about integrating data models with application architecture.

---

## Key Interview Talking Points

- You understand an API contract as a **published, consumer-optimized, often denormalized view** of the logical data model, distinct from the underlying storage schema.
- You can distinguish **domain events, CDC events, and command events**, and explain why conflating CDC with domain events creates fragile coupling.
- You know multiple **CDC implementation patterns** (log-based, trigger-based, polling, outbox) and can argue for the outbox pattern when contract stability matters most.
- You can explain why **OLTP and OLAP models diverge** (normalized vs. denormalized) and describe the pipeline (CDC/events → staging → dimensional model) that connects them.
- You can walk through a **realistic, multi-system worked scenario** connecting API contracts, events, CDC, and analytics modeling end to end.

## Likely Interview Questions and Model Answers

**Q1: How does an API contract relate to the underlying data model?**
> An API contract is effectively a published, versioned, consumer-facing view of part of the logical data model, but it's deliberately shaped for the consumer's needs rather than mirroring the storage schema — it's often denormalized to reduce round trips, and it deliberately hides internal implementation details. My role as a data modeler is to make sure the underlying model can efficiently produce that shape and that any business rules implied by the API, like a computed total, align with where that value's source of truth actually lives.

**Q2: What's the difference between a domain event and a CDC event, and why does the distinction matter?**
> A domain event describes a meaningful business occurrence, like OrderShipped, with business-level attributes chosen deliberately as a public contract. A CDC event mirrors a row-level database change — a before/after image tied directly to the source table's internal schema. The distinction matters because CDC events are tightly coupled to internal implementation, so if the source table gets refactored, every downstream consumer of raw CDC events breaks. Domain events, by contrast, are designed as an intentional, decoupled interface, so internal refactors don't ripple downstream.

**Q3: What is the outbox pattern and why would you recommend it over relying purely on log-based CDC for event-driven integration?**
> The outbox pattern has the application write both its state change and an explicit event record to an outbox table in the same transaction, with a separate process publishing from that outbox. It guarantees the event accurately reflects committed state and lets the application explicitly define the event's shape as a real contract. Log-based CDC is simpler to bolt on and has low source impact, but it exposes the internal schema shape directly, so I'd recommend outbox specifically when the goal is a stable, decoupled domain event contract rather than raw replication.

**Q4: Why can't one physical data model serve both OLTP application needs and downstream analytics well?**
> OLTP needs fast, consistent single-row reads and writes, which favors normalization to minimize update anomalies and keep writes cheap. Analytics needs fast large-scan aggregations, which favors denormalized, dimensional structures to minimize joins. Forcing one model to do both usually means either slow application writes (from an over-denormalized OLTP schema) or slow, join-heavy reporting queries (from an over-normalized analytics schema). The practical solution is to keep them separate and connect them with a CDC or event pipeline feeding a purpose-built analytics remodel.

**Q5: How would you handle a breaking change to an event schema that many downstream consumers depend on?**
> The same way I'd handle a breaking database schema change: avoid it if possible by making the change additive, and if it's truly unavoidable, version the schema explicitly through a schema registry, publish the new version alongside the old for a transition period, and migrate consumers individually with visibility into who's still on the old version before retiring it. I wouldn't silently change the meaning of an existing field — that's the most dangerous kind of change because it fails without an error.

**Q6: A microservice team wants direct database access to another service's tables instead of using its API or events. What's your concern?**
> That breaks the bounded-context boundary and creates tight coupling to internal implementation — any schema refactor in the owning service now risks breaking a consumer it doesn't even know about, and the owning team loses the ability to evolve its own model safely. I'd push for the consuming team to use the published API or domain events instead, which are explicit, versioned contracts designed for external consumption, even if it means the owning team needs to add a new event or endpoint to serve a use case the current contract doesn't cover.

**Q7: How do you decide what context to include in a domain event payload?**
> I aim for the event to be self-describing enough that a typical downstream consumer doesn't need to call back to the source system just to act on it — so alongside the primary key, I'll include key denormalized attributes as they existed at the time of the event, like a customer's tier at the time an order was placed. I balance that against payload bloat and staleness risk — I wouldn't embed an entire related entity if consumers rarely need it, since that also increases the surface area of the contract and how often it needs to change.

**Q8: Walk me through how you'd design the data flow from an order-placement application to an executive sales dashboard.**
> The Order Service owns a normalized OLTP schema and publishes OrderPlaced and related domain events via an outbox pattern, decoupled from its internal schema. A CDC stream separately captures raw changes into a bronze/staging layer for full-fidelity historical reprocessing. From there, an analytics pipeline cleanses and conforms the data to shared identifiers in a silver layer, then builds a dimensional gold-layer model — an order fact table plus customer and product dimensions — optimized for the BI tool powering the dashboard. Schema changes on the application side, like a new order attribute, get added additively through this whole chain so the dashboard never breaks from an upstream change.
