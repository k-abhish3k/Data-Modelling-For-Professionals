# Chapter 4: Case Studies

These three case studies are written as full narratives — problem, approach, model decisions, GenAI application, stakeholder challenges, and outcome — the way you should be able to *tell* them in an interview. Each closes with explicit guidance on presenting it as a STAR story. Read them, then rewrite each one in your own words using your own real project experience mapped onto this structure; reciting these verbatim will sound rehearsed and generic. Notebook `01-case_study_walkthrough.ipynb` implements Case Study 3 in runnable SQLite so you can see the resolved model, not just read about it.

---

## Case Study 1: Redesigning a Retail Order-Management Data Model for Scale

### Problem statement

A mid-size omnichannel retailer's order-management data model was originally built for a single-country, single-currency, in-store-only business. Over three years the company expanded to online, marketplace (third-party sellers), and five additional countries. The original model had:

- A single `orders` table with `order_id` as the natural key sourced directly from the point-of-sale system, which turned out not to be globally unique once online and marketplace order sources were added (two different systems both emitted `order_id = 100234`).
- No concept of multi-currency — `order_total` was a bare decimal, implicitly assumed to be the home currency.
- No support for split fulfillment (a single order shipped from two warehouses, common in the new online channel) — the model assumed one order = one shipment = one fulfillment event.
- Nightly batch ETL that had grown from 40 minutes to 6+ hours as order volume scaled 15x, threatening the morning reporting SLA.

The business symptom that triggered the engagement: finance could no longer close the books on time because reconciliation between order, shipment, and payment data required manual spreadsheet patching every month-end.

### Approach

I was brought in as the data modeling SME on a team that included data engineers, a BI lead, and business stakeholders from finance, supply chain, and e-commerce. Rather than starting with a redesign in isolation, I ran:

1. A data discovery/profiling pass against all three order sources (POS, e-commerce platform, marketplace API feed) to find real collisions and inconsistencies — confirmed the `order_id` collision hypothesis and found currency was inconsistently populated in ~12% of legacy records.
2. Stakeholder interviews with finance (revenue recognition and multi-currency close requirements), supply chain (split-fulfillment and multi-warehouse tracking), and e-commerce (near-real-time order status for customer-facing tracking).
3. A JAD-style workshop with a strawman dimensional model to reconcile the three teams' differing mental models of "order" in one room.

### Data model decisions

- **Introduced a surrogate `order_sk`** independent of any source system's natural key, with the original source `order_id` retained as a degenerate dimension attribute plus a `source_system` column — resolving the collision without discarding traceability to the source record.
- **Changed the grain from order-header to order-line** for the core fact table (`fact_order_line`), because finance's margin reporting and supply chain's fulfillment tracking both actually needed line-level detail; the header-grain fact became a derived/aggregated view rather than the base table.
- **Added a `fact_fulfillment` table at shipment-line grain**, bridged to `fact_order_line` via a `bridge_order_line_fulfillment` many-to-many table, to correctly represent split fulfillment (one order line fulfilled by multiple shipments, or one shipment covering multiple order lines) — a many-to-many pattern (Lesson 1 concept) that the original one-to-one model could not express.
- **Added a conformed `dim_currency` and stored both `amount_local_currency` and `amount_reporting_currency`** with an explicit `fx_rate_id` foreign key to a `dim_fx_rate` table keyed by date and currency pair, rather than silently converting at load time and losing the original transaction currency — a design directly informed by the future-need principle from Chapter 1 (the business later added a seventh country, and this design absorbed it with zero schema change).
- **Redesigned the ETL to incremental/CDC-based loading** partitioned by order date and source system (Lesson 4 scalability pattern), cutting batch time from 6 hours to under 25 minutes, which restored the finance close SLA.

### GenAI application

