# Chapter 4: Retrieval-Augmented Generation (RAG) Architecture

> **Lesson 2 of 5 — Generative AI Essentials for the Accenture Data Modeler role**
> RAG is where Chapters 1–3 come together into a working system. It's also the single most commonly discussed GenAI architecture pattern in enterprise data interviews, because it's the practical answer to "how do we let an LLM safely and accurately answer questions about *our* data?"

## 4.1 Why RAG, and Why a Data Modeler Should Care

An LLM's parametric knowledge (Chapter 1) is frozen at training time and contains nothing about your company's specific schemas, business rules, or data dictionary. Two ways to fix that: fine-tune the model on your data (expensive, slow to update, and still doesn't guarantee factual grounding), or **retrieve** the relevant information at query time and hand it to the model as context. The second approach is **Retrieval-Augmented Generation (RAG)** — and it is now the dominant pattern for enterprise "chat with your data" and "AI-powered data catalog" applications.

For a Data Modeler, RAG matters for two distinct reasons:

1. **As a consumer**: you'll use RAG-based tools (internal copilots, catalog search assistants) day to day.
2. **As a builder/architect**: you are frequently the right person to design the *metadata layer and chunking strategy* that a RAG-over-the-data-catalog system depends on — this is a direct, high-value intersection of classic data modeling skill and GenAI architecture, and it's exactly the kind of engagement Accenture staffs data modelers onto.

## 4.2 The End-to-End RAG Pipeline

```
                     ┌─────────────────────────────────────────────┐
                     │              OFFLINE / INGESTION              │
                     │                                                 │
  Source Data   ──▶  │  1. Ingest  ──▶ 2. Chunk ──▶ 3. Embed ──▶ 4. Index │
 (DDL, catalog,      │                                        (Vector DB) │
  glossary, docs)    └─────────────────────────────────────────────┘
                                                    │
                                                    ▼
                     ┌─────────────────────────────────────────────┐
                     │                ONLINE / QUERY TIME             │
                     │                                                 │
  User Question ──▶  │  5. Embed Query ──▶ 6. Retrieve top-k ──▶       │
                     │        7. Augment Prompt ──▶ 8. Generate Answer │
                     └─────────────────────────────────────────────┘
                                                    │
                                                    ▼
                                          Grounded Answer + Citations
```

### Stage-by-stage detail

| Stage | What happens | Data-Modeler-relevant notes |
|---|---|---|
| **1. Ingestion** | Pull source content: DDL, data dictionaries, business glossaries, ER diagrams (as text/metadata), Confluence pages, past design decisions | You typically own or heavily influence *what* counts as authoritative source content here |
| **2. Chunking** | Split content into retrievable units (see 4.3) | Chunking strategy for structured metadata is a genuinely different problem than chunking prose — covered in depth below |
| **3. Embedding** | Convert each chunk into a vector (Chapter 3) | Choice of embedding model affects retrieval quality; domain-specific catalogs sometimes benefit from embedding models fine-tuned on technical/code text |
| **4. Indexing** | Store vectors + original chunk text + metadata in a vector database (Chapter 3) | Metadata filters (e.g., "only retrieve from the `FINANCE` domain," "only ACTIVE tables, not DEPRECATED") are often as important as the vector search itself — this is squarely a data governance/metadata modeling concern |
| **5. Query embedding** | The user's question is embedded using the *same* embedding model as ingestion | Model mismatch between ingestion and query embeddings silently breaks retrieval — a common real-world bug |
| **6. Retrieval** | Top-k most similar chunks are fetched via cosine similarity / ANN search | k is a tunable tradeoff: too small misses relevant context, too large introduces noise and cost |
| **7. Augmentation** | Retrieved chunks are inserted into the LLM prompt alongside the user's question and instructions | This is literally an application of the prompt engineering patterns from Chapter 2 |
| **8. Generation** | The LLM generates an answer, ideally citing which chunks it used | Citations/source attribution are critical for trust in an enterprise setting — never present ungrounded prose as if it's authoritative |

## 4.3 Chunking Strategies — Especially for Structured/Semi-Structured Metadata

Chunking prose documents (split by paragraph, split by N tokens with overlap) is well-trodden. **Chunking data catalog/DDL/metadata content requires different thinking**, because the natural unit of meaning is structural, not narrative.

| Chunking Strategy | Description | Best for |
|---|---|---|
| **Fixed-size token chunking with overlap** | Split text every N tokens (e.g., 500) with ~10–20% overlap between chunks | Generic prose docs (design rationale write-ups, requirements documents) |
| **Per-table chunking** | One chunk = one table's full metadata (name, description, all columns, keys, relationships) | Data dictionaries — keeps a table's context intact so a query about any of its columns retrieves the whole table's picture |
| **Per-column chunking with table context prepended** | One chunk = one column, but the chunk text includes the parent table name/description so it's self-contained | Very wide tables (100+ columns) where per-table chunks would be too large; prevents "orphaned" column descriptions that lose their table context |
| **Hierarchical / parent-child chunking** | Retrieve at a fine granularity (column) but also pull in the parent chunk (table) for context — "small-to-big" retrieval | Large catalogs where you need both precision (find the exact column) and context (understand its table) |
| **Semantic chunking** | Split based on topic/meaning shifts detected by an embedding model, rather than fixed size | Long-form business glossaries or design documents with mixed topics |
| **Structured/schema-aware chunking** | Preserve the logical structure (e.g., one chunk per `CREATE TABLE` statement, not split mid-statement) | DDL scripts — never split a table definition across chunk boundaries, or you'll retrieve an incomplete/misleading column list |

**Practical guidance for a data catalog RAG system**: per-table chunking (with column-level chunks for very wide tables) consistently outperforms naive fixed-size chunking for data dictionary use cases, because it respects the natural semantic unit of the domain — exactly like a data modeler would naturally think about grouping information. This is a genuinely good interview answer because it shows you're applying *modeling judgment* to a GenAI engineering decision, not just quoting a generic RAG tutorial.

We implement per-record (per-dictionary-entry) chunking explicitly in `03-rag_pipeline_for_data_catalog.ipynb`.

## 4.4 RAG Applied to Enterprise Data Catalogs and Data Dictionaries

A concrete target architecture you should be able to sketch in an interview (verbally or on a whiteboard):

```
Data Dictionary / Catalog (source of truth)
        │
        ▼
Chunk per table (+ per-column for wide tables)
        │
        ▼
Embed each chunk  ──────────────► Vector DB (e.g., pgvector / Weaviate)
        │                                      ▲
        ▼                                      │
Store metadata filters alongside vectors:      │
  domain, sensitivity/PII flag, environment,   │
  owner, last-verified date                    │
                                                │
User question ──► embed query ──► retrieve top-k (with metadata filters applied)
                                                │
                                                ▼
                              Prompt = system instructions
                                     + retrieved chunks (with citations)
                                     + user question
                                                │
                                                ▼
                                    LLM generates grounded answer
                                    citing exact table/column sources
```

Key design decisions a Data Modeler is well-placed to drive:

- **What counts as the authoritative source of truth** for retrieval (e.g., the data catalog tool's metadata export, not stale wiki pages) — data quality/governance judgment.
- **Metadata filters** (domain, PII sensitivity, environment, deprecation status) that should gate retrieval *before* similarity ranking even applies — e.g., never retrieve from a `DEPRECATED` schema version, or restrict PII-tagged columns from being surfaced to users without appropriate access. This is access control and data classification work, squarely in a Data Modeler / data governance skillset.
- **Freshness/versioning**: catalogs change; a RAG system needs a re-ingestion/re-embedding pipeline whenever the underlying schema or documentation changes, or it will confidently answer with stale information — arguably worse than no answer at all.

## 4.5 RAG vs. Fine-Tuning vs. Long-Context — Decision Framework

| Dimension | RAG | Fine-Tuning | Long-Context (stuff everything in the prompt) |
|---|---|---|---|
| Keeps knowledge current | Yes — update the index, no retraining | No — requires retraining on new data | Yes, if it fits |
| Cost to update | Low (re-embed changed docs) | High (retraining pipeline, compute, validation) | Low, but cost-per-query rises with context size |
| Reduces hallucination | Yes, strongly (grounds answers in retrieved facts) | Partially — doesn't guarantee factual grounding, model can still hallucinate fluently in the fine-tuned style | Yes, if genuinely relevant content is included |
| Data privacy | Proprietary data stays in your retrieval store; only relevant snippets sent per-query | Proprietary data effectively gets "baked into" model weights — bigger governance/IP consideration | Full dataset sent to the model provider on every call unless self-hosted |
| Good for changing behavior/style/format | Weak — RAG adds facts, not behavior change | Strong — this is what fine-tuning is actually best at | Weak |
| Good for large, evolving knowledge bases | Strong (this is the primary use case) | Weak — impractical to retrain on every catalog change | Weak beyond a certain scale, and expensive per call |
| Implementation complexity | Moderate (needs chunking, embedding, vector DB, retrieval logic) | High (data curation, training infra, evaluation, MLOps) | Low (just a bigger prompt) — until it doesn't fit |
| Typical Data Modeler relevance | High — directly involves metadata/chunking design | Low — usually an ML engineering function | Moderate — useful for smaller, stable schemas |

**The decision framework in one sentence** (a strong interview soundbite): *use RAG when the knowledge is large, changes often, and factual grounding matters (which describes almost every enterprise data catalog use case); use fine-tuning when you need to change the model's behavior, tone, or output format consistently, not add new facts; use long-context stuffing only for small, stable, one-off contexts where standing up a retrieval pipeline isn't worth the engineering cost.* This framework is expanded fully in Chapter 6 alongside the risk/governance angle.

## 4.6 Evaluating RAG Quality

Briefly worth knowing (deeper coverage in Chapter 6): RAG systems are evaluated on both **retrieval quality** (did we fetch the right chunks? — precision/recall of retrieval) and **generation quality** (did the model produce a correct, well-grounded answer given those chunks?). A RAG system can fail at either stage independently — retrieving the wrong table's metadata (retrieval failure) or retrieving the right metadata but still hallucinating an incorrect detail on top of it (generation failure). Good RAG evaluation checks both, and for a data-catalog RAG system specifically, checking that every column/table name cited in the answer actually exists in the retrieved source (not just "sounds plausible") is a cheap, high-value automated validation layer.

## 4.7 Key Interview Talking Points

- Present RAG as the **default enterprise pattern** for "AI over our data," and be ready to justify why over fine-tuning: currency, cost, privacy, and grounding.
- Bring the conversation back to **chunking strategy as a modeling decision** — this is your differentiator versus a generic ML engineer answer. Say explicitly: "chunking a data catalog well is itself a data modeling problem — you're deciding the right grain of retrievable unit, which is conceptually the same judgment call as deciding a table's grain in dimensional modeling."
- Mention **metadata filters at retrieval time** (PII sensitivity, deprecation status, domain) as a governance-aware detail — shows enterprise maturity beyond "just wire up a vector DB."
- Be ready to sketch the pipeline (ingestion → chunk → embed → index → retrieve → augment → generate) verbally or on a whiteboard without hesitation.
- If asked "have you built one," you can honestly describe the offline pipeline in `03-rag_pipeline_for_data_catalog.ipynb` as a worked example of the mechanics, while being clear it's a simplified/local demonstration of the pattern, not a production deployment claim.

## 4.8 Likely Interview Questions & Model Answers

**Q1: Walk me through the RAG pipeline end to end.**
> RAG has an offline ingestion phase and an online query phase. Offline: you take your source content — for a data catalog, that's DDL, data dictionaries, glossaries — chunk it into retrievable units, embed each chunk into a vector, and store those vectors plus the original text and metadata in a vector database. Online: when a user asks a question, you embed their query with the same embedding model, retrieve the top-k most similar chunks from the vector store, insert those chunks into the LLM's prompt alongside the question and instructions, and the LLM generates an answer grounded in that retrieved content — ideally citing which source chunks it used.

**Q2: Why is chunking strategy particularly tricky for data catalogs and DDL compared to regular documents?**
> Regular prose can be chunked reasonably well with fixed-size windows because meaning is distributed fairly evenly through the text. Data catalog and DDL content is structured — the natural unit of meaning is a table or a column, not an arbitrary 500-token window. If you chunk naively and split a `CREATE TABLE` statement across two chunks, you can retrieve an incomplete column list and the model will answer confidently but incompletely or incorrectly. I'd chunk per table, keeping the table description and all its columns together, and for very wide tables, chunk per column but always prepend the parent table's name and description so each chunk is self-contained.

**Q3: When would you choose fine-tuning over RAG, or vice versa?**
> I'd choose RAG by default for enterprise data questions because the underlying knowledge — the schema, the data dictionary — changes frequently, and RAG lets you update the index without retraining anything, while also grounding answers in actual retrieved facts, which directly reduces hallucination. I'd only reach for fine-tuning when the goal is changing the model's behavior, tone, or output format consistently — for example, forcing a very specific DDL style across every generation — rather than adding new facts, since fine-tuning doesn't reliably guarantee factual grounding and is much more expensive to keep current as source data changes.

**Q4: What role does metadata play in a RAG system for a data catalog, beyond the embeddings themselves?**
> Metadata stored alongside each vector — like domain, PII sensitivity, environment, deprecation status, owner — lets you filter retrieval before or alongside similarity ranking. For example, you'd want to exclude deprecated schema versions from retrieval entirely, or restrict PII-tagged column descriptions from being surfaced to users without appropriate access, regardless of how semantically similar they are to the query. This is really an access control and data classification problem layered on top of the retrieval mechanics, and it's an area where data governance and data modeling expertise directly shapes whether the RAG system is safe to deploy.

**Q5: How do you keep a RAG-based data catalog assistant from giving stale or outdated answers?**
> The vector index has to be kept in sync with the actual source of truth — whenever the underlying schema, DDL, or data dictionary changes, the affected chunks need to be re-chunked and re-embedded and the index updated. I'd build this as a triggered or scheduled re-ingestion pipeline tied to catalog change events, not a one-time load. I'd also want each retrieved chunk to carry a last-verified or last-updated timestamp so the generation step, or a human reviewer, can flag answers based on stale metadata rather than presenting them as current with full confidence.

**Q6: What's the difference between a retrieval failure and a generation failure in a RAG system, and why does the distinction matter?**
> A retrieval failure is when the system fetches the wrong or irrelevant chunks for a given query — for example, retrieving metadata about the wrong table because of an embedding mismatch or poor chunking. A generation failure is when the retrieved chunks were actually correct and relevant, but the LLM still produces an inaccurate or hallucinated answer on top of them. The distinction matters because they require completely different fixes — a retrieval failure points to your chunking, embedding model, or indexing strategy, while a generation failure points to your prompting, grounding instructions, or possibly the need for an output validation layer.

**Q7: Why might you prefer RAG over simply using a model with a very large context window and pasting in the whole data dictionary?**
> Even with a very large context window, enterprise catalogs can be big enough that they simply don't fit, and even when they do, stuffing the entire catalog into every prompt is expensive and slow, and can dilute the model's attention on the actually relevant portion. RAG retrieves only the relevant slice for the specific question, which keeps cost and latency down and tends to produce more focused, accurate answers. Long-context stuffing can be a reasonable choice for a small, stable schema where the engineering cost of standing up a retrieval pipeline isn't justified, but it doesn't scale well as the catalog grows or changes frequently.

**Q8: As a Data Modeler, what part of a RAG-over-data-catalog project would you expect to own?**
> I'd expect to own the metadata layer and retrieval design more than the LLM plumbing itself — defining what counts as the authoritative source of truth, designing the chunking grain (per-table vs. per-column) the same way I'd think about grain in a dimensional model, specifying the metadata attributes needed for filtering at retrieval time like sensitivity classification and deprecation status, and validating that generated answers only cite columns and tables that actually exist in the source. The embedding model choice and vector database operations would typically sit with an ML/platform engineering counterpart, but the quality of the whole system depends heavily on the modeling and governance decisions upstream of that.

---
**Previous:** [Chapter 3 — Embeddings and Vector Databases](./03-embeddings-and-vector-databases.md) | **Next:** [Chapter 5 — GenAI for Data Modeling Workflows](./05-genai-for-data-modeling-workflows.md)
