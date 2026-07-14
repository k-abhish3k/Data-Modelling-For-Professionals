# Chapter 5: Performance Optimization for Data Models

## Why This Matters

Scalable and well-integrated models are only useful if they actually perform. Interviewers routinely test whether a Data Modeler understands *why* a query is slow and *which lever* (indexing, denormalization, materialization, partitioning) is the right fix for a given symptom — as opposed to reflexively reaching for "just add an index" or "just denormalize everything." This chapter covers the core performance toolkit and, critically, the anti-patterns that senior interviewers specifically probe for.

## 1. Indexing Strategies

An index is a separate data structure that lets the query engine find rows without scanning the entire table — the fundamental trade-off is **faster reads at the cost of slower writes and extra storage**, because every index must be updated on every insert/update/delete.

### 1.1 Index Types

| Index type | How it works | Best for | Watch-outs |
|---|---|---|---|
| **B-tree (default in most RDBMS)** | Balanced tree structure, ordered | Equality and range queries (`=`, `<`, `>`, `BETWEEN`), sorting | Least effective on low-cardinality columns (e.g., a boolean) |
| **Hash index** | Hash of the key maps directly to a location | Pure equality lookups | Useless for range queries or sorting |
| **Bitmap index** | A bitmap per distinct value | Low-cardinality columns (e.g., `status`, `region`) in read-heavy analytical workloads | Poor for high-write OLTP tables — bitmap updates are expensive |
| **Composite (multi-column) index** | Index on multiple columns in a defined order | Queries filtering/sorting on the same combination of columns | Column order matters — an index on `(a, b)` doesn't efficiently serve a query filtering only on `b` |
| **Covering index** | Includes all columns needed by a query, so the engine never touches the base table ("index-only scan") | High-frequency queries with a stable, small set of selected columns | Extra storage; must be kept in sync with query patterns |
| **Partial/filtered index** | Indexes only rows matching a condition (e.g., `WHERE status = 'active'`) | Queries that almost always filter on a rare condition | Only helps that specific filter |

### 1.2 Choosing What to Index

The decision process, in order:
1. **Identify the actual query patterns** (from slow query logs, not guesswork) — what columns appear in WHERE, JOIN, ORDER BY, GROUP BY clauses most often?
2. **Check selectivity** — an index on a column with only a few distinct values (e.g., `is_deleted` boolean) rarely helps a B-tree index because the engine may still need to scan a large fraction of the table; low-cardinality columns are often better served by bitmap indexes (analytical) or not indexed at all.
3. **Weigh write cost** — a table with heavy insert/update throughput (e.g., an OLTP orders table) should carry only the indexes that pay for themselves; an analytics-only table can afford more.
4. **Prefer composite indexes matching real query shapes** over many single-column indexes, when queries consistently filter on the same combination of columns.

### 1.3 Indexing on Cloud/Columnar Platforms — An Important Caveat

Traditional B-tree indexing is largely **not how modern cloud columnar warehouses (Snowflake, BigQuery, Redshift, Delta Lake) achieve performance** — see Chapter 2. Instead they rely on micro-partitioning/clustering, column pruning, and statistics-based pruning. Conflating "indexing" (an OLTP/row-store concept) with "clustering/partitioning" (a columnar/MPP concept) is a common mistake interviewers listen for — being precise about which technique applies on which platform is a strong signal.

## 2. Query Optimization Fundamentals

### 2.1 How a Query Optimizer Thinks

Most engines use a **cost-based optimizer**: it estimates the cost (I/O, CPU, memory, network shuffle) of multiple possible execution plans using table/column statistics (row counts, cardinality, histograms) and picks the cheapest. Stale statistics are a very common, very fixable cause of bad query plans — a Data Modeler should know to recommend `ANALYZE`/statistics refresh as a first troubleshooting step before redesigning anything.

### 2.2 Common Optimization Levers

