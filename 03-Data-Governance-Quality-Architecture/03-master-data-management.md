# Chapter 3: Master Data Management (MDM)

## 3.1 What MDM is and why it exists

**Master data** is the core business entity data that's shared and reused across many systems and processes — customers, products, employees, suppliers, locations, chart of accounts. It's distinct from **transactional data** (orders, claims, shipments — events that happen *to* master data) and **reference data** (controlled lists like country codes, currency codes, status codes that master and transactional data point to).

The problem MDM solves: in any organization of meaningful size, the *same* real-world customer (or product, or supplier) ends up represented multiple times across CRM, ERP, billing, support, and marketing systems — each with its own ID, its own slightly different name/address, and no reliable way to know they're the same entity. **Master Data Management is the discipline and set of processes/technology for creating and maintaining a single, trusted, reconciled version of master data — the "golden record" — and distributing it back out to the systems that need it.**

| Data type | Definition | Example | Changes how often |
|---|---|---|---|
| Master data | Core business entities shared across systems | Customer, Product, Employee, Supplier | Rarely (relative to transactions) |
| Transactional data | Events that reference master data | Order, Invoice, Shipment, Claim | Constantly (high volume) |
| Reference data | Controlled/standardized value lists | Country codes, currency codes, status codes | Very rarely, centrally governed |

## 3.2 The golden record and the matching → merging → survivorship pipeline

Creating a golden record is a three-stage pipeline:

### Stage 1: Matching (a.k.a. identity resolution / entity resolution)

Matching determines which records across (or within) source systems represent the *same real-world entity*, even when there's no shared key.

| Matching technique | How it works | Example |
|---|---|---|
| **Deterministic (exact) matching** | Match on an exact shared identifier | Two records with the same `tax_id` or `email` are the same customer |
| **Probabilistic / fuzzy matching** | Score similarity across multiple attributes when no reliable shared key exists | `"Jon Smith, 123 Main St"` and `"Jonathan Smith, 123 Main Street"` are scored as a likely match based on name + address similarity |
| **Rule-based matching** | Explicit business rules combining fields | "If last name matches exactly AND phone matches exactly AND zip matches, treat as a match" |
| **Machine-learning-based matching** | A trained model scores match probability using many weighted features | A classifier trained on labeled match/non-match pairs scores new record pairs, increasingly common in modern MDM tools and enhanced by GenAI-based embedding similarity |

Fuzzy matching commonly relies on string-similarity algorithms — edit distance (Levenshtein), token/set-based similarity (Jaccard on tokenized name parts), or phonetic algorithms (Soundex/Metaphone for name variants like "Catherine" vs. "Kathryn"). See `03-mdm_matching_deduplication.ipynb` for a hands-on implementation using `difflib.SequenceMatcher`.

### Stage 2: Merging

Once records are matched into a **cluster** (a group of records believed to represent one entity), merging determines how to combine them into one master record — but merging is really a *linking* decision (which source records belong to which entity) followed by...

### Stage 3: Survivorship

Survivorship rules decide, **attribute by attribute**, which source value "wins" and becomes part of the golden record when matched records disagree. This is where a lot of real design work happens.

| Survivorship strategy | Rule | Example |
|---|---|---|
| **Most recent wins** | Take the value from the most recently updated source record | Use the address from whichever system last updated the customer |
| **Source system priority / trust ranking** | A predefined hierarchy of trusted sources per attribute | For `legal_name`, ERP always wins over CRM; for `email`, CRM (opt-in captured) wins over ERP |
| **Most complete record wins** | Prefer the record with fewer nulls / more populated attributes | If Record A has a populated `middle_name` and Record B doesn't, take it from A |
| **Frequency/consensus wins** | The value that appears most often across matched sources wins | If 3 of 4 source systems agree on the spelling of a company name, that spelling wins |
| **Manual/steward override** | A human data steward makes the final call for high-value or contested entities | A steward manually resolves a VIP customer's golden record after an automated match conflict |

A well-designed survivorship policy is usually a **combination**: e.g., "use source-priority as the default rule, but if the highest-priority source's value is null, fall back to most-recent-non-null, and route anything below an 80% match confidence to manual steward review." Notebook 3 (`03-mdm_matching_deduplication.ipynb`) implements a simplified version of this: source trust ranking with a most-complete-record fallback.

## 3.3 MDM architecture styles

There are four widely recognized MDM implementation styles, differing mainly in **where the golden record physically lives** and **how much source systems are changed**.

