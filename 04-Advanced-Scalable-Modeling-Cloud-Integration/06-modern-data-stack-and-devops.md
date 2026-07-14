# Chapter 6: Modern Data Stack and DevOps for Data Models

## Why This Matters

Modern data modeling doesn't stop at drawing an ERD — in a mature client organization, a data model is **code**: version-controlled, tested, reviewed, deployed through CI/CD, and governed by explicit contracts with the teams that produce and consume it. This is where "Data Modeler" and "Data Engineer" responsibilities visibly overlap, and Accenture interviewers use this chapter's topics to assess whether a candidate can operate in a modern, software-engineering-disciplined data organization rather than only producing static design documents.

## 1. dbt-Style Transformation Modeling

dbt (data build tool) popularized a specific philosophy for organizing SQL transformations that has become close to a de facto industry standard, independent of whether a team literally uses the dbt tool.

### 1.1 The Layered Model

| Layer | Purpose | Characteristics | Naming convention (dbt community norm) |
|---|---|---|---|
| **Staging** | 1:1 (or near 1:1) cleaned representation of a raw source table | Light transformation only: renaming, type casting, basic filtering; no joins across sources | `stg_<source>__<entity>` e.g. `stg_salesforce__accounts` |
| **Intermediate** | Reusable building blocks that combine/reshape staging models | Joins, business logic that's reused by multiple downstream marts but not meant for direct end-user consumption | `int_<entity>_<verb>` e.g. `int_orders_joined_with_customers` |
| **Marts (a.k.a. core/marts)** | Final, business-consumable, often dimensional models | Denormalized, aggregated, optimized for BI tools; this is what analysts and dashboards query directly | `fct_<entity>` / `dim_<entity>` e.g. `fct_orders`, `dim_customers` |

This is the same conceptual pipeline as the medallion (bronze/silver/gold) architecture from Chapter 2 — different vocabulary, same underlying principle of **progressively refining data and adding business meaning in discrete, testable, reusable layers**, rather than one giant SQL query going straight from raw source to final report.

### 1.2 Why Layering Matters for Modeling (Not Just Engineering)

- **Reusability**: an intermediate model joining `orders` to `customers` can feed multiple downstream marts (a finance mart, a marketing mart) without duplicating the join logic — reducing the "same metric computed three different ways in three dashboards" problem that plagues ungoverned analytics.
- **Testability per layer**: data quality tests (uniqueness, not-null, accepted values, referential integrity) can be attached at the staging layer (catch source data problems early) and at the mart layer (catch business-logic errors), isolating where a problem was introduced.
- **Lineage clarity**: when a number looks wrong, you can trace it layer by layer instead of untangling a single 400-line SQL query.
- **Grain discipline**: each model in the DAG has an explicit, documented grain (one row per what?) — a modeling discipline, not just an engineering one, that directly supports Chapter 1's principle of modeling at the correct atomic grain.

### 1.3 Modeling Layer Comparison Across Paradigms

| Concept | dbt terminology | Medallion terminology | Purpose |
|---|---|---|---|
| Raw ingestion | (source, not modeled) | Bronze | Preserve source fidelity |
| Cleansed/typed | Staging | Silver (early) | Conform types, rename, light filter |
| Joined/business logic | Intermediate | Silver (later) / Gold (early) | Reusable joined building blocks |
| Consumption-ready | Marts (fct/dim) | Gold | BI-ready, dimensional/aggregated |

## 2. Version Control for Schemas

Treating schema definitions as version-controlled code (SQL DDL files, dbt model files, Terraform for infrastructure-as-code warehouse objects) rather than manually applied, undocumented changes is foundational to a modern data stack.

### 2.1 Why This Matters

| Without version control | With version control |
|---|---|
| "What does prod actually look like?" requires querying prod directly | The repo *is* the source of truth; prod should match what's committed |
| No history of *why* a column was added/changed | Git history + PR descriptions document intent |
| Manual, undocumented `ALTER TABLE` runs by whoever has access | Changes go through code review before being applied |
| Hard to reproduce an environment | Environment can be rebuilt from the versioned definitions |

