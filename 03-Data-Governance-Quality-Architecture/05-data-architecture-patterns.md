# Chapter 5: Data Architecture Patterns

## 5.1 Why architecture choice is a modeling decision, not just an infrastructure decision

The same business entity — say, "Customer Order" — gets modeled very differently depending on the underlying architecture: a 3NF/Data Vault structure on a warehouse, a schema-on-read file layout on a lake, a medallion-layered lakehouse table, or a domain-owned data product in a mesh. **Architecture determines the toolbox of modeling techniques that make sense, and modeling technique determines whether the architecture actually delivers governed, trustworthy data or just becomes a faster way to create a mess.** This chapter compares the major architecture patterns and, for each, calls out the modeling implications explicitly — that link is what an Accenture-style interview is really probing for.

## 5.2 Data warehouse vs. data lake vs. lakehouse

| Dimension | Data Warehouse | Data Lake | Lakehouse |
|---|---|---|---|
| **Data structure** | Structured, schema-on-write | Any format — structured, semi-structured, unstructured; schema-on-read | Structured/semi-structured, open table formats with enforced schema but flexible storage (schema-on-write *and* read supported) |
| **Storage** | Proprietary, often coupled to compute (traditional MPP) or cloud columnar (e.g., Redshift, Synapse, Snowflake) | Cheap object storage (e.g., S3, ADLS, GCS), decoupled from compute | Object storage + open table format (Delta Lake, Apache Iceberg, Apache Hudi) layered on top |
| **Primary modeling technique** | Dimensional (star/snowflake), 3NF, Data Vault | Often minimal upfront modeling — files/folders, sometimes a semantic layer bolted on later | Medallion layering (bronze/silver/gold, see 5.3) combining raw ingestion with progressively modeled layers |
| **Schema enforcement** | Strong, enforced at write time | Weak/none by default — a classic risk ("data swamp") | Strong, enforced by the table format, but versioned/evolvable (schema evolution support) |
| **Transactions / ACID** | Yes, natively | No, historically (a major original weakness) | Yes — this is the core lakehouse innovation (ACID on top of lake storage) |
| **Cost profile** | Higher storage cost, tightly coupled compute | Very cheap storage, flexible compute | Cheap storage with warehouse-grade reliability |
| **Best for** | Governed BI/reporting with strict consistency needs | Data science, ML, unstructured/raw data at low cost, exploratory analytics | Trying to get warehouse-grade governance/quality on lake-scale, lake-cost data — the dominant modern default for new builds |
| **Governance/quality risk** | Low risk of an unmanaged swamp, but rigid and slow to change | High risk of becoming an unmanaged swamp without disciplined metadata practices | Mitigates lake risk via enforced schema + ACID, but still requires deliberate layering discipline to avoid dumping ungoverned data into "gold" |

**The historical arc matters for interview context**: warehouses came first (structured, governed, expensive, rigid) → lakes emerged to handle cheap, flexible, large-scale, varied data but sacrificed governance/consistency → lakehouses emerged specifically to recombine lake economics with warehouse-grade governance, ACID transactions, and schema enforcement. If asked "why would you pick a lakehouse today," the honest answer is usually "it removes the false choice between cheap/flexible and governed/reliable that used to force an either/or decision."

## 5.3 Medallion architecture (bronze / silver / gold)

Medallion architecture is a data organization pattern (popularized by Databricks but broadly applicable to any lakehouse or even a well-run lake) that structures data into progressively refined, quality-increasing layers.

| Layer | Purpose | Data quality state | Modeling approach | Who consumes it |
|---|---|---|---|---|
| **Bronze (raw)** | Immutable landing zone for raw source data, exactly as received | Unvalidated, may contain duplicates/errors/nulls; append-only, full history | Minimal modeling — source structure preserved, often with added ingestion metadata (load timestamp, source system, batch ID) | Data engineers only; rarely queried directly by business users |
| **Silver (cleansed/conformed)** | Validated, deduplicated, conformed, joined across sources | Data quality rules (Chapter 2) applied and enforced; conformed to shared keys/reference data (Chapter 3) | Closer to 3NF or a lightly conformed structure; this is where MDM matching/survivorship and DQ rules typically get applied | Data engineers, analysts building further transformations |
| **Gold (curated/business-level)** | Business-ready, aggregated, purpose-built for consumption | High trust, governed, scorecard-monitored (Chapter 2) | Dimensional modeling (star schema), semantic layers, purpose-built marts | Business users, BI tools, dashboards, ML feature stores |

**Governance mapping — this is the part worth volunteering in an interview**: the medallion layers map almost one-to-one onto the DQ enforcement hierarchy from Chapter 2 — bronze is where you *capture* everything (even bad data, because you need it for audit/reprocessing), silver is where you *enforce* quality rules and MDM survivorship, and gold is where you *deliver* governed, business-glossary-aligned, dimensionally modeled data. A data quality gate between bronze→silver and a governance/glossary-alignment check between silver→gold is a very defensible design to describe.

