# Chapter 2: Modeling Considerations on Modern Cloud Data Platforms

## Why This Matters

Accenture engagements are overwhelmingly cloud-first — Snowflake, Databricks, Azure Synapse/Fabric, Redshift, and BigQuery dominate modern client landscapes. A Data Modeler who only knows textbook relational normalization (3NF, indexes, foreign keys as enforced constraints) will struggle in an interview once the conversation turns to "how would you model this on Snowflake?" or "what's different about Delta Lake?" This chapter covers how *physical* modeling diverges from traditional RDBMS practice once you move to cloud MPP (massively parallel processing) warehouses and lakehouse architectures, while your *logical* modeling skills (entities, relationships, normalization theory) remain the constant foundation underneath.

## 1. The Core Shift: Logical Modeling Stays, Physical Modeling Changes

| Layer | Traditional RDBMS (Oracle, SQL Server) | Cloud MPP / Lakehouse |
|---|---|---|
| Conceptual/logical model | Entities, relationships, normalization | **Unchanged** — same discipline applies |
| Primary keys / foreign keys | Enforced constraints, indexes | **Often declared but not enforced** (Snowflake, most lakehouses) — used for documentation/optimizer hints only |
| Indexes | B-tree, bitmap, etc., manually tuned | Largely replaced by automatic **micro-partitioning**, **clustering keys**, **Z-ordering**, **file layout** |
| Storage | Row-oriented, tightly coupled to compute | **Columnar**, and in lakehouses, storage/compute are **decoupled** |
| Joins | Optimized via indexes & statistics on a single node | Distributed/shuffle joins across compute nodes; **co-location and distribution keys** matter enormously |
| Schema enforcement | Strict, transactional (ACID) | Varies: Snowflake/Synapse are strict; raw data lake zones are often schema-on-read; Delta Lake/Iceberg bring ACID back to the lake |

The interview-relevant takeaway: **normalization theory and entity/relationship modeling are platform-agnostic and still matter**, but the *physical* implementation decisions — how data is distributed, sorted, and organized on disk/in object storage — look very different, and that's where cloud-specific expertise is evaluated.

## 2. Snowflake

### 2.1 Micro-Partitions

Snowflake automatically divides every table into micro-partitions — contiguous units of storage, roughly 50-500MB uncompressed, generated automatically as data is loaded. Unlike traditional partitioning, **you do not manually declare partitions**; Snowflake stores metadata (min/max values, distinct counts) about each micro-partition and uses it to prune irrelevant micro-partitions from a scan automatically, based on the *natural ordering* of data as it was ingested.

Implication for modeling: **load order and ingestion pattern matter**. If you load data already roughly sorted by a column you'll frequently filter on (e.g., `event_date`), Snowflake's automatic pruning is naturally effective. If data arrives out of order (e.g., late-arriving events scattered across many micro-partitions by date), pruning effectiveness degrades over time — this is where clustering keys come in.

### 2.2 Clustering Keys

A clustering key is an explicit hint telling Snowflake which column(s) to keep co-located within micro-partitions, maintained via background re-clustering. It's the closest analog to a traditional index, but it doesn't create a separate structure — it reorganizes the base table's physical layout.

**When to define a clustering key:**
- Table exceeds many GB/TB and query performance on a specific filter column is degrading.
- Natural ingestion order diverges from the primary query filter column (e.g., data lands by `load_timestamp` but 90% of queries filter by `customer_region`).

**When to avoid it:** small tables, tables with naturally well-clustered ingestion (e.g., append-only event tables loaded in date order and always queried by date) — clustering has a re-clustering cost (compute credits) that isn't worth paying without a demonstrated query performance problem.

### 2.3 Zero-Copy Cloning

Snowflake's `CREATE TABLE ... CLONE` creates a new table/schema/database that shares the underlying micro-partitions with the source (metadata-only operation, near-instant, no extra storage cost until data diverges via copy-on-write).

**Modeling implication:** this fundamentally changes how you design for environments and testing. Rather than modeling separate "dev/test/prod" ETL pipelines that physically copy data, a common pattern is:
- Clone production schemas into dev/test instantly for realistic testing without duplicating storage cost.
- Clone a table before a risky bulk update as a cheap rollback point.
- Support "time travel" style what-if modeling (e.g., clone at a specific point before a bad load).