| Style | Description | Golden record location | Source systems modified? | Best for |
|---|---|---|---|---|
| **Registry** | A lightweight index that stores *only* the matching keys/cross-references, not the full golden record; the real data stays in source systems and is assembled on read | Virtual — cross-reference index only | No | Fast to implement, low risk, but weaker single source of truth; good first step or for read-heavy analytics |
| **Consolidation** | Data is physically copied from sources into a central MDM hub, matched, merged into a golden record — but the golden record is used mainly for downstream reporting/analytics, not written back | Central hub (analytical use) | No (one-way feed out) | Reporting, analytics, data warehousing — a very common style for a Data Modeler to interact with directly |
| **Coexistence** | Same as consolidation (central golden record is built), but the golden record is also **written back** to the source systems, which continue to operate and can still make local edits | Central hub, synced bidirectionally | Yes (data flows back) | Organizations that want a trusted central record but can't force full centralization of transactional systems |
| **Centralized (Transactional)** | The MDM hub *is* the system of record; source/transactional systems consume master data live from the hub rather than owning their own copies | Central hub (system of record) | Yes (fully, source systems become consumers) | Greenfield builds, or org-wide mandates where central control outweighs the cost of migration |

> **Interview shorthand**: Registry = "just an index, don't touch anything." Consolidation = "copy it centrally for reporting, don't write back." Coexistence = "copy it centrally *and* sync changes both ways." Centralized = "the hub is the only source of truth, everyone else just reads from it."

The styles form a rough maturity/control spectrum: **Registry → Consolidation → Coexistence → Centralized**, with increasing governance control and data consistency but increasing implementation cost and organizational change required. A pragmatic MDM rollout often starts with Registry or Consolidation and evolves toward Coexistence as trust and funding grow — full Centralized MDM is relatively rare because it requires re-platforming operational systems.

## 3.4 MDM's relationship to data modeling

This is the part most directly tested in a Data Modeler interview: **MDM isn't just an application, it's a modeling concern.**

### Conformed dimensions

In dimensional modeling (star schema), a **conformed dimension** is a dimension table with consistent structure, keys, and attribute definitions that is shared across multiple fact tables/data marts — for example, one `dim_customer` used by both the Sales fact table and the Support fact table, instead of each building its own incompatible customer dimension. **MDM is the process that makes conformed dimensions possible**: without a golden `customer` record and a stable surrogate key strategy, you cannot build a single `dim_customer` that means the same thing everywhere.

| Without MDM | With MDM |
|---|---|
| `dim_customer_sales` and `dim_customer_support` are separate, incompatible tables | One governed `dim_customer` conformed across all subject areas |
| Cross-functional analysis ("which support-heavy customers are also high-value?") requires fragile ad hoc joins | Cross-functional analysis is a simple join through the shared conformed dimension |
| Each team's surrogate keys mean nothing outside their own mart | MDM-issued cross-reference keys let every mart resolve back to the same golden entity |

### Reference data

MDM and reference data management are closely related but distinct: reference data (Chapter 4 also touches this) is *simpler* — small, controlled, static-ish lists (currency codes, country codes, status codes) — while master data is *entity-level* data about real-world things with many attributes and relationships. Both, however, are **conformed and centrally governed** for the same reason: a `country_code` value needs to mean the same thing in every fact table exactly like a `customer_id` does. A Data Modeler typically implements reference data as small governed dimension/lookup tables with foreign keys pointing to them from both transactional and master tables — enforcing consistency (Chapter 2) structurally.

### Practical modeling implications of MDM

