# Chapter 4: Dimensional Modeling

> Lesson 1 of 5 — *Data Modeling Fundamentals*
> Track: Accenture "Data Modeler" Interview Prep

## Learning Objectives

By the end of this chapter you will be able to:

- Contrast the Kimball and Inmon philosophies for data warehouse design.
- Explain star schema vs. snowflake schema and when to choose each.
- Define "grain" and explain why it's the single most important decision in dimensional modeling.
- Classify fact tables (transaction, periodic snapshot, accumulating snapshot) and dimension tables, including conformed dimensions.
- Explain and give worked examples of Slowly Changing Dimension (SCD) Types 0 through 6.
- Explain bridge tables and factless fact tables and when each is needed.

---

## 1. Kimball vs. Inmon: Two Philosophies

These are the two foundational approaches to building a data warehouse, and "compare Kimball and Inmon" is a near-guaranteed interview question for any Data Modeler role touching analytics.

| | **Kimball (Bottom-Up / Dimensional)** | **Inmon (Top-Down / Corporate Information Factory)** |
|---|---|---|
| Core idea | Build dimensional data marts organized around business processes first; the "warehouse" is the union of well-integrated marts | Build a single, normalized (3NF) enterprise data warehouse first; dimensional data marts are derived *from* it downstream |
| Starting point | A specific business process (e.g., "Sales") | The entire enterprise's data landscape |
| Schema style | Star schema (denormalized, fact + dimension tables) | 3NF relational model at the core; marts are dimensional |
| Speed to value | Faster — deliver one subject area quickly | Slower — enterprise model must mature before marts are trustworthy |
| Integration approach | **Conformed dimensions** (shared, standardized dimensions like Date/Customer used across every mart) glue marts together over time | Single integrated model from the start avoids inconsistency by construction |
| Risk | Marts can drift apart if conformed dimensions aren't governed carefully | Longer time-to-value; risk of the enterprise model never "finishing" |
| Best fit | Agile-friendly, incremental analytics delivery, most common in modern cloud data warehouses | Highly regulated, enterprise-wide consistency-first environments |

**Modern reality (2026-era answer that plays well in interviews):** the industry has largely converged on a Kimball-flavored approach for the *consumption* layer, often built on top of a more normalized or Data Vault-modeled (Chapter 5) integration layer — effectively blending both philosophies: **Inmon-style integration underneath, Kimball-style dimensional marts on top for consumption.** This "hybrid" answer signals current, practical experience rather than reciting a decades-old textbook rivalry as if it's still an either/or choice.

---

## 2. Star Schema vs. Snowflake Schema

### 2.1 Star Schema

A central **fact table** surrounded by **dimension tables**, each joined directly to the fact table by a single join (one hop) — visually resembles a star.

```
                    ┌───────────────┐
                    │  DIM_DATE      │
                    └───────┬───────┘
                            │
┌───────────────┐   ┌──────┴────────┐   ┌───────────────┐
│ DIM_CUSTOMER   ├───┤  FACT_SALES    ├───┤ DIM_PRODUCT    │
└───────────────┘   └──────┬────────┘   └───────────────┘
                            │
                    ┌───────┴───────┐
                    │  DIM_STORE     │
                    └───────────────┘
```

Dimension tables are typically **denormalized** — e.g., `DIM_PRODUCT` holds `ProductName`, `Category`, `Subcategory`, `Brand` all flattened into one wide table, even though Category/Subcategory/Brand could themselves be normalized into separate tables.

### 2.2 Snowflake Schema

Dimension tables are **normalized** into sub-dimensions, so a dimension "snowflakes" out into related tables instead of staying flat.

```
┌───────────────┐   ┌──────────────┐   ┌───────────────┐
│ DIM_CATEGORY   ├───┤ DIM_PRODUCT   ├───┤  FACT_SALES    │
└───────────────┘   └──────────────┘   └──────┬────────┘
                                                │
                                        ┌───────┴───────┐
                                        │  DIM_DATE      │
                                        └───────────────┘
```

Here, `DIM_PRODUCT` only holds a `CategoryID` foreign key, and category attributes (name, department, manager) live in a separate `DIM_CATEGORY` table.

### 2.3 Comparison

