# Chapter 6: Compliance, Security & Privacy

## 6.1 Why this belongs in a data modeling lesson

Privacy and compliance requirements used to be treated as a perimeter concern — encrypt the database, lock down the network, done. Modern practice treats them as **modeling decisions**: which attributes get classified, which tables get split into secure vs. general-access schemas, which views apply masking, and which security predicates are baked into row-level access — all of this is designed *into the model*, not bolted on afterward. An interviewer asking about compliance in a Data Modeler interview is testing whether you think about privacy structurally or only procedurally.

## 6.2 Privacy principles at a conceptual level (GDPR/CCPA-style)

You are not expected to be a privacy lawyer, but you should be able to speak to the common *principles* that GDPR (EU), CCPA/CPRA (California), and similar regulations share conceptually — these recur across virtually every modern privacy regulation.

| Principle | What it means | Modeling implication |
|---|---|---|
| **Purpose limitation** | Personal data may only be used for the specific purpose it was collected for | Attributes/tables should be traceable to a documented purpose; avoid a generic "customer_all_data" table that mixes purposes indiscriminately |
| **Data minimization** | Collect and retain only the data actually needed | Model only necessary attributes; avoid speculative "might need it someday" PII columns |
| **Storage limitation / retention** | Data should not be kept longer than necessary | Model needs explicit retention metadata (e.g., `retention_expiry_date`) and a mechanism (partitioning by date, archival/purge jobs) to enforce it |
| **Right to access** | Individuals can request a copy of their data | Requires the model (and lineage/catalog metadata) to reliably locate *every* place a given individual's data lives — hard without good MDM (Chapter 3) and lineage (Chapter 4) |
| **Right to erasure ("right to be forgotten")** | Individuals can request deletion of their data | Requires a model design that supports true deletion or irreversible anonymization, including in historical/derived tables — a major challenge for immutable/append-only bronze layers (Chapter 5) |
| **Right to rectification** | Individuals can correct inaccurate data | Requires the model to support updates, not just appends, at least at the golden-record/MDM layer |
| **Consent and lawful basis** | Processing personal data requires a valid legal basis (often consent) | Model often needs a `consent` entity/attribute tracking what a person agreed to, when, and for what purpose — consent is itself data that needs governance |
| **Data portability** | Individuals can receive their data in a portable format | Favors a model where an individual's data can be assembled cleanly (again pointing back to strong MDM/lineage) |

> **Interview framing that works well**: "Regulations differ in specifics — GDPR is opt-in consent-first, CCPA is closer to opt-out-with-disclosure — but the *modeling* implications are largely the same: I need to know what personal data I hold, where every copy of it lives, why I'm holding it, for how long, and I need the technical ability to find, correct, export, or delete a specific individual's data on request." This shows you understand principles matter more than memorizing statute text.

## 6.3 PII/PHI classification

| Category | Definition | Examples | Typical handling |
|---|---|---|---|
| **PII (Personally Identifiable Information)** | Data that can identify a specific individual, alone or combined with other data | Name, SSN/national ID, email, phone, address, IP address, device ID | Classify, restrict access, often mask in non-prod |
| **Sensitive PII** | A subset of PII that carries heightened risk if exposed | SSN, financial account numbers, government ID numbers, biometric data | Strongest protection tier — encryption at rest, strict access, audit logging |
| **PHI (Protected Health Information)** | Health-related data tied to an identifiable individual (regulated distinctly, e.g., under HIPAA in the US) | Diagnosis codes, treatment history, prescriptions, health insurance IDs | Regulatory-grade protection, typically stricter than general PII |
| **Quasi-identifiers** | Not identifying alone, but identifying in combination | ZIP code + birth date + gender (famously shown to re-identify a large share of individuals when combined) | Often overlooked — must be classified as a *set*, not just individually, because risk is combinatorial |
| **Non-sensitive / public** | No meaningful re-identification or confidentiality risk | Product category, public price list, aggregate statistics | Minimal restriction |

