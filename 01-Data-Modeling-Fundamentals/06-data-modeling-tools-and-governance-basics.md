# Chapter 6: Data Modeling Tools & Governance Basics

> Lesson 1 of 5 — *Data Modeling Fundamentals*
> Track: Accenture "Data Modeler" Interview Prep

## Learning Objectives

By the end of this chapter you will be able to:

- Compare the major data modeling tools (ERwin, ER/Studio, Lucidchart, dbt, SQLDBM) and speak to when each is appropriate.
- Apply consistent naming convention standards across conceptual, logical, and physical models.
- Describe good model documentation practices, including data dictionaries and business glossaries.
- Explain data model versioning approaches and why they matter in team environments.
- Understand how this chapter's topics connect forward into full data governance (Lesson 3).

---

## 1. Common Data Modeling Tools

Different tools serve different points in the modeling lifecycle (Chapter 1, Section 5). Knowing the landscape — not deep tool-specific mastery — is what interviewers are checking for, since most clients standardize on one or two of these and expect you to ramp quickly.

| Tool | Category | Strengths | Typical use |
|---|---|---|---|
| **ERwin Data Modeler** | Dedicated enterprise modeling tool | Long-standing industry standard; strong forward/reverse engineering (model ↔ DDL), naming standards enforcement, model version comparison, complex enterprise model management | Large enterprises with formal, governed modeling practices; regulated industries |
| **ER/Studio (IDERA)** | Dedicated enterprise modeling tool | Strong data dictionary/business glossary integration, universal mapping (tracking the same entity across multiple physical implementations), collaborative team modeling | Enterprises needing tight metadata/glossary governance alongside modeling |
| **Lucidchart / draw.io / dbdiagram.io** | General-purpose or lightweight ER diagramming | Fast, collaborative, cloud-based, low learning curve, good for conceptual models and stakeholder workshops | Early-stage conceptual modeling, cross-functional workshops, teams without budget for a dedicated CASE tool |
| **dbt (data build tool)** | Transformation/modeling-as-code for the analytics layer | Models defined as version-controlled SQL + YAML, built-in testing, automatic lineage/documentation generation, tight fit with modern cloud warehouses | Building and documenting the dimensional/analytics layer in code, especially in ELT-first cloud-warehouse architectures |
| **SQLDBM** | Cloud-native, lightweight physical/logical modeling | Browser-based, fast DDL generation for cloud warehouses (Snowflake, BigQuery, Redshift), good git-style versioning of models | Cloud-warehouse-centric teams wanting a lighter-weight alternative to ERwin/ER/Studio |

### Choosing a tool — the interview-ready framing

*"The tool matters less than the discipline — naming standards, definitions, and version control apply regardless of which tool a client has standardized on. That said, I'd reach for a dedicated CASE tool like ERwin or ER/Studio when an enterprise needs formal governance, glossary integration, and forward/reverse-engineering at scale; a lightweight tool like Lucidchart for fast conceptual-model workshops with business stakeholders who shouldn't be looking at a technical tool; and increasingly, dbt for the analytics/dimensional layer specifically, because 'model as code' gives you version control, automated testing, and lineage documentation for free, which is hard to get from a diagram-only tool."*

### A note on Generative AI and modeling tools

