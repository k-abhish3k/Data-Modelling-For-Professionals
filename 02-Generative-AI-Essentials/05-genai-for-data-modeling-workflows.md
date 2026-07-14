# Chapter 5: GenAI for Data Modeling Workflows

> **Lesson 2 of 5 — Generative AI Essentials for the Accenture Data Modeler role**
> This is the most directly "job simulation" chapter in the lesson. Everything here maps to a task you could plausibly be handed in your first month on this role, and everything here is a concrete story you can tell in a behavioral/technical interview.

## 5.1 Overview: The GenAI-Augmented Data Modeling Lifecycle

| Traditional Data Modeling Step | GenAI Augmentation |
|---|---|
| Read requirements docs, interview stakeholders | LLM-assisted extraction of candidate entities/attributes/relationships from requirements text |
| Draft conceptual/logical ER model | LLM drafts a first-pass model for human review and refinement |
| Design physical model / write DDL | LLM generates DDL from the reviewed logical model or from natural language |
| Document the schema (data dictionary) | LLM auto-generates draft column/table descriptions from DDL + context |
| Write mapping/transformation logic (ETL/ELT) | LLM drafts SQL/Python mapping code from source-to-target field mappings |
| Prepare test data | LLM/rule-based synthetic data generation respecting constraints |
| Define data quality rules | LLM proposes candidate DQ rules from schema constraints + business context |

The consistent theme across every row: **GenAI drafts, the Data Modeler reviews, corrects, and approves.** This "AI drafts, human owns correctness" framing is the single most important thing to communicate in interviews — it positions you as someone who uses GenAI to move faster *without* abdicating modeling judgment or governance responsibility.

## 5.2 Auto-Generating Draft ER/Dimensional Models from Requirements

### 5.2.1 The workflow

1. **Input**: a business requirements document, user stories, or stakeholder interview notes (often messy, ambiguous, incomplete prose).
2. **Prompt** (combining few-shot + chain-of-thought + structured output from Chapter 2): extract candidate entities, attributes, relationships, and cardinality; explicitly flag ambiguity rather than guessing.
3. **Output**: a structured draft (JSON or markdown table) of entities/attributes/relationships.
4. **Human review**: the modeler validates against domain knowledge, resolves flagged ambiguities with stakeholders, applies normalization rules, and finalizes cardinality — particularly many-to-many relationships that need junction tables.
5. **Iterate**: feed the refined model back to the LLM to generate the next artifact (DDL, ERD description, documentation).

### 5.2.2 Worked example

**Requirements excerpt:**
> "Employees are assigned to exactly one department, but can be temporarily assigned to work on multiple projects at the same time. Each project has a lead employee. Departments have a manager who is also an employee. We need to track the percentage of time each employee spends on each project they're assigned to."

**A well-formed extraction prompt** would ask the model to work through entities, then relationships, then flag anything ambiguous — and a well-calibrated model should flag, for instance: "Is a department's manager required to belong to that same department, or could they manage a different department? The text doesn't specify." That flag is exactly the kind of question a good business analyst would raise — and it's a strong sign of prompt quality when the LLM raises it too rather than silently picking an assumption.

**Resulting draft (after human resolves the ambiguity as "manager must belong to a different, higher-level org unit — out of scope for this schema"):**

| Entity | Key Attributes | Notes |
|---|---|---|
| `Department` | `department_id` (PK), `name`, `manager_employee_id` (FK → Employee) | 1:N with Employee |
| `Employee` | `employee_id` (PK), `name`, `department_id` (FK → Department) | Each employee belongs to exactly one department |
| `Project` | `project_id` (PK), `name`, `lead_employee_id` (FK → Employee) | Each project has exactly one lead |
| `EmployeeProjectAssignment` (junction table) | `employee_id` (FK), `project_id` (FK), `allocation_pct` (numeric) | Resolves the M:N relationship; carries the "percentage of time" attribute — a classic **associative entity with its own attribute** |

This example is deliberately chosen because "the M:N relationship carries its own attribute" is one of the most commonly tested data modeling concepts, and it's a great demonstration that GenAI drafting doesn't replace foundational modeling knowledge — you still need to recognize that `allocation_pct` belongs on the junction table, not on `Employee` or `Project`, and a naive LLM prompt might get this wrong if not guided carefully. This is exactly the kind of nuance to mention when an interviewer asks "how do you validate what the AI gives you?"

## 5.3 Auto-Generating Schema Documentation and Data Dictionaries

Given DDL (or `information_schema` metadata) as grounded input, an LLM can draft, for every table and column:

