# Chapter 1: Data Governance Fundamentals

## 1.1 What data governance actually is

Data governance is the system of **decision rights, accountability, policies, and processes** that ensures data is managed as a valued enterprise asset — accurate, consistent, secure, and usable — throughout its lifecycle. It answers three questions for every important dataset in the organization:

- **Who decides** what this data means, who can access it, and how it can be used? (decision rights)
- **Who is accountable** when it's wrong, stale, or misused? (accountability)
- **How do we make sure** those decisions are actually followed day to day? (policy, process, and tooling)

A common misconception — including among candidates in interviews — is that governance is a compliance checkbox owned entirely by a "governance team" off in a corner. In a mature organization, governance is **embedded in engineering practice**: it lives in the data model (constraints, domains, classifications), in the pipeline code (validation steps, quality gates), and in the catalog (ownership metadata, lineage), not just in a policy PDF.

> **Governance vs. management vs. quality — a distinction interviewers listen for:**
> - **Data governance** = the *decision-making and accountability framework* (who decides, who owns, what rules apply).
> - **Data management** = the *operational execution* of those decisions (ETL, storage, modeling, security implementation).
> - **Data quality** = *one measurable outcome* that governance is meant to produce (along with security, compliance, and usability).
>
> Governance is the "constitution"; management is the "government running the country"; quality is one of the outcomes you check to see if the government is doing its job.

## 1.2 Why governance matters for a Data Modeler specifically

| Without governance | With governance |
|---|---|
| Five teams each build their own `customer` entity with different keys and definitions | One conformed, governed `customer` entity with an agreed definition and golden source |
| "Active customer" means something different in Sales vs. Finance | A business glossary term ties "Active Customer" to one authoritative definition, enforced in the model |
| Schema changes break downstream reports with no warning | Change requests go through a governance/impact-review process before a model is altered |
| No one can say who is allowed to see SSNs in a table | Data classification + stewardship assigns ownership and access rules per attribute |
| Data quality issues are found by end users in a dashboard | Data quality rules are defined against model attributes and monitored proactively |

For a Data Modeler, governance isn't paperwork — it's the reason your model has a single source of truth instead of being one of many competing, contradictory versions.

## 1.3 Governance frameworks (conceptual level)

You won't be asked to reproduce a framework from memory, but you should be able to speak fluently about the two most commonly referenced ones and what problem each solves.

### DAMA-DMBOK (Data Management Body of Knowledge)

DAMA-DMBOK, published by DAMA International, is the most widely referenced framework for the *scope* of data management. It organizes data management into knowledge areas, typically visualized as a wheel around a governance hub:

| Knowledge Area | What it covers | Relevance to a Data Modeler |
|---|---|---|
| Data Governance | Policy, stewardship, decision rights (the hub connecting all others) | Provides the mandate and standards your model must comply with |
| Data Architecture | Enterprise-wide structure of data assets | Sets the boundaries your logical/physical models live in |
| Data Modeling & Design | Conceptual, logical, physical modeling | Your core discipline |
| Data Storage & Operations | Database administration, performance | Physical model decisions (partitioning, indexing) |
| Data Security | Access control, classification | Drives row/column-level security in the model |
| Data Integration & Interoperability | ETL/ELT, APIs, data movement | Determines source-to-target mappings and staging models |
| Document & Content Management | Unstructured data | Increasingly relevant with GenAI/RAG use cases |
| Reference & Master Data | Conformed, shared data | Directly shapes conformed dimensions (see Chapter 3) |
| Data Warehousing & Business Intelligence | Analytical data delivery | Dimensional modeling, semantic layers |
| Metadata Management | Documenting data about data | Data dictionaries, catalogs (see Chapter 4) |
| Data Quality | Fit-for-purpose data | See Chapter 2 |

The key takeaway to articulate in an interview: **DAMA-DMBOK treats data governance as the connective tissue across every other discipline, including data modeling** — it's not a separate silo.

### DCAM (Data Management Capability Assessment Model)

DCAM, from the EDM Council, is less about *scope* and more about **maturity assessment**. It defines capabilities across categories (strategy, governance, metadata, architecture, technology, quality, operations) and rates each on a maturity scale (roughly: not initiated → conceptual → developmental → defined → achieved → enhanced). Organizations use DCAM assessments to answer "how mature is our data governance program?" and to build roadmaps.

**Why this matters in an interview**: if asked "how would you assess whether governance is working," DCAM-style thinking is your answer — you don't just say "we have a policy," you talk about maturity levels, measurable capability, and a roadmap from ad hoc to managed to optimized.

| DAMA-DMBOK | DCAM |
|---|---|
| Defines *what* data management disciplines exist | Defines *how mature* your execution of those disciplines is |
| A reference body of knowledge / taxonomy | An assessment and maturity-scoring model |
| Used to scope a governance program | Used to audit and roadmap a governance program |