Classification is typically implemented as **metadata tags on the model** (column-level classification attributes, as introduced in Chapter 4), which then drive downstream automated enforcement — masking views, access policies, catalog warnings — rather than relying on every consumer to know by memory that a column is sensitive.

### A common classification mistake worth naming in an interview

Treating classification as a **per-column, independent decision** misses quasi-identifier risk. Five columns that are each individually "safe" can combine to re-identify someone. A mature classification approach evaluates **combinations of attributes commonly queried together**, not just each column in isolation — this is exactly the kind of nuance that signals real experience rather than textbook knowledge.

## 6.4 Masking, anonymization, and pseudonymization — know the differences precisely

This trio is frequently confused, and precision here is a strong signal in an interview.

| Technique | Reversible? | What happens to the value | Example | Typical use case |
|---|---|---|---|---|
| **Masking (data obfuscation)** | Often reversible with the right access/key, or simply hides the real value from view | Value is hidden, redacted, or replaced with a realistic-looking but fake value, usually deterministically or dynamically at query time | `SSN: 123-45-6789` displayed as `SSN: XXX-XX-6789` to a non-privileged role | Non-production environments, tiered access (support agents see partial data) |
| **Anonymization** | No — irreversible by design | The link back to the individual is permanently destroyed; the record can no longer be re-identified, even by the data owner | Aggregating individual purchase data into a regional average with no individual-level trace retained | Analytics/reporting where individual-level identity is never needed, or to fully exit regulatory scope |
| **Pseudonymization** | Yes, but only with access to a separately-held key/lookup table | Direct identifiers are replaced with a consistent artificial identifier (a pseudonym/token); the mapping back to the real identity is kept separately and access-controlled | Replacing `customer_id=12345, name="Jane Doe"` with `token="a7f3e9"` everywhere in an analytics dataset, with the token-to-identity mapping stored in a separate, tightly restricted vault table | Analytics/ML/data science where you need to track *the same individual* across records/time without exposing who they are directly |

**Why the distinction matters practically**: under GDPR-style thinking, truly anonymized data generally falls *outside* the scope of personal data regulation (because it can never be traced back), while pseudonymized data is still considered personal data because re-identification remains *possible* given the separately-held key — this changes what compliance obligations apply and is a common interview trap ("is pseudonymized data still 'personal data'? — yes, because it's reversible in principle").

```
Original:        customer_id=12345, name="Jane Doe", ssn="123-45-6789"

Masking:          customer_id=12345, name="Jane Doe", ssn="XXX-XX-6789"
                  (real identity still visible/inferable; only ssn obscured)

Pseudonymization: customer_token="a7f3e9", name_token="tok_88b2", ssn="[tokenized]"
                  (re-identifiable ONLY via a separately held, access-controlled mapping table)

Anonymization:    region="Northeast", avg_purchase=142.50, count=3800
                  (no path back to any individual — the mapping was never
                   retained or the aggregation makes it mathematically infeasible)
```

## 6.5 Access control modeling: row-level and column-level security

Beyond classification and masking, the model itself often needs to encode *who can see which rows and columns*.

### Column-level security

Restricts visibility of specific columns based on the querying role/user, typically implemented via:

- **Masking views** — a view layer that conditionally masks a column based on the caller's role (e.g., `CASE WHEN has_role('pii_viewer') THEN ssn ELSE mask(ssn) END`).
- **Native column-level grants** — many modern platforms (Snowflake, BigQuery, Databricks Unity Catalog) support column-level security policies enforced natively rather than through a view layer, tied directly to the classification tags from Section 6.3.

### Row-level security (RLS)

Restricts which *rows* a user can see based on attributes of the row and the user — the classic use case is multi-tenant or regional data isolation.