Most major modeling tools (and dbt's ecosystem in particular) are rapidly adding AI-assisted features — natural-language-to-schema drafting, AI-suggested naming/documentation, AI-assisted lineage summarization. Being able to say *"I use AI assistance to accelerate first-draft documentation and naming suggestions, but I always validate AI output against the actual business definitions and governance standards before it goes in the model"* is a strong, current, and appropriately cautious answer for a role where Generative AI is the must-have skill.

---

## 2. Naming Convention Standards

Consistent naming is one of the cheapest, highest-leverage governance practices a Data Modeler owns directly — and it's a frequent, concrete interview topic because it's something you can be tested on with a quick example.

### 2.1 Principles

- **Consistency over personal preference.** The "best" convention is the one applied uniformly, not the objectively best-sounding one.
- **Business-readable at the logical layer, platform-conformant at the physical layer.** A logical attribute `Customer Name` might become `customer_name` (Snowflake/Postgres convention) or `CustomerName` (some SQL Server shops) at the physical layer — pick one house style and apply it everywhere.
- **Singular entity names, plural table names (or vice versa) — pick one and standardize.** Common convention: entities are singular in the model (`Customer`), physical tables are often pluralized (`customers`) to read naturally in query results, but plenty of shops keep tables singular too. What matters is documenting the choice and never mixing both within one schema.
- **Standard, documented abbreviations only.** E.g., always `qty` for quantity, always `amt` for amount, never mixing `qty`/`quant`/`quantity` across tables in the same model.
- **Prefix/suffix conventions for special column types**, commonly:

| Convention | Meaning | Example |
|---|---|---|
| `_id` / `_key` / `_sk` | Surrogate key | `customer_sk` |
| `_nk` / no suffix, business-recognizable name | Natural/business key | `customer_id` (as sourced), `sku` |
| `_fk` (sometimes, though redundant with `_id`) | Foreign key | `customer_id` on `orders` |
| `is_` / `has_` | Boolean flag | `is_current`, `has_discount` |
| `_dt` / `_date` | Date | `order_dt` |
| `_ts` / `_at` | Timestamp | `created_at`, `loaded_ts` |
| `dim_` / `fact_` | Dimensional model table type | `dim_customer`, `fact_sales` |
| `stg_` / `int_` / `mart_` | Layered architecture (staging/intermediate/mart), common in dbt projects | `stg_orders`, `int_customer_orders`, `mart_sales` |

- **Reserved word avoidance** — never name a column/table something that collides with SQL reserved words (`order`, `user`, `date`, `group`) without a clear house convention for handling it (quoting, or simply avoiding it — e.g., `order_date` instead of a bare `date` column).

### 2.2 Why this matters beyond aesthetics

Inconsistent naming is a leading cause of:
- Analysts misjoining tables (two tables both having a column called `id` with different meanings).
- Wasted onboarding time for new team members (and for AI copilots/text-to-SQL agents, as noted in Chapter 1).
- Governance failures — if PII columns aren't named/tagged consistently, automated classification and access-control tooling can miss them.

---

## 3. Model Documentation Practices

A model without documentation is only half a deliverable. Core documentation artifacts a Data Modeler is expected to own or contribute to:

### 3.1 Data Dictionary

A structured catalog of every entity/table and attribute/column, typically including:

| Field | Example |
|---|---|
| Entity/Table name | `Customer` |
| Attribute/Column name | `SalesRegion` |
| Business definition | "The geographic sales territory currently assigned to this customer for revenue attribution purposes." |
| Data type | `VARCHAR(50)` |
| Nullable? | No |
| Key type | N/A (regular attribute) |
| Source system | CRM (Salesforce) |
| Sensitivity/classification | Internal (non-PII) |
| Owner/steward | Sales Operations |
| Notes | "Historized via SCD Type 2 in dim_customer; do not use for current-state region reporting without joining on is_current = Y" |

### 3.2 Business Glossary

A separate but related artifact: definitions of **business terms** (not table/column names specifically), owned collaboratively with business stakeholders and data governance, that the data dictionary should trace back to. E.g., the glossary defines what "Active Customer" *means* as a business concept (a specific, agreed rule — "placed an order in the last 12 months"); the data dictionary then documents which column/logic implements that definition. This distinction (glossary = business meaning, dictionary = technical implementation of that meaning) is worth stating explicitly in an interview — it shows you understand governance isn't just "documentation," it's traceability between business intent and technical structure.

### 3.3 Model-level documentation

- **Purpose/scope statement** — what subject area/business process this model covers, and explicitly what it does *not* cover.
- **Assumptions and open questions log** — decisions made and rationale (e.g., "Assumed one Order = one Customer; guest checkout still creates a lightweight Customer record — confirmed with [SME] on [date]").
- **Change log** — what changed between model versions and why (ties directly into versioning, below).
- **ERD with a legend** — notation used, key/relationship symbol meanings, especially important if mixing notations across a program.

---

## 4. Versioning Data Models

Data models are living artifacts that change as business requirements evolve — treating them as version-controlled assets (not a single static diagram emailed around) is a maturity signal interviewers listen for.

### 4.1 Why version models

- **Traceability** — "what did the Customer entity look like before the Q2 CRM migration, and what changed?"
- **Impact analysis** — before approving a change, understand what downstream reports/pipelines/consumers depend on the entity/attribute being changed.
- **Collaboration** — multiple modelers working on different subject areas of the same enterprise model need merge/diff capability, not just "last save wins."
- **Rollback** — the ability to revert a model change that turns out to be wrong, same as code.

### 4.2 Approaches

| Approach | How it works | Fit |
|---|---|---|
| **Tool-native versioning** | ERwin/ER/Studio built-in model version compare & baseline features | Teams standardized on a dedicated CASE tool |
| **Git-based "model as code"** | dbt models, SQLDBM exports, or hand-maintained DDL/YAML tracked in Git with normal branching/PR review | Cloud-warehouse-centric, DevOps-mature teams; increasingly the default in modern data platform teams |
| **Manual changelog + naming convention** | e.g., `CustomerModel_v3.2_2026-06.erwin` plus a change log document | Lower-maturity teams, smaller engagements — better than nothing, but should be treated as a stepping stone toward tool-native or git-based versioning |

### 4.3 Semantic versioning applied to data models (a useful mental model, borrowed from software)

- **Major version bump** — breaking change (e.g., a key structure changes, an entity is split, grain of a fact table changes) that requires downstream consumers to update.
- **Minor version bump** — additive, backward-compatible change (e.g., a new optional attribute added).
- **Patch version bump** — non-structural fix (e.g., correcting a definition/documentation typo, fixing a data type that was wrong but never actually violated).

Framing model changes this way in an interview — *"I'd flag that as a breaking change requiring a major version bump and a coordinated migration with downstream consumers"* — signals you think about models the way a mature engineering org thinks about APIs, which is exactly the right instinct for a senior modeling role.

---

## 5. Tie-In to Data Governance (Preview of Lesson 3)

This chapter deliberately stops at the boundary of full data governance — Lesson 3 in this curriculum goes deep on governance frameworks, stewardship models, data quality dimensions, regulatory compliance (GDPR/CCPA/HIPAA-style requirements), and master data management. What's worth knowing *now*, as a Data Modeler specifically (rather than a dedicated governance role), is where your responsibilities sit relative to governance:

| Data Modeler's governance-adjacent responsibilities | Owned by dedicated Governance/Stewardship roles instead |
|---|---|
| Applying naming conventions consistently | Setting/approving the enterprise-wide naming standard itself |
| Documenting attribute-level definitions in the data dictionary | Approving the authoritative business glossary definition |
| Tagging columns with sensitivity/classification metadata (e.g., PII flags) as part of the physical model | Defining the classification policy and regulatory mapping |
| Flagging when a model change has data quality or lineage implications | Running data quality monitoring and lineage tooling enterprise-wide |
| Designing models that make governed definitions *implementable* (e.g., building the "Active Customer" logic the glossary defines) | Owning the business definition and its approval workflow |

**The practical takeaway to state in an interview:** *"I see data governance and data modeling as tightly coupled but distinct — I don't own the governance policy, but a model is often where policy either succeeds or silently fails to be enforced. If I don't tag a PII column correctly, or I let a business term get implemented three different ways across three different models, governance policy exists on paper but isn't actually operating. So I treat naming standards, documentation, and classification tagging as governance responsibilities I actively execute, even when I'm not the one setting the policy."*

---

## Key Interview Talking Points

- **Know 2-3 tools by name and their differentiators**, not just "I've used ERwin" — comparative knowledge (ERwin vs. ER/Studio vs. dbt) signals broader market awareness, especially valuable in consulting where you'll meet different client stacks.
- **Bring a concrete naming convention example** you've applied or would apply (prefix/suffix table above) — specificity beats "I follow best practices."
- **Distinguish data dictionary from business glossary explicitly** — this is a nuanced point that most candidates blur together, so getting it right stands out.
- **Talk about model versioning using software engineering vocabulary** (breaking change, major/minor/patch, impact analysis) — it reframes data modeling as an engineering discipline, not just documentation.
- **Preview Lesson 3 naturally** if governance comes up — acknowledge the boundary between what a Data Modeler executes versus what a governance function owns, without trying to answer questions that are really Lesson 3's territory.
- **Mention AI-assisted tooling with appropriate caution** — useful for acceleration, but human validation against governed definitions is non-negotiable.

---

## Likely Interview Questions & Model Answers

**Q1. What data modeling tools have you used, and how do you decide between them?**
> A: (Tailor to your actual experience, but structure it like this) I've worked with both dedicated CASE tools like ERwin and ER/Studio, and lighter-weight tools like Lucidchart and dbt. For enterprise engagements needing formal governance, glossary integration, and forward/reverse engineering, a dedicated tool like ERwin or ER/Studio earns its complexity. For fast conceptual-model workshops with business stakeholders, I'd rather use something lightweight like Lucidchart so the tool doesn't get in the way of the conversation. And increasingly, for the analytics/dimensional layer specifically, I lean toward dbt, because defining models as version-controlled code gives you testing, lineage, and documentation generation that a diagram-only tool can't provide on its own.

**Q2. Why do naming conventions matter, and can you give an example of a convention you'd enforce?**
> A: Inconsistent naming is one of the most common, avoidable causes of misjoined tables, slow onboarding, and governance gaps — for example, if PII columns aren't consistently named or tagged, automated classification tooling can miss them. A concrete convention I'd enforce: surrogate keys always suffixed `_sk`, natural/business keys kept as the source-recognizable name without a suffix, boolean flags always prefixed `is_` or `has_`, and dimensional tables prefixed `dim_`/`fact_`. The specific convention matters less than applying it with zero exceptions across the whole model — one inconsistently named column undermines the whole point.

**Q3. What's the difference between a data dictionary and a business glossary?**
> A: A business glossary defines business terms and concepts — what "Active Customer" means as a business rule, agreed with business stakeholders and governance. A data dictionary documents the technical implementation — which table, column, data type, and logic actually implements that glossary definition. I think of the glossary as the "why/what" owned collaboratively with the business, and the dictionary as the "where/how" that traces back to it. Keeping them explicitly linked, rather than treating documentation as one big undifferentiated blob, is what makes a model auditable against business intent.

**Q4. How do you version and manage changes to a data model over time?**
> A: I treat model changes the way a mature engineering team treats API changes — I distinguish breaking changes, like a key structure change or a fact table grain change, from additive, backward-compatible changes, like a new optional attribute. Breaking changes get a coordinated migration plan and impact analysis on downstream consumers before they ship. Where the team's toolchain supports it, I prefer git-based, model-as-code versioning — dbt models or exported DDL/YAML under normal branch-and-PR review — because it gives real diff and rollback capability, not just "here's the latest file."

**Q5. How does data modeling relate to data governance, in your view?**
> A: They're tightly coupled but distinct. Governance sets policy — naming standards, business term definitions, classification and regulatory requirements. Data modeling is often where that policy actually gets executed or silently fails to be enforced — if I don't tag a PII column correctly in the physical model, or a business term ends up implemented three inconsistent ways across three models, the governance policy exists on paper but isn't operating in practice. So while I don't own governance policy myself, I treat consistent naming, accurate documentation, and correct classification tagging as governance responsibilities that fall squarely on the Data Modeler to execute well.

**Q6. How would you document a newly built data model for a team that didn't build it?**
> A: At minimum: a data dictionary with business definitions (not just data types) for every entity and attribute, an ERD with a clear notation legend, a purpose/scope statement describing what the model does and explicitly doesn't cover, and an assumptions/open-questions log capturing decisions made during modeling and who confirmed them. For a dimensional model specifically, I'd also document the grain of every fact table explicitly, since that's the detail new team members are most likely to get wrong if it's not written down.

**Q7. How are you incorporating Generative AI into your data modeling workflow?**
> A: I use AI assistance to accelerate first-draft work that used to be manual and repetitive — drafting initial data dictionary descriptions from column names and sample data, suggesting naming convention fixes across a large model, or summarizing lineage/impact analysis before a change. What I don't do is let AI output go into a model unreviewed — I validate any AI-suggested definition against the actual, governed business glossary and confirm it with the data owner before it's treated as authoritative. The productivity gain is real, but the accountability for correctness still sits with me as the modeler.

**Q8. Tell me about a time inconsistent naming or documentation caused a real problem.**
> A: (Tailor to your own experience; structure like this) I've seen — and this is a very common pattern — two tables each with a generically named `status` or `id` column that meant different things, which led an analyst to build a report joining on the wrong assumption and quietly misreporting numbers for weeks before anyone noticed the join was wrong. The fix wasn't just correcting that one report; it was going back through the model and enforcing more specific, unambiguous naming (`order_status` vs. `shipment_status`) and adding data dictionary definitions so the next person wouldn't have to guess. It's a good example of how "just naming things clearly" is a real governance control, not a cosmetic nice-to-have.

---

**Previous:** [Chapter 5 — NoSQL and Modern Modeling](./05-nosql-and-modern-modeling.md)

**This completes Lesson 1: Data Modeling Fundamentals.** Continue to Lesson 2 in the broader curriculum for advanced/applied topics building on this foundation.