- A plain-language business description.
- A likely PII/sensitivity classification (flagged for human confirmation, never auto-approved).
- An example value.
- Cross-references to likely-related tables/columns (especially useful combined with the embeddings techniques from Chapter 3).

**Prompt pattern** (from Chapter 2, applied here):

```text
For each column in the DDL below, produce a row with: Column Name,
Business-Friendly Name, Description, Likely PII (Yes/No/Uncertain),
Example Value. Base descriptions only on the column name, data type,
and any inline comments provided — do not guess business meaning
you cannot reasonably infer, and mark it "Needs SME input" instead.

DDL:
CREATE TABLE CUSTOMER (
  CUST_ID INT PRIMARY KEY,
  CUST_STAT_CD CHAR(1),  -- A=Active, D=Dormant, C=Closed
  SSN_ENCRYPTED VARCHAR(256),
  SIGNUP_DT DATE
);
```

This produces a strong first draft in seconds — the value isn't that the LLM is infallible, it's that it converts a blank-page documentation task into a **review-and-correct** task, which is dramatically faster. The `SSN_ENCRYPTED` column is a good test case: a well-grounded model should flag it as "Likely PII: Yes" based on the name alone, which is exactly the kind of automated first-pass flag that helps a data governance program scale.

## 5.4 Generating SQL/DDL from Natural Language

This is the most mature, lowest-risk GenAI application for a data modeler, because SQL/DDL output is **immediately verifiable** — you can run it, lint it, and check it against constraints programmatically, unlike free-text prose.

Effective natural-language-to-DDL prompting includes:

- **Target platform**: "Generate Snowflake DDL" vs. generic ANSI SQL — vendor SQL dialects differ (identity columns, clustering keys, data types).
- **Constraint requirements**: explicitly ask for `NOT NULL`, `CHECK`, `FOREIGN KEY`, `UNIQUE` constraints where implied by the requirements, since models sometimes omit them unless prompted.
- **Naming convention enforcement**: provide the naming standard (e.g., "snake_case, singular table names, `_id` suffix for surrogate keys") as part of the system prompt or few-shot examples.
- **Comment/documentation inline**: ask for inline `COMMENT ON COLUMN` statements to combine DDL generation and documentation generation in one pass.

Example natural language ask → generated DDL:

```text
Prompt: "Generate ANSI SQL DDL for a table tracking product returns.
Each return references exactly one original order line item, has a
reason code (limited to: DEFECTIVE, WRONG_ITEM, NO_LONGER_NEEDED,
OTHER), a return date, and a refund amount that cannot be negative.
Use snake_case naming and a surrogate integer primary key."
```

```sql
CREATE TABLE product_return (
    return_id           INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_line_item_id  INTEGER NOT NULL,
    reason_code         VARCHAR(20) NOT NULL
        CHECK (reason_code IN ('DEFECTIVE', 'WRONG_ITEM', 'NO_LONGER_NEEDED', 'OTHER')),
    return_date         DATE NOT NULL,
    refund_amount       NUMERIC(10,2) NOT NULL CHECK (refund_amount >= 0),
    CONSTRAINT fk_return_order_line
        FOREIGN KEY (order_line_item_id) REFERENCES order_line_item(order_line_item_id)
);
```

Notice the model correctly translated "cannot be negative" into a `CHECK` constraint and the enumerated reason codes into a `CHECK ... IN (...)` constraint — this is exactly the kind of business-rule-to-constraint translation you should validate by eye every time, since a model given a less explicit prompt might omit constraints entirely and just produce bare column definitions.

## 5.5 Mapping and Transformation Code Generation

For source-to-target mapping documents (common in migrations, ETL/ELT design, and integration projects), GenAI can draft the transformation logic (SQL, dbt models, Python/PySpark) from a mapping specification:

| Source Field | Target Field | Transformation Rule |
|---|---|---|
| `legacy.CUST_STAT_CD` | `target.customer_status` | `A` → `'ACTIVE'`, `D` → `'DORMANT'`, `C` → `'CLOSED'` |
| `legacy.CUST_DOB` (string `MM/DD/YYYY`) | `target.date_of_birth` (DATE) | Parse string to DATE type |
| `legacy.SSN` | `target.ssn_hash` | One-way hash for PII protection |

Prompting an LLM with this mapping table as grounded input and asking for the equivalent SQL `CASE` expressions / dbt model / PySpark transformation is a fast, low-risk use case — again because the output (code) is directly testable. The main governance point worth raising in an interview: **never let the LLM infer the mapping rule itself from field names alone for anything PII- or business-rule-sensitive** — the mapping rule must come from a validated source-to-target spec (human- or SME-approved), with the LLM only translating an already-agreed rule into code. This distinction — "AI translates approved logic into code" vs. "AI invents the logic" — is an important nuance to articulate.

