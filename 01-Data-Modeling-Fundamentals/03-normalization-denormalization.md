# Chapter 3: Normalization & Denormalization

> Lesson 1 of 5 — *Data Modeling Fundamentals*
> Track: Accenture "Data Modeler" Interview Prep

## Learning Objectives

By the end of this chapter you will be able to:

- Define functional dependency and use it to justify every normal form.
- Walk an unnormalized table step by step through 1NF, 2NF, 3NF, BCNF, 4NF, and 5NF.
- Identify update, insert, and delete anomalies in an unnormalized design.
- Explain why and when to deliberately denormalize, and the OLTP vs. OLAP tradeoffs involved.
- Answer senior-level interview questions distinguishing 3NF vs. BCNF and 4NF vs. 5NF (a common differentiator question).

---

## 1. Why Normalize? Functional Dependencies and Anomalies

**Normalization** is the process of organizing attributes and tables to minimize data redundancy and eliminate certain classes of data inconsistency, guided by a formal theory of **functional dependencies**.

### 1.1 Functional Dependency (FD)

An attribute (or set of attributes) **B** is *functionally dependent* on attribute (or set) **A**, written `A → B`, if knowing the value of A always determines exactly one value of B. Example: `StudentID → StudentName` — given a StudentID, there is exactly one StudentName.

- **Full functional dependency:** B depends on the *entire* composite key A, not just part of it.
- **Partial functional dependency:** B depends on only *part* of a composite key — this is what 2NF eliminates.
- **Transitive functional dependency:** B depends on C, and C depends on A, so B indirectly depends on A (`A → C → B`) — this is what 3NF eliminates.

### 1.2 The Three Anomalies Normalization Prevents

| Anomaly | Description | Example in an unnormalized table |
|---|---|---|
| **Update anomaly** | The same fact is stored in multiple rows; updating it in one row but not others leaves the data inconsistent | Changing a customer's address requires updating it in every row for every order that customer placed |
| **Insert anomaly** | You cannot record a fact until an unrelated fact is also available | You can't add a new Product to the catalog until it appears on an Order, because Product only exists as columns on the Order table |
| **Delete anomaly** | Deleting a row unintentionally destroys an unrelated fact | Deleting the only order a customer ever placed deletes all knowledge of that customer |

Normalization is not "a rule for its own sake" — every normal form is a targeted fix for one of these anomalies, caused by one specific category of functional dependency. That framing — "normalization eliminates anomalies by removing dependencies that don't belong in a table" — is the single most important sentence to be able to say confidently in an interview.

---

## 2. Worked Example: From Unnormalized to 3NF, Step by Step

This is the same walkthrough implemented in code in `02-normalization_walkthrough.ipynb`. We start with a single, denormalized "everything in one spreadsheet" table typical of what a business hands a modeler at the start of a project.

### 2.0 Starting point — Unnormalized Table (UNF)

| OrderID | OrderDate | CustomerID | CustomerName | CustomerCity | ProductID | ProductName | Category | UnitPrice | Quantity |
|---|---|---|---|---|---|---|---|---|---|
| 1001 | 2026-01-05 | C01 | Acme Corp | Chicago | P01 | Widget A | Hardware | 12.50 | 3 |
| 1001 | 2026-01-05 | C01 | Acme Corp | Chicago | P02 | Widget B | Hardware | 8.00 | 1 |
| 1002 | 2026-01-06 | C02 | Bolt LLC | Denver | P01 | Widget A | Hardware | 12.50 | 5 |
| 1003 | 2026-01-07 | C01 | Acme Corp | Chicago | P03 | Gadget C | Software | 25.00 | 2 |

Problems visible immediately:
- `CustomerName` and `CustomerCity` repeat on every row for the same customer (update anomaly risk).
- `ProductName`, `Category`, `UnitPrice` repeat for every order that includes that product.
- `OrderDate` repeats once per order line, even though it's a fact about the *order*, not the *order line*.
- We cannot record a new customer or product until they appear on an order (insert anomaly).

