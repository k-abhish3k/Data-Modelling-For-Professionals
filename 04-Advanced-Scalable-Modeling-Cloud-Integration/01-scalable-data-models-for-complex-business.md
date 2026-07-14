# Chapter 1: Scalable Data Models for Complex Business Processes

## Why This Matters for the Accenture Data Modeler Role

The job description asks explicitly for someone who can "design and implement scalable data models that support complex business processes." At a systems-integrator like Accenture, this is not academic — you will be dropped into client engagements where the data model you design on day one has to survive mergers, new product lines, regulatory changes, and 10x data growth over the next three to five years without a rebuild. Interviewers are testing whether you think about a data model as a *living contract* between the business and every system that touches the data, not a one-time ER diagram exercise.

Scalability in data modeling has two dimensions that are often conflated:

| Dimension | Question it answers | Typical techniques |
|---|---|---|
| **Volume scalability** | Can the model handle 100x the rows/events without a redesign? | Partitioning, sharding, columnar storage, distribution keys |
| **Complexity scalability** | Can the model absorb new business rules, entities, and relationships without breaking existing consumers? | Schema evolution, versioning, loose coupling, extensible attribution (EAV/JSON sparingly), bounded contexts |

A model can be volume-scalable but complexity-fragile (e.g., a beautifully partitioned fact table with 40 hardcoded columns that breaks every time finance adds a new cost category), or complexity-flexible but volume-fragile (e.g., a fully generic EAV model that scales to any new attribute but collapses under real query load). Senior data modelers are expected to balance both.

## 1. Partitioning Strategies

Partitioning splits a large table into smaller physical or logical segments while presenting a single logical table to consumers. The goal is **partition pruning**: letting the query engine skip segments that cannot contain relevant data.

### 1.1 Common Partitioning Schemes

| Strategy | How it works | Best for | Watch-outs |
|---|---|---|---|
| **Range partitioning** | Rows split by a value range (e.g., `order_date` by month) | Time-series / event data, retention policies | Skew if ranges aren't evenly sized (e.g., Black Friday month vs. February) |
| **List partitioning** | Rows split by discrete category values (e.g., `region` = US, EU, APAC) | Naturally categorical business dimensions | New categories require partition maintenance |
| **Hash partitioning** | A hash function distributes rows evenly across N partitions | Even distribution when no natural range/list key exists | No partition pruning benefit for range queries; good for join co-location |
| **Composite (range + hash)** | E.g., range by month, then hash by customer_id within month | High-volume multi-tenant time-series data | More operational complexity |

### 1.2 Choosing a Partition Key

A good partition key is:
1. **Frequently used in WHERE clauses / filters** — if 90% of queries filter on `order_date`, that is your candidate.
2. **Aligned with data lifecycle** — if you purge data older than 7 years, partitioning by date makes purging a metadata operation (drop partition) instead of a slow `DELETE`.
3. **Not prone to extreme skew** — a partition key like `customer_id` for a business with one whale customer creates a "hot partition."

**Worked example.** A retail client has an `ORDER_FACT` table growing by 50M rows/month. Analysts almost always filter by date range (last 30/90/365 days) and secondarily by region.

- Partition by `order_date` (monthly range partitions) → prunes to the relevant months immediately.
- Within each date partition, cluster/sort by `region` and `store_id` → speeds up the secondary filter and improves compression (co-located similar values compress better in columnar formats).
- Old partitions (> 7 years) are archived to cold storage or dropped to satisfy retention policy — an operation that is near-instant compared to row-by-row deletes.

### 1.3 Partition Pruning in Practice

Partition pruning means the optimizer eliminates entire partitions from a scan plan *before* touching data, based on the query predicate and partition metadata. This is conceptually distinct from an index seek — pruning happens at the partition/segment level, often before any I/O occurs, whereas an index narrows rows *within* a scan. See the accompanying notebook `01-partitioning_sharding_simulation.ipynb` for a hands-on timing comparison between a filtered (pruned) scan and a full scan.

## 2. Sharding