| Lever | What it addresses |
|---|---|
| **Predicate pushdown** | Filtering as early as possible, ideally before a join, and ideally at the storage layer (partition/file pruning) |
| **Join order** | Joining smaller/more selective tables first reduces intermediate result size; cost-based optimizers usually handle this automatically given good statistics, but explicit hints or query restructuring sometimes help |
| **Avoiding SELECT \*** | Reduces I/O, especially critical in columnar stores where reading unused columns is pure waste |
| **Avoiding functions on indexed/filtered columns** | `WHERE YEAR(order_date) = 2026` can prevent index/partition pruning, whereas `WHERE order_date BETWEEN '2026-01-01' AND '2026-12-31'` preserves it (this is the same partition-pruning logic from Chapter 1) |
| **Reducing row width early** | Filter and project down to needed columns/rows before joining, not after |
| **Explain plans** | Always validate assumptions with `EXPLAIN` / `EXPLAIN ANALYZE` / `EXPLAIN QUERY PLAN` rather than guessing — see the hands-on demonstration in `04-performance_indexing_demo.ipynb` |

### 2.3 Reading an Explain Plan (Conceptual Walkthrough)

A query plan typically shows, per step: the operation (seq scan, index scan, index-only scan, hash join, nested loop join, sort, aggregate), the estimated vs. actual row counts, and the cost. Key things to look for:

- **Sequential/full table scan where an index scan was expected** → missing index, or the optimizer decided the index wasn't selective enough (often correct for large result fractions — a full scan can be *faster* than an index scan if you're retrieving most of the table, since index scans involve random I/O).
- **Large discrepancy between estimated and actual row counts** → stale statistics.
- **Nested loop join on two large tables** → usually bad; expect a hash or merge join instead — may indicate a missing statistics refresh or an unhelpful join predicate.

## 3. Materialized Views

A materialized view **physically stores** the result of a query (unlike a regular view, which is just a stored query re-executed every time), refreshed on a schedule or incrementally.

| Aspect | Regular view | Materialized view |
|---|---|---|
| Storage | None — logical only | Physical, occupies storage |
| Freshness | Always current (re-run live) | As fresh as the last refresh (full or incremental) |
| Query cost | Full underlying query cost every time | Near-instant read of pre-computed results |
| Best for | Simplifying/abstracting queries, security (row/column-level filtering) | Expensive, frequently-repeated aggregations; dashboards hitting the same rollup repeatedly |

**Trade-off to articulate in an interview:** materialized views trade freshness and storage/refresh compute cost for read speed. The modeling decision is: *how stale can this data be, and how often is this exact aggregation requested?* A materialized view refreshed hourly for a dashboard queried thousands of times a day is an easy win; a materialized view for a report run once a month is usually wasted overhead — a plain view or on-demand query suffices.

Modern platforms increasingly automate this trade-off (Snowflake's automatic clustering plus materialized views with automatic incremental refresh; Databricks' materialized views in Delta Live Tables) but the underlying cost/freshness reasoning is unchanged.

## 4. Partitioning/Clustering for Performance (Cross-Reference)

Covered in depth in Chapters 1 and 2 — partitioning enables pruning (skip irrelevant data before scanning), and clustering/sort order improves compression and in-partition filtering. The performance-specific framing worth restating here: **partition pruning is the single highest-leverage performance technique for large fact tables**, because it reduces the *amount of data read* rather than merely speeding up how it's read — no amount of indexing beats simply not reading the data at all.

## 5. Denormalization for Read Performance

Denormalization deliberately introduces redundancy to avoid expensive joins at read time — the mirror image of normalization's goal of eliminating redundancy to avoid update anomalies.

### 5.1 When Denormalization Is the Right Call

| Signal | Why it favors denormalization |
|---|---|
| Read-heavy, write-light workload | Fewer writes means the redundancy-maintenance cost is paid rarely |
| Reporting/analytics use case (star schema) | Dimensional modeling *is* a structured, principled form of denormalization — dimensions carry descriptive attributes directly rather than requiring the fact table to join through multiple normalized lookup tables |
| High-fan-out join at read time | E.g., every dashboard query joining `orders` → `customers` → `regions` → `countries`; embedding `region_name`/`country_name` directly on the fact/dimension avoids a repeated 3-way join chain |
| API response shaping | As discussed in Chapter 4, API payloads are routinely denormalized relative to the underlying storage |

### 5.2 When Denormalization Is a Trap