This is a genuinely cloud-native capability with no real traditional-RDBMS equivalent at this cost/speed, and it changes how you architect CI/CD and QA data flows (see Chapter 6).

### 2.4 Distribution / Multi-Cluster Warehouses

Snowflake separates storage from compute — multiple independently-sized "virtual warehouses" can query the same underlying tables concurrently without contention. Modeling implication: you don't need to worry about physical co-location for join performance the way you would with distribution keys in Redshift — Snowflake's engine handles shuffle joins dynamically. Your job shifts toward *logical* correctness and *query pattern-informed* clustering rather than manual distribution key tuning.

## 3. Databricks / Delta Lake

### 3.1 Delta Tables

Delta Lake brings ACID transactions, schema enforcement, and time travel to files stored in object storage (Parquet + a transaction log). Compared to raw Parquet/CSV in a data lake, Delta tables give you:
- **Schema enforcement and evolution** (`mergeSchema`, `overwriteSchema` options) — controlled, not accidental.
- **ACID transactions** — concurrent writers don't corrupt the table.
- **Time travel** — query `VERSION AS OF` or `TIMESTAMP AS OF` for historical states, useful for audit and reproducibility.
- **`MERGE INTO`** — enables efficient upsert patterns, critical for CDC-style loading (see Chapter 4).

### 3.2 The Medallion Architecture

The medallion (bronze/silver/gold) pattern is the dominant modeling philosophy on Databricks and is frequently referenced in interviews:

| Layer | Purpose | Modeling characteristics |
|---|---|---|
| **Bronze** | Raw, immutable ingestion from source systems | Schema-on-read or loosely typed; append-only; preserves source fidelity (including bad/duplicate records) for reprocessing/audit |
| **Silver** | Cleansed, conformed, deduplicated | Typed schemas enforced; business keys resolved; joins across sources begin; roughly analogous to a normalized/staging layer |
| **Gold** | Business-level aggregates and marts | Denormalized, dimensional (star schema) or highly aggregated tables optimized for BI/reporting consumption |

This maps closely to the staging → intermediate → mart layering used in dbt-style transformation modeling (Chapter 6) — the same conceptual pipeline, expressed in lakehouse terminology. Being able to draw this parallel explicitly is a strong interview signal.

### 3.3 Z-Ordering

Databricks' analog to Snowflake's clustering key: `OPTIMIZE table ZORDER BY (col)` co-locates related data within files using a space-filling curve across *multiple* columns simultaneously (unlike simple single-column sort order), improving data skipping for multi-column filters.

### 3.4 Partitioning on Delta Lake

Delta/Spark-style partitioning (e.g., `PARTITIONED BY (event_date)`) creates actual directory-level splits in object storage — closer to traditional range partitioning than Snowflake's automatic micro-partitioning. Modeling guidance: **partition by low-cardinality, frequently-filtered columns only** (e.g., date at day/month grain, not customer_id which could create millions of tiny partitions/files — the "small files problem," a well-known Spark/lakehouse anti-pattern that degrades performance).

## 4. Azure Synapse / Microsoft Fabric

### 4.1 Synapse Dedicated SQL Pools (MPP)

Azure Synapse dedicated pools are a classic MPP architecture requiring explicit **distribution strategy** per table:

| Distribution type | How it works | Best for |
|---|---|---|
| **Hash distributed** | Rows distributed across 60 compute nodes by hash of a chosen column | Large fact tables — choose a high-cardinality column involved in frequent joins/aggregations (e.g., a foreign key to the dimension most joined against) to minimize data movement (shuffling) during joins |
| **Round-robin** | Rows distributed evenly, no logical grouping | Staging tables where you'll immediately reshuffle anyway; simplest default |
| **Replicated** | Full copy of the table on every compute node | Small dimension tables (a few million rows or fewer) — avoids shuffle entirely for joins against large fact tables |