| | Star Schema | Snowflake Schema |
|---|---|---|
| Dimension normalization | Denormalized (flat) | Normalized (multiple related tables) |
| Query complexity | Simpler — fewer joins | More complex — extra joins per snowflaked dimension |
| Query performance | Generally faster for typical BI queries | Can be slower due to extra joins (though modern columnar engines narrow this gap significantly) |
| Storage | More redundancy | Less redundancy |
| Ease of understanding for business users / BI tools | High — flat, intuitive | Lower — more tables to navigate |
| Maintenance of hierarchies (e.g., Category → Department) | Redundant updates if hierarchy changes | Single point of update |
| Typical recommendation | **Default choice** for most modern analytics/BI, especially with columnar cloud warehouses (Snowflake, BigQuery, Redshift) | Used selectively — very large, deeply hierarchical dimensions, or storage-constrained environments |

**Interview-ready position:** *"I default to star schema because query simplicity for BI tools and analysts — and increasingly for AI-driven text-to-SQL agents — outweighs the storage savings of snowflaking, especially on modern columnar warehouses where storage is cheap and joins across many normalized dimension tables slow both humans and query optimizers down. I'd snowflake selectively, e.g., a very large, slowly-changing hierarchical dimension where update consistency matters more than query simplicity."*

---

## 3. Grain: The Most Important Decision in Dimensional Modeling

**Grain** is the precise definition of what a single row in a fact table represents. Kimball's methodology insists grain be declared *before* choosing dimensions or measures, because every other decision flows from it.

Examples of grain statements:
- "One row per line item, per order" (fine grain — supports drill-down to individual products)
- "One row per order" (coarser — loses product-level detail)
- "One row per customer, per day" (a daily snapshot grain)

**Why grain matters so much:** mixing grains in a single fact table (e.g., some rows are order-level totals, others are line-item detail) silently corrupts every aggregate query run against it — `SUM(SalesAmount)` will double-count. A senior Data Modeler is expected to catch and prevent grain-mixing before it ships.

**Rule of thumb:** always model at the *lowest* (most atomic) grain the business can supply and reasonably needs, because you can always aggregate up from atomic grain in a query, but you can never recover detail from a fact table that was built too coarse.

---

## 4. Fact Table Types

| Type | Grain | Characteristics | Example |
|---|---|---|---|
| **Transaction fact table** | One row per discrete business event | Most granular; additive measures; rows are inserted once and rarely updated | One row per sales transaction line item |
| **Periodic snapshot fact table** | One row per entity per fixed time interval (day/week/month) | Captures state at regular intervals, even if nothing happened (useful for balances/levels); semi-additive measures common | One row per account per month-end, showing account balance |
| **Accumulating snapshot fact table** | One row per process instance, updated repeatedly as the process moves through milestones | Rows are *updated in place* as new milestone dates/facts become known — unusual among fact tables in that it's mutable | One row per order, with columns for OrderDate, ShippedDate, DeliveredDate, each filled in as the order progresses |

```
TRANSACTION FACT              PERIODIC SNAPSHOT FACT         ACCUMULATING SNAPSHOT FACT
─────────────────             ───────────────────────         ───────────────────────────
OrderLineID  Amount            AccountID  MonthEnd  Balance     OrderID  OrderDt  ShipDt  DeliverDt
1            50.00              A1        2026-05   1,200.00    O1       01-02    01-04   01-07
2            75.00              A1        2026-06   1,350.00    O2       01-03    NULL    NULL   ← still
3            20.00              A2        2026-05     300.00                                     in flight,
(insert-only,                  (one row per account            (row for O2 gets UPDATED           updated
never updated)                  per month, even if no            in place when it ships)           later
                                 activity — captures the
                                 "state," not just events)
```

**Measure additivity** matters when choosing/using fact types:
- **Additive** measures can be summed across *any* dimension (e.g., `SalesAmount` across product, time, customer). Typical of transaction facts.
- **Semi-additive** measures can be summed across some dimensions but not others — e.g., account `Balance` can be summed across accounts but not across time (summing 12 monthly balances doesn't give a meaningful annual "balance"; you'd average or take the period-end value instead). Typical of periodic snapshots.
- **Non-additive** measures can't be summed at all — e.g., a ratio like `UnitPrice` or a percentage; these are typically recomputed from additive components (`SUM(Revenue)/SUM(Quantity)`), not summed directly.

---

