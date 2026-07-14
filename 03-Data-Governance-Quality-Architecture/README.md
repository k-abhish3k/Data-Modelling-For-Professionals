# Lesson 3: Data Governance, Quality & Architecture

## Where this fits in the curriculum

This is **Lesson 3 of 5** in the Accenture Data Modeler interview-prep curriculum:

1. Data Modeling Fundamentals
2. Generative AI Essentials
3. **Data Governance, Quality & Architecture** ← you are here
4. Advanced & Scalable Modeling / Cloud Integration
5. Leadership, Stakeholder Management & Interview Prep

The Accenture Data Modeler job description explicitly calls for **5+ years of experience**, lists **Generative AI as a must-have skill**, and — the focus of this lesson — requires **"familiarity with data governance principles and ensuring data quality and consistency across models."** That single line in the JD maps to an enormous surface area of real interview questions: governance frameworks, stewardship roles, data quality dimensions, MDM, metadata/lineage, architecture patterns (warehouse/lake/lakehouse/mesh), and privacy/compliance-aware modeling. This lesson covers all of it at the depth expected of a senior candidate.

## Why this matters for a Data Modeler specifically

A Data Modeler is not just a person who draws ER diagrams. In any organization with mature data practices, the data model is the **contract** that governance, quality, and architecture decisions are enforced through:

- **Governance** gives the modeler the authority structure (who owns what, who approves changes) needed to keep a model from drifting into chaos as dozens of teams consume it.
- **Data quality** rules are only enforceable if they are anchored to specific entities, attributes, and relationships in a model — the modeler is the one who decides where a `NOT NULL`, a uniqueness constraint, or a valid-values domain lives.
- **Architecture** (warehouse vs. lake vs. lakehouse vs. mesh) determines *how* you model — third normal form vs. dimensional vs. Data Vault vs. domain-oriented data products all imply different modeling techniques for the same business.
- **Metadata, lineage, and MDM** are what make a model trustworthy at scale: they let a consumer answer "where did this number come from?" and "which of these five `customer` tables is the real one?"
- **Privacy and compliance** requirements (GDPR/CCPA, PII/PHI classification, masking) are increasingly implemented *in* the model — as column classifications, row-level security predicates, and separate secure/derived schemas — not bolted on afterward.

Interviewers at this level are testing whether you've actually operated in an environment with governance councils, stewardship RACI charts, DQ scorecards, and lineage tooling — not just whether you know what "3NF" means. This lesson is built to give you both the conceptual grounding and the vocabulary to demonstrate that.

## Learning Objectives

By the end of this lesson you will be able to:

1. Explain data governance frameworks (DAMA-DMBOK, DCAM) at a working conceptual level and describe how governance roles (owner, steward, custodian, council) interact with a Data Modeler's day-to-day work.
2. Define the six core dimensions of data quality, profile a dataset to measure them, and design data quality rules and scorecards that trace back to specific model elements.
3. Explain Master Data Management (MDM): golden records, matching/merging/survivorship, and the four architecture styles, and connect MDM to conformed dimensions and reference data in a model.
4. Distinguish technical, business, and operational metadata; explain the role of data catalogs and lineage; and describe how GenAI is changing metadata/catalog tooling.
5. Compare data warehouse, data lake, lakehouse, and data mesh architectures, including the medallion (bronze/silver/gold) pattern, and explain how each shapes modeling decisions.
6. Apply privacy/compliance concepts (GDPR/CCPA principles, PII/PHI classification, masking/anonymization/pseudonymization, row- and column-level security) to concrete data model design choices.
7. Run hands-on data quality profiling, lineage/impact-analysis, and MDM matching/survivorship exercises in Python so the concepts are muscle memory, not just definitions, going into the interview.

## How to use this lesson

Read the chapters in order — each builds vocabulary the next one assumes. Every chapter ends with a **Key Interview Talking Points** section (soundbites you can drop into an answer) and 5-8 **practice interview questions with model answers**. The three notebooks are hands-on labs — run them, then try re-explaining what the code does out loud, since that's exactly the kind of "walk me through what this does" follow-up an interviewer will ask.

## Table of Contents

| # | File | Description |
|---|------|-------------|
| 1 | [`01-data-governance-fundamentals.md`](01-data-governance-fundamentals.md) | What data governance is, DAMA-DMBOK and DCAM at a conceptual level, governance roles (owner/steward/custodian/council), policy vs. standard vs. procedure, and how a Data Modeler participates in governance. |
| 2 | [`02-data-quality-management.md`](02-data-quality-management.md) | The six core data quality dimensions with worked examples, data profiling techniques, writing and implementing DQ rules, DQ scorecards/metrics, and root cause analysis for quality issues. |
| 3 | [`03-master-data-management.md`](03-master-data-management.md) | MDM concepts, golden record creation, matching/merging/survivorship rules, the four MDM architecture styles, and the link between MDM and conformed dimensions/reference data. |
| 4 | [`04-metadata-management-and-data-catalogs.md`](04-metadata-management-and-data-catalogs.md) | Technical vs. business vs. operational metadata, data catalogs, data lineage (why and how), business glossaries, and GenAI-powered catalog search (cross-referenced to Lesson 2). |
| 5 | [`05-data-architecture-patterns.md`](05-data-architecture-patterns.md) | Data warehouse vs. data lake vs. lakehouse, medallion architecture (bronze/silver/gold), data mesh principles (domain ownership, data-as-a-product, federated governance), and how architecture shapes modeling. |
| 6 | [`06-compliance-security-privacy.md`](06-compliance-security-privacy.md) | GDPR/CCPA principles conceptually, PII/PHI classification, masking/anonymization/pseudonymization, row-level and column-level security modeling, and how privacy shapes model design. |
| 7 | [`01-data_quality_profiling.ipynb`](01-data_quality_profiling.ipynb) | Hands-on: profile a messy mock dataset (nulls, duplicates, inconsistent formats, outliers), compute completeness/uniqueness/validity/consistency metrics, roll up a data quality score, and visualize results. |
| 8 | [`02-data_lineage_metadata_example.ipynb`](02-data_lineage_metadata_example.ipynb) | Hands-on: build and visualize a source → transformation → target lineage graph with `networkx`, then run impact analysis (downstream effect of a source change) and root-cause tracing (upstream sources of a target field). |
| 9 | [`03-mdm_matching_deduplication.ipynb`](03-mdm_matching_deduplication.ipynb) | Hands-on: fuzzy-match and deduplicate a mock customer dataset with near-duplicate records, then apply survivorship rules to build a golden record. |

## Prerequisites

- Lesson 1 (Data Modeling Fundamentals) — you should be comfortable with entities, attributes, keys, normalization, and dimensional modeling vocabulary before starting this lesson.
- Python environment with `pandas`, `numpy`, `networkx`, and `matplotlib` installed for the notebooks (all standard, no API keys or internet access required).

## Next Lesson

Lesson 4 — **Advanced & Scalable Modeling / Cloud Integration** — builds on the architecture patterns introduced here (Section 5) and goes deeper into cloud-native and large-scale modeling techniques.
