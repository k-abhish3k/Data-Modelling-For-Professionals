# Lesson 1: Data Modeling Fundamentals

> **Accenture "Data Modeler" Interview Prep — Lesson 1 of 5**
> Role context: 5+ years experience, must-have skill Generative AI, focus on designing scalable data
> models, ER modeling, dimensional modeling, data governance, stakeholder collaboration, mentoring.

## Why This Lesson Matters for the Data Modeler Role

Every later lesson in this curriculum — and nearly every interview question you'll face for this
role — rests on the concepts covered here. Before an interviewer can evaluate whether you can
"design scalable data models" or "collaborate with stakeholders," they need to confirm you have
rock-solid command of the fundamentals: what a data model actually is, how entities and
relationships are formally represented, why normalization rules exist (and when to deliberately
break them), how analytical/dimensional models differ from transactional ones, how modern NoSQL and
Data Vault approaches extend the discipline, and how professional teams document, name, and govern
models day to day.

This lesson is deliberately built "bottom-up and hands-on": each concept is explained in depth in a
chapter, then immediately implemented and queried in a runnable notebook, because in a senior
interview you're expected to reason about tradeoffs with concrete, worked examples — not just recite
definitions. Generative AI shows up throughout as a recurring thread (per the JD's must-have skill),
specifically around how clean, well-governed, well-documented models are what make AI-driven
text-to-SQL, RAG, and knowledge-graph applications trustworthy rather than a source of hallucinated
joins.

## Learning Objectives

By the end of Lesson 1, you will be able to:

1. Explain what data modeling is, how the Data Modeler role differs from Data Architect and DBA
   roles, and describe the conceptual/logical/physical modeling lifecycle and its stakeholder
   ecosystem.
2. Build and critique entity-relationship models: entities, attributes, relationships, cardinality/
   optionality, all key types, and the major ER notations — and avoid the classic ER pitfalls (fan
   traps, chasm traps, and more).
3. Normalize a messy real-world table from UNF through 3NF (and explain BCNF/4NF/5NF conceptually),
   and make a deliberate, well-justified case for denormalization in OLAP contexts.
4. Design a dimensional (star schema) model: grain, fact table types, conformed dimensions, and
   every Slowly Changing Dimension type from 0 through 6, with a hand-built SCD Type 2 implementation.
5. Compare relational modeling to document, key-value, columnar, and graph NoSQL paradigms, and
   build a working Data Vault 2.0 model (hubs, links, satellites) as an enterprise integration layer.
6. Apply professional data modeling practices: tool selection, naming conventions, documentation
   (data dictionary vs. business glossary), model versioning, and the boundary between modeling and
   full data governance (previewing Lesson 3).

Every chapter ends with a **Key Interview Talking Points** section and **5-8 likely interview
questions with model answers** — treat these as flashcard-quality material for final review before
an interview.

## How to Use This Lesson

1. Read the chapters in order (01 → 06) — each builds vocabulary and concepts the next one assumes.
2. After each chapter, open its companion notebook (where one exists) and run it top to bottom. Then
   attempt the **Try it yourself** exercises before looking at the provided solutions.
3. Before an interview, re-skim the **Key Interview Talking Points** and **Likely Interview
   Questions** sections across all six chapters — this is the highest-value, fastest review pass.

## Table of Contents

### Chapters

| File | Description |
|---|---|
| [`01-intro-to-data-modeling.md`](./01-intro-to-data-modeling.md) | What data modeling is; Data Modeler vs. Data Architect vs. DBA; conceptual/logical/physical model layers; the stakeholder ecosystem; the end-to-end modeling lifecycle. |
| [`02-entity-relationship-modeling.md`](./02-entity-relationship-modeling.md) | Entities, attributes, relationships, cardinality/optionality, every key type (PK/FK/candidate/surrogate/natural), Crow's Foot/IE/Chen notations, a full worked order-management ER model, and common ER pitfalls (fan traps, chasm traps, and more). |
| [`03-normalization-denormalization.md`](./03-normalization-denormalization.md) | Functional dependencies and anomalies; a step-by-step worked example from UNF through 3NF; BCNF/4NF/5NF explained with canonical examples; when and why to deliberately denormalize; OLTP vs. OLAP tradeoffs. |
| [`04-dimensional-modeling.md`](./04-dimensional-modeling.md) | Kimball vs. Inmon; star vs. snowflake schema; grain; fact table types (transaction/periodic snapshot/accumulating snapshot) and measure additivity; conformed dimensions; Slowly Changing Dimensions Types 0-6 with a worked Type 2 example; bridge tables and factless fact tables. |
| [`05-nosql-and-modern-modeling.md`](./05-nosql-and-modern-modeling.md) | Query-first vs. structure-first modeling; document, key-value, columnar, and graph NoSQL paradigms and when to use each; Data Vault 2.0 (hubs, links, satellites) with a worked example; polyglot persistence. |
| [`06-data-modeling-tools-and-governance-basics.md`](./06-data-modeling-tools-and-governance-basics.md) | Modeling tools compared (ERwin, ER/Studio, Lucidchart, dbt, SQLDBM); naming convention standards; data dictionary vs. business glossary; model versioning practices; the boundary between modeling and full data governance (previewing Lesson 3). |

### Notebooks

| File | Description |
|---|---|
| [`01-er_modeling_examples.ipynb`](./01-er_modeling_examples.ipynb) | Builds the Chapter 2 order-management schema (`customer`, `product`, `orders`, `order_item`) in SQLite with enforced PK/FK constraints, inserts sample data, proves referential integrity by attempting an invalid insert, runs queries demonstrating one-to-many and resolved many-to-many cardinality, and visualizes both the schema and the actual data relationships with `matplotlib`. |
| [`02-normalization_walkthrough.ipynb`](./02-normalization_walkthrough.ipynb) | Starts from a messy denormalized `pandas` DataFrame, builds a reusable functional-dependency detector (`check_fd`/`fd_holds`), and decomposes the table step by step into 1NF/2NF/3NF, verifying every decomposition is lossless and demonstrating a live update anomaly. |
| [`03-dimensional_modeling_star_schema.ipynb`](./03-dimensional_modeling_star_schema.ipynb) | Builds a star schema (`fact_sales` + `dim_customer`, `dim_product`, `dim_date`) in SQLite, implements a hand-rolled Slowly Changing Dimension Type 2 update (region change), and runs analytical queries proving historical facts stay correctly attributed across the SCD boundary. |
| [`04-data_vault_modeling.ipynb`](./04-data_vault_modeling.ipynb) | Builds a Data Vault 2.0 model (`hub_customer`, `hub_order`, `link_customer_order`, `sat_customer_details`, `sat_order_details`) in SQLite with hash-diff-driven historization from multiple simulated source systems, supports both current-state and true point-in-time queries, and closes with a direct comparison against the Notebook 3 star schema. |

## Prerequisites

- Comfort reading and writing basic SQL.
- Python fundamentals (the notebooks use only the standard library, `sqlite3`, `pandas`, and
  `matplotlib` — no internet access or API keys required to run them).
- No prior formal data modeling training assumed — Chapter 1 starts from first principles.

## What's Next

**Lesson 2** builds on this foundation with more advanced/applied modeling topics. **Lesson 3**
goes deep on data governance (previewed briefly at the end of Chapter 6). Lessons 4 and 5 continue
the curriculum toward full interview readiness for the Accenture Data Modeler role.