Sharding is horizontal scaling *across compute/storage nodes*, not just logical partitions within one engine. Where partitioning is often transparent to the application (the engine handles routing), sharding frequently requires the application or a routing layer to know which shard holds a given piece of data.

| Aspect | Partitioning | Sharding |
|---|---|---|
| Scope | Usually within a single database/warehouse instance | Across multiple database instances/nodes, often physically separate |
| Transparency | Query engine handles pruning transparently | Application or middleware often needs shard-awareness (though modern distributed databases like CockroachDB, Spanner, Citus abstract this) |
| Primary goal | Query performance, lifecycle management | Horizontal scale-out of both storage AND compute/throughput |
| Cross-shard operations | N/A (single engine) | Expensive — cross-shard joins/transactions need special handling (2PC, saga patterns, or application-side joins) |

### 2.1 Sharding Key Selection

The sharding key decision is one of the highest-stakes choices in a scalable data model because **it is very expensive to change later** (requires re-sharding = re-distributing data across nodes, often with downtime or complex online migration).

Common approaches:
- **Tenant/customer ID** — natural for multi-tenant SaaS platforms; keeps a tenant's data co-located, which is good for queries but can create hot shards for large tenants.
- **Geographic key** — useful for data residency/regulatory requirements (e.g., GDPR requiring EU customer data to stay in the EU).
- **Hash of a natural key** — evens out distribution but scatters related data, making cross-entity queries harder.

### 2.2 A Concrete Business Scenario

A global insurance client models `POLICY` and `CLAIM` entities. They shard by `region_id` because:
1. Claims processing is regulated per-region (data residency).
2. Regional claims volume is roughly even across shards.
3. 95% of queries (claims adjusters, regional reporting) are scoped to one region — cross-region queries (global executive dashboards) are rare and can tolerate a slower federated/aggregated path (e.g., a nightly rollup into a central analytics warehouse).

This illustrates a key principle: **shard along the axis that matches your dominant access pattern and your organizational/regulatory boundaries**, and accept that the rare cross-cutting query will be slower or served from a separately modeled aggregate layer.

## 3. Schema Evolution Without Breaking Downstream Consumers

Complex business processes change constantly — new products, new regulations, acquisitions. A scalable model must evolve without forcing every downstream consumer (BI dashboards, ML pipelines, other microservices) to break or require a synchronized "big bang" deployment.

### 3.1 Safe vs. Unsafe Schema Changes

| Change type | Backward compatible? | Notes |
|---|---|---|
| Add a new nullable column | Yes | Existing readers ignore it; safest change |
| Add a new column with a default value | Yes | New writers populate it; old writers unaffected |
| Add a new table | Yes | No impact on existing consumers |
| Rename a column | **No** | Breaks any consumer referencing the old name — use a view/alias or dual-write period |
| Change a column's data type (widen, e.g., INT → BIGINT) | Usually yes | Narrowing (BIGINT → INT) is unsafe — risk of overflow/truncation |
| Drop a column | **No** | Breaks consumers reading it; deprecate first, monitor usage, then drop |
| Change a column's semantic meaning (same name, new meaning) | **No — silent and dangerous** | Worse than a breaking change because it fails silently; always use a new column/version |
| Add a NOT NULL constraint to an existing column | **No**, unless backfilled | Breaks existing writers that don't populate it |
| Split one table into two (normalization) | No | Requires a compatibility view during transition |

### 3.2 Techniques for Safe Evolution

1. **Additive-first design.** Prefer adding new columns/tables over modifying existing ones. Treat destructive changes as a last resort requiring a deprecation cycle.
2. **Schema versioning.** Especially for event/message schemas (Avro, Protobuf, JSON Schema) — version the schema explicitly (`OrderEvent.v2`) and support N-1 compatibility during rollout.
3. **Compatibility views / contract layers.** Expose a stable "public" view over an evolving physical table so consumers are insulated from internal refactors. This is the data-modeling equivalent of an API's public interface vs. internal implementation.
4. **Expand-contract (parallel change) pattern.** 
   - *Expand*: add the new column/structure alongside the old one, dual-write to both.
   - *Migrate*: move consumers over to the new structure at their own pace.
   - *Contract*: once all consumers have migrated (verified via usage monitoring), remove the old structure.
