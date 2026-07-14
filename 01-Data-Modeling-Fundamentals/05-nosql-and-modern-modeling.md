# Chapter 5: NoSQL and Modern Modeling

> Lesson 1 of 5 — *Data Modeling Fundamentals*
> Track: Accenture "Data Modeler" Interview Prep

## Learning Objectives

By the end of this chapter you will be able to:

- Explain the four major NoSQL data modeling paradigms (document, key-value, columnar, graph) and when each beats relational modeling.
- Articulate the core relational-vs-NoSQL modeling mindset shift (query-first vs. structure-first design).
- Explain Data Vault 2.0 modeling — hubs, links, satellites — with a worked example.
- Define polyglot persistence and justify it as an architectural strategy.

---

## 1. The Mindset Shift: Structure-First vs. Query-First Modeling

Relational modeling (Chapters 2–4) is fundamentally **structure-first**: you model the business's entities and relationships correctly and normalize them, and then you write whatever queries the business needs against that structure — the schema is designed to be relatively query-agnostic.

Most NoSQL modeling is fundamentally **query-first** (also called **access-pattern-driven design**): you start from the specific, known queries/access patterns the application needs to serve at scale and shape the data structure specifically to make *those* queries fast and simple — often at the cost of redundancy, and often making some other, unanticipated query awkward or expensive.

This is the single most important conceptual pivot to articulate in an interview when asked "how is NoSQL modeling different?" — it's not "NoSQL has no model," it's "the model optimizes for access patterns instead of for normalized structure."

---

## 2. The Four Major NoSQL Paradigms

### 2.1 Document Databases (e.g., MongoDB, Couchbase, DynamoDB with document-style items)

- **Model unit:** A self-contained document (typically JSON/BSON) that nests related data together instead of splitting it across normalized tables.
- **Modeling approach:** **Embed** related data that's read together and doesn't grow unbounded; **reference** (store an ID, like a foreign key) for data that's large, shared across many parents, or changes independently.

```json
// Embedded (denormalized) — good when order items are always read/written with the order
{
  "_id": "order_1001",
  "customer": { "id": "C01", "name": "Acme Corp" },
  "orderDate": "2026-01-05",
  "items": [
    { "productId": "P01", "productName": "Widget A", "qty": 3, "unitPrice": 12.50 },
    { "productId": "P02", "productName": "Widget B", "qty": 1, "unitPrice": 8.00 }
  ]
}
```

- **When to use:** Read-heavy, hierarchical data that's naturally accessed as a whole unit (a product catalog entry, a user profile with preferences, an order with its line items); flexible/evolving schemas; high write throughput on independent documents.
- **Tradeoffs:** Joins across documents are expensive or unsupported at scale, encouraging embedding; embedding too much causes document bloat and duplication anomalies analogous to denormalization anomalies in the relational world.

### 2.2 Key-Value Stores (e.g., Redis, DynamoDB in key-value mode, Riak)

