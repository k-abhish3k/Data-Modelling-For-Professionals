# Chapter 4: Metadata Management and Data Catalogs

## 4.1 What metadata is, and why "data about data" undersells it

Metadata is data that describes other data — but that phrase undersells how central metadata is to everything covered so far in this lesson. Governance policies (Chapter 1) are enforced *through* metadata (classification tags). Data quality rules (Chapter 2) are defined *against* metadata (attribute definitions and constraints). MDM golden records (Chapter 3) are useless without metadata describing match confidence and source lineage. In practice: **metadata is the substrate that makes governance, quality, and MDM operational rather than aspirational.**

## 4.2 Technical, business, and operational metadata

| Type | Definition | Examples | Primary audience |
|---|---|---|---|
| **Technical metadata** | Structural/system facts about the data — how it's physically stored and structured | Table/column names, data types, constraints, schema version, file format, partition keys, index definitions | Engineers, DBAs, Data Modelers |
| **Business metadata** | The meaning, context, and business rules behind the data — how humans should interpret it | Business term definitions ("Active Customer" means...), business rules, data owner/steward assignments, sensitivity classification, KPIs and their calculation logic | Analysts, business users, stewards |
| **Operational metadata** | Facts about how the data moves and behaves at runtime | Job run history, load timestamps, row counts processed, pipeline success/failure logs, data freshness, lineage execution logs, SLA compliance | Data engineers, operations, support |

A single attribute typically has metadata of all three types simultaneously. Consider `customer.email`:

| Metadata type | Example values for `customer.email` |
|---|---|
| Technical | `VARCHAR(255)`, `NOT NULL`, indexed, part of a unique composite key |
| Business | "The customer's primary contact email for marketing communications, per the CRM glossary definition"; owned by the Customer Data Steward; classified as PII |
| Operational | Last loaded 2026-07-14 03:00 UTC; 1.2M rows processed in the last run; 99.4% completeness in the last DQ run |

A Data Modeler is most directly responsible for *technical* metadata (it's essentially your model's DDL and documentation), but a senior modeler actively contributes to and consumes *business* metadata (definitions must match what you build) and relies on *operational* metadata to validate the model performs as designed in production.

## 4.3 Data catalogs

A **data catalog** is a searchable inventory of an organization's data assets that aggregates technical, business, and operational metadata into one place, so users can discover, understand, and trust data without having to ask an engineer directly. Modern catalogs (e.g., Microsoft Purview, Collibra, Alation, Atlan, AWS Glue Data Catalog, Google Dataplex/Data Catalog) typically provide:

| Capability | What it does | Why it matters to a Data Modeler |
|---|---|---|
| **Automated metadata harvesting** | Scans databases/warehouses/lakes and extracts technical metadata automatically | Keeps your model's documentation from going stale the moment you stop manually updating a wiki |
| **Business glossary integration** | Links technical assets (tables/columns) to governed business terms | Lets you tag a column as *the* implementation of "Customer Lifetime Value" rather than a guess |
| **Search and discovery** | Full-text and increasingly semantic/GenAI-powered search over assets | Prevents duplicate modeling effort — someone can find your `dim_customer` before building a fifth one |
| **Lineage visualization** | Shows upstream/downstream relationships between assets | Directly supports impact analysis and root cause analysis (Chapter 2, Section 2.6) |
| **Classification and sensitivity tagging** | Flags PII/PHI and other sensitive classifications, often automatically via pattern detection | Feeds directly into the access-control and masking design in Chapter 6 |
| **Data quality score display** | Surfaces DQ scorecard results (Chapter 2) alongside the asset | Lets a consumer judge fitness-for-use before building on top of a table |
| **Usage/popularity metrics** | Shows how often an asset is queried and by whom | Helps prioritize which shared/conformed entities need the most governance rigor |

## 4.4 Data lineage: why it matters and how it's captured

**Data lineage** is the traceable record of where data came from, what transformations it went through, and where it ends up — the map from source system, through pipelines, to reports/ML models/APIs.

### Why lineage matters

- **Impact analysis** — "if I change or deprecate this source column, what breaks downstream?" Without lineage, this question can only be answered by tribal knowledge or trial and error.
- **Root cause analysis** — "this report number looks wrong, where did it actually come from?" (see the worked RCA example in Chapter 2).
- **Regulatory/audit compliance** — many regulations (e.g., BCBS 239 in banking, various privacy regulations) require organizations to demonstrate they can trace a reported number back to its origin.
- **Trust** — a business user is far more likely to trust (and adopt) a dataset when they can see, transparently, what it's built from.
- **Change management** — supports the governance change-review process from Chapter 1 by making "who's affected" answerable before a change ships, not after.

### How lineage is captured — three broad approaches