## 1.4 Governance roles and responsibilities

This is one of the most frequently tested areas in governance interviews — know these roles cold and be ready to give an example of each.

| Role | Who they usually are | Responsibility | Example |
|---|---|---|---|
| **Data Owner** | Senior business leader (e.g., VP of Sales) | Accountable for a data domain's definition, quality, and appropriate use; approves access policy | The VP of Sales owns the "Customer" domain and approves who can see customer PII |
| **Data Steward** | Subject matter expert, often embedded in the business or IT | Day-to-day custodian of definitions, quality rules, and issue resolution for a domain; the "boots on the ground" role | A Sales Ops analyst maintains the business glossary definition of "Active Customer" and triages quality issues |
| **Data Custodian** | IT/Engineering (often includes the Data Modeler/DBA) | Technical implementation and protection of the data — storage, access controls, backups, physical model | A DBA enforces the encryption and access control the Owner/Steward specified |
| **Data Governance Council / Board** | Cross-functional group of Owners, IT leadership, Legal/Compliance, sometimes the CDO | Sets enterprise-wide policy, resolves cross-domain disputes, approves standards, prioritizes governance investment | The council decides that all PII fields must be tagged and masked in non-production environments |
| **Chief Data Officer (CDO)** | Executive sponsor | Owns the overall data strategy and governance program; escalation point for the council | Sponsors the governance program and reports data risk to the board |
| **Data Governance Lead/Manager** | Program manager | Runs the governance operating model day to day — facilitates the council, tracks policy compliance, coordinates stewards | Schedules council meetings, tracks the DQ scorecard, manages the glossary tool |

**Where does the Data Modeler sit?** Typically as a **Data Custodian**, but a good modeler operates as a *bridge* between Stewards and Custodians: you translate a Steward's business rule ("a customer's SSN must never be visible to Marketing") into a technical model artifact (a column classification + a masking view + a security role). You don't set policy, but you are often the person whose design choices make policy enforceable — or not.

> **RACI shorthand worth using in an interview:** Owner = **A**ccountable, Steward = **R**esponsible for the definition/quality, Custodian = **R**esponsible for the technical implementation, Council = **C**onsulted/approves policy, everyone downstream = **I**nformed.

## 1.5 Policy vs. standard vs. procedure

Interviewers sometimes probe this distinction specifically because candidates conflate the three.

| Term | Definition | Scope | Example |
|---|---|---|---|
| **Policy** | A high-level statement of intent and mandate — the "what" and "why," rarely changes | Enterprise-wide | "All customer PII must be classified and access-controlled in accordance with applicable privacy law." |
| **Standard** | A measurable, specific rule that implements a policy — the "what, precisely" | Domain or platform-wide | "PII columns must be tagged with a `pii_classification` metadata attribute of `high`/`medium`/`low`, and `high` columns must be encrypted at rest." |
| **Procedure** | Step-by-step instructions for how to comply — the "how, exactly" | Team or tool-specific | "To tag a new column as PII in the catalog: open the table in [Catalog Tool], set the `pii_classification` tag, submit for Steward approval, wait for the nightly classification job to propagate the tag to the masking view." |

A useful mental model: **Policy is durable and rarely revised (years). Standards evolve with regulation and technology (annually-ish). Procedures change whenever the tooling changes (frequently).** If you can say this hierarchy back to an interviewer with an example at each layer, it signals you've actually operated inside a governance program rather than just read about one.

## 1.6 How a Data Modeler participates in governance day to day

Concretely, expect to be able to describe your own governance touchpoints:

1. **Naming standards and definitions** — enforcing an approved naming convention and pulling attribute definitions from (and contributing new terms to) the business glossary rather than inventing ad hoc names.
2. **Classification at design time** — tagging entities/attributes with sensitivity classification (public/internal/confidential/restricted) and data domain ownership as part of the modeling process, not as an afterthought.
3. **Change management** — routing model changes (especially to shared/conformed entities) through an impact assessment and, for significant changes, a governance review — because a schema change to a shared dimension can silently break dozens of downstream reports.
4. **Embedding quality rules structurally** — using constraints (`NOT NULL`, uniqueness, foreign keys, valid-value domains/check constraints) so the model *enforces* quality rules rather than relying purely on downstream validation.
5. **Supporting lineage and metadata capture** — ensuring source-to-target mappings and transformation logic are documented so lineage tooling (Chapter 4) can trace data accurately.
6. **Participating in the stewardship conversation** — a modeler often *sits with* stewards to translate a fuzzy business rule ("a customer is 'inactive' after 12 months without an order") into a precise, testable model rule (a derived attribute/status column with a documented calculation).

## Key Interview Talking Points