| Pattern | Example |
|---|---|
| **Tenant isolation** | A `tenant_id` column on every table; a security policy ensures `WHERE tenant_id = current_user_tenant()` is implicitly applied to every query |
| **Regional/organizational scoping** | A Sales rep can only see orders in their assigned `region_id`; a security predicate joins the user's assigned regions against the row's `region_id` |
| **Sensitivity-tiered access** | Only users with a `restricted_data_access` entitlement can see rows flagged `classification = 'restricted'` |

### Modeling implications

Row-level and column-level security both depend on the model containing (or being joinable to) the **attributes the security predicate needs** — you can't build tenant isolation without a `tenant_id` on every relevant table, and you can't build classification-based row filtering without a classification attribute somewhere in the model or its metadata. This is why security design has to happen **during** modeling, not after: retrofitting a `tenant_id` or a classification column onto an already-built, already-populated warehouse of tables is a large, error-prone migration, whereas including it from the start is nearly free.

| Security type | Restricts | Typical implementation | Model dependency |
|---|---|---|---|
| Column-level | Which *attributes* are visible | Masking views, native column grants | Classification metadata (Chapter 4) tagged per column |
| Row-level | Which *records* are visible | RLS policies/predicates | A predicate-relevant attribute (tenant_id, region_id, classification) present on every governed table |

## 6.6 How privacy requirements influence data model design — synthesis

Pulling the chapter together, here's how a privacy-aware Data Modeler's design choices differ from a naive approach:

| Naive approach | Privacy-aware approach |
|---|---|
| One wide `customer` table with every attribute, PII and non-PII mixed together | PII/sensitive attributes split into a separately secured table or schema, joined only when needed, so broad analytical access doesn't imply PII access |
| No retention metadata; data kept indefinitely "just in case" | Explicit retention attributes and a purge/archival mechanism baked into the model from day one |
| `customer_id` used directly everywhere, including in analytics/ML datasets | Pseudonymized tokens used in analytics contexts, with the real identity mapping isolated in a restricted vault table |
| Access control handled entirely by database grants on whole tables | Fine-grained row-level and column-level security driven by classification/tenant/region attributes modeled explicitly |
| Deletion requests handled by manual, ad hoc lookups across systems | A model (supported by MDM + lineage) that can reliably locate every copy of an individual's data across bronze/silver/gold layers for erasure or export |

## Key Interview Talking Points

- Frame privacy/compliance as **built into the model**, not a perimeter/network concern — this is the single most important framing shift to demonstrate.
- Nail the **masking vs. anonymization vs. pseudonymization** distinction precisely, especially that pseudonymized data is *still considered personal data* because it's reversible via a separate key — this is a common trap question.
- Mention **quasi-identifiers** and the combinatorial re-identification risk — classifying columns independently isn't enough, and volunteering this shows real depth.
- Be ready to describe **row-level vs. column-level security** with a concrete pattern each (tenant isolation for RLS, masking views for column-level) and explain why the underlying attribute (tenant_id, classification tag) has to be part of the model from the start.
- Tie GDPR/CCPA-style rights (access, erasure, rectification, portability) back to **MDM and lineage** — being able to reliably find every copy of one person's data is a modeling/architecture capability, not just a policy statement.

## Practice Interview Questions

**Q1: How do privacy regulations like GDPR and CCPA influence how you design a data model?**
> Rather than memorizing statute specifics, I focus on the common principles they share: purpose limitation, data minimization, retention limits, and individual rights like access, correction, and erasure. Practically, that means designing with explicit retention metadata and purge mechanisms from the start, splitting sensitive attributes into separately secured structures rather than one wide table, and making sure the model — together with MDM and lineage — can reliably locate every copy of a given individual's data across the environment so I can actually honor an access or deletion request, not just claim to be compliant on paper.