### 2.2 Migration Tools

Schema migration tools (Flyway, Liquibase, Alembic, dbt's own model materialization, Terraform providers for Snowflake/Databricks) apply versioned, ordered, idempotent changes and track which migrations have already been applied to a given environment — preventing the classic problem of an environment drifting out of sync with what the team believes the schema looks like.

## 3. CI/CD for Data Models

### 3.1 What a Data Model CI/CD Pipeline Actually Checks

| Stage | What it validates |
|---|---|
| **Lint/compile** | SQL syntax validity, style conventions, dbt model compiles without error |
| **Unit/logic tests** | Transformation logic produces expected output on known small fixture inputs |
| **Data quality tests** | Uniqueness, not-null, accepted-value, referential-integrity tests (dbt tests, Great Expectations) run against real or sampled data |
| **Schema diff/breaking-change detection** | Compares the proposed schema to the current production schema and flags breaking changes (column removed/renamed/type-narrowed) for explicit review |
| **Impact analysis** | Uses model lineage (dbt's DAG) to identify which downstream models/dashboards a change touches, so reviewers know the blast radius |
| **Deploy** | Applies the migration/model changes to the target environment, often via a cloned/ephemeral environment first (Snowflake zero-copy clone — Chapter 2 — is a natural fit here) |

### 3.2 Why This Matters for a Data Modeler Specifically

A Data Modeler participating in CI/CD isn't just "letting engineering handle deployment" — the modeler's specific contribution is defining *what a breaking change means for this schema* (which the automated tooling can then enforce) and reviewing schema-diff/impact-analysis output with full context about downstream business consumers that a generic CI tool can't infer on its own.

## 4. Data Contracts Between Producers and Consumers

### 4.1 What a Data Contract Is

A data contract is a formal, versioned, machine-readable (and human-readable) agreement between the team producing a dataset and the teams consuming it, typically specifying:

- **Schema**: field names, types, nullability, allowed values.
- **Semantics**: what each field actually means (ties back to Chapter 3's ubiquitous language).
- **SLAs**: freshness (data available by X time), completeness, uptime.
- **Quality guarantees**: e.g., "primary key is guaranteed unique," "referential integrity to `dim_customer` is guaranteed."
- **Change policy**: how breaking changes are communicated and how much notice consumers get.

### 4.2 Why Contracts Matter More in Decentralized (Data Mesh) Architectures

In a centralized warehouse, one team controls the whole pipeline, so implicit coordination is possible (if painful). In a data mesh (Chapter 3), the producing and consuming teams are organizationally separate, so an explicit, enforced contract is the *only* reliable coordination mechanism — this is precisely what data mesh's "data as a product" principle requires operationally.

### 4.3 Contract Enforcement in Practice

Contracts are strongest when enforced computationally, not just documented:
- Schema validation at write/publish time (reject a write that violates the declared schema — e.g., using a schema registry with Avro/Protobuf for streaming data, Chapter 4).
- Automated data quality tests gating a release (a producer's CI pipeline fails if a change would violate the contract).
- Consumer-facing monitoring/alerting when contract SLAs are breached (freshness, completeness).

## 5. Schema Migration Strategies: Backward and Forward Compatibility

This section formalizes and extends the schema evolution principles from Chapter 1, framed specifically around compatibility terminology used in schema registries and API design — a common precise-vocabulary check in interviews.

### 5.1 Compatibility Definitions

| Compatibility type | Definition | Practical meaning |
|---|---|---|
| **Backward compatible** | New schema can read data written with the old schema | A consumer upgraded to the new schema can still process old messages/rows — safe to deploy consumers before producers finish migrating |
| **Forward compatible** | Old schema can read data written with the new schema | A consumer still on the old schema can process new messages/rows (typically by ignoring unknown new fields) — safe to deploy producers before all consumers upgrade |
| **Full compatible** | Both backward and forward compatible | The safest, most flexible option — allows producers and consumers to upgrade independently, in any order |

### 5.2 How Common Changes Map to Compatibility Types

| Change | Backward compatible | Forward compatible |
|---|---|---|
| Add an optional field with a default | Yes | Yes (old readers ignore unknown field) |
| Add a required field with no default | No (old data lacks it) | Depends on reader tolerance |
| Remove an optional field | Yes (old readers just don't see it) | No (new data lacks it; old readers expecting it may fail depending on strictness) |
| Rename a field | No | No — treat as remove + add, requires a migration/dual-write period |
| Change a field's type (widening, e.g., int32 → int64) | Often yes | Often yes, format-dependent (check Avro/Protobuf specific promotion rules) |

**Interview-precise phrasing to use**: "I design changes to be at least backward compatible by default, and ideally fully compatible, using an additive-first approach — new optional fields with defaults — which satisfies both directions simultaneously."

### 5.3 Migration Strategy Playbook

1. **Prefer additive, fully-compatible changes** whenever the requirement allows it (this covers the large majority of real-world schema changes).
2. **For genuinely breaking changes**, use the expand-contract pattern (Chapter 1): introduce the new shape alongside the old, dual-write/dual-publish, migrate consumers with usage monitoring, then remove the old shape only once usage is verified at zero.
3. **Use a schema registry with an enforced compatibility mode** (e.g., Confluent Schema Registry's `BACKWARD`, `FORWARD`, `FULL` settings) so incompatible changes are rejected automatically at publish time rather than discovered in production.
4. **Communicate deprecation timelines explicitly** as part of the data contract — "field X is deprecated as of version 2.3, will be removed in version 3.0, targeted for [date]" — rather than silent removal.
5. **Test migrations against realistic data volumes/shapes** before production rollout — a cloned environment (Chapter 2's zero-copy clone) is ideal for this.

## 6. Worked Example: Shipping a Schema Change Through a Modern Data Stack

**Scenario:** The `Order Service` team wants to split a single `customer_name` field into `first_name` and `last_name` in the `orders` mart consumed by 12 downstream dashboards and 3 other services.

1. **Recognize this as a breaking change** — a straight rename/split, not additive.
2. **Propose via data contract update**: draft the new schema version, circulate to the 12 dashboard owners and 3 consuming services (identified through dbt's lineage/impact analysis) with a deprecation timeline.
3. **Expand phase**: add `first_name` and `last_name` as new fields alongside the existing `customer_name`, populated via a backfill; CI schema-diff check confirms this phase is additive/non-breaking.
4. **Migrate phase**: consumers switch to the new fields at their own pace; usage monitoring on `customer_name` tracks which consumers still read it.
5. **Contract compatibility mode enforcement**: the schema registry (if this also flows through a streaming event) is set to `BACKWARD` at minimum during this period, preventing any other accidental breaking change from shipping while the migration is in flight.
6. **Contract phase**: once monitoring shows zero reads of `customer_name` for an agreed window (e.g., 30 days) and the deprecation deadline in the contract has passed, remove it in a final PR, which CI's breaking-change detector flags for a required, deliberate review-and-approve step (not an accidental auto-merge).

This example ties together nearly every concept in this lesson: additive-first design (Ch. 1), a dimensional mart (Ch. 2/6), a data contract enforced computationally (data mesh, Ch. 3), consumer impact awareness (Ch. 4's integration mindset), and CI/CD-gated, version-controlled deployment (this chapter).

---

## Key Interview Talking Points

- You can explain the **staging → intermediate → mart** layering (or its medallion equivalent) and *why* each layer exists, not just its name.
- You treat schema as **version-controlled, tested, CI/CD-deployed code**, and can describe what a data-model CI pipeline actually checks (lint, tests, breaking-change detection, impact analysis).
- You can precisely define **backward, forward, and full compatibility** and map common schema changes to the correct category — this is a favorite exact-terminology check.
- You understand **data contracts** as the mechanism that makes decentralized/data-mesh architectures reliable, and know they're strongest when enforced computationally, not just documented.
- You can walk through a **realistic breaking-change rollout** end to end using the expand-contract pattern with contract governance and CI gating.

## Likely Interview Questions and Model Answers

**Q1: Explain the staging, intermediate, and mart layers in dbt-style modeling, and why you wouldn't just write one big query.**
> Staging models do light, close-to-1:1 cleanup of a single raw source — renaming, type casting, minimal filtering, no cross-source joins. Intermediate models combine staging models with reusable business logic, like joining orders to customers, and are meant to be building blocks, not directly queried by end users. Mart models are the final, business-consumable layer — typically dimensional, denormalized, and optimized for BI tools. Splitting the pipeline this way makes each layer independently testable, makes join/business logic reusable across multiple downstream marts instead of duplicated, and makes it possible to trace a wrong number back to the specific layer where it went wrong instead of untangling one enormous query.

**Q2: What's the difference between backward and forward compatibility in schema evolution?**
> Backward compatible means a new schema can still read data written under the old schema — so I can upgrade consumers first, safely. Forward compatible means an old schema can still read data written under the new schema, typically by ignoring new fields it doesn't recognize — so I can upgrade producers first, safely. Fully compatible changes satisfy both, which is what I aim for by default through additive-only changes: new optional fields with sensible defaults.

**Q3: What should a CI/CD pipeline for data models actually check before deploying a schema change?**
> Beyond basic SQL lint and compile checks, it should run data quality tests — uniqueness, not-null, referential integrity — against real or sampled data, run a schema diff against the current production schema to explicitly flag breaking changes like a removed or renamed column, and ideally run impact analysis using model lineage to show exactly which downstream models or dashboards the change touches, so a reviewer has full context on blast radius before approving.

**Q4: What is a data contract, and why does it matter more in a data mesh than a centralized warehouse?**
> A data contract is a formal, versioned agreement between a producing team and consuming teams covering schema, field-level semantics, freshness and quality SLAs, and a policy for how breaking changes are communicated. In a centralized warehouse, one team controls the whole pipeline so coordination can happen informally, if painfully. In a data mesh, producers and consumers are organizationally separate domain teams, so an explicit, ideally computationally-enforced contract is the only reliable way to keep them in sync — it's the practical mechanism behind data mesh's "data as a product" principle.

**Q5: How would you roll out a breaking schema change, like splitting a name field into first and last name, without breaking 12 downstream dashboards?**
> I'd use an expand-contract pattern. First, expand: add the new first_name and last_name fields alongside the existing field, backfilled, which is a purely additive and non-breaking change. Then migrate: let consumers switch to the new fields at their own pace, tracked through usage monitoring so I know who's still on the old field. Only once monitoring confirms zero remaining usage and an agreed deprecation deadline has passed do I contract — remove the old field — and that removal goes through a CI breaking-change check that requires deliberate review rather than an accidental merge.

**Q6: Why treat schema definitions as version-controlled code instead of applying changes directly in the warehouse UI?**
> Without version control, there's no reliable answer to "what does production actually look like right now" beyond querying it directly, no record of why a column was added, and changes can be applied by anyone with access without review. Treating schema as code — SQL DDL or dbt models in git, deployed through migration tooling — makes the repository the source of truth, puts every change through code review, and lets me reconstruct or reproduce an environment reliably instead of hoping it matches what people remember.

**Q7: What's the risk of relying only on documentation for a data contract instead of enforcing it computationally?**
> Documentation drifts from reality — a producer can make a breaking change without realizing it violates the documented contract, because nothing stops them at publish time. I'd rather enforce the contract computationally wherever possible: schema validation at write time through a schema registry with an explicit compatibility mode, and automated data quality tests gating the producer's own CI pipeline, so a violation is caught before it ships rather than discovered by an angry downstream consumer in production.

**Q8: How does the medallion architecture relate to dbt's staging/intermediate/mart pattern — are they competing approaches?**
> No, they're the same underlying philosophy expressed in different ecosystems' vocabulary. Bronze is raw ingestion, roughly analogous to dbt's raw sources before staging. Silver corresponds to staging and intermediate — cleansed, typed, conformed, with reusable joined logic. Gold corresponds to marts — business-consumable, often dimensional. I'd choose the vocabulary that matches the client's existing tooling and team background — Databricks shops tend to think in medallion terms, dbt-centric shops think in staging/intermediate/mart — but I'd design the actual layering discipline the same way either way.