## 5.6 Synthetic Test Data Generation Respecting Referential Integrity

Data modelers are frequently asked to provide realistic test/demo data — and GenAI (combined with straightforward procedural generation) accelerates this considerably, provided referential integrity and business rules are respected.

**Key principles** (implemented hands-on in `04-synthetic_data_generation_with_genai.ipynb`):

- **Generate dimension tables first**, establishing valid surrogate keys.
- **Generate fact/transaction tables referencing only existing dimension keys** — never generate a fact row with a foreign key that doesn't exist in the corresponding dimension.
- **Respect business rules and value domains**: enumerated status codes, valid date ranges (e.g., a `ship_date` cannot precede an `order_date`), numeric ranges (no negative amounts where they shouldn't exist), and realistic distributions (e.g., most orders are small, few are very large — not uniformly random).
- **Respect uniqueness/cardinality constraints**: e.g., in a 1:1 relationship, don't generate duplicate foreign keys where the model requires uniqueness.

Where a real LLM adds value beyond straightforward rule-based/`Faker`-style generation: **realistic edge cases and adversarial/boundary test data** — e.g., asking an LLM to "generate 20 rows that are realistic but designed to stress-test edge cases in this schema: NULL-able foreign keys, boundary date values, unusual-but-valid business scenarios (e.g., a return processed the same day as the order, a customer with zero historical orders placing their first order above the 99th percentile amount)." This is qualitatively different from what `Faker`-style random generation naturally produces, because it requires reasoning about the *semantics* of what makes a test case interesting, not just filling a data type. The best real-world approach usually combines both: procedural generation for high-volume, referentially-correct bulk data, plus LLM-assisted generation for a smaller set of deliberately interesting edge cases.

## 5.7 GenAI-Assisted Data Quality Rule Generation

Given a schema (with constraints, data types, and descriptions) and business context, an LLM can propose candidate data quality (DQ) rules for human review:

| Column | Candidate DQ Rule (LLM-proposed) | Human Disposition |
|---|---|---|
| `order_total` | "Must be > 0; flag if > $50,000 as a potential outlier requiring review" | Accepted — aligns with known business threshold |
| `email` | "Must match standard email regex pattern" | Accepted |
| `ship_date` | "Must be >= order_date" | Accepted — encodes a real business constraint |
| `customer_status` | "Must be one of: ACTIVE, DORMANT, CLOSED" | Accepted — matches enumerated domain |
| `discount_pct` | "Should typically be between 0–30%, investigate values above 50%" | **Modified** — SME clarifies that clearance events legitimately allow up to 70% discount, so the threshold proposed by the LLM was too conservative for this business |

This table illustrates the correct posture: the LLM is good at proposing *plausible* rules quickly from schema shape and naming conventions, but **domain/business threshold validation still requires a subject-matter expert** — exactly the "modified" row above, where blindly accepting the AI's proposed threshold would have generated false-positive DQ alerts during every legitimate clearance sale.

## 5.8 Key Interview Talking Points

- Repeat, in your own words, across multiple answers: **"GenAI accelerates drafting; the Data Modeler retains ownership of correctness, normalization, and governance."** This is the throughline interviewers are listening for across this entire lesson.
- Use the **allocation_pct junction table example** (5.2.2) as a go-to story — it shows you can catch a subtle modeling nuance an under-guided LLM might miss, which is a strong signal of genuine expertise, not just AI enthusiasm.
- Use the **discount_pct DQ rule example** (5.7) as a go-to story for "tell me about a time you had to correct or validate AI output" — even as a hypothetical/illustrative scenario, it's concrete and shows healthy skepticism.
- Explicitly separate **"AI translates already-approved business logic into code"** from **"AI invents business logic"** (Section 5.5) — this distinction reads as mature risk judgment.
- Mention that **DDL/SQL generation is lower-risk than prose generation** because it's directly testable/executable — a good example of risk-tiering GenAI use cases by how verifiable the output is, rather than treating all GenAI output as equally trustworthy.

## 5.9 Likely Interview Questions & Model Answers

**Q1: Walk me through how you'd use GenAI to go from a business requirements document to a first-draft data model.**
> I'd start by feeding the requirements text to the LLM with a structured extraction prompt asking it to identify candidate entities, attributes, and relationships with cardinality, and explicitly instruct it to flag anything ambiguous rather than silently guessing — combining few-shot examples of the output format with a chain-of-thought instruction to reason through entities, then relationships, before finalizing. I'd treat the output strictly as a draft: I review every relationship and cardinality decision myself, resolve any flagged ambiguities with stakeholders, and specifically check for many-to-many relationships that need a junction table, including whether that junction table needs to carry its own attributes, since that's a nuance a less carefully prompted model can miss.

**Q2: Give an example of a data modeling nuance an AI-generated schema might get wrong, and how you'd catch it.**
> A classic one is a many-to-many relationship that carries its own attribute — like employees assigned to multiple projects with a percentage-of-time-allocated value. A quick or under-specified prompt might have the AI put an "allocation percentage" field directly on the Employee or Project entity, which is wrong — it belongs on the associative/junction entity, since it's a property of the *relationship*, not either entity alone. I catch this by always reviewing the cardinality and any relationship-level attributes myself against core normalization principles before accepting a generated model, rather than accepting the draft as final.

**Q3: How would you use GenAI to generate a data dictionary from an existing DDL script, and what would you double check?**
> I'd provide the actual DDL as grounded context and prompt the model to produce, for every column, a business-friendly name, a plain-language description, a likely PII classification, and an example value — explicitly instructing it to say "needs SME input" rather than guess when it can't reasonably infer meaning from the column name and type alone. I'd double-check every PII classification manually before it's trusted for compliance purposes, spot-check a sample of the descriptions against people who actually know the domain, and verify no columns were skipped or invented compared to the actual DDL.

**Q4: What's a lower-risk versus higher-risk GenAI use case in data modeling, and why?**
> DDL and SQL generation is comparatively lower risk because the output is immediately verifiable — you can run it, check it against a linter, or validate it compiles and enforces the constraints you asked for. Free-text outputs like business descriptions or proposed data quality thresholds are higher risk because there's no automatic way to verify they're factually or contextually correct — they require a human with domain knowledge to validate. I try to design my GenAI workflows so verifiable, testable outputs get generated with less friction, while anything that's ultimately a judgment call gets explicitly routed to human review before it's trusted.

**Q5: How would you use GenAI to help with a source-to-target mapping task in a migration project, and what guardrail would you insist on?**
> I'd give the model the approved source-to-target mapping specification — the actual field-level transformation rules already validated by SMEs — and ask it to generate the SQL, dbt model, or PySpark code implementing those rules. The guardrail I'd insist on is that the LLM only translates already-approved mapping logic into code; I would never let it infer the transformation rule itself from field names alone, especially for anything involving PII handling or business-rule-sensitive fields, because that's exactly the kind of silent assumption that causes real data quality incidents in a migration.

**Q6: How would you generate realistic test data for a star schema while preserving referential integrity?**
> I'd generate dimension tables first to establish a valid set of surrogate keys and attribute value domains, then generate fact table rows that only reference foreign keys that actually exist in those dimensions, respecting business rules like a ship date never preceding an order date and using realistic, non-uniform distributions rather than pure randomness — for example, most order amounts should be small with a long tail of larger ones. For straightforward bulk volume I'd rely on procedural generation, like Python or Faker, but I'd also use an LLM specifically to generate a smaller set of deliberately tricky edge cases — like same-day returns or a brand-new customer's first order being unusually large — because reasoning about what makes a test case interesting is something an LLM does well and pure random generation doesn't.

**Q7: Would you trust an LLM's proposed data quality rules as-is? Why or why not?**
> Not as-is. An LLM can propose plausible-looking DQ rules quickly based on column names, data types, and constraints — things like "email should match a standard pattern" are usually safe to accept — but rules involving business-specific thresholds, like what discount percentage counts as anomalous, need domain expert validation, because the AI has no visibility into things like a legitimate clearance event that temporarily makes a 70% discount normal rather than suspicious. I treat AI-proposed DQ rules as a fast first draft to react to, not a final rule set to deploy directly into a monitoring pipeline.

**Q8: How do you make sure the value of GenAI in data modeling doesn't come at the cost of schema quality or governance?**
> By keeping the human explicitly in the loop at every stage where judgment, not just pattern completion, is required — normalization decisions, cardinality resolution, PII classification, business rule thresholds — and by preferring outputs that are independently verifiable, like DDL you can execute and validate, over outputs you have to take on faith. I also make sure every GenAI-assisted artifact is grounded in real source material — actual requirements text, actual DDL, actual approved mapping specs — rather than the model's general assumptions, and I treat "the AI generated it" as the start of a review process, never the end of one.

---
**Previous:** [Chapter 4 — RAG Architecture](./04-rag-architecture.md) | **Next:** [Chapter 6 — LLM Integration, Governance, and Risk](./06-llm-integration-governance-and-risk.md)