## 5. Dimension Tables and Conformed Dimensions

A **dimension table** provides the descriptive context ("who, what, where, when, how") for the measures in a fact table. Dimensions are typically wide, denormalized, and change much less frequently than facts.

**Conformed dimensions** are dimensions built once, to a shared standard, and reused across multiple fact tables/data marts — this is the mechanism Kimball uses to keep independently-built marts consistent with each other over time. If `DIM_DATE` and `DIM_CUSTOMER` are conformed, a Sales mart and a Support Tickets mart can be safely joined/compared ("revenue per customer vs. support tickets per customer") because both marts share the exact same customer and date dimension keys and definitions. Without conformance, each mart risks building its own slightly-different notion of "Customer," making cross-mart analysis unreliable or outright wrong.

**Interview-ready point:** conformed dimensions are the practical mechanism that makes the "bottom-up" Kimball approach scale to enterprise-wide consistency without needing Inmon's full top-down enterprise model built first — governance of the conformed dimension bus matters as much as the individual star schemas.

---

## 6. Slowly Changing Dimensions (SCD) Types 0–6

SCDs answer the question: **when an attribute of a dimension changes in the source system (e.g., a customer moves to a new city, or gets a new sales region), how does the dimension table reflect that change over time?** This is one of the highest-yield topics for a Data Modeler interview — expect it to be probed in real depth.

| Type | Strategy | History kept? | Typical use case |
|---|---|---|---|
| **Type 0** | Retain original — never update the attribute once loaded | None (frozen at original value) | Attributes that must never change by policy, e.g., original signup date/channel |
| **Type 1** | Overwrite — update the attribute in place | None (only current value survives) | Correcting data entry errors; attributes where history genuinely doesn't matter (e.g., fixing a misspelled name) |
| **Type 2** | Add a new row — insert a new dimension row with a new surrogate key, and flag old/new rows with effective dates and/or a current-flag | Full history, one row per version | The classic, most common SCD pattern — e.g., tracking a customer's sales region over time so historical sales stay attributed to the region that was correct *at the time of sale* |
| **Type 3** | Add a new column — keep "previous value" and "current value" as separate columns on the same row | Limited history (typically only one prior value) | When the business only ever needs to compare "current vs. immediately previous," e.g., `CurrentRegion` / `PriorRegion` |
| **Type 4** | Add a history table — current values stay in the main dimension table; a separate history table captures every change | Full history, separated from the "hot" current table | High-churn attributes where keeping history inline would bloat the main dimension and slow common queries |
| **Type 5** | Type 1 + Type 4 hybrid — current dimension carries a "mini-dimension" key for frequently-changing attributes, combined with a Type 4 history table | Current + queryable history via mini-dimension | Very high-cardinality, fast-changing attributes (e.g., customer behavioral segments) combined with stable attributes |
| **Type 6** | Combine Type 1 + Type 2 + Type 3 ("Hybrid SCD") — add a new row like Type 2 (full history), but also maintain "current value" columns on *every* historical row (Type 1 style) so you can filter history by either the value that was true *at the time* or the value that is true *today* | Full history AND easy "as of today" filtering | Advanced reporting requirements needing both "as it was" and "as it is now" views from the same row |

### 6.1 Worked example: Type 2 SCD (the one you must know cold)

Business rule: track a customer's `SalesRegion` over time so historical sales stay attributed to the region that was accurate when the sale happened.

**Before the change** — `DIM_CUSTOMER`:

| CustomerSK (surrogate) | CustomerID (natural) | CustomerName | SalesRegion | EffectiveDate | ExpirationDate | IsCurrent |
|---|---|---|---|---|---|---|
| 501 | C01 | Acme Corp | West | 2024-01-01 | 9999-12-31 | Y |

**Customer C01 moves from West to East region on 2026-03-15.** A Type 2 update:

1. **Expire** the current row: set `ExpirationDate = 2026-03-14`, `IsCurrent = N` on `CustomerSK 501`.
2. **Insert** a new row with a new surrogate key: `CustomerSK 812`, same `CustomerID = C01`, `SalesRegion = East`, `EffectiveDate = 2026-03-15`, `ExpirationDate = 9999-12-31`, `IsCurrent = Y`.