- **High-write OLTP entities** — redundant copies of a value (e.g., a customer's name duplicated across every order row) must be kept in sync on every update; this reintroduces update anomalies and is exactly what normalization exists to prevent.
- **Fields that change frequently and retroactively should be correct everywhere** — if `product_name` denormalized onto historical order line items should reflect the name *at the time of sale* (an intentional historical snapshot — appropriate for SCD Type 2 style dimension attributes), that's fine; but if it should always reflect the *current* name and was denormalized purely for read convenience, you now need a fan-out update process to keep it consistent, and it will eventually drift.
- **Premature denormalization** — flattening a model before there's a demonstrated read-performance problem, based on assumption rather than evidence, adds write complexity and storage cost for no measured benefit.

## 6. Common Performance Anti-Patterns

| Anti-pattern | Why it hurts | Better approach |
|---|---|---|
| **Indexing every column "just in case"** | Every index slows every write; many indexes are never used by the optimizer | Index based on observed query patterns and slow query logs |
| **Functions/casts wrapped around filtered columns** | Prevents index/partition pruning (`WHERE CAST(status AS INT) = 1`) | Keep filter predicates in their natural, sargable form |
| **Over-normalization in an analytics model** | Forces many joins for common reporting queries, hurting scan performance and usability | Use dimensional (denormalized-by-design) models for the analytics layer, even if the OLTP source is normalized |
| **High-cardinality partition/shard keys** | "Small files problem" (Chapter 2), too many tiny partitions, pruning overhead exceeds benefit | Partition/shard on lower-cardinality, access-pattern-aligned keys |
| **SELECT \* in production pipelines** | Reads unnecessary columns, especially wasteful in columnar formats; also silently breaks when upstream schema changes add columns | Select explicit columns |
| **Ignoring statistics/ANALYZE** | Optimizer makes bad plan choices on stale cardinality estimates | Schedule regular statistics refresh, especially after large bulk loads |
| **One-size-fits-all model for OLTP and OLAP** | Neither workload is served well (Chapter 4) | Separate physical models connected by a pipeline |
| **Materializing everything "for speed"** | Wastes storage/compute on rarely-queried aggregates, adds staleness and refresh-pipeline complexity | Materialize only for measured, frequent, expensive query patterns |
| **Wide fact tables with dozens of rarely-used columns** | Hurts compression and scan performance for the common case even in columnar stores, and signals unclear grain/design | Split into multiple fact tables by grain/subject area, or move rarely-used attributes to a satellite/bridge table |

## 7. Worked Example: Diagnosing a Slow Dashboard Query

**Scenario:** A sales dashboard query aggregating `SUM(order_amount) GROUP BY region, month` over a 2-billion-row `ORDER_FACT` table takes 45 seconds; the business needs it under 3 seconds.

Diagnostic sequence a senior modeler would follow:
1. **Run `EXPLAIN`/`EXPLAIN ANALYZE`** — check whether it's doing a full scan versus pruning by partition. If `order_date` isn't the partition key and the query implicitly needs a date range, that's the first fix.
2. **Check for a function wrapped around the filter/group column** (e.g., `GROUP BY EXTRACT(MONTH FROM order_date)` preventing partition alignment) — restructure to a sargable form or add a precomputed `order_month` column.
3. **Check statistics freshness** — was this table bulk-loaded recently without a stats refresh?
4. **Evaluate a materialized view** — if this exact aggregation (by region/month) is queried repeatedly throughout the day by many dashboard users, a materialized rollup refreshed on a schedule (e.g., every 15 minutes, or incrementally on load) turns a 45-second scan into a sub-second read against a pre-aggregated table.
5. **Evaluate denormalization** — if `region` currently requires a join through `store` → `region` dimension tables, consider whether region can be carried directly on the fact table (or the join dimension is small enough to be efficiently broadcast/replicated — Chapter 2).

Notice the order: **diagnose before prescribing.** Jumping straight to "add an index" or "denormalize everything" without first checking partition pruning and statistics is exactly the kind of shallow answer that a senior-level interview is designed to catch.

---

## Key Interview Talking Points

- You can name multiple **index types** and match each to the right query shape and workload (OLTP vs. analytical), and you know indexing is largely superseded by clustering/partitioning on modern columnar platforms.
- You understand **materialized views as a freshness-vs-speed trade-off**, not a free performance win.
- You can articulate **when denormalization helps and when it becomes a trap**, tying it back to write frequency and whether historical-snapshot semantics are intended.
- You have a **diagnostic process** (check the plan, check statistics, check pruning, then consider structural changes) rather than reflexively reaching for one fix.
- You can list performance **anti-patterns** from real experience, not just name techniques.

## Likely Interview Questions and Model Answers

**Q1: How would you decide which columns to index on a large OLTP table?**
> I'd start from actual query patterns — slow query logs or known high-frequency queries — rather than indexing speculatively, since every index adds write overhead. I'd check selectivity, since low-cardinality columns often don't benefit from a standard B-tree index, and I'd favor composite indexes that match the real combination of columns used together in WHERE/JOIN/ORDER BY clauses over many single-column indexes. On a write-heavy table I'd be conservative, because each additional index is paid for on every insert and update.

**Q2: Why doesn't traditional indexing matter as much on Snowflake or BigQuery?**
> Those platforms are columnar and achieve performance primarily through automatic micro-partitioning, column pruning, and statistics-based partition/file skipping rather than traditional B-tree indexes on rows. My job on those platforms shifts from choosing indexes to making sure data is loaded or clustered in a way that aligns with common filter patterns, so the engine can prune large chunks of data before scanning at all.

**Q3: When would you use a materialized view instead of a regular view?**
> When the same expensive query — usually an aggregation over a large table — is run frequently by many consumers, and the business can tolerate some staleness between refreshes. A materialized view trades freshness and refresh compute/storage cost for near-instant reads. If the query is rarely run or needs to always reflect live data, a regular view or direct query is more appropriate; materializing it would just add refresh overhead without a real benefit.

**Q4: Give an example of when denormalization is the right design choice, and one where it's a trap.**
> It's right in a dimensional/analytics model — embedding a region name directly on a fact or dimension table avoids repeated multi-table joins on every reporting query, and the workload is read-heavy so the redundancy is cheap to maintain. It's a trap on a high-write OLTP table where, say, a customer's name is duplicated across every order row — every time the customer updates their name, you need a fan-out update across potentially millions of rows, reintroducing exactly the update anomalies normalization exists to prevent, unless the denormalized value is intentionally a historical snapshot rather than meant to stay current.

**Q5: A query that used to be fast is now slow after a large bulk load. What's your first suspicion?**
> Stale statistics. A large bulk load can shift the table's actual cardinality and distribution significantly, and if the optimizer's statistics weren't refreshed afterward, it may choose a bad plan — for example a nested loop join it would never pick with accurate row estimates. I'd run an EXPLAIN ANALYZE to compare estimated versus actual row counts; a large gap points straight at statistics, which is a much cheaper fix than a schema redesign.

**Q6: What's wrong with adding an index to every column that appears anywhere in a WHERE clause?**
> Every index has to be maintained on every write, so indexing indiscriminately slows down inserts and updates, often for indexes the optimizer rarely or never chooses to use — especially on low-selectivity columns where a full scan is actually competitive with or faster than an index scan. I'd rather index deliberately based on demonstrated query patterns and selectivity than apply a blanket rule.

**Q7: How does partition pruning relate to indexing, and why do you consider it higher-leverage for large fact tables?**
> Indexing speeds up how efficiently you find rows within data that still gets scanned or touched. Partition pruning eliminates entire chunks of data from consideration before any scan happens at all, based on partition metadata. For a very large fact table, reducing the total data read is usually a bigger performance lever than optimizing how a scan of that data is executed — you can't out-index a scan of data you didn't need to touch in the first place.

**Q8: Walk me through how you'd diagnose a slow dashboard query on a multi-billion-row fact table.**
> First I'd look at the query plan to see whether partition pruning is happening at all — if the filter isn't hitting the partition key or is wrapped in a function that defeats pruning, that's usually the biggest win available. Then I'd check statistics freshness, especially after any recent bulk loads. If the query is structurally sound but simply expensive and repeated often by many users, I'd evaluate a materialized view or incremental rollup. Only after ruling those out would I consider a structural change like denormalizing a frequently-joined dimension directly onto the fact table — I don't jump straight to a schema redesign before confirming the plan and statistics are already optimal.