```
Source Systems
     │
     ▼
 ┌─────────┐   raw, append-only, no validation
 │ BRONZE  │
 └────┬────┘
      │  DQ rules + MDM matching/survivorship + conformance
      ▼
 ┌─────────┐   cleansed, deduplicated, conformed keys
 │ SILVER  │
 └────┬────┘
      │  dimensional modeling + business glossary alignment
      ▼
 ┌─────────┐   curated, governed, business-ready
 │  GOLD   │
 └─────────┘
      │
      ▼
  BI / Dashboards / ML / Reports
```

## 5.4 Data mesh

Data mesh is an *organizational and architectural* paradigm (not just a technology) built on four principles, proposed as a response to the bottlenecks of a single, centralized data team owning all pipelines and models for an entire enterprise.

| Principle | What it means | Contrast with centralized architecture |
|---|---|---|
| **Domain ownership** | Each business domain (e.g., Sales, Supply Chain, Finance) owns and is accountable for its own analytical data, not a central data team | Centralized: one data team owns all pipelines/models for every domain, becoming a bottleneck |
| **Data as a product** | Each domain publishes its data as a discoverable, documented, quality-guaranteed "product" with a defined interface/contract, treated with the same rigor as a customer-facing product | Centralized: data is a byproduct of pipelines, often undocumented and low-trust |
| **Self-serve data platform** | A central platform team provides shared infrastructure/tooling (storage, compute, catalog, quality tooling) that domain teams use to build and publish their own data products without needing deep infra expertise | Centralized: infra and modeling expertise both sit centrally, creating a skills bottleneck |
| **Federated computational governance** | Global standards (interoperability, security, compliance — the standards discussed in Chapter 1) are set centrally and enforced *automatically/computationally* (e.g., via automated policy checks in the platform), while domain-specific decisions stay local | Centralized: governance is enforced manually and centrally on every dataset, which doesn't scale |

**Where a Data Modeler fits in a mesh**: instead of one team modeling the entire enterprise, modelers are often embedded *within* domains, modeling that domain's data products, but must still adhere to enterprise-wide interoperability standards (shared conformed dimensions/reference data from Chapter 3, common metadata standards from Chapter 4) set by federated governance — otherwise a mesh degenerates into isolated silos that can't be joined together, which is the classic failure mode critics point to.