| CustomerSK | CustomerID | CustomerName | SalesRegion | EffectiveDate | ExpirationDate | IsCurrent |
|---|---|---|---|---|---|---|
| 501 | C01 | Acme Corp | West | 2024-01-01 | 2026-03-14 | N |
| 812 | C01 | Acme Corp | East | 2026-03-15 | 9999-12-31 | Y |

Every fact row loaded **before** 2026-03-15 references `CustomerSK 501` (West), and every fact row loaded on/after that date references `CustomerSK 812` (East) — so `SUM(Sales) GROUP BY SalesRegion` correctly reports historical West-region sales as West, even though the customer is in the East region today. This is *why* dimensional models use surrogate keys instead of the natural key directly as the fact table's foreign key — the surrogate key is what allows the same real-world customer to have multiple valid dimension rows over time.

This exact pattern (expire old row, insert new row, repoint new facts) is implemented step by step in `03-dimensional_modeling_star_schema.ipynb`.

### 6.2 Choosing an SCD type in an interview

A strong answer names the tradeoff explicitly: *"Type 1 is cheapest but destroys history — fine for corrections, wrong for anything analytically meaningful like region or tier. Type 2 is the default for attributes where historical accuracy of facts matters, at the cost of a growing dimension table and needing effective-dated joins. Type 3 only works when you truly never need more than one prior value. I'd reach for Type 4/5/6 only when Type 2 alone becomes awkward — e.g., a very high-churn attribute that would bloat the dimension, or a hard requirement to filter history by both 'as-of-then' and 'as-of-now' simultaneously."*

---

## 7. Bridge Tables and Factless Fact Tables

### 7.1 Bridge Tables