| Approach | How it works | Pros | Cons |
|---|---|---|---|
| **Parsing-based (static)** | Tooling parses SQL/pipeline code (e.g., dbt models, stored procedures) to statically determine source-to-target relationships | Doesn't require runtime instrumentation; can lineage-map before code even runs | Struggles with dynamic SQL, complex procedural logic, or non-SQL transformations |
| **Runtime/execution-based (dynamic)** | Instrumentation captures actual data flow as pipelines execute (e.g., via job orchestrator hooks, OpenLineage events) | Captures what *actually* happened, including conditional logic | Requires instrumentation across every tool in the stack; gaps appear wherever a tool isn't instrumented |
| **Manual/declared** | Engineers/modelers explicitly document source-to-target mappings as metadata (e.g., in a catalog or a mapping spreadsheet) | Works for anything, including non-technical systems and manual processes | Goes stale quickly if not enforced as part of the development process; relies on discipline |

Most mature environments use a **combination**: automated parsing/runtime capture for anything that flows through governed pipeline tooling, supplemented by manual declaration for edge cases (manual uploads, external vendor feeds, spreadsheet-based processes) that automated tools can't see.

**Column-level vs. table-level lineage**: table-level lineage ("this report is built from these five tables") is easier to capture but far less useful for precise impact analysis. Column-level lineage ("this specific report field is built from `orders.amount` and `fx_rates.rate`, joined and multiplied") is what actually answers "what breaks if I change this specific column" — it's harder to capture but is what mature governance programs aim for. `02-data_lineage_metadata_example.ipynb` builds a hands-on example of exactly this kind of graph and demonstrates impact analysis and root-cause tracing over it using `networkx`.

## 4.5 Business glossaries

A **business glossary** is the governed, agreed-upon set of business term definitions (e.g., "Active Customer," "Qualified Lead," "Net Revenue") maintained by data stewards and approved through governance (Chapter 1). It is distinct from — but linked to — the technical catalog:

| | Business Glossary | Data Catalog |
|---|---|---|
| Contains | Definitions of business concepts and terms | Inventory of technical data assets (tables, columns, files) |
| Owned by | Data stewards / business SMEs | Data engineers / platform teams (with steward input on tagging) |
| Example entry | "Active Customer: a customer who has placed at least one order in the trailing 12 months, per Sales' definition (see also Finance's differing definition, DQ-linked)" | `sales.dim_customer.is_active_flag` — `BOOLEAN`, derived nightly, 99.8% populated |
| Link between them | — | Each technical asset can be **tagged** with the glossary term(s) it implements |

The glossary-to-catalog link is exactly how you resolve the Chapter 1 scenario of two departments disagreeing on "active customer" — instead of one ambiguous flag, you'd have two named, glossary-linked, catalog-tagged attributes (`is_active_sales`, `is_active_finance`), each traceable to its authoritative definition.

## 4.6 GenAI and metadata / catalog search (cross-reference to Lesson 2)

Lesson 2 covered Generative AI fundamentals; this is where those capabilities plug directly into the governance stack:

- **Semantic/natural-language catalog search** — instead of requiring exact table/column name matches, GenAI-powered catalogs let users search in natural language ("where do we track customer churn?") and use embeddings to surface semantically related assets even when naming is inconsistent.
- **Auto-generated documentation** — LLMs can draft column/table descriptions from schema, sample data, and usage patterns, dramatically reducing the "nobody ever wrote the docs" problem — though a steward should review/approve AI-generated definitions before they're treated as authoritative, since hallucinated or subtly wrong definitions are a real risk in a governance context.
- **Automated PII/sensitivity classification** — GenAI-enhanced classifiers can flag likely-sensitive columns (going beyond regex/pattern matching to understand context, e.g., recognizing a `notes` free-text field that occasionally contains SSNs) feeding directly into the classification work in Chapter 6.
- **Natural-language lineage/impact queries** — asking "what breaks if I change this column?" in plain language against an underlying lineage graph, rather than manually tracing a diagram.
- **RAG over the catalog/glossary itself** — using the business glossary and catalog metadata as a retrieval corpus so an internal chatbot can correctly explain what a metric means, citing the governed definition instead of guessing.

**The governance caveat that matters most in an interview**: GenAI accelerates metadata *generation*, but the *approval and accountability* still has to run through the governance model from Chapter 1 — an AI-suggested glossary definition should still be reviewed by a steward before it becomes authoritative, otherwise you've just automated the creation of new, ungoverned "shadow" definitions at scale.

## Key Interview Talking Points

- Confidently separate **technical, business, and operational metadata** with an example of all three for the *same* attribute — this shows you understand metadata isn't one flat concept.
- Explain **why lineage matters** using both an impact-analysis angle and a root-cause angle — and be ready to say whether you'd prefer table-level or column-level lineage and why (column-level, for precision).
- Know the three lineage capture approaches (**parsing/static, runtime/dynamic, manual/declared**) and that mature orgs blend them.
- Distinguish a **business glossary** from a **data catalog** — glossary is meaning/ownership, catalog is technical inventory, and tagging links them.
- Be ready to speak to **GenAI's role in metadata/catalogs** (semantic search, auto-documentation, auto-classification) while flagging the governance caveat that AI-suggested metadata still needs steward review — this directly answers the JD's dual emphasis on GenAI *and* governance.