**Q2: What's the difference between masking, anonymization, and pseudonymization?**
> Masking hides or obscures a value from view — often reversible with the right access — mainly used to protect data in lower environments or for tiered access. Anonymization irreversibly destroys the link back to an individual, so the data can never be re-identified, even by the data owner — that's what you'd use for pure aggregate analytics where individual identity is never needed. Pseudonymization replaces identifiers with a consistent token, but keeps the mapping back to the real identity in a separately controlled vault, so it's reversible in principle. That reversibility is exactly why pseudonymized data is still legally considered personal data under most privacy regulations, while properly anonymized data generally isn't.

**Q3: How would you design row-level security for a multi-tenant data warehouse?**
> I'd make sure every governed table includes a `tenant_id` (or equivalent) attribute from the start, since retrofitting it later is a large, error-prone migration. Then I'd implement a security predicate — either natively, if the platform supports row-level security policies, or through a view layer — that implicitly filters every query to `tenant_id = current_user_tenant()`. The key modeling point is that row-level security is only as good as the attribute it filters on, so that attribute has to be a first-class, reliably populated part of the model, not an afterthought bolted onto queries.

**Q4: What are quasi-identifiers, and why does classifying columns individually understate privacy risk?**
> Quasi-identifiers are attributes that aren't identifying on their own but become identifying in combination — the classic example is ZIP code, birth date, and gender together being enough to re-identify a large share of individuals even without a name. If I classify each column in isolation, I might correctly mark all three as "low risk" individually and miss that querying them together creates a real re-identification risk. A mature classification approach has to consider commonly co-queried attribute combinations, not just individual columns, which is a distinction that's easy to miss but matters a lot in practice.

**Q5: How would you design a data model to support a 'right to be forgotten' request efficiently?**
> The core requirement is being able to reliably locate every copy of a given individual's data across the environment, which depends heavily on MDM giving me a stable golden identifier and lineage telling me everywhere that identifier's data flows — bronze, silver, gold, and any downstream extracts. For immutable append-only bronze layers, true deletion is often impractical, so I'd design for either a documented exception process, encryption-key deletion (crypto-shredding) to render the data irrecoverable without deleting the physical rows, or scoped purges. At the golden-record/MDM layer and in gold/consumption layers, I'd design tables to support real deletes or irreversible anonymization, not just appends.

**Q6: What's the difference between column-level and row-level security, and how does each depend on the underlying data model?**
> Column-level security restricts which attributes a user can see — implemented through masking views or native column-level grants — and depends on classification metadata being tagged at the column level so the policy knows what to protect. Row-level security restricts which records a user can see — implemented through security predicates like tenant or region scoping — and depends on a predicate-relevant attribute, like `tenant_id` or `region_id`, actually existing on every governed table. Both only work if the model was designed with those attributes and tags from the start; adding them retroactively to an already-populated warehouse is expensive and error-prone.

**Q7: Is pseudonymized data still considered 'personal data' under privacy regulations? Why does that matter for a data model?**
> Yes — because pseudonymization is reversible in principle via the separately held mapping, regulations like GDPR still treat pseudonymized data as personal data, even though it looks anonymous on the surface. This matters for modeling because I can't treat a pseudonymized analytics table as fully out-of-scope for privacy controls just because it doesn't show real names — access controls, retention limits, and the isolation of the token-to-identity mapping table all still need to be enforced, just at a lower operational burden than on the raw identified data.

**Q8: How would you classify and protect PII in a table that has a free-text 'notes' field, where sensitive data might appear unpredictably?**
> Free-text fields are one of the hardest classification cases because sensitive data — an SSN a support agent typed into a notes field, for instance — can appear unpredictably rather than being confined to a well-defined column. I'd treat the column itself as high-risk by default rather than assuming it's safe, apply automated PII-pattern scanning (regex plus, increasingly, GenAI-based context-aware detection as discussed in Chapter 4) to flag likely sensitive content, and restrict broad access to the raw field by default, exposing a redacted/masked version to general consumers while routing detected-sensitive instances to a steward for review and potential redaction at the source or masking downstream.
