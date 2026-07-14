# Chapter 2: Prompt Engineering

> **Lesson 2 of 5 — Generative AI Essentials for the Accenture Data Modeler role**
> Prompt engineering is the highest-leverage, lowest-cost GenAI skill you can bring into a data modeling job day one. This chapter gives you the principles, patterns, and pitfalls — all anchored in schema/DDL/data-catalog tasks you'll actually be asked to do.

## 2.1 Why Prompt Engineering Is a Core Data Modeler Skill

Before you reach for fine-tuning or complex RAG pipelines, prompt engineering is almost always the first and cheapest lever. A well-crafted prompt turns a general-purpose LLM into a surprisingly capable assistant for:

- Drafting a first-pass conceptual/logical data model from a business requirements document.
- Generating DDL from natural-language specifications, or the reverse — explaining DDL in business terms for non-technical stakeholders.
- Producing consistent, standards-compliant column/table documentation at scale.
- Reviewing an existing schema for normalization issues, missing constraints, or naming inconsistencies.

Interviewers will probe whether you understand prompting as a **discipline with principles**, not "typing a question into ChatGPT."

## 2.2 Core Principles of Prompt Design

| Principle | What it means | Data Modeling Example |
|---|---|---|
| **Be specific about role and output format** | Tell the model who it is and exactly what shape the answer should take | "You are a senior data modeler. Output only a markdown table with columns: Table, Column, DataType, Nullable, Description." |
| **Provide context/grounding** | Give the model the actual source material rather than relying on its general knowledge | Paste the actual requirements doc excerpt or DDL, not just "design a CRM schema" |
| **Decompose complex tasks** | Break a large ask into smaller, sequential prompts | First "extract entities and attributes," then "propose relationships and cardinality," then "generate DDL" — rather than one giant prompt |
| **Show, don't just tell (few-shot)** | Provide 1–3 examples of the desired input/output pattern | Show one example of "DDL → business glossary entry" before asking it to do the next 20 |
| **Constrain the output** | Explicitly restrict format, length, vocabulary | "Use only ANSI SQL. Do not use vendor-specific syntax. Return JSON matching this schema: {...}" |
| **Iterate** | Treat the first response as a draft; refine with follow-up prompts | "Now add appropriate CHECK constraints for the `status` column based on the enumerated values described above." |
| **State what NOT to do** | Negative constraints reduce common failure modes | "Do not invent columns that are not present in the source text. If information is missing, explicitly say 'Not specified in source.'" |

## 2.3 Zero-Shot vs. Few-Shot Prompting

**Zero-shot prompting** asks the model to perform a task with no examples — relying entirely on its pre-trained knowledge and your instructions.

```text
Generate a 3NF logical data model (entities, attributes, primary keys,
foreign keys) for an e-commerce order management system based on this
requirement: "Customers place orders. Each order contains one or more
line items, each referencing a product. Orders have a status and a
shipping address."
```

This works reasonably well for common, well-understood domains (order management is a textbook pattern the model has seen thousands of times in training data). It works poorly for **domain-specific conventions** — e.g., your company's internal naming standards, abbreviation dictionary, or non-standard status codes.

**Few-shot prompting** provides worked examples inside the prompt so the model can pattern-match your specific conventions:

```text
You are generating column descriptions in our company's documentation
style. Follow these examples exactly:

Example 1
Column: CUST_STAT_CD
Description: "Status code indicating the customer's current
relationship state (active, dormant, closed). See CUSTOMER_STATUS
reference table for valid values."

Example 2
Column: ORD_DT
Description: "Calendar date the order was placed by the customer, in
the system's local timezone. Immutable after order creation."

Now generate a description in the same style for:
Column: SHIP_ADDR_VERIFIED_FLG
```