- Governance is a **decision-rights and accountability framework**, not a policy binder — and it's operationalized *through* the data model, not separately from it.
- Know the **Owner / Steward / Custodian / Council** roles cold, and be ready to say where a Data Modeler typically sits (Custodian, bridging to Steward) with a concrete example.
- Be able to distinguish **DAMA-DMBOK** (scope/taxonomy of disciplines, governance as the hub) from **DCAM** (maturity assessment model) — one tells you *what*, the other tells you *how mature*.
- Know **policy → standard → procedure** as a hierarchy of decreasing abstraction and increasing change frequency, with an example at each layer.
- Always be ready with a **concrete story**: a time you enforced a naming standard, resolved a conflicting definition across teams, or pushed a schema change through impact review.

## Practice Interview Questions

**Q1: In your own words, what is data governance, and how is it different from data management?**
> Data governance is the framework of decision rights and accountability that determines who owns data, who can access it, and what rules it must follow. Data management is the operational execution of those decisions — the actual modeling, pipelines, storage, and security implementation. Governance answers "who decides and who's accountable"; management is "how we actually do it." As a Data Modeler, I sit mostly in data management, but I implement governance decisions directly in the model — for example, translating a steward's classification rule into column-level tagging and constraints.

**Q2: Describe the difference between a data owner and a data steward, and give an example of each.**
> The data owner is typically a senior business leader who is *accountable* for a domain — for example, a VP of Marketing owning the "Campaign" domain, approving who can access campaign performance data and what quality bar is acceptable. The data steward is the subject-matter expert who does the day-to-day work of maintaining definitions, resolving data quality issues, and answering "what does this field actually mean" — for example, a marketing analyst who maintains the glossary definition of "Qualified Lead" and triages discrepancies when two reports disagree on the count. The owner sets direction and is accountable; the steward executes and is responsible for the details.

**Q3: How would you handle a situation where two departments have conflicting definitions of the same business term, like 'active customer'?**
> First I'd document both definitions precisely, including the business logic behind each (e.g., Sales defines "active" as "placed an order in the last 90 days," Finance defines it as "has an open, non-zero balance"). Then I'd escalate to the respective data stewards and, if they can't reconcile it, to the data governance council, since a cross-domain definition conflict is exactly the kind of dispute that role exists to resolve. Once resolved, I'd model it explicitly — for example, as two distinct, clearly named derived attributes (`is_active_sales`, `is_active_finance`) rather than a single ambiguous `is_active` flag, and register both definitions in the business glossary so no one has to guess again.

**Q4: What's the difference between a policy, a standard, and a procedure? Give an example of each for handling PII.**
> A policy is the high-level mandate — "customer PII must be protected in accordance with privacy regulations." A standard makes that measurable — "PII columns must be tagged and encrypted at rest, and masked in all non-production environments." A procedure is the exact steps to comply — "to add a new PII column, tag it in the catalog, submit for steward approval, and the nightly job will apply the masking view automatically." Policy rarely changes, standards evolve with regulation, procedures change whenever the tooling does.

**Q5: How does a Data Modeler concretely participate in a data governance program, rather than just being aware of it?**
> A few concrete touchpoints: applying approved naming standards and pulling definitions from the business glossary instead of inventing new ones; classifying entities and attributes for sensitivity at design time; routing changes to shared/conformed entities through impact assessment before altering them; encoding quality rules structurally as constraints rather than relying only on downstream checks; and ensuring transformation logic is documented well enough that lineage tooling can trace it accurately. Governance isn't a separate meeting I attend — it shows up in how I name a column and where I put a `NOT NULL`.

**Q6: What is DCAM and how is it different from DAMA-DMBOK?**
> DAMA-DMBOK is a body of knowledge that defines the scope of data management disciplines — governance, architecture, modeling, quality, metadata, and so on — with governance as the hub connecting the rest. DCAM, from the EDM Council, is a maturity assessment model: it scores an organization's capability in each of those areas on a maturity scale, from not-initiated to optimized, so you can build a roadmap. DMBOK tells you what disciplines should exist; DCAM tells you how mature your execution of them actually is.

**Q7: Tell me about a time schema changes broke downstream consumers, and how governance practices would prevent that.**
> [Framed as a general answer pattern] Without a change management process, a "quick fix" to a shared dimension — renaming a column, changing a grain, tightening a constraint — can silently break every downstream report or pipeline that depends on it. A governance-aware approach requires: registering the entity as a shared/conformed asset with known consumers (via lineage/catalog metadata), running an impact assessment before the change, notifying affected owners, and often versioning the change (e.g., additive change first, deprecation window, then removal) rather than a breaking in-place edit.

**Q8: Where does a Data Modeler typically sit in the Owner/Steward/Custodian model, and why does that matter?**
> Most commonly as a data custodian — responsible for the technical implementation that protects and structures the data according to policy. But in practice, a good modeler operates as the translation layer between the steward (who knows the business rule) and the technical system (which needs a precise, enforceable rule). That matters because governance policies are only as good as their implementation — if I don't correctly translate "only Finance can see this," the policy exists on paper but not in practice.