| Failure mode | Cause | Mitigation |
|---|---|---|
| Mesh becomes a "distributed swamp" | Domains publish inconsistent, unconformed data products with no shared standards | Federated governance must actually enforce interoperability standards (shared keys, common reference data, consistent quality bars), not just say it does |
| Duplicate modeling effort | No visibility across domains into what's already been modeled | A strong central catalog (Chapter 4) is non-negotiable in a mesh — it's the "self-serve discovery" half of the self-serve platform principle |
| Governance becomes theater | "Federated" governance is used as an excuse to skip standards enforcement entirely | Computational governance means standards are enforced by tooling/automation (e.g., a data product can't be published without passing schema/quality/classification checks), not by trust alone |

## 5.5 How architecture choice shapes the modeling approach — summary table

| Architecture | Dominant modeling technique(s) | Governance emphasis |
|---|---|---|
| Data Warehouse | Dimensional (star/snowflake), 3NF for staging, sometimes Data Vault for auditable history | Strong upfront schema governance; changes are costly, so get the model right early |
| Data Lake | Minimal at ingestion; modeling deferred to consumption time via a semantic layer | Governance risk is highest here — metadata/catalog discipline (Chapter 4) has to compensate for weak schema enforcement |
| Lakehouse | Medallion layering: minimal at bronze, conformed/3NF-ish at silver, dimensional at gold | Enforced schema + layered DQ gates recreate warehouse-grade governance at lake economics |
| Data Mesh | Domain-scoped modeling (often dimensional or product-specific) plus enterprise-shared conformed dimensions/reference data for interoperability | Federated: enterprise standards are non-negotiable and computationally enforced; domain-specific choices are local |

## Key Interview Talking Points

- Frame the warehouse → lake → lakehouse evolution as **"lakehouse resolves the false choice between cheap/flexible and governed/reliable"** — this single framing answers a huge fraction of architecture comparison questions cleanly.
- Know **bronze/silver/gold** cold, and volunteer the mapping to DQ enforcement (bronze = capture everything, silver = enforce quality/conformance, gold = business-ready/governed) — this ties architecture directly back to the governance/quality focus of this lesson.
- On data mesh, know all **four principles by name** (domain ownership, data as a product, self-serve platform, federated computational governance) and be ready to name the classic failure mode (mesh becomes a distributed swamp without enforced interoperability standards).
- Always close an architecture answer by connecting it back to **modeling technique** — dimensional vs. 3NF vs. Data Vault vs. domain-product modeling — since that's your actual discipline and what the interviewer is really evaluating.
- Be ready to give a **recommendation with trade-offs**, not just a definition — Accenture-style interviews often want "which would you choose for X situation and why," not a textbook recitation.

## Practice Interview Questions

**Q1: What's the difference between a data warehouse, a data lake, and a lakehouse?**
> A data warehouse stores structured data with schema enforced at write time, strong ACID guarantees, and is typically dimensionally modeled for governed reporting — but it's relatively rigid and can be expensive at scale. A data lake stores any format cheaply in object storage with schema-on-read and little upfront structure, which is great for flexibility and scale but historically lacked transactions and schema enforcement, risking an ungoverned "data swamp." A lakehouse layers an open table format like Delta Lake or Iceberg on top of lake storage to add ACID transactions and enforced-but-evolvable schema, essentially trying to get warehouse-grade governance and reliability at lake-scale economics — which is why it's become the dominant default for new builds.

**Q2: Explain the medallion architecture and how it relates to data quality management.**
> Medallion architecture organizes data into bronze, silver, and gold layers of increasing refinement. Bronze is the raw, immutable landing zone — data lands exactly as received, unvalidated, because you want full history for audit and reprocessing. Silver is where data quality rules and MDM matching/survivorship get applied — deduplication, conformance to shared keys and reference data, validation. Gold is business-ready, curated, typically dimensionally modeled, and aligned to the governed business glossary. So the layers aren't just a storage convention — they map directly onto the data quality enforcement hierarchy: capture everything at bronze, enforce rules at silver, deliver trusted data at gold.

**Q3: What are the four principles of data mesh?**
> Domain ownership — each business domain owns and is accountable for its own analytical data rather than a central team owning everything. Data as a product — each domain publishes its data with the same rigor as a customer-facing product: discoverable, documented, with a quality guarantee. Self-serve data platform — a central platform team provides shared infrastructure so domains can build and publish without deep infra expertise. And federated computational governance — global interoperability and compliance standards are set centrally but enforced automatically through tooling, while domain-specific decisions stay local.

**Q4: What's the biggest risk with data mesh, and how would you mitigate it as a Data Modeler?**
> The biggest risk is that mesh degenerates into a distributed data swamp — domains publish data products with inconsistent keys, definitions, and quality bars, and nothing is actually joinable across domains, which defeats the purpose. As a modeler, I'd mitigate this by making sure enterprise-wide conformed dimensions and reference data (Chapter 3) are non-negotiable standards enforced computationally — a domain shouldn't be able to publish a "customer" data product that doesn't use the governed customer key — and by relying on a strong central catalog so domains can discover what already exists instead of re-modeling the same entities independently.

**Q5: If a business wants both cheap, flexible storage for data science and strict governance for financial reporting, what architecture would you recommend?**
> I'd lean toward a lakehouse with a medallion layering strategy specifically because it removes the false choice between the two. Bronze and silver give data science teams access to raw and lightly-cleansed data cheaply and flexibly, while gold delivers a strictly governed, dimensionally modeled, business-glossary-aligned layer for financial reporting with the schema enforcement and ACID guarantees that reporting needs. A pure lake would under-govern the reporting use case; a pure warehouse would over-constrain and add cost to the data science use case.

**Q6: How does the choice of architecture change the modeling techniques you'd use?**
> In a warehouse, I'd lean on dimensional modeling for consumption layers and possibly Data Vault or 3NF for an auditable staging layer, since schema is enforced upfront and changes are costly, so getting the model right early matters. In a lake, I'd often defer heavy modeling to consumption time via a semantic layer, since schema-on-read means the raw layer itself isn't meant to be a finished model. In a lakehouse, I'd apply medallion layering — minimal structure at bronze, conformed/near-3NF at silver, dimensional at gold. In a mesh, I'd model within a domain but ensure interoperability by reusing enterprise-shared conformed dimensions and reference data rather than inventing domain-local versions of shared concepts like "customer."

**Q7: Why did data lakes historically struggle with governance, and how does the lakehouse pattern address that?**
> Data lakes offered schema-on-read and no enforced structure at write time, which was great for flexibility but meant there was nothing stopping ungoverned, inconsistent, or low-quality data from accumulating — the "data swamp" problem — and lakes also lacked ACID transactions, so concurrent writes and updates were unreliable. Lakehouse architecture addresses this by layering an open table format (Delta Lake, Iceberg, Hudi) on top of lake storage that adds ACID transactions and enforced-but-evolvable schema, essentially bringing warehouse-grade reliability and governance capability back to lake-scale, lake-cost storage.

**Q8: How would you decide between a centralized architecture and a data mesh approach for a large enterprise?**
> I'd weigh organizational scale and bottleneck symptoms more than pure technology preference. If a single central data team is genuinely becoming a bottleneck — long backlogs, domains waiting months for new datasets, domain experts frustrated that a central team doesn't understand their business context — that's a strong signal for mesh, since it pushes ownership to where the business context actually lives. But mesh only works if the organization is willing to invest in a real self-serve platform and truly enforce federated governance computationally; if those investments won't happen, a centralized architecture with strong metadata/catalog discipline is more likely to succeed than a mesh that becomes a distributed swamp in practice.