| | Zero-shot | Few-shot |
|---|---|---|
| Setup effort | None | Requires curating 1–5 good examples |
| Best for | Generic, well-known patterns (standard schemas, common SQL) | Company-specific conventions, unusual formats, consistent tone/style at scale |
| Token cost | Lower | Higher (examples consume context) |
| Reliability on niche formats | Lower | Significantly higher |
| Data modeler use case | "Draft a star schema for retail sales" | "Generate 200 column descriptions matching our exact glossary tone" |

## 2.4 Chain-of-Thought (CoT) Prompting

Chain-of-thought prompting asks the model to reason step by step before producing a final answer, rather than jumping straight to a conclusion. This improves accuracy on multi-step reasoning tasks — which describes most non-trivial data modeling work (resolving cardinality, detecting transitive dependencies, choosing between snowflake vs. star schema).

```text
Before producing the final schema, work through this step by step:
1. List every noun phrase in the requirements text that could be an
   entity.
2. For each candidate entity, list its attributes as mentioned or
   implied in the text.
3. Identify relationships between entities and their cardinality
   (1:1, 1:N, N:M), and note any that need a junction/associative
   table.
4. Only after completing steps 1–3, produce the final entity list
   with primary keys and foreign keys as a markdown table.

Requirements text: "..."
```

**Why this helps with data modeling specifically**: normalization and cardinality decisions are exactly the kind of reasoning where LLMs jumping straight to an answer tend to make superficial errors (e.g., missing an implied many-to-many relationship that needs a junction table). Forcing an explicit intermediate reasoning step measurably improves output quality on this class of problem.