A **bridge table** resolves a many-to-many relationship between a fact table and a dimension (a situation the simple star schema can't represent directly without double-counting). Classic example: a bank account can have multiple account holders, and an account holder can have multiple accounts — `FACT_ACCOUNT_BALANCE` can't have a single clean foreign key to `DIM_CUSTOMER`.

```
DIM_CUSTOMER ──N───M── BRIDGE_ACCOUNT_CUSTOMER ──M───N── FACT_ACCOUNT_BALANCE (via DIM_ACCOUNT)
```

A bridge table often carries a **weighting factor** (e.g., "ownership percentage") so that additive measures can be allocated correctly across the many-to-many join rather than double-counted when summed.

### 7.2 Factless Fact Tables

A **factless fact table** has no numeric measures at all — it exists purely to record that an *event occurred* or that a *relationship exists*, and its value comes entirely from counting rows.

- **Event tracking example:** `FACT_STUDENT_ATTENDANCE(DateKey, StudentKey, ClassKey)` — there's no "measure" column; the fact that a row exists *is* the fact. Queries count rows to answer "how many students attended class X on date Y."
- **Coverage/relationship example:** `FACT_PROMOTION_COVERAGE(DateKey, ProductKey, StoreKey)` — records which products were on promotion at which stores on which dates, with no numeric measure; it's later joined against `FACT_SALES` to answer "did promoted products sell better than non-promoted ones?"

---

## Key Interview Talking Points

- **Give the modern hybrid answer on Kimball vs. Inmon** rather than treating it as a binary choice — shows current, practical judgment.
- **Say "grain first" unprompted** whenever you're asked to design a fact table — it's the single strongest signal of Kimball methodology fluency.
- **Know SCD Type 2 mechanics precisely** (expire old row, insert new row, surrogate key repointing, effective/expiration dates, current flag) — this is asked constantly and is easy to get subtly wrong under pressure if you haven't rehearsed it.
- **Distinguish additive / semi-additive / non-additive measures** — this differentiates "I've used a star schema" from "I understand why it's built the way it is."
- **Bring up conformed dimensions** when discussing enterprise scale — it answers "how do you keep multiple data marts consistent?" before it's even asked.
- **Mention bridge tables and factless facts only when relevant** — they're advanced-but-real patterns that show depth beyond the textbook star schema.

---

## Likely Interview Questions & Model Answers

**Q1. What's the difference between Kimball and Inmon approaches to data warehousing?**
> A: Kimball is bottom-up — you build dimensional data marts around individual business processes first, and tie them together over time with conformed, shared dimensions. Inmon is top-down — you build a single normalized enterprise data warehouse first, then derive dimensional marts from it. Kimball gets value delivered faster and fits agile delivery well; Inmon front-loads consistency at the cost of speed. In practice, most modern architectures I'd advocate for are a hybrid: a more integrated or Data Vault-modeled layer underneath for consistency and auditability, with Kimball-style star schemas on top as the actual consumption/BI layer.

**Q2. What is "grain" in dimensional modeling, and why is it decided first?**
> A: Grain is the precise definition of what one row in a fact table represents — for example, "one row per order line item." It has to be decided before choosing dimensions or measures because every other decision depends on it: which dimensions are even valid at that grain, and whether a measure is additive at that grain. If you mix grains in a single fact table — some rows at order level, others at line-item level — every SUM aggregation against that table becomes silently wrong through double-counting. My rule of thumb is to always model at the most atomic grain available, since you can aggregate up in a query but can never recover detail that wasn't captured.

**Q3. Explain the difference between star and snowflake schema, and which do you prefer?**
> A: Star schema keeps dimension tables denormalized and flat, joined directly to the fact table in one hop. Snowflake schema normalizes dimensions into sub-tables, so a dimension can join through multiple hops. I default to star schema for most analytics because it's simpler for both BI tools and analysts to query, and modern columnar warehouses handle the storage redundancy cheaply. I'd snowflake selectively — for example, a very large, deeply hierarchical dimension where keeping the hierarchy normalized avoids painful update anomalies when the hierarchy itself changes.

**Q4. Explain SCD Type 2 with an example.**
> A: Type 2 tracks full history by inserting a new dimension row whenever a tracked attribute changes, rather than overwriting it. Say a customer's sales region changes from West to East. I'd expire the current row — setting its expiration date and a current-flag to 'N' — and insert a brand-new row with a new surrogate key, the same natural/business key, the new region value, and a new effective date with the current-flag set to 'Y'. Fact rows loaded before the change keep referencing the old surrogate key, so historical sales stay correctly attributed to the West region, while new fact rows reference the new surrogate key for East. This is exactly why dimension tables use surrogate keys rather than natural keys as the join target from the fact table — it's what allows one real-world entity to have multiple valid historical versions.

**Q5. What's the difference between a transaction fact table, a periodic snapshot, and an accumulating snapshot?**
> A: A transaction fact table has one row per discrete business event, is insert-only, and is the most granular. A periodic snapshot has one row per entity per fixed time interval — like an account balance at every month-end — even if nothing happened that period, which lets you track semi-additive measures like balances over time. An accumulating snapshot has one row per process instance — like an order — that gets updated in place as the process passes through milestones, with columns for each milestone date. It's the one fact table type that's genuinely mutable by design, which is unusual since most fact tables are insert-only.

**Q6. What's a conformed dimension, and why does it matter?**
> A: A conformed dimension is a dimension — like Date or Customer — built once to a shared standard and reused across multiple fact tables or data marts, with the same keys and definitions everywhere it's used. It's the mechanism that lets independently-built marts stay comparable to each other; without it, a Sales mart's notion of "Customer" and a Support mart's notion of "Customer" could quietly diverge, making any attempt to join or compare across marts unreliable. Conformed dimensions are really what makes the Kimball bottom-up approach scale to enterprise-wide consistency without needing a full top-down model built first.

**Q7. What is a factless fact table, and when would you use one?**
> A: It's a fact table with no numeric measures — its rows exist purely to record that an event happened or that a relationship existed, and the analytical value comes from counting rows rather than summing a column. A common example is attendance tracking: a row per student per class per date, with no measure column, used to answer "how many students attended." Another is a coverage table recording which products were promoted at which stores on which dates, which gets joined against an actual sales fact table to analyze promotion effectiveness.

**Q8. When would you need a bridge table in a dimensional model?**
> A: When a fact table needs to relate to a dimension in a many-to-many way that a simple foreign key can't represent — for example, a bank account with multiple joint account holders. I'd introduce a bridge table between the account dimension and the customer dimension, often carrying a weighting or allocation factor, so that additive measures like account balance can be correctly split across account holders instead of being double-counted if you naively joined the fact table straight to all customers on an account.

---

**Previous:** [Chapter 3 — Normalization & Denormalization](./03-normalization-denormalization.md)
**Next:** [Chapter 5 — NoSQL and Modern Modeling](./05-nosql-and-modern-modeling.md)