I used a GenAI-assisted workflow (Lesson 2 concepts) in two places: first, to accelerate reverse-engineering documentation for the legacy model — feeding the existing DDL and a sample of stakeholder interview notes into an LLM to generate a first-draft data dictionary and entity glossary, which I then verified and corrected with the team rather than trusting blindly (critical discipline: GenAI output was a draft, not a source of truth). Second, during the redesign, I used an LLM to generate candidate SQL for the new incremental load logic against edge cases we specified (late-arriving fulfillment records, out-of-order currency updates), which sped up engineering's implementation while I reviewed the generated logic against our documented grain and key decisions before it was accepted.

### Stakeholder challenges

Supply chain initially resisted the order-line grain change, worried it would slow down their operational dashboards. I addressed this by building a materialized order-header aggregate view specifically for their existing dashboards, so their query patterns didn't change even though the base model did — the trade-off (Chapter 2's framework) was made visible and the operational team didn't have to absorb migration pain to get finance and e-commerce their needed grain.

### Outcome

Month-end close returned to schedule (from 4 days of manual reconciliation to same-day automated reconciliation). The model absorbed a new country and a new marketplace partner over the following year with no breaking schema changes — only additive changes (new dimension rows, no new tables) — directly validating the proactive design investment.

### How to present this in an interview (STAR)

- **Situation:** "A retailer's order model, originally built for single-country in-store sales, broke down after online and marketplace expansion — finance couldn't close the books on time."
- **Task:** "As the data modeling SME, I needed to redesign the model to support multi-source, multi-currency, split-fulfillment orders at scale, while keeping supply chain's existing operational reporting intact."
- **Action:** "I profiled the real data to confirm the failure modes, ran stakeholder interviews and a joint workshop to reconcile finance, supply chain, and e-commerce's different definitions of 'order,' then redesigned around a surrogate key, order-line grain, a fulfillment bridge table, and a conformed currency dimension — while building a compatibility view so supply chain's dashboards didn't need to change."
- **Result:** "Month-end close went from 4 days of manual patching to same-day automated reconciliation, and the model absorbed a new country and marketplace partner over the next year with zero breaking changes."

---

## Case Study 2: Building a GenAI-Assisted Enterprise Data Catalog with RAG Search over Metadata

### Problem statement

A large financial services client had over 400 tables across five data domains (customer, account, transaction, risk, product) documented inconsistently — some in a legacy Excel-based data dictionary, some in Confluence pages, some not documented at all beyond DDL comments. New analysts and even experienced engineers routinely spent hours searching for "which table has customer risk score" or "what does `acct_stat_cd = 7` mean," and duplicate/near-duplicate tables were being created because people couldn't find existing ones. This is a governance and discoverability failure (Lesson 3), and it was actively costing delivery velocity.

### Approach

I led the design of a GenAI-assisted enterprise data catalog with natural-language search, combining traditional metadata management with a Retrieval-Augmented Generation (RAG) layer (Lesson 2 concept) so users could ask questions like "which table tracks a customer's risk score history?" in plain English and get a grounded answer pointing to the actual table, column, and lineage — not a hallucinated guess.

### Data model / architecture decisions

- **Built a metadata model first, RAG second.** Before any GenAI component, I modeled the catalog's own metadata schema: `dim_table`, `dim_column`, `dim_business_term` (the glossary from Chapter 2), `fact_lineage` (source-to-target relationships), and `fact_data_quality_result` (linking to DQ rule outcomes, tying into Lesson 3's data quality frameworks). This was a deliberate sequencing decision — a RAG system over ungoverned, inconsistent metadata just retrieves and confidently repeats inconsistency faster.
- **Standardized metadata capture** by defining a required minimum documentation schema (business definition, grain, PII classification, owning team, refresh cadence) and running a structured harvesting pass: pulling DDL and existing comments programmatically, and using an LLM to *draft* missing business definitions from column names, sample values, and any existing but scattered documentation — every AI-drafted definition was routed to the owning data steward for approval before being marked "verified" in the catalog, never auto-published.
- **Built the RAG layer on top of the verified metadata**, not raw source tables: each table/column's approved business definition, sample values, and lineage summary were chunked and embedded into a vector store; a retrieval step pulled the most relevant metadata chunks for a user's natural-language question, and the LLM synthesized an answer strictly grounded in retrieved chunks, with the answer always citing the specific table/column so users could verify rather than blindly trust the output.
- **Added a feedback loop**: when users marked an answer as unhelpful or wrong, that flagged the underlying metadata entry for steward review — treating the RAG system's failures as a metadata quality signal, not just a chatbot bug to patch.