## Practice Interview Questions

**Q1: What's the difference between technical, business, and operational metadata? Give an example of each for a single column.**
> Technical metadata is the structural facts — data type, constraints, indexing. Business metadata is the meaning and context — the governed definition, ownership, and sensitivity classification. Operational metadata is runtime behavior — load timestamps, row counts, freshness, and quality scores. For a `customer.email` column: technical metadata would be `VARCHAR(255) NOT NULL`; business metadata would be its glossary definition as "primary marketing contact email," owned by a named steward and classified as PII; operational metadata would be that it was last loaded at 3am with 99.4% completeness in the last quality run.

**Q2: Why does data lineage matter, and how would you capture it in a modern data platform?**
> Lineage matters for two main use cases: impact analysis — knowing what breaks downstream before you change a source — and root cause analysis — tracing a wrong-looking number back to where it actually originated. It also supports regulatory audit requirements and builds user trust in data. I'd capture it using a combination of approaches: automated static parsing of pipeline/SQL code where possible, runtime/execution-based capture for anything with dynamic logic, and manual declaration for edge cases like vendor feeds or manual uploads that automated tools can't see. Wherever feasible I'd push for column-level rather than just table-level lineage, since table-level lineage can't answer "what specifically breaks if I change this one field."

**Q3: What's the difference between a business glossary and a data catalog?**
> A business glossary is the governed set of business term definitions — what "Active Customer" or "Net Revenue" actually means, owned by data stewards. A data catalog is the technical inventory of actual data assets — tables, columns, files — typically harvested automatically, along with lineage, classification, and quality metadata. The two are linked by tagging: a technical asset in the catalog gets tagged with the glossary term it implements, so a user can go from "what does this term mean" to "which exact column implements it," and vice versa.

**Q4: How is GenAI changing data catalogs and metadata management?**
> GenAI is mainly accelerating discovery and documentation: semantic natural-language search over catalogs instead of requiring exact name matches, auto-drafted table/column descriptions from schema and sample data, more context-aware PII/sensitivity classification that goes beyond simple pattern matching, and natural-language impact-analysis queries against the underlying lineage graph. The important caveat is that AI-generated metadata — especially glossary definitions — still needs to go through steward review before being treated as authoritative, otherwise you're just automating the creation of new, ungoverned definitions at scale, which undermines the whole point of a governed glossary.

**Q5: As a Data Modeler, which type of metadata are you most responsible for, and how do you interact with the others?**
> I'm most directly responsible for technical metadata — my model's structure essentially is the technical metadata: table and column definitions, types, constraints, keys. But I have to actively consume business metadata, because my model needs to correctly implement the governed definitions stewards maintain, not invent competing ones. And I rely on operational metadata to validate that the model performs as intended in production — for example, checking load times and row counts against expectations after a schema change.

**Q6: Why is column-level lineage more valuable than table-level lineage, even though it's harder to capture?**
> Table-level lineage tells you a report is "built from these five tables," which is a start but not precise enough to act on — if I change one column in one of those tables, table-level lineage can't tell me whether that specific report field is even affected. Column-level lineage traces exactly which source columns, through which transformations, feed a specific downstream field, so impact analysis and root cause analysis are precise instead of "check everything just in case." It's harder to capture because it requires understanding transformation logic, not just source-to-target table relationships, but it's what mature governance programs need to make change management and quality debugging actually efficient.

**Q7: How would you use a data catalog and business glossary to resolve the earlier scenario of two departments disagreeing on the definition of 'active customer'?**
> Rather than a single ambiguous `is_active` flag, I'd register both definitions as distinct, named terms in the business glossary — each with its owning steward and precise business logic — and model two separate, clearly named attributes in the technical layer, like `is_active_sales` and `is_active_finance`. Each attribute gets tagged in the catalog to the glossary term it implements, so any consumer searching or browsing can immediately see there are two governed definitions, what each means, and pick the right one instead of guessing or assuming there's only one "active" flag.

**Q8: What are the risks of relying entirely on automated metadata harvesting and AI-generated documentation without human review?**
> Automated harvesting is great at capturing technical metadata reliably, but business meaning isn't something a scanner or even an LLM can be fully certain of — an AI-drafted description of a column can sound authoritative while being subtly wrong, especially for ambiguous or context-dependent fields. If that gets published into a catalog without steward review, users start trusting an incorrect definition, which is arguably worse than no definition at all because it's confidently wrong. I'd treat AI-generated business metadata as a draft that speeds up the steward's work, not a replacement for the steward's sign-off — technical metadata can be fully automated with much higher confidence, but business metadata still needs a governed accountability step.