- **Model unit:** A key mapped to an opaque value (string, blob, or structured value the store doesn't index into).
- **Modeling approach:** Design the **key structure** itself to encode the access pattern — e.g., `session:{userId}`, `cart:{userId}:{sku}` — since lookups are essentially always "get me the value for this exact key."
- **When to use:** Caching, session storage, feature flags, real-time leaderboards, anything needing sub-millisecond single-key lookups at massive scale.
- **Tradeoffs:** No query flexibility beyond the key — no secondary indexes, filtering, or joins (or only limited support, depending on product); all query patterns must be known and baked into key design upfront.

### 2.3 Columnar / Wide-Column Stores (e.g., Cassandra, HBase, Google Bigtable)

- **Model unit:** Rows identified by a key, but columns are grouped into flexible "column families," and different rows can have different columns — physically stored column-family-by-column-family rather than row-by-row (distinct from *columnar analytical formats* like Parquet, though the "column-oriented storage" idea rhymes).
- **Modeling approach:** Design the **partition key** and **clustering columns** around the dominant query pattern — data that's queried together is stored together, sorted by clustering column, on the same partition/node. This is arguably the most access-pattern-driven modeling style of all the NoSQL paradigms — in Cassandra specifically, the guidance is famously "one table per query."
- **When to use:** Massive write throughput, time-series data, data with a very well-known, limited set of access patterns at very large (multi-node, geo-distributed) scale.
- **Tradeoffs:** Denormalization is the norm, not the exception — the same data is often duplicated into multiple tables, one per query pattern, and kept in sync at write time; ad hoc queries outside the modeled access patterns are difficult or impossible without a full scan.

### 2.4 Graph Databases (e.g., Neo4j, Amazon Neptune, ArangoDB)

- **Model unit:** Nodes (entities) and edges (relationships), both of which can carry properties. Relationships are first-class, indexed citizens — not implemented via foreign key joins.
- **Modeling approach:** Model relationships as explicitly as entities — deciding what should be a node vs. an edge property is the key design skill, similar in spirit to entity vs. attribute decisions in ER modeling.
- **When to use:** Highly interconnected data where relationship *traversal depth* is unpredictable or the primary query pattern — fraud detection (ring detection across transactions), recommendation engines, social networks, organizational hierarchies, knowledge graphs feeding retrieval-augmented generation (RAG) pipelines.
- **Tradeoffs:** Excellent for traversal-heavy queries ("find all products purchased by friends-of-friends of this customer") that would require an unbounded number of joins in a relational model; less efficient than columnar/relational for simple bulk aggregation across a whole dataset.

### 2.5 Comparison table

| | Relational | Document | Key-Value | Columnar (wide-column) | Graph |
|---|---|---|---|---|---|
| Design starts from | Entities & normalized structure | Access pattern per document type | Access pattern per key | Access pattern per query (often "one table per query") | Entities *and* relationships, both first-class |
| Schema flexibility | Rigid, enforced | Flexible/semi-structured | Flexible (opaque value) | Flexible per row (sparse columns) | Flexible node/edge properties |
| Join support | Native, arbitrary joins | Limited/discouraged; embed instead | None | None (denormalize per query) | Native, and optimized for deep traversal |
| Consistency model | Strong (ACID) typical | Varies (often eventual, tunable) | Varies (often eventual) | Tunable, often eventual | Varies by product, often ACID at graph level (e.g., Neo4j) |
| Best fit | Transactional systems, complex multi-entity queries, strong integrity needs | Catalogs, profiles, content management, semi-structured data | Caching, sessions, real-time counters | Massive-scale, high-write, time-series/IoT data | Highly connected data, deep relationship traversal, fraud/recommendation/knowledge graphs |
| Weak fit | Very high write throughput at extreme scale; wildly variable schema | Complex multi-document transactions/joins | Anything needing query flexibility | Ad hoc queries outside modeled access patterns | Simple bulk aggregation over the whole dataset |

**Interview-ready framing:** *"I choose the model based on the dominant access pattern and consistency needs, not on what's trendy. If I need strong consistency and flexible ad hoc querying across many related entities, relational wins. If I have a well-known, small set of access patterns at very high scale, I lean columnar or key-value. If the data is naturally hierarchical and read as a unit, document. If relationship traversal itself is the primary query — like multi-hop fraud rings or recommendations — graph wins clearly, because expressing that in SQL means an unbounded number of self-joins."*

---

## 3. Data Vault 2.0 Modeling

**Data Vault** is a modeling methodology (created by Dan Linstedt) purpose-built for the **enterprise data warehouse integration layer** — it sits between raw source systems and the Kimball-style dimensional marts consumers actually query (Chapter 4). It optimizes for **auditability, traceability, and resilience to source-system change**, at the cost of query simplicity (nobody hands a Data Vault schema directly to a BI tool).

### 3.1 The three core table types

| Table type | Purpose | Contains |
|---|---|---|
| **Hub** | Represents a unique business key/entity | The business key (natural key), a surrogate hub key, load timestamp, record source |
| **Link** | Represents a relationship/transaction/association between two or more hubs | Foreign keys to the hubs it connects, a surrogate link key, load timestamp, record source |
| **Satellite** | Represents descriptive, time-varying attributes about a hub or a link | Foreign key to hub/link, load timestamp, record source, all the descriptive attributes, often with a hash-diff for change detection |

```
   HUB_CUSTOMER              LINK_CUSTOMER_ORDER            HUB_ORDER
   ─────────────              ────────────────────            ─────────
   CustomerHK (PK)            OrderCustomerLK (PK)             OrderHK (PK)
   CustomerID (business key)  CustomerHK (FK)                  OrderID (business key)
   LoadDate                   OrderHK (FK)                     LoadDate
   RecordSource               LoadDate                         RecordSource
        │                     RecordSource                          │
        │                                                            │
        ▼                                                            ▼
   SAT_CUSTOMER_DETAILS                                    SAT_ORDER_DETAILS
   ──────────────────────                                   ────────────────
   CustomerHK (FK)                                           OrderHK (FK)
   LoadDate (part of PK)                                     LoadDate (part of PK)
   CustomerName                                              OrderDate
   Email                                                      OrderStatus
   SalesRegion                                                HashDiff
   HashDiff
```

Key design principles:
- **Hubs never store descriptive attributes** — only the business key and metadata about when/where it was first loaded. This means hubs are extremely stable — a new source system feeding the same business key just adds new satellite rows, never requires restructuring the hub.
- **Links model relationships (including many-to-many and even ternary relationships) as their own first-class table**, decoupling relationship structure from descriptive detail — similar in spirit to a junction/associative entity (Chapter 2), but formalized as a standard pattern applied uniformly across the whole warehouse.
- **Satellites are insert-only and fully historized** — every change to a tracked attribute inserts a new satellite row rather than updating in place (conceptually similar to SCD Type 2, but applied uniformly as the *default* pattern for all descriptive data, not a special case reserved for a few "slowly changing" attributes).
- **Multiple satellites per hub/link are normal** — attributes that change at different rates or come from different source systems are split into separate satellites (e.g., `SAT_CUSTOMER_CONTACT_INFO` from the CRM vs. `SAT_CUSTOMER_CREDIT_INFO` from the finance system), so a fast-changing satellite doesn't force full historization of slow-changing attributes it has nothing to do with.

### 3.2 Worked example scenario

Business scenario: track customers, orders, and the relationship between them, integrating data arriving from two source systems (a CRM and an e-commerce platform).

1. `HUB_CUSTOMER` — one row per unique `CustomerID`, regardless of which source system first introduced it.
2. `HUB_ORDER` — one row per unique `OrderID`.
3. `LINK_CUSTOMER_ORDER` — one row per unique (CustomerID, OrderID) pairing — i.e., per "this customer placed this order" fact.
4. `SAT_CUSTOMER_DETAILS` — historized name/email/region attributes, one new row per change, each tagged with which source system supplied it.
5. `SAT_ORDER_DETAILS` — historized order date/status attributes.

This exact structure is implemented in `04-data_vault_modeling.ipynb`, including inserting a satellite update to demonstrate historization, and the notebook closes with a side-by-side comparison against the star schema built in notebook 3.

### 3.3 Data Vault vs. star schema vs. 3NF — when to use which

| | 3NF (OLTP) | Data Vault 2.0 | Star Schema (Kimball) |
|---|---|---|---|
| Primary purpose | Transactional integrity | Auditable, resilient enterprise integration layer | Fast, simple analytical consumption |
| Audience | Application/transactional systems | Data engineers building the warehouse | Business users, analysts, BI tools, AI query agents |
| Resilience to source-system change | Low — schema changes ripple | **High** — hubs/links rarely change; new satellites are additive | Low — dimension/fact restructuring needed if grain or hierarchy changes |
| History tracking | Not built-in (must be added manually, e.g., audit columns) | **Built-in by design** — every satellite is historized by default | Only for attributes explicitly modeled as SCD Type 2+ |
| Query simplicity for end users | Moderate | **Low** — many hub/link/satellite joins needed | **High** — this is the whole point |
| Typical position in architecture | System of record (source) | Integration/raw vault layer | Consumption/presentation layer |

**Interview-ready synthesis:** *"I think of these as three different jobs, not competing choices for the same job: 3NF is how the transactional system of record is built; Data Vault is how I'd build the raw integration layer of an enterprise warehouse when auditability, historization, and resilience to source-system change matter more than query simplicity; and a star schema is what I'd build on top of that integration layer specifically for consumption, because business users and BI tools need query simplicity more than they need audit trails."*

---

## 4. Polyglot Persistence

**Polyglot persistence** is the architectural principle of using **different data stores for different parts of a system**, chosen per workload rather than forcing one database technology to serve every access pattern.

Example architecture for an e-commerce platform:

| Component | Store | Why |
|---|---|---|
| Order transactions, inventory | Relational (PostgreSQL) | Strong consistency, ACID transactions, complex multi-entity queries |
| Product catalog | Document store (MongoDB) | Flexible, evolving schema per product category; read-heavy |
| Session/cart data | Key-value (Redis) | Sub-millisecond reads/writes, TTL expiry built in |
| Clickstream/event logs | Columnar/wide-column (Cassandra) or a data lake table | Massive write throughput, time-series access pattern |
| "Customers who bought X also bought Y" recommendations | Graph (Neo4j) | Deep relationship traversal is the native query pattern |
| Analytics/reporting | Dimensional warehouse (star schema on Snowflake/BigQuery/Redshift) | Optimized for aggregation across the whole business |

**The Data Modeler's role in a polyglot architecture** is not to pick one paradigm and force-fit everything into it, but to model *each* subject area in the paradigm that fits its dominant access pattern — and to make sure there's a clear, governed way to reconcile/integrate data that needs to flow between these stores (which is exactly where things like Data Vault, conformed dimensions, and data governance/master data management, covered further in Chapter 6 and Lesson 3, come in).

**Tradeoff to acknowledge in an interview:** polyglot persistence adds operational complexity (more systems to run, secure, and monitor) and can complicate cross-store consistency and reporting — so it's a deliberate architectural tradeoff, not a default, and should be justified per subject area rather than adopted wholesale "because it's modern."

---

## Key Interview Talking Points

- **Lead with the query-first vs. structure-first framing** — it's the cleanest, most senior-sounding way to explain "how is NoSQL modeling different from relational."
- **Never say "NoSQL means no modeling"** — say the opposite: NoSQL modeling is arguably *more* access-pattern-sensitive than relational, because getting it wrong is much more expensive to fix (schema-on-write flexibility hides design mistakes until they hit production scale).
- **Know Data Vault's three table types cold** (hub = business key, link = relationship, satellite = historized descriptive attributes) and be able to say *why* each exists (resilience to source-system change, auditability).
- **Position Data Vault, 3NF, and star schema as different layers/jobs**, not competing choices — this is the single highest-leverage synthesis point in this chapter.
- **Tie graph databases to Generative AI/RAG** where relevant — knowledge graphs are an increasingly common pattern for grounding LLM retrieval, which connects directly to the JD's Generative AI requirement.
- **Frame polyglot persistence as a deliberate tradeoff**, not a buzzword — added operational complexity must be justified per subject area.

---

## Likely Interview Questions & Model Answers

**Q1. How is modeling for a NoSQL database different from relational modeling?**
> A: Relational modeling is structure-first — you model entities and relationships correctly and normalize them, and the schema stays relatively agnostic to which queries will run against it. Most NoSQL modeling is query-first, or access-pattern-driven — you start from the specific, known queries the application needs to serve at scale and shape the data structure specifically around those patterns, often intentionally duplicating data to make the dominant queries fast. It's not that NoSQL has no modeling discipline — if anything it demands more upfront rigor, because getting the access pattern wrong is expensive to fix once you're at scale, whereas a relational schema can usually absorb a new, unanticipated query with just a new join or index.

**Q2. When would you choose a document database over a relational database?**
> A: When the data is naturally hierarchical and is almost always read and written as a complete unit — a product catalog entry with variable attributes per category, or a user profile with nested preferences. Embedding that hierarchy into one document avoids the joins a relational model would need to reassemble the same object, and document stores tolerate a flexible, evolving schema well, which matters if the shape of "a product" varies significantly by category. I'd stay relational instead if the dominant need is complex, ad hoc, multi-entity queries with strong consistency guarantees, since documents don't join well at scale.

**Q3. Explain Data Vault 2.0 — what are hubs, links, and satellites?**
> A: A hub represents a unique business entity, identified purely by its business key, plus load metadata — hubs deliberately hold no descriptive attributes, which makes them extremely stable over time. A link represents a relationship or transaction between two or more hubs — for example, a customer placing an order — modeled as its own first-class table rather than just a foreign key on one side. A satellite holds the descriptive, time-varying attributes for a hub or link, and satellites are insert-only and fully historized by design, so every change creates a new row rather than overwriting. The combination gives you a warehouse integration layer that's resilient to source-system schema changes and fully auditable, because hubs and links rarely need to change structurally — new source systems or new attributes just mean new satellites.

**Q4. Why would you use Data Vault instead of just building a star schema directly from source systems?**
> A: A star schema is optimized for consumption — query simplicity for business users and BI tools — not for auditability or resilience to upstream change, and it doesn't historize everything by default the way Data Vault does. If I'm integrating multiple source systems into an enterprise warehouse and need full historization, traceability of where every attribute came from, and a structure that won't require a redesign every time a source system changes, I'd build a Data Vault as the integration layer first, then generate Kimball-style star schemas from it for actual consumption. I wouldn't hand a Data Vault schema directly to analysts — that's not what it's designed for.

**Q5. What is polyglot persistence, and what's the Data Modeler's role in it?**
> A: Polyglot persistence is using different data store technologies for different parts of a system based on each workload's dominant access pattern, rather than forcing one database to serve every use case — for example, relational for transactional order data, a document store for a flexible product catalog, Redis for session/cart data, and a graph database for recommendations. My role as the modeler is to design each subject area's model appropriately for the store it lives in, while making sure there's a governed way to integrate and reconcile data that needs to move between stores — which is where things like conformed dimensions and master data management come in. It's a deliberate tradeoff, though — more moving pieces means more operational and consistency complexity, so I'd justify each store choice by its access pattern rather than adopting a store just because it's popular.

**Q6. When would you use a graph database instead of a relational one?**
> A: When the primary query pattern is deep, unpredictable relationship traversal — for example, fraud ring detection across chains of transactions, or "friends of friends" style recommendations. In a relational model, that kind of query requires a self-join for every hop, and the number of hops isn't always known in advance, which gets both slow and awkward to write in SQL. A graph database treats relationships as first-class, indexed citizens, so traversal queries like that are both natural to express and efficient to execute. I wouldn't reach for graph, though, if the dominant need is simple bulk aggregation across the whole dataset — relational or columnar stores handle that better.

**Q7. How would you decide the partition key and clustering columns for a wide-column store like Cassandra?**
> A: I'd start from the specific queries the application needs to serve, not from the entities themselves — in Cassandra the guidance is essentially one table per query pattern. The partition key should group together the data that's always read together in a single query, since Cassandra is efficient at reading a whole partition but expensive at scanning across partitions. Clustering columns then determine the sort order within that partition, typically matching how results need to be ordered — for example, partitioning a table by CustomerID and clustering by OrderDate descending, if "get this customer's recent orders" is the dominant query. If I have several very different access patterns against the same underlying data, I'd expect to denormalize into multiple tables, one per pattern, and keep them in sync at write time.

**Q8. How do graph databases and knowledge graphs relate to Generative AI use cases?**
> A: Graph databases are increasingly used as the grounding layer for retrieval-augmented generation, especially when the value is in relationships between entities rather than just document similarity — a knowledge graph lets an LLM-based agent traverse explicit, structured relationships (e.g., "which products are compatible with which other products, sold by which supplier") rather than relying purely on vector similarity search, which can miss precise relational facts. As a Data Modeler, the skill transfers directly: deciding what should be a node versus an edge property is conceptually the same discipline as deciding what's an entity versus an attribute in ER modeling, just applied in a context where the traversal itself is the primary consumer of the model rather than a downstream BI query.

---

**Previous:** [Chapter 4 — Dimensional Modeling](./04-dimensional-modeling.md)
**Next:** [Chapter 6 — Data Modeling Tools & Governance Basics](./06-data-modeling-tools-and-governance-basics.md)
