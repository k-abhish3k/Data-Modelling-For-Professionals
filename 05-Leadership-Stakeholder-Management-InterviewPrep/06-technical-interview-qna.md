# Chapter 6: Technical Interview Q&A Bank

This chapter is a drill bank spanning Lessons 1–4. Each answer is intentionally concise (2–5 sentences) — the length you should actually give in a live interview before pausing for a follow-up, not an essay. Organize your prep by reading a category straight through, then quizzing yourself with the questions hidden.

---

## A. Data Modeling Fundamentals (ER Modeling & Normalization)

**A1. What's the difference between a logical and a physical data model?**
A logical data model describes entities, attributes, and relationships in business terms, independent of any specific database technology — it captures *what* the data means. A physical data model translates that into implementation-specific structures: actual table names, column data types, indexes, partitioning, and constraints for a target platform. Keeping them distinct lets you validate business meaning with stakeholders before committing to technology-specific trade-offs.

**A2. Explain 1NF, 2NF, and 3NF with a practical example of a violation.**
1NF requires atomic values and no repeating groups (a column storing `"red,blue,green"` violates it). 2NF requires every non-key attribute to depend on the *whole* primary key, not part of it (in a composite key `(order_id, product_id)`, storing `product_name` violates 2NF because it depends only on `product_id`). 3NF requires non-key attributes to depend only on the key, not on other non-key attributes (storing both `zip_code` and `city` where city is derivable from zip is a 3NF violation, a transitive dependency).

**A3. When would you deliberately denormalize a model?**
When read/query performance for known, high-frequency access patterns outweighs the storage cost and update-anomaly risk of duplication — typically in reporting/analytical layers rather than transactional systems. A common example is embedding a customer's current region into a fact table to avoid a join on every query, accepting that the value reflects "region at time of load" rather than always-current, which must be an explicit, documented trade-off, not an accident.