### Stakeholder challenges

Data stewards were initially concerned that AI-generated definitions would be "confidently wrong" and erode trust in the catalog faster than the old undocumented state. I addressed this directly by making the human-in-the-loop approval step non-negotiable and visible — every catalog entry showed an "AI-drafted, pending review" vs. "steward-verified" badge, so users could calibrate trust, and nothing reached the RAG index until verified. This transparency was the difference between stewards seeing GenAI as a threat to data quality versus a force multiplier for their backlog (they had 400+ tables and 3 stewards; AI-drafted-then-human-verified let them clear the backlog in weeks instead of over a year).

### Outcome

Time-to-find-the-right-table for new analysts dropped from a reported "half a day of asking around" to under 10 minutes for most queries. Duplicate table creation incidents dropped sharply because discoverability improved. The verified-metadata-first approach also became the foundation for automated data quality rule suggestions in a later phase, since the same metadata model captured ownership and classification needed to route DQ alerts correctly.

### How to present this in an interview (STAR)

- **Situation:** "A financial services client had 400+ undocumented or inconsistently documented tables, causing analysts to waste hours searching for data and engineers to create duplicate tables."
- **Task:** "I was asked to design a GenAI-powered catalog that let people search metadata in natural language, without the AI introducing new trust or accuracy problems into an already messy metadata landscape."
- **Action:** "I modeled a proper metadata schema first — tables, columns, business glossary, lineage, DQ results — then used an LLM to draft missing definitions from column names and samples, routed every AI draft through mandatory steward approval before it was marked verified, and built the RAG search layer only on top of verified metadata with citations back to source tables."
- **Result:** "Time to find the right table dropped from half a day to under 10 minutes, duplicate table creation incidents fell sharply, and the metadata model became the foundation for later automated data quality tooling."

---

## Case Study 3: Resolving Conflicting Requirements Between Finance and Marketing on a Customer 360 Model

### Problem statement

A subscription-based B2C company wanted a "Customer 360" model to unify customer data across billing, support, and marketing systems. Two stakeholder groups had directly conflicting requirements:

- **Finance** needed one row per *billing account* (legal/contractual entity — the entity that is invoiced and holds a single payment method), because revenue recognition, dunning, and tax reporting are legally tied to the billing account, and merging billing accounts incorrectly could cause real financial/compliance errors.
- **Marketing** needed one row per *household* (the group of people who actually live together and share purchasing influence), because campaign targeting and lifetime-value modeling are wildly inaccurate if two billing accounts belonging to the same household (e.g., a couple who each pay for their own subscription tier) are treated as unrelated customers.

Early in the engagement, each team had commissioned separate spreadsheet-based "customer lists" that disagreed on basic questions like "how many customers do we have," which had already caused a public disagreement in a leadership review.

### Approach

Rather than picking a side, I applied the conflict-resolution framework from Chapter 2: separate the stated position from the underlying need, and look for a finer grain both views can be derived from.