**Practical note for interviews**: some modern "reasoning" models (e.g., OpenAI's o-series, extended-thinking modes in Claude) perform a version of this internally without you needing to prompt for it explicitly — but explicit CoT prompting is still valuable for standard models and for making the model's reasoning auditable, which matters when a human needs to review why the model proposed a given cardinality.

## 2.5 System Prompts vs. User Prompts

| | System Prompt | User Prompt |
|---|---|---|
| Purpose | Sets persistent role, constraints, and behavior for the whole session | The specific task/question for this turn |
| Persistence | Applies across the whole conversation/session | Changes with every request |
| Typical content | "You are a senior data modeling assistant for a financial services client. Always follow 3NF unless explicitly asked for a dimensional model. Never fabricate column names — if unsure, say so." | "Here is our DDL for the ACCOUNTS table. Generate a business glossary entry for each column." |
| Analogy | Job description / standing instructions for a new team member | Today's specific work ticket |

Example system prompt for a data-modeling assistant tool:

```text
You are a data modeling assistant embedded in an enterprise data
catalog tool. Rules you must always follow:
1. Only reference tables/columns that appear in the metadata provided
   in the user message. Never invent column names.
2. When generating DDL, use ANSI SQL unless the user specifies a
   platform (Snowflake, Redshift, Synapse, BigQuery).
3. Default to Third Normal Form for OLTP schemas and star schema
   (Kimball) conventions for analytical/reporting schemas, unless
   told otherwise.
4. If the requirements are ambiguous or incomplete, ask a clarifying
   question rather than guessing silently.
5. Always output valid, parseable SQL or JSON when asked for
   structured output — no prose mixed into code blocks unless
   explicitly requested.
```

This is the kind of system prompt you'd expect to see (and should be able to write) if a client asked you to help configure an internal "data modeling copilot" — a very realistic Accenture engagement scenario.

## 2.6 Structured Output Prompting (JSON Schema)

For any downstream automation (feeding LLM output into a modeling tool, a CI/CD pipeline, or a metadata repository), you need **reliably parseable structured output**, not prose. Two complementary techniques:

1. **Explicit schema-in-prompt**: describe the exact JSON shape you want, ideally with a schema or example.
2. **API-level structured output / JSON mode / tool-calling**: many LLM APIs (OpenAI, Anthropic, Gemini) offer a mode that constrains generation to valid JSON matching a schema you provide, which is far more reliable than prompting alone.

Example prompt requesting structured output for entity extraction:

```text
Extract data entities from the requirements text below and return
ONLY valid JSON matching this exact schema — no explanation, no
markdown code fences, no extra text:

{
  "entities": [
    {
      "name": "string (PascalCase)",
      "attributes": [
        {"name": "string (snake_case)", "type": "string", "isPrimaryKey": "boolean"}
      ],
      "relationships": [
        {"toEntity": "string", "cardinality": "one-to-one | one-to-many | many-to-many"}
      ]
    }
  ]
}

Requirements text:
"A patient can have multiple appointments. Each appointment is with
exactly one doctor, at one clinic location. A doctor can work at
multiple clinic locations."
```

Expected model output (this is the kind of output you should be able to sanity-check by eye):

```json
{
  "entities": [
    {
      "name": "Patient",
      "attributes": [{"name": "patient_id", "type": "integer", "isPrimaryKey": true}],
      "relationships": [{"toEntity": "Appointment", "cardinality": "one-to-many"}]
    },
    {
      "name": "Doctor",
      "attributes": [{"name": "doctor_id", "type": "integer", "isPrimaryKey": true}],
      "relationships": [
        {"toEntity": "Appointment", "cardinality": "one-to-many"},
        {"toEntity": "ClinicLocation", "cardinality": "many-to-many"}
      ]
    },
    {
      "name": "ClinicLocation",
      "attributes": [{"name": "location_id", "type": "integer", "isPrimaryKey": true}],
      "relationships": [{"toEntity": "Doctor", "cardinality": "many-to-many"}]
    },
    {
      "name": "Appointment",
      "attributes": [
        {"name": "appointment_id", "type": "integer", "isPrimaryKey": true},
        {"name": "patient_id", "type": "integer", "isPrimaryKey": false},
        {"name": "doctor_id", "type": "integer", "isPrimaryKey": false},
        {"name": "location_id", "type": "integer", "isPrimaryKey": false}
      ],
      "relationships": []
    }
  ]
}
```

Notice the model correctly inferred that "a doctor can work at multiple clinic locations" plus "a clinic has multiple doctors" (implied) is a many-to-many relationship — which in a physical model requires a junction table (`Doctor_ClinicLocation`). A good follow-up prompt would explicitly ask the model to resolve all many-to-many relationships into junction tables before generating DDL. See Chapter 5 for the full end-to-end workflow.

## 2.7 Prompt Patterns for Data & Schema Tasks

These are reusable "recipe" prompts worth memorizing the shape of, because they map directly to real day-to-day tasks:

| Pattern | Purpose | Prompt Skeleton |
|---|---|---|
| **Requirements → ER model** | Draft entities/attributes/relationships from prose requirements | "Extract entities, attributes, PKs, and relationships (with cardinality) from this requirements text. Flag any ambiguous requirements as questions rather than guessing. Text: {requirements}" |
| **Schema → business explanation** | Translate technical DDL into plain-language documentation for business stakeholders | "Explain this table in plain business language a non-technical stakeholder would understand. Avoid technical jargon. DDL: {ddl}" |
| **DDL → data dictionary** | Bulk-generate structured metadata | "For each column in this DDL, output: business name, description, PII classification (Yes/No), example value. Format as a markdown table. DDL: {ddl}" |
| **Natural language → SQL/DDL** | Generate DDL or queries from a plain-English ask | "Generate ANSI SQL DDL for a table storing {description}, following 3NF and including appropriate constraints and comments." |
| **Schema review / critique** | Get the model to critique an existing design | "Review this schema for normalization issues, missing constraints, and naming inconsistencies against {naming standard}. List issues as a numbered list with severity (High/Medium/Low)." |
| **Legacy → modern mapping** | Support migration projects | "Map each column in this legacy COBOL copybook layout to an equivalent column in a normalized relational schema, noting any data type conversion risks." |
| **Synthetic data spec** | Generate test data generation rules | "Given this schema and these business rules {rules}, describe generation rules for realistic synthetic test data that preserves referential integrity." |

We build several of these into runnable examples in the companion notebook `01-prompt_engineering_examples.ipynb`.

## 2.8 Common Prompt Engineering Pitfalls

| Pitfall | Why it happens | Fix |
|---|---|---|
| **Vague asks** ("design me a good schema") | No grounding, no constraints, no output format | Specify domain, normalization target, output format, and constraints explicitly |
| **No grounding → hallucinated columns/tables** | Model fills gaps with plausible-sounding fabrications | Always provide actual source material (requirements text, existing DDL, catalog metadata); explicitly instruct "do not invent fields not present in the source" |
| **Context stuffing** | Pasting an entire data dictionary "just in case" | Retrieve only relevant excerpts (see Chapter 3–4 on embeddings/RAG); irrelevant context can dilute attention and even degrade accuracy |
| **Mixing multiple tasks in one prompt** | "Design the schema, write the DDL, generate test data, and document it" in one shot | Decompose into sequential prompts/steps; verify each stage before moving to the next |
| **Ambiguous cardinality left unresolved** | Prose requirements are often genuinely ambiguous | Prompt the model to explicitly flag ambiguity rather than silently picking one interpretation; chain-of-thought helps surface this |
| **Assuming determinism** | Expecting identical output on every run | Set temperature low for tasks needing reproducibility; still validate output programmatically since even low-temperature output can vary slightly |
| **No output format contract** | Free-text response that's hard to parse downstream | Use structured output prompting / JSON mode; validate against a schema (e.g., `jsonschema` in Python) before trusting it |
| **Treating the first draft as final** | Not iterating or reviewing | Always treat LLM schema output as a *draft* requiring human review, especially for constraints, cardinality edge cases, and PII classification |
| **Prompt injection via untrusted input** | Business requirement docs or catalog comments from external/uncontrolled sources containing embedded instructions | Sanitize/quote untrusted content clearly as "data," not "instructions"; never let retrieved content override system-level rules |

## 2.9 Key Interview Talking Points

- Emphasize that prompt engineering is **not a one-shot art** — it's an iterative, testable practice: draft a prompt, evaluate output against known-good examples, refine, and version the prompt like you'd version code.
- Always connect prompting techniques back to **data quality/governance outcomes** — e.g., "I use structured output prompting because downstream I need to validate the LLM's proposed schema programmatically against our naming standards before a human ever sees it."
- Be ready to say explicitly: **"I never let an LLM invent schema elements without grounding it in real source material"** — this single sentence signals strong risk-awareness to an interviewer.
- Mention **decomposition** (breaking "design my whole data warehouse" into staged prompts) as a technique that mirrors good software engineering practice (single responsibility) — interviewers like this analogy because it shows transferable engineering judgment, not just AI trivia.
- If asked about tools, mention that these same principles apply whether you're using a chat UI, the API directly, or a copilot embedded in a modeling tool (e.g., a GenAI feature inside erwin, SqlDBM, or an internal Accenture accelerator) — the underlying discipline is tool-agnostic.

## 2.10 Likely Interview Questions & Model Answers

**Q1: What's the difference between zero-shot and few-shot prompting, and when would you use each for a data modeling task?**
> Zero-shot prompting asks the model to perform a task with no examples, relying on instructions and its general training. Few-shot prompting includes 1–3 worked examples in the prompt so the model can match a specific pattern or style. I'd use zero-shot for generic, well-understood tasks like drafting a standard order-management schema, and few-shot when I need the model to follow a company-specific convention — for example, matching our exact data dictionary tone and abbreviation standards across hundreds of columns, where showing 2–3 examples dramatically improves consistency.

**Q2: How would you prevent an LLM from hallucinating columns that don't exist when generating documentation for a table?**
> Two things together: grounding and constraints. First, I always provide the actual DDL or `information_schema` metadata in the prompt rather than describing the table from memory, so the model has the real column list in front of it. Second, I explicitly instruct it not to invent fields — something like "only describe columns present in the provided DDL; do not add columns that aren't listed." As a final safeguard, I'd validate the model's output programmatically — check that every column name it produced documentation for actually exists in the source schema — before publishing it.

**Q3: Explain chain-of-thought prompting and why it's useful for cardinality/relationship decisions in data modeling.**
> Chain-of-thought prompting asks the model to reason through intermediate steps explicitly before giving a final answer, rather than jumping straight to a conclusion. For data modeling, cardinality resolution — deciding whether a relationship is one-to-many or many-to-many, and whether a junction table is needed — benefits a lot from this because it's genuinely multi-step reasoning. If I just ask "design the schema," the model sometimes jumps to a superficial answer. If I instead ask it to first list entities, then list relationships and cardinality with justification, then produce the schema, the intermediate reasoning is both more accurate and auditable — I can see why it decided something is many-to-many before I trust the resulting junction table.

**Q4: How do you get an LLM to produce output you can reliably parse programmatically, like feeding into a modeling tool?**
> I use structured output prompting — explicitly specifying the exact JSON shape I want, ideally with a schema example, and instructing the model to return only that JSON with no surrounding prose. Where the API supports it, I also use native structured-output or JSON-mode features, which constrain generation at the token level to valid JSON matching a schema, which is much more reliable than prompt instructions alone. On top of that, I validate the returned JSON against a formal schema (like a Python `jsonschema` check) before passing it downstream, since even constrained output should be verified, not blindly trusted.

**Q5: What's the difference between a system prompt and a user prompt, and can you give an example system prompt you'd write for a data modeling copilot?**
> A system prompt sets persistent role, behavior, and constraints for the whole session — it's like a standing job description. The user prompt is the specific task for that turn. For a data modeling copilot, my system prompt would include things like: only reference tables/columns present in provided metadata and never invent new ones; default to 3NF for OLTP and Kimball star schema for analytics unless told otherwise; ask a clarifying question rather than silently guessing on ambiguous requirements; and always return valid, parseable SQL or JSON when structured output is requested.

**Q6: What's "context stuffing" and why is it a problem?**
> It's the anti-pattern of pasting excessive or irrelevant context into a prompt "just in case it's useful" — for example, pasting an entire 500-table data dictionary when the question only concerns three tables. It's a problem for a few reasons: it wastes context window budget that could hold more relevant information, it increases cost and latency, and irrelevant context can actually dilute the model's attention and degrade answer quality rather than improve it. The fix is targeted retrieval — using embeddings-based search to pull only the relevant metadata slice, which is exactly the motivation for RAG, covered in Chapter 4.

**Q7: Describe a prompt engineering pattern you'd use to turn a raw DDL script into a business-friendly data dictionary.**
> I'd use a "DDL → data dictionary" pattern: provide the actual DDL as grounding, and instruct the model to output, for each column, a business name, a plain-language description, a PII classification, and an example value, formatted as a markdown or JSON table. I'd keep temperature low for consistency, and I'd likely run this with a few-shot example first showing the exact tone and format we want, since data dictionary style is very organization-specific. I'd also explicitly instruct it to flag any column whose purpose is unclear from naming alone rather than guessing, since ambiguous business meaning is common in legacy schemas.

**Q8: What's a mistake you'd actively avoid when prompting an LLM to help redesign part of an existing production schema?**
> I'd avoid asking it to do everything in one giant prompt — "review, redesign, and generate migration DDL" all at once — because that makes errors hard to catch and review. Instead I'd decompose it: first get a critique of the existing schema against our standards, review that myself, then in a separate step ask for a proposed redesign grounded in the actual current DDL, review that, and only then ask for migration DDL. I'd also make sure every step is grounded in the real current schema rather than the model's general assumptions about what an "order management schema" typically looks like, since production schemas always have quirks that a generic assumption would miss.

---
**Previous:** [Chapter 1 — GenAI Foundations](./01-genai-foundations.md) | **Next:** [Chapter 3 — Embeddings and Vector Databases](./03-embeddings-and-vector-databases.md)