This is a much more manual, RDBMS-adjacent modeling decision than Snowflake's largely automatic approach — Synapse dedicated pools require you to actively reason about data movement, which is a favorite interview probe point ("why would you replicate a dimension table instead of hash-distributing it?").

### 4.2 Microsoft Fabric / OneLake

Fabric unifies Synapse, Power BI, and Data Factory concepts around a single logical data lake (OneLake) using Delta Parquet as the common format, with "shortcuts" allowing virtual (non-copying) access to data across workspaces. Modeling implication: it pushes toward a **lakehouse-first, single-copy-of-truth** philosophy — model your gold/mart layer once in Delta format and let multiple engines (Power BI's Direct Lake mode, Spark, SQL) query it without materializing separate copies, which reduces the classic problem of divergent "shadow" copies of the same conformed data.

## 5. Comparison Summary

| Consideration | Snowflake | Databricks/Delta Lake | Synapse Dedicated Pool |
|---|---|---|---|
| Partition/cluster mechanism | Automatic micro-partitions + optional clustering key | Explicit `PARTITIONED BY` + `ZORDER` | Explicit distribution (hash/round-robin/replicate) |
| PK/FK enforcement | Declared, not enforced | Not enforced (constraints are metadata-only / limited) | Declared, not enforced by default in most MPP configs |
| Storage/compute coupling | Decoupled (multi-cluster warehouses) | Decoupled (clusters vs. object storage) | Coupled within a dedicated pool (though serverless pool decouples) |
| Cloning / time travel | Zero-copy clone; Time Travel (up to 90 days) | Time travel via Delta log versions | Limited; relies on backups/restore points |
| Typical modeling pattern | Star schema or wide denormalized tables in a warehouse | Medallion (bronze/silver/gold) | Star schema, hash-distributed facts + replicated dimensions |
| Small-file sensitivity | Handled automatically | Manual concern (small files problem) | N/A (columnstore-managed) |

## 6. Worked Example: Choosing a Physical Design Across Platforms

**Scenario:** A `SALES_FACT` table (5B rows/year) joins to `PRODUCT_DIM` (50K rows) and `CUSTOMER_DIM` (20M rows). Primary query pattern: filter by `sale_date` range, join to both dimensions, aggregate by `product_category` and `region`.

- **On Snowflake:** Load in `sale_date` order (natural clustering from ingestion); optionally define an explicit clustering key on `sale_date` if late-arriving data disrupts natural ordering over time. No distribution key decisions needed — rely on the engine's automatic shuffle join handling.
- **On Databricks/Delta:** Partition `SALES_FACT` by `sale_date` at month grain (avoids small-files problem versus day-grain on lower-volume tables, but day-grain is fine here given 5B rows/year). Z-ORDER by `product_id` and `region` to speed up the secondary filter/join columns within each date partition.
- **On Synapse dedicated pool:** Hash-distribute `SALES_FACT` on `customer_id` (high cardinality, avoids skew, matches a frequent join). Replicate `PRODUCT_DIM` (small, avoids shuffle). Consider whether `CUSTOMER_DIM` at 20M rows is small enough to replicate (borderline — usually hash-distributed on its own key instead, accepting the join shuffle cost as a trade-off against replication overhead).

The reasoning process — not the specific answer — is what interviewers are evaluating: identify the dominant access pattern, then apply the platform's specific physical modeling levers to serve it.

---

## Key Interview Talking Points

- You clearly separate **logical modeling** (platform-agnostic: entities, relationships, normalization) from **physical modeling** (platform-specific: partitioning, clustering, distribution).
- You can name the platform-specific physical tuning mechanism for at least three major cloud platforms and explain *when* to use it, not just *what* it is.
- You understand that primary/foreign keys are often **declared but not enforced** on cloud warehouses, and can explain the implication (data quality becomes a modeling+pipeline responsibility, not a database-enforced guarantee).
- You can explain the medallion architecture and explicitly connect it to the staging/intermediate/mart layering used in dbt-style modeling.
- You know the "small files problem" and why naive high-cardinality partitioning is an anti-pattern on lakehouse platforms.

## Likely Interview Questions and Model Answers

**Q1: How does modeling on Snowflake differ from modeling on a traditional RDBMS like Oracle?**
> The logical modeling discipline — entities, relationships, normalization — stays the same. What changes is physical modeling: Snowflake automatically micro-partitions data and prunes based on metadata, so I don't design indexes; instead I think about ingestion order and, for very large tables, an explicit clustering key if the natural load order doesn't match the dominant filter pattern. I also stop relying on the database to enforce primary/foreign keys — Snowflake allows declaring them for documentation and optimizer hints, but doesn't enforce them, so referential integrity has to be enforced upstream in the pipeline or via data quality checks.

**Q2: When would you define a clustering key in Snowflake, and when would you avoid it?**
> I'd define one when a table is large (many GB to TB+), query performance on a specific filter column is measurably degrading, and the natural ingestion order doesn't align with that filter column — for example, data lands by load timestamp but queries filter by customer region. I'd avoid it on smaller tables or tables where ingestion order already matches the query pattern, because re-clustering consumes compute credits continuously and isn't worth the cost without a demonstrated problem.

**Q3: Explain the medallion architecture and how it relates to other transformation modeling patterns you know.**
> Bronze is raw, immutable, schema-flexible ingestion that preserves source fidelity for reprocessing. Silver is cleansed, deduplicated, and conformed — types enforced, business keys resolved, first joins across sources. Gold is business-level, often dimensional or aggregated, optimized for BI consumption. It's conceptually the same pipeline as dbt's staging → intermediate → mart layering, just using lakehouse terminology — both encode the principle of progressively refining and adding business meaning to data as it moves through layers, with each layer independently testable and reusable.

**Q4: What's the "small files problem" and how does it affect how you'd partition a Delta table?**
> Partitioning by a high-cardinality column, like customer_id, on a Spark/Delta table creates a huge number of small partition directories, each potentially containing tiny files. This hurts performance because the engine has to open and manage metadata for many small files instead of efficiently scanning fewer, larger ones. I mitigate this by partitioning only on low-cardinality, frequently-filtered columns like date at day or month grain, and using Z-ORDER for secondary multi-column filtering within partitions instead of over-partitioning.

**Q5: On Azure Synapse dedicated SQL pools, how would you decide between hash-distributing and replicating a dimension table?**
> I replicate small dimension tables — roughly a few million rows or fewer — because a full copy on every compute node eliminates data movement during joins against large fact tables, which is usually the single biggest performance lever in an MPP system. For larger dimensions, replication becomes expensive to store and maintain, so I hash-distribute on a column that's frequently used to join against the fact table, accepting some shuffle cost as the trade-off.

**Q6: Why does Snowflake's zero-copy cloning matter for how you design environments and testing pipelines?**
> It changes the cost/speed calculus for having realistic dev/test environments. Traditionally, giving a QA environment a full copy of production data means duplicating storage and running a slow ETL copy job. Zero-copy cloning makes that a near-instant, metadata-only operation with no extra storage cost until data diverges. As a modeler, that means I can design CI/CD and testing workflows that clone production-scale data confidently, rather than testing against a stale or synthetic subset that might hide real-world data issues.

**Q7: If primary and foreign keys aren't enforced on most cloud warehouses, how do you ensure referential integrity?**
> Referential integrity shifts from being a database guarantee to being a pipeline and testing responsibility. I rely on data quality checks in the transformation layer — for example, dbt tests for uniqueness, not-null, and relationships (foreign key existence checks) run on every build — plus monitoring for orphaned records. The declared (but unenforced) keys still matter because the query optimizer uses them for join elimination and documentation, so I still declare them even though the database won't reject bad data on my behalf.

**Q8: How would you model a fact table differently on Databricks versus Snowflake for the same 5-billion-row-a-year dataset?**
> On Databricks, I'd explicitly partition by date at an appropriate grain to avoid the small-files problem, and use Z-ORDER on secondary filter/join columns. On Snowflake, I generally wouldn't manually partition at all — I'd rely on automatic micro-partitioning and only add an explicit clustering key if natural load order diverges from the dominant query pattern over time. The Databricks approach requires more upfront, explicit physical design; the Snowflake approach is more reactive — you tune it after observing real query performance.