5. **Data contracts.** Formal agreements (schema + semantics + SLAs) between producing and consuming teams — covered in depth in Chapter 6.
6. **Semantic versioning for schemas.** MAJOR.MINOR.PATCH — breaking changes bump MAJOR, additive changes bump MINOR, so consumers can pin and reason about compatibility.

### 3.3 Designing for Future Business Needs (Proactive Planning)

The JD calls out "proactive planning and design." In practice this means:

- **Anticipate growth axes, don't over-build for them.** Ask "what is likely to change?" (new product lines, new geographies, new regulatory attributes) and leave room — e.g., a generic `attributes` JSON/semi-structured column for low-volume, evolving metadata, while keeping high-volume, well-known attributes as first-class typed columns. This is a deliberate trade-off, not a default.
- **Model at the right grain from the start.** Under-granular fact tables (e.g., storing only daily order totals) can't be un-aggregated later. When in doubt, model at the most atomic grain the business can produce, and aggregate upward with views/marts — you can always summarize; you can't un-summarize.
- **Decouple identifiers from business meaning.** Use surrogate keys (system-generated, meaningless) rather than natural/business keys (like a legacy product SKU) as primary keys, because business keys change meaning or format over time (company reissues SKUs, merges customer numbers after an acquisition) while surrogate keys remain stable anchors.
- **Slowly Changing Dimensions (SCD).** For master data (customer, product, employee) that changes over time, decide up front whether you need history (SCD Type 2) or only current state (SCD Type 1) — retrofitting history tracking after the fact is painful and often impossible for past changes that weren't captured.
- **Design for M&A and org change.** Multi-entity/multi-tenant support (a `business_unit_id` or `legal_entity_id` on shared dimensions) is cheap to add early and extremely expensive to retrofit after an acquisition forces a multi-company model onto a single-company schema.

## 4. Putting It Together: A Worked Scalable Model

**Scenario:** A healthcare payer needs a claims data model expected to grow from 50M to 2B+ claim line items over 5 years, with new claim types and regulatory fields added roughly quarterly.

Design decisions and rationale:

| Decision | Rationale |
|---|---|
| Fact table `CLAIM_LINE_FACT` partitioned by `service_date` (monthly range) | Matches dominant query pattern (date-range reporting) and retention/purge policy |
| Clustered/sorted by `payer_plan_id` within partition | Second-most-common filter; improves compression and pruning within partition |
| Surrogate key `claim_line_sk` (not the source system's claim number) | Source claim numbers get reissued after system migrations; surrogate key is stable |
| `SCD Type 2` on `MEMBER_DIM` and `PROVIDER_DIM` | Regulatory audits require "what did we know about this member/provider at the time of the claim" |
| New regulatory fields added as nullable columns with a `schema_version` tag on the batch load | Additive-first; old loads remain valid, no backfill required immediately |
| Semi-structured `extended_attributes` JSON column for rarely-queried, fast-changing regulatory metadata | Avoids a schema migration for every minor regulatory tweak, at the cost of harder querying — an accepted trade-off for low-volume fields |
| Sharded by `region_id` at the operational (OLTP) tier; single partitioned warehouse table at the analytics tier | Regulatory data residency at the transactional layer; simpler unified reporting at the analytical layer |

This example demonstrates the core theme interviewers probe for: **there is no universal "best" scalable design — only design decisions justified by access patterns, growth trajectory, and organizational/regulatory constraints.**

---

## Key Interview Talking Points

- You understand the difference between **volume scalability** (partitioning, sharding, distribution) and **complexity scalability** (schema evolution, versioning, extensibility) and can speak to both.
- You can justify a partition/shard key choice using **actual query and access patterns**, not a generic rule.
- You default to **additive, backward-compatible schema changes** and use patterns like expand-contract for anything destructive.
- You proactively design for **future business needs** without over-engineering (e.g., grain, surrogate keys, SCD, multi-entity readiness) — you can articulate the cost of *not* doing this upfront versus retrofitting later.
- You can walk through a **concrete worked example** end-to-end, tying each design decision to a business or technical driver.

## Likely Interview Questions and Model Answers

**Q1: What's the difference between partitioning and sharding, and when would you use each?**
> Partitioning divides a table into smaller segments — usually within a single database or warehouse — to enable partition pruning and lifecycle management (e.g., dropping old partitions). It's largely transparent to the application. Sharding distributes data across multiple physical nodes/instances to scale both storage and compute/throughput horizontally, and often requires shard-awareness in the application or a routing layer, unless using a distributed database that abstracts it. I'd use partitioning within a single high-volume table for query performance and retention, and sharding when a single node's storage or throughput capacity is the actual bottleneck, or when regulatory/geographic data residency requires physical separation.

**Q2: How do you choose a partition key for a large fact table?**
> I look at the dominant filter predicates in real or expected query workloads — the column most frequently used in WHERE clauses is the strongest candidate. I also weigh it against the data lifecycle (does this align with retention/purge policy?) and check for skew — a key that creates one enormous partition and many tiny ones defeats the purpose. Time-based columns like transaction date are common because they satisfy all three: frequently filtered, aligned with retention, and generally evenly distributed.

**Q3: How would you evolve a schema without breaking downstream consumers who depend on it?**
> I favor additive-first changes — new nullable columns, new tables — over modifying or removing existing structures. For genuinely breaking changes, like a rename or a semantic change, I use an expand-contract pattern: add the new structure, dual-write, migrate consumers at their own pace with visibility into who's still on the old path, then remove the old structure only once usage drops to zero. For event/message schemas specifically, I version them explicitly and maintain N-1 compatibility during rollout windows.

**Q4: A business key changes format after a company merger. How does your model design prevent this from becoming a crisis?**
> By never using the business/natural key as the primary key or as the basis for downstream joins in the first place — I use a system-generated surrogate key that has no business meaning and therefore no reason to change. The business key becomes just another attribute, and I can map old and new business key formats to the same surrogate via a crosswalk/bridge table without touching any existing relationships.

**Q5: How do you decide the grain of a fact table?**
> I model at the most atomic grain the source system can actually produce — e.g., individual claim line items rather than daily claim totals — because you can always aggregate upward with a view or mart, but you can never recover detail that was never captured. The only exception is when the atomic grain is provably never needed and storage/compute cost materially outweighs the optionality, which is rare with modern columnar/cloud storage costs.

**Q6: What's the risk of using a fully generic EAV (entity-attribute-value) model for maximum flexibility?**
> It solves complexity-scalability (any new attribute fits without a schema change) but usually fails volume-scalability and usability — queries require many self-joins or pivots, type safety and constraints are lost, and query optimizers can't use statistics effectively on a generic value column. I'd reserve EAV-like/semi-structured patterns (e.g., a JSON "extended attributes" column) for genuinely low-volume, rarely-queried, fast-changing metadata, while keeping high-volume, well-understood attributes as first-class typed columns.

**Q7: How do you design a data model to survive a merger or acquisition without a rebuild?**
> I add a lightweight multi-entity dimension early — a business_unit_id or legal_entity_id on shared dimension tables — even if there's only one entity today. It's essentially free to include upfront and extremely costly to retrofit, because retrofitting means touching every fact table, every join, and every downstream report that assumed a single-entity world.

**Q8: What is Slowly Changing Dimension handling and why does it matter for scalability?**
> SCD techniques manage how dimension attributes (like a customer's address or a product's category) change over time. Type 1 overwrites history (simplicity, but loses the past), Type 2 preserves history by versioning rows with effective dates (auditability, correct point-in-time joins to facts). Deciding this upfront matters because if you only find out later that you need history — e.g., for a regulatory audit — you can't reconstruct changes that were never captured; retrofitting SCD Type 2 only protects future changes, not past ones.