1. **Surrogate keys + durable cross-reference keys**: the model needs a stable, MDM-issued key (a golden `customer_key`) plus a mapping table (or embedded cross-reference attributes) linking every source system's natural/local ID back to that golden key.
2. **Slowly Changing Dimension (SCD) handling for merges**: when two previously-separate customer records get matched and merged after the fact, the model needs a strategy for what happens to historical facts that pointed to the old, now-retired keys (typically an SCD Type 2-style "superseded by" reference, so history isn't silently rewritten).
3. **Survivorship transparency**: some models retain source-level attribute lineage (which source contributed the winning `email` value) alongside the golden record, particularly in regulated industries where you must be able to justify why a value was chosen.
4. **Confidence/match-score attributes**: golden records are often modeled with an associated match confidence score and a status (`auto-matched`, `steward-confirmed`, `disputed`) rather than treated as unconditionally certain.

## Key Interview Talking Points

- Be crisp on the distinction between **master, transactional, and reference data** — this often opens an MDM question.
- Know the **matching → merging → survivorship** pipeline by name and be able to describe at least two survivorship strategies with trade-offs.
- Have the **four architecture styles** (registry, consolidation, coexistence, centralized) memorized with the one-line shorthand, and know they form a maturity/control spectrum.
- Be ready to explicitly connect MDM to **conformed dimensions** — this is the single most direct link between MDM and core data modeling skill, and a strong signal of seniority if you volunteer it unprompted.
- Mention that golden records should carry **confidence/lineage metadata**, not be treated as unconditionally authoritative — shows practical, real-world experience.

## Practice Interview Questions

**Q1: What is Master Data Management, and why do organizations need it?**
> MDM is the discipline of creating and maintaining a single, trusted, reconciled version — a golden record — of core business entities like customers, products, or suppliers that are shared across many systems. Organizations need it because the same real-world entity ends up duplicated with inconsistent data across CRM, ERP, billing, and other systems, with no shared key to reconcile them. Without MDM, cross-functional reporting is unreliable and every team effectively has its own incompatible version of "the customer."

**Q2: Walk me through the matching, merging, and survivorship process in MDM.**
> Matching identifies which records across systems likely represent the same real-world entity, using deterministic matching on shared identifiers where available, or probabilistic/fuzzy matching on attributes like name and address similarity when there's no shared key. Merging groups matched records into a cluster representing one entity. Survivorship then decides, attribute by attribute, which source value wins when matched records disagree — using strategies like source-system trust ranking, most-recent-wins, or most-complete-record-wins, often combined with a fallback hierarchy and manual steward review for low-confidence matches.

**Q3: What are the four MDM architecture styles, and how would you decide which one to recommend?**
> Registry just maintains a cross-reference index without physically centralizing data — fast and low-risk but a weaker source of truth. Consolidation physically centralizes and merges data into a golden record for downstream analytics without writing back to sources. Coexistence does the same but syncs changes back to source systems bidirectionally. Centralized makes the MDM hub the actual system of record that source systems consume from. I'd recommend based on how much organizational appetite there is for re-platforming source systems and how strict the consistency requirement is — Registry or Consolidation for a first phase or analytics-only use case, moving toward Coexistence or Centralized as trust and funding mature, since full centralization is expensive and disruptive to existing operational systems.

**Q4: How does MDM relate to conformed dimensions in a data warehouse?**
> A conformed dimension is a dimension table with consistent keys and definitions shared across multiple fact tables, like one `dim_customer` used by both a Sales and a Support fact table. MDM is what makes that possible — without a golden customer record and a stable cross-reference key strategy, you can't build a single customer dimension that means the same thing across subject areas; each team ends up with its own incompatible version. So MDM is really the upstream process that conformed dimensions depend on.

**Q5: How would you handle historical facts when two previously separate master records get matched and merged after the fact?**
> I wouldn't silently rewrite history by repointing old facts to a new merged key with no trace. I'd use an SCD Type 2-style approach: retain the original keys as "superseded by" the new golden key, so historical facts still resolve correctly to what was true at the time, while new facts and current-state reporting use the merged golden key. This preserves auditability — you can still explain why a report from six months ago showed two separate customers if that's what the system believed at the time.

**Q6: How would you design fuzzy matching for a customer deduplication problem, and what are the risks?**
> I'd combine multiple similarity signals rather than relying on one — string similarity (edit distance or token-based) on name and address, plus deterministic matches on high-confidence identifiers like email or tax ID where available, and combine them into a weighted match score. Records above a high threshold auto-merge; records in a middle band route to manual steward review; records below a low threshold are left separate. The key risk is false positives — merging two genuinely different people who happen to share a name and city — versus false negatives — missing real duplicates with typos or nicknames. I'd tune thresholds based on the cost asymmetry: for something like billing or compliance, a false merge is often more dangerous than a missed duplicate, so I'd bias conservative.

**Q7: What's the difference between master data and reference data, and why does the distinction matter for modeling?**
> Master data is entity-level data about real-world things — customers, products, suppliers — with many attributes and relationships, matched and merged through an MDM process. Reference data is smaller, simpler, controlled value lists — country codes, currency codes, status codes — that master and transactional records point to. Both need to be centrally governed and conformed for the same underlying reason: a `country_code` needs to mean the same thing in every table, just like a `customer_id` does. Practically, I model reference data as small governed lookup tables with foreign keys pointing into them, enforced structurally, whereas master data typically needs a full MDM pipeline with matching, survivorship, and a durable cross-reference key strategy.

**Q8: Should a golden record be treated as unconditionally correct? Why or why not?**
> No — a golden record is the output of an automated (and sometimes manual) matching and survivorship process, and it can be wrong, especially for low-confidence matches. I'd model golden records with an associated match confidence score and status — auto-matched, steward-confirmed, disputed — and, in regulated contexts, retain which source contributed each surviving attribute value. That gives downstream consumers and auditors the ability to judge how much to trust a given golden record rather than treating MDM output as infallible by default.