### 2.1 First Normal Form (1NF)

**Rule:** Each column holds a single, atomic value; each row is uniquely identifiable; no repeating groups.

Our starting table is actually already close to 1NF *if* we assume each row already represents one (Order, Product) line — but a genuinely common real-world violation looks like this instead, with products crammed into one cell:

| OrderID | CustomerID | Products (repeating group) |
|---|---|---|
| 1001 | C01 | P01:3, P02:1 |

**Fix:** split the repeating group into its own row per value, so every cell holds one atomic fact:

| OrderID | CustomerID | ProductID | Quantity |
|---|---|---|---|
| 1001 | C01 | P01 | 3 |
| 1001 | C01 | P02 | 1 |

Combined with the customer/product descriptive columns from our starting table, our working 1NF table is the flat table shown in section 2.0 — every cell atomic, no repeating groups, and (critically for 1NF specifically) every row uniquely identifiable, here by the composite key `(OrderID, ProductID)`.

### 2.2 Second Normal Form (2NF)

**Rule:** Must be in 1NF, and every non-key attribute must depend on the **entire** primary key — no partial dependencies on composite keys.

Our 1NF table's key is `(OrderID, ProductID)`. Let's check every non-key column against the *full* key:

| Column | Depends on | Full or partial dependency? |
|---|---|---|
| OrderDate | OrderID only | **Partial** (doesn't need ProductID) |
| CustomerID | OrderID only | **Partial** |
| CustomerName | CustomerID (→ OrderID) only | **Partial** (transitively, see 3NF too) |
| CustomerCity | CustomerID only | **Partial** |
| ProductName | ProductID only | **Partial** |
| Category | ProductID only | **Partial** |
| UnitPrice | ProductID only | **Partial** |
| Quantity | OrderID **and** ProductID | **Full** ✓ (this is genuinely a fact about the order line) |

Everything except `Quantity` is a partial dependency — a huge red flag, and exactly what 2NF is designed to catch. **Fix:** split into tables where every non-key column depends on the *whole* key of its own table.

```
ORDER (OrderID PK)                    ORDER_LINE (OrderID, ProductID PK)
 - OrderDate                           - Quantity
 - CustomerID                           (Quantity IS fully dependent on
                                          both OrderID and ProductID — stays)

CUSTOMER (CustomerID PK)              PRODUCT (ProductID PK)
 - CustomerName                        - ProductName
 - CustomerCity                        - Category
                                        - UnitPrice
```

### 2.3 Third Normal Form (3NF)

**Rule:** Must be in 2NF, and no non-key attribute may depend on another non-key attribute (no transitive dependencies) — every non-key attribute must depend on "the key, the whole key, and nothing but the key."

Check the tables we just produced:
- In `CUSTOMER`: does `CustomerCity` depend on `CustomerName`, or independently on `CustomerID`? It depends directly on `CustomerID` — fine as-is *unless* City rolls up to a State/Region reference table with its own attributes (a common real-world extension, see below).
- In `PRODUCT`: does `Category` have its own attributes elsewhere the business tracks (e.g., a category manager, a department)? If category data is just a label, `PRODUCT` is already 3NF. But suppose the business also wants `CategoryManager` and `CategoryDepartment` — if we naively added those as columns on `PRODUCT`, we'd have a **transitive dependency**: `ProductID → Category → CategoryManager`. `CategoryManager` doesn't depend on `ProductID` directly; it depends on `Category`, which depends on `ProductID`. **Fix:** extract `Category` into its own table.

```
PRODUCT (ProductID PK)                CATEGORY (CategoryID PK)
 - ProductName                         - CategoryName
 - CategoryID (FK)                     - CategoryManager
 - UnitPrice                           - CategoryDepartment
```

Now every non-key attribute in every table depends only on that table's own primary key, directly. This is our final 3NF schema:

```
CUSTOMER ──1───N── ORDER ──1───N── ORDER_LINE ──N───1── PRODUCT ──N───1── CATEGORY
```

**3NF is the industry-standard target for OLTP logical models.** It eliminates all three anomaly types while remaining practical to query and maintain.

---

## 3. Beyond 3NF: BCNF, 4NF, 5NF

These are less commonly implemented in full but are **frequently asked about conceptually** in senior interviews as a differentiator question, so know the definitions and a canonical example for each.

### 3.1 Boyce-Codd Normal Form (BCNF)

**Rule:** For every non-trivial functional dependency `A → B`, `A` must be a **superkey** (a "stricter 3NF" — closes a loophole that 3NF leaves open when a table has multiple overlapping composite candidate keys).

**Canonical example:** A table `StudentAdvisor(StudentID, Subject, Advisor)` where:
- `(StudentID, Subject) → Advisor` (each student has one advisor per subject)
- But also `Advisor → Subject` (each advisor teaches only one subject)

This table can be in 3NF (every non-key attribute depends on the whole key, and there's arguably no strict transitive dependency depending on how you define the keys) yet still have redundancy, because `Advisor` — a non-superkey — determines `Subject`. BCNF fixes this by splitting into `StudentAdvisor(StudentID, Advisor)` and `AdvisorSubject(Advisor, Subject)`.

**When BCNF matters in practice:** tables with multiple overlapping composite candidate keys — relatively rare, but a known gap in 3NF that interviewers use to test depth.

### 3.2 Fourth Normal Form (4NF)

**Rule:** Must be in BCNF, and must have no **multi-valued dependencies** — i.e., no table should encode two or more independent multi-valued facts about the same entity together.

**Canonical example:** A table `EmployeeSkillsLanguages(EmployeeID, Skill, Language)` where an employee's skills and spoken languages are independent of each other, but the table forces every combination to be listed (if Employee X has 2 skills and 3 languages, you need 6 rows to represent all combinations, even though skills and languages have nothing to do with each other). **Fix:** split into `EmployeeSkill(EmployeeID, Skill)` and `EmployeeLanguage(EmployeeID, Language)`.

### 3.3 Fifth Normal Form (5NF) / Project-Join Normal Form (PJ/NF)

**Rule:** A table is in 5NF if it cannot be losslessly decomposed into any smaller set of tables without losing information via join dependencies — i.e., every join dependency is implied by the candidate keys.

**Canonical example:** `SupplierPartProject(Supplier, Part, Project)` might look like it needs all three columns together, but if the real business rule is "Supplier supplies Part," "Part is used in Project," and "Supplier supplies Project" *independently*, then the three-way table can hide a join anomaly — decomposing into three separate two-column tables and rejoining them may produce spurious combinations that were never true in the original data. 5NF is about verifying decomposition doesn't invent facts that weren't there originally. This is the most theoretical and least commonly hand-applied normal form in day-to-day work.

### Normal form summary table

| Normal Form | Fixes | Rule in one line |
|---|---|---|
| 1NF | Repeating groups, non-atomic values | Atomic values, unique rows |
| 2NF | Partial dependency on a composite key | Every non-key attribute depends on the *whole* key |
| 3NF | Transitive dependency between non-key attributes | Every non-key attribute depends *only* on the key |
| BCNF | Anomalies from non-superkey determinants | Every determinant of a dependency must be a superkey |
| 4NF | Independent multi-valued facts bundled together | No multi-valued dependencies |
| 5NF | Join dependencies not implied by keys | No lossless-join decomposition possible without loss of meaning |

---

## 4. When and Why to Denormalize

**Denormalization** is the deliberate, controlled reintroduction of redundancy for performance or usability reasons — it is not "failing to normalize," it's a conscious tradeoff made *after* understanding the normalized form.

### 4.1 Why denormalize

- **Read performance:** Fewer joins means faster queries, which matters enormously for analytical/reporting workloads scanning millions of rows.
- **Query simplicity:** Business users and BI tools (and, increasingly, AI text-to-SQL agents) produce far more reliable results against a small number of wide, intuitive tables than against a highly normalized schema requiring many joins.
- **Historical accuracy:** As seen in Chapter 2's `UnitPriceAtOrder` example, sometimes redundancy is what *correctly* captures a fact "as of a point in time," rather than a normalization violation.
- **Aggregation-heavy workloads:** Pre-computed, flattened structures (like a star schema's fact table) are purpose-built for `GROUP BY`/`SUM`-style analytical queries.

### 4.2 The cost of denormalization

- **Update anomalies return** — redundant data must be kept in sync (usually handled by ETL/ELT pipelines rather than manual updates, which is what makes it safe in an analytical context).
- **More storage** — an acceptable, usually trivial tradeoff at modern storage costs.
- **Risk of inconsistency** if the pipeline maintaining the redundancy has bugs or timing gaps.

### 4.3 OLTP vs. OLAP: the central tradeoff

| | OLTP (Online Transaction Processing) | OLAP (Online Analytical Processing) |
|---|---|---|
| Primary workload | Many small reads/writes (inserts, updates, single-row lookups) | Large scans/aggregations across millions of rows |
| Typical normalization target | 3NF | Deliberately denormalized (star schema) |
| Optimizes for | Data integrity, fast single-row transactions, minimal redundancy | Query speed, simplicity for analysts and BI tools |
| Example system | E-commerce checkout database, banking core system | Data warehouse, BI semantic layer |
| Join pattern | Many small joins across normalized tables | Few large joins from a fact table to conformed dimensions |
| Update pattern | Frequent, real-time, single-record | Batch loads (ETL/ELT), rarely single-record updates |

**The practical rule of thumb an interviewer wants to hear:** *normalize for write-heavy, integrity-critical, transactional systems; denormalize (dimensionally) for read-heavy, aggregation-heavy, analytical systems.* Most real enterprise environments run both simultaneously — a normalized OLTP system as the system of record, feeding a denormalized OLAP/dimensional warehouse downstream via ETL/ELT. This tradeoff is explored in full in Chapter 4 (dimensional modeling) and is central to the Kimball vs. Inmon debate.

---

## Key Interview Talking Points

- **Anchor every normal form to the anomaly it fixes**, not just the rule — "3NF removes transitive dependencies, which prevents the update anomaly where changing a category manager's name requires updating every product row in that category."
- **Have the FD notation ready** (`A → B`) — using it correctly signals formal training, not just tool experience.
- **3NF is the practical default answer** for "what level do you normalize to" in OLTP contexts — say so confidently, then show you know BCNF/4NF/5NF exist and when they'd matter, without implying you normalize to 5NF in production (almost nobody does, and claiming you do is a red flag, not a flex).
- **Frame denormalization as a decision, not a mistake** — "I denormalize deliberately and document why, typically in the OLAP/dimensional layer, after first understanding the fully normalized model."
- **Be ready to distinguish 3NF from BCNF crisply**: 3NF has a loophole for overlapping composite candidate keys where a non-key... actually a determinant that is a *part* of one candidate key can still determine an attribute that's part of another candidate key; BCNF closes it by requiring every determinant to be a superkey.

---

## Likely Interview Questions & Model Answers

**Q1. What is a functional dependency, and why does it matter for normalization?**
> A: A functional dependency, written A → B, means that for any given value of A there is exactly one corresponding value of B. Normalization is really the process of restructuring tables so that every non-key attribute is functionally dependent only on its table's key — not on part of a composite key (that's what 2NF fixes) and not on another non-key attribute (that's what 3NF fixes). Framing it this way is useful because every normal form maps directly to eliminating one specific, undesirable kind of functional dependency, rather than being an arbitrary rule to memorize.

**Q2. Walk me through normalizing a denormalized table to 3NF.**
> A: (Use the worked example.) I'd start by identifying the candidate key of the flat table — here a composite of OrderID and ProductID. Then for 2NF, I check every other column against the whole key: OrderDate and CustomerID only depend on OrderID, and ProductName, Category, and UnitPrice only depend on ProductID — all partial dependencies — so I split those into Order, Customer, and Product tables, leaving only Quantity, which genuinely depends on the full composite key, in the order-line table. Then for 3NF, I check for transitive dependencies within each new table — for example, if Category itself has attributes like a category manager, those don't depend on ProductID directly, they depend on Category, so I'd extract a separate Category table. The end state is Customer, Order, OrderLine, Product, and Category, each with non-key attributes depending only on that table's own key.

**Q3. What are the three anomalies normalization prevents, and can you give an example of each?**
> A: Update anomalies — the same fact stored redundantly can go out of sync, like a customer's address stored on every order row. Insert anomalies — you can't record a new fact independently, like being unable to add a new product to a catalog until it appears on an order, because product details only exist as columns on the order table. Delete anomalies — deleting one fact accidentally destroys another, like losing all record of a customer because you deleted their only order. Each higher normal form is really targeting one or more of these.

**Q4. What's the difference between 3NF and BCNF?**
> A: 3NF requires that every non-key attribute depend only on the whole primary key, with no transitive dependencies through other non-key attributes. BCNF is stricter: it requires that for every functional dependency A → B in the table, A must be a superkey — a candidate key or a superset of one. The gap between them shows up in tables with multiple overlapping composite candidate keys, where a non-superkey attribute can still functionally determine part of another key, which 3NF allows but BCNF doesn't. In practice BCNF violations are rare enough that I mainly watch for them in tables with several composite candidate keys, but I know how to identify and resolve them if they show up.

**Q5. When would you deliberately denormalize a data model?**
> A: Most often in the analytical/reporting layer — dimensional models for a data warehouse are intentionally denormalized into star schemas because analysts and BI tools need to run large aggregations with a minimum of joins, and query simplicity and read performance matter more than write-time integrity there. I'd also denormalize in an OLTP context in narrow, well-understood cases — for example, snapshotting a price onto an order line so historical revenue doesn't change retroactively when the product's current price changes. In every case I treat it as a documented, deliberate tradeoff made after I understand the fully normalized model, not a shortcut taken instead of normalizing.

**Q6. How do you decide what normalization level is "enough" for a given system?**
> A: It depends on the workload. For OLTP systems where data integrity and transactional correctness matter most, 3NF is my practical default — it removes all three anomaly types while staying maintainable. For an analytical/OLAP layer, I intentionally denormalize into a dimensional model. I don't chase 4NF or 5NF as a default target; I only apply them when I actually find multi-valued or join dependencies causing real anomalies, since over-normalizing analytical structures just reintroduces the joins that dimensional modeling exists to eliminate.

**Q7. What's a multi-valued dependency, and why does 4NF matter?**
> A: A multi-valued dependency exists when one key determines a set of values for one attribute, independent of another attribute in the same table — for example, an employee's set of skills and set of spoken languages are independent of each other. If you store both in one table keyed only by EmployeeID, you're forced to represent every skill-language combination as a separate row even though they're unrelated, which creates redundancy and update anomalies of its own. 4NF fixes this by splitting independent multi-valued facts into separate tables. It doesn't come up as often as 2NF/3NF in day-to-day OLTP modeling, but it's a real pattern I watch for whenever a table has more than one independent "list-like" attribute about the same entity.

**Q8. Give an example of a good reason to keep a table denormalized rather than normalizing it further.**
> A: A fact table in a star schema is the clearest example — it's deliberately denormalized by design, holding foreign keys to conformed dimensions plus numeric measures, rather than being split further, because the entire point is fast aggregation with minimal joins for BI tools and analysts. Another example is a reporting "wide table" or a materialized view built specifically to serve one high-traffic dashboard query — I'd rather maintain that redundancy through a well-tested transformation pipeline than force every dashboard query to reconstruct it from a fully normalized schema at query time.

---

**Previous:** [Chapter 2 — Entity-Relationship Modeling](./02-entity-relationship-modeling.md)
**Next:** [Chapter 4 — Dimensional Modeling](./04-dimensional-modeling.md)