**A4. What is a surrogate key, and why prefer it over a natural key?**
A surrogate key is a system-generated, meaningless identifier (e.g., an auto-incrementing integer or UUID) used as the primary key instead of a business/natural key. It insulates the model from natural keys changing, being reused, or colliding across source systems (as in Chapter 4's order-management case study), and it's typically more efficient for indexing and joins than composite or text-based natural keys.

**A5. Explain the difference between one-to-many and many-to-many relationships, and how you'd model the latter.**
One-to-many means a single parent record relates to multiple child records, but each child relates to only one parent (one customer, many orders). Many-to-many means records on both sides can relate to multiple records on the other side (students and courses), and it's modeled by introducing a bridge/associative table holding foreign keys to both entities, often carrying additional attributes specific to the relationship itself (e.g., enrollment date).

**A6. What is referential integrity and how do you enforce it?**
Referential integrity guarantees that a foreign key value always corresponds to an existing primary key value in the referenced table — no orphaned child records. It's enforced via database-level foreign key constraints in transactional systems, or, in analytical/big-data platforms that often don't enforce FKs physically for performance reasons, through data quality rules, lineage checks, and load-time validation instead.

---

## B. Dimensional Modeling & Data Warehousing

**B1. What's the difference between a star schema and a snowflake schema?**
A star schema has a central fact table joined directly to fully denormalized dimension tables (one join hop). A snowflake schema normalizes dimensions into multiple related tables (e.g., splitting `dim_product` into product, category, and subcategory tables), reducing storage redundancy at the cost of more joins. Star schemas are generally preferred for BI query simplicity and performance; snowflaking is used selectively for very large, slowly-changing dimensions like a huge product hierarchy.

**B2. Explain the concept of "grain" in a fact table and why getting it wrong is costly.**
Grain is the precise definition of what a single row in the fact table represents — e.g., "one row per order line per fulfillment shipment." Getting it wrong causes silent double-counting (if the grain is finer than assumed) or loss of necessary detail (if too coarse), and both are expensive to fix after downstream reports have already been built against the wrong assumption — as covered in Chapter 4's retail case study, where changing the grain required a compatibility view to avoid breaking existing dashboards.

**B3. What are the four Slowly Changing Dimension (SCD) types, and when do you use each?**
Type 0 keeps the original value forever (immutable attributes). Type 1 overwrites the old value with no history (use when the business only cares about current state). Type 2 adds a new row with effective/expiry dates and a current-flag to preserve full history (use when the business needs "as of a point in time" accuracy, e.g., what a sales rep's territory was last quarter). Type 3 adds a separate column for the previous value, capturing only one prior state (used rarely, for limited "compare to last value" needs).

**B4. What is a conformed dimension and why does it matter?**
A conformed dimension is a shared dimension (like `dim_date` or `dim_customer`) used consistently across multiple fact tables/data marts, with the same keys, definitions, and attributes — enabling consistent "drill across" analysis between subject areas (e.g., comparing sales and support-ticket volume by the same customer definition). Without conformance, different teams build subtly incompatible versions of "customer," reproducing the exact conflict resolved in Chapter 4's Customer 360 case study.

**B5. What's the difference between a fact table and a bridge table?**
A fact table stores measurable, quantitative business events at a defined grain (sales amount, quantity). A bridge table resolves many-to-many relationships between a fact and a dimension, or between two dimensions, without introducing incorrect fan-out in the fact table itself — for example, connecting order lines to multiple partial shipments, as in Chapter 4's fulfillment example.

**B6. Explain additive, semi-additive, and non-additive facts with an example of each.**
Additive facts can be summed across all dimensions (sales quantity, revenue). Semi-additive facts can be summed across some dimensions but not others — most commonly account balances, which can be summed across accounts but not across time (you don't sum a balance across 12 months, you take the ending balance). Non-additive facts can't be meaningfully summed at all, like a ratio or percentage (e.g., a profit margin percentage), which must be recalculated from its additive components rather than aggregated directly.

**B7. What is Data Vault modeling, and how does it differ from a Kimball dimensional model?**
Data Vault decomposes entities into Hubs (business keys), Links (relationships), and Satellites (descriptive, time-variant attributes), optimizing for auditability, historical traceability, and resilience to source system change, at the cost of query complexity. Kimball dimensional modeling optimizes for direct BI query performance and business usability via facts and dimensions. In practice they're often combined: Data Vault as an auditable integration layer, with a Kimball star schema built on top for reporting consumption.

**B8. How would you model a "role-playing dimension," like a single date dimension used for order date, ship date, and delivery date on the same fact?**
Rather than creating three physically separate date tables, you create separate foreign keys on the fact table (`order_date_key`, `ship_date_key`, `delivery_date_key`), each referencing the same underlying `dim_date` table through different views or aliases at query time. This keeps the dimension conformed and avoids maintaining redundant copies of essentially the same calendar data.

---

## C. Data Governance & Data Quality

**C1. What are the core dimensions of data quality, and how would you measure one?**
The common dimensions are accuracy, completeness, consistency, timeliness, uniqueness, and validity. To measure completeness, for example, you'd calculate the percentage of non-null values in a required field against total row count, ideally as an automated, scheduled rule rather than a one-time manual check, with results tracked over time to catch regressions.

**C2. What is master data management (MDM) and how does it relate to data modeling?**
MDM is the discipline (and often the tooling) for creating and maintaining a single, trusted "golden record" for core business entities (customer, product, vendor) that are used consistently across multiple systems. As a data modeler, MDM directly shapes how you design golden-record entities and their relationships to source-system-specific records — the `dim_party` golden record and its bridges to billing accounts and households in Chapter 4's Customer 360 case study is a direct MDM modeling pattern.

**C3. What's the difference between a data dictionary and a business glossary?**
A data dictionary is a technical inventory of database objects — table names, column names, data types, constraints. A business glossary defines business terms and concepts (e.g., what "active customer" means) in business language, independent of any specific table, and is then mapped to its physical implementation. Both matter, but the glossary is what actually prevents miscommunication between stakeholders and technical teams, as discussed in Chapter 2.

**C4. Explain data lineage and why it matters for governance.**
Data lineage tracks a data element's origin and every transformation it undergoes from source to consumption, answering "where did this number come from and how was it derived." It's essential for debugging discrepancies, auditing regulatory-sensitive fields, assessing the downstream impact of a proposed schema change before making it, and building trust when a stakeholder questions a report's numbers.

**C5. How would you approach classifying and protecting PII within a data model?**
I'd tag PII at the column level during modeling — not as an afterthought — using a classification scheme (e.g., direct identifier, quasi-identifier, sensitive) captured in metadata, then apply masking, tokenization, or row/column-level security appropriate to each classification and the consuming audience's need-to-know. This needs to be a modeling-time decision because retrofitting PII protection after a model is in wide use is far more disruptive.

**C6. What is a data steward, and how do they differ from a data owner?**
A data owner is typically accountable at a business/organizational level for a data domain (e.g., a VP of Finance owning financial data) — accountable for policy and outcomes. A data steward is the operationally responsible person who defines and enforces data quality rules, definitions, and access policies day-to-day for that domain, often collaborating directly with data modelers, as in the steward-approval workflow in Chapter 4's data catalog case study.

**C7. How do data governance requirements influence data model design decisions?**
Governance requirements shape decisions like whether to use Type 2 history tracking (for audit requirements), how to structure access control (row-level security needs a tenant/ownership attribute modeled explicitly), retention policy (may require an `effective_date`/`purge_date` pattern), and classification metadata capture — all of which are far cheaper to build into the model from the start than to retrofit after regulatory pressure forces a redesign.

---

## D. Generative AI

**D1. At a high level, how does a large language model generate text, and why does that matter for how you use it in data modeling work?**
An LLM predicts the most probable next token given the preceding context, based on patterns learned during training — it does not "look up" facts from a database by default. That matters practically: an LLM can produce fluent, plausible-sounding but factually wrong output (a hallucinated column name or an invented business rule), so any GenAI-assisted modeling output needs verification against real source systems or stakeholder confirmation before being trusted.

**D2. What is Retrieval-Augmented Generation (RAG), and why would you use it over just prompting a model with a large context?**
RAG retrieves relevant, grounded content from an external knowledge source (e.g., a vector database of verified metadata) at query time and includes it in the prompt, so the model's answer is anchored to real, current, citable information rather than only its training data. It's preferable to stuffing everything into context because it scales to knowledge bases far larger than any context window, keeps answers current without retraining, and lets you trace an answer back to its source, as in Chapter 4's data catalog case study.

**D3. What are embeddings, and how are they used in a RAG or semantic search system?**
Embeddings are dense numerical vector representations of text (or other data) where semantic similarity corresponds to proximity in vector space — texts with similar meaning end up close together even if they don't share exact words. In RAG, both the knowledge base content and the user's query are embedded, and a vector similarity search retrieves the most semantically relevant chunks to feed into the LLM's context.

**D4. How would you evaluate whether a GenAI-generated data model or documentation output is trustworthy enough to use?**
I treat GenAI output as a first draft requiring the same verification discipline as a junior teammate's work: cross-check generated definitions or schema suggestions against actual source data/DDL, have a subject-matter owner or steward review and explicitly approve before anything is marked authoritative, and never let AI-generated content skip the review gate simply because it looks polished — as implemented in the steward-approval workflow of Chapter 4's catalog case study.

**D5. Describe a concrete way you'd use GenAI to accelerate data modeling work, beyond generating boilerplate SQL.**
Concrete uses include: drafting a first-pass business glossary or data dictionary from legacy DDL and scattered documentation for human review; summarizing lengthy legacy requirements documents before a stakeholder workshop; generating candidate ER diagrams from a plain-English requirements description as a discussion starter; and explaining unfamiliar legacy schema/column naming conventions to speed up onboarding. In each case, the AI accelerates a draft; a person still validates the substance.

**D6. What is prompt engineering, and why does it matter in a data modeling / RAG context?**
Prompt engineering is deliberately structuring instructions, context, and examples given to an LLM to reliably get accurate, appropriately-scoped output — e.g., explicitly instructing a RAG-backed assistant to answer only from retrieved context and to say "not found" rather than guessing when the retrieved metadata doesn't cover the question. In a governed data context, well-engineered prompts (with explicit grounding and citation instructions) are a meaningful control against hallucination, not just a quality-of-answer tweak.

**D7. What are the risks of using GenAI in a regulated or compliance-sensitive data environment, and how do you mitigate them?**
Risks include hallucinated or subtly incorrect outputs being trusted as fact, sensitive data being sent to an external model without proper controls, and opaque "black box" decisions in compliance-relevant contexts (like entity resolution merges) that can't be explained to an auditor. Mitigations include human-in-the-loop approval for anything consequential (as with billing-account merges in Chapter 4's Customer 360 case study, kept advisory-only), data handling controls appropriate to the model's deployment (private/VPC-hosted models for sensitive data where required), and always retaining an explainable, auditable trail for decisions with real business consequence.

**D8. How would you explain the difference between fine-tuning and RAG to a non-technical stakeholder deciding which to invest in?**
Fine-tuning further trains the model itself on your specific examples so its general behavior/style adapts, which is better suited to teaching a consistent tone or specialized task pattern but is costly to update and doesn't inherently "know" your current, ever-changing metadata. RAG instead keeps the model as-is and feeds it your current, real information at query time, which is cheaper to keep up-to-date and far better suited to something like a data catalog search where the underlying tables and definitions change constantly.

---

## E. Cloud, Scalability & Performance

**E1. What is data partitioning, and how would you choose a partition key for a large fact table?**
Partitioning splits a large table into smaller physical segments based on a column's value (commonly a date), so queries and maintenance operations only need to scan relevant partitions instead of the whole table. I'd choose a partition key aligned with the dominant query filter pattern (most analytical queries filter by date range) and with reasonably even data distribution across partitions to avoid a few oversized "hot" partitions.

**E2. Explain the difference between horizontal and vertical scaling, and which is more common in modern cloud data platforms.**
Vertical scaling adds more resources (CPU, memory) to a single node; horizontal scaling adds more nodes and distributes load/data across them. Modern cloud data platforms (cloud data warehouses, distributed query engines) are built around horizontal scaling because it has no hard ceiling and allows elastic, pay-for-what-you-use capacity, whereas vertical scaling eventually hits a hardware ceiling and requires downtime to resize.

**E3. What's the difference between batch and streaming (real-time) data ingestion, and how does that affect data model design?**
Batch ingestion processes data in scheduled chunks (hourly/nightly), which is simpler and often good enough for reporting use cases with tolerance for some latency. Streaming ingestion processes events continuously/near-real-time, which often requires the model to handle out-of-order or late-arriving data explicitly (e.g., watermarking, upsert-friendly keys) and favors append-friendly, idempotent load patterns over full-table overwrites.

**E4. What is Change Data Capture (CDC), and why is it preferred over full-table reloads at scale?**
CDC captures only the inserted, updated, or deleted rows since the last extraction (often by reading a database transaction log) rather than re-extracting the entire source table each time. At scale, this dramatically reduces load time and source system load — as in Chapter 4's retail case study, where moving to CDC-based incremental loading cut batch processing from 6 hours to under 25 minutes.

**E5. How would you design a data model to support both real-time operational queries and heavy analytical workloads without one degrading the other?**
Generally by physically separating the two workloads: an operational/transactional store optimized for fast, small reads/writes (often normalized, indexed for point lookups), feeding into a separate analytical store (dimensional/columnar, optimized for large scans and aggregations) via CDC or scheduled replication, so heavy analytical queries never compete for resources with operational traffic on the same system.

**E6. What is data mesh, and how does it change the data modeler's role compared to a centralized data warehouse approach?**
Data mesh decentralizes data ownership to domain teams, each responsible for producing and modeling their own data as a governed "data product" with clear contracts/interfaces, rather than one central team owning all modeling. As a data modeler in a mesh, the role shifts toward defining strong interoperability standards (conformed keys, shared glossary, interface contracts) across domains and consulting/enabling domain teams to model well themselves, rather than being the sole modeler for the whole enterprise.

---

## F. Architecture & Application Integration

**F1. How do you decide between a normalized relational model and a NoSQL document model for a given use case?**
I look at query pattern predictability and relationship complexity: relational/normalized models suit workloads with many ad-hoc queries, complex joins, and strong consistency/transactional needs; document models suit workloads with a known, stable access pattern per entity (fetch one aggregate document at a time), flexible/evolving schemas, and where denormalizing relationships into a single document avoids costly joins at high scale.

**F2. What's the role of an API contract in ensuring a data model integrates cleanly with application design?**
An API contract defines the exact shape, types, and semantics of data exchanged between the application layer and the data layer, acting as a stable interface so the underlying model can evolve without breaking every consuming application, and so application designers don't need to know internal model details. Designing the model with the contract's needs in mind (not exposing internal surrogate keys unnecessarily, for example) keeps application and data teams properly decoupled.

**F3. How would you approach integrating a new data model with an existing application's data layer without a disruptive big-bang migration?**
I'd favor an incremental approach: build the new model alongside the old one, dual-write or use CDC to keep both in sync during a transition window, migrate read paths (or specific application features) over gradually while validating against the old system, and only decommission the old model once the new one has been proven in production under real load — directly mirroring the compatibility-view approach used for supply chain's dashboards in Chapter 4's retail case study.

**F4. What is a semantic layer, and why is it useful in a modern data architecture?**
A semantic layer sits between the underlying physical data model and the tools/users querying it, defining business-friendly metrics, dimensions, and terminology once (e.g., "revenue" defined consistently) so different BI tools and consumers don't each reimplement — and potentially misdefine — the same business logic independently. It also gives you a place to evolve the physical model without breaking every downstream report, as long as the semantic layer's contract stays stable.

**F5. How does event-driven architecture affect the way you model data?**
Event-driven architectures center on immutable events (things that happened) rather than only current-state records, which favors append-only, timestamped fact-like structures and often benefits from an event-sourcing-style pattern where current state is derived/replayed from the event log rather than stored as the primary source of truth. It requires modeling explicit event schemas/contracts up front, since many independent consumers depend on them remaining stable.

**F6. When integrating data from multiple microservices each with their own database, how do you handle entity consistency across them?**
Since each microservice typically owns its own data store (database-per-service), I wouldn't try to force a single shared schema across them; instead I'd rely on well-defined event contracts or APIs for cross-service data sharing, and build a separate, explicitly governed integration/analytics layer (a data warehouse or data product) that reconciles and conforms entities across services — accepting eventual consistency between services as a deliberate trade-off rather than a defect to eliminate.