1. Interviewed both teams separately first (to get honest requirements without one group anchoring on the other's position), then ran a joint workshop once I had a strawman.
2. Ran an entity-resolution profiling pass on existing account data — matching accounts by shared payment method, shared shipping/service address, and shared last name plus address, with confidence scoring — which showed that roughly 68% of billing accounts could be confidently linked into households, with the remainder either genuinely single-person households or ambiguous matches requiring a manual/steward review queue.
3. Presented this finding to both teams together: the "conflict" was not actually about which grain was correct, it was that neither existing spreadsheet had a *shared, deduplicated base entity* to derive their own view from — they were maintaining two independent flat lists that happened to disagree.

### Data model decisions

- **Introduced a `dim_party` entity at the finest resolvable grain** — an individual person, deduplicated via entity resolution (probabilistic matching on name, address, payment instrument, and verified contact details) — as the golden record, following MDM principles from Lesson 3.
- **Modeled `dim_billing_account`** as its own entity (satisfying finance's legal/contractual grain requirement exactly, unchanged), linked to `dim_party` via a `bridge_party_billing_account` many-to-many table (handling both "one party, multiple accounts" and, rarely, "one account, multiple responsible parties").
- **Modeled `dim_household`** as a derived grouping of `dim_party` records connected by high-confidence address/payment linkage, with an explicit `match_confidence` score and `resolution_method` stored per link — critically, household membership was never silently forced to 100% certainty; low-confidence links were routed to a steward review queue rather than auto-merged, protecting finance's legal-accuracy requirement from being corrupted by marketing's fuzzier need.
- **Finance's reporting continued to query `dim_billing_account`-grain views directly** — nothing about their existing legal/contractual reporting changed. **Marketing's reporting queried `dim_household`-grain views**, built by aggregating up from `dim_party`. Both were now derived from one shared, governed base rather than two independently-maintained lists that could silently drift apart.

### GenAI application

I used an LLM-assisted matching *suggestion* step (not a decision-making step) for the ambiguous name/address entity resolution cases — generating candidate match explanations in natural language (e.g., "these two records share a payment method and a shipping address, differing only by a likely middle-name variant") to speed up the human stewards' review of the ambiguous queue, cutting manual review time roughly in half, while every actual merge decision above a defined confidence threshold still required explicit steward sign-off — deliberately keeping the AI in an advisory role given the financial/compliance sensitivity of incorrectly merging billing entities.

### Stakeholder challenges

The core challenge was trust, not technology: finance was worried that a "household" concept would eventually leak into billing and cause an incorrect merge with real financial consequences (e.g., one household member's unpaid invoice affecting another's account), and marketing was worried finance's insistence on entity-level rigor would delay their campaign work indefinitely. I resolved this by making the separation between `dim_billing_account` (authoritative, finance-owned, never auto-merged) and `dim_household` (derived, marketing-owned, confidence-scored) a firm architectural boundary presented and agreed to in the joint workshop, with governance sign-off from both data owners documented in the decision log — so the model itself enforced the boundary, not just a verbal agreement.

### Outcome

Both teams began reporting from the same underlying base entity, eliminating the "whose number is right" disputes at leadership reviews. Marketing's campaign targeting accuracy improved measurably (documented via a controlled campaign comparison showing higher response rates when household-level rather than account-level targeting was used) without any change to finance's billing accuracy or audit posture.

### How to present this in an interview (STAR)

- **Situation:** "Finance needed one row per legal billing account and marketing needed one row per household for a Customer 360 initiative — directly conflicting grains that had already caused a public numbers disagreement at a leadership review."
- **Task:** "As the data modeling SME, I needed to resolve this without compromising finance's legal/compliance accuracy or leaving marketing without the household view they needed for effective targeting."
- **Action:** "I interviewed both teams separately, then ran entity-resolution profiling that showed the real problem was two independently-maintained lists with no shared base — not an unsolvable grain conflict. I introduced a deduplicated `dim_party` golden record with `dim_billing_account` and `dim_household` as separate, clearly-owned derived views, kept billing entities free of auto-merging for compliance safety, and used GenAI only as an advisory tool to speed up human review of ambiguous matches, never as the final decision-maker."
- **Result:** "Both teams began reporting from the same governed base entity, the recurring 'whose numbers are right' disputes stopped, and marketing's targeting accuracy measurably improved with zero impact to finance's audit posture."
