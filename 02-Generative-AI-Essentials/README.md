# Lesson 2: Generative AI Essentials

> **Curriculum position:** Lesson 2 of 5 in the Accenture Data Modeler interview-prep track.
> **Focus:** Generative AI as it applies specifically to a Data Modeler's day-to-day work.

## Why This Lesson Exists

The job description for this Accenture Data Modeler role lists **Generative AI as a must-have skill, with a minimum of 5 years of experience required** — placed on equal footing with core responsibilities like conceptual/logical/physical data modeling, normalization, dimensional design, and metadata management. That is not a token "nice to have" line; it signals that the interview panel will expect you to speak fluently and specifically about how GenAI intersects with modeling work, not just recite general AI trivia.

This lesson exists to close that gap directly. It is not a generic "intro to ChatGPT" primer — every chapter is built around the question: **"How does this GenAI concept change what a Data Modeler actually does, and how would I defend my use of it to a client or a technical panel?"**

Two other forces make this pairing (GenAI + Data Modeling) especially relevant right now, both worth internalizing before your interview:

1. **GenAI accelerates the modeler's own work** — drafting ER/dimensional models from requirements, generating DDL and documentation, writing mapping/transformation code, and producing synthetic test data, all faster than fully manual methods.
2. **The modeler's own deliverables are what make GenAI applications work well** — embeddings-based catalog search, RAG systems, and AI copilots are only as good as the underlying schema, metadata, and data dictionary. A well-modeled, well-documented enterprise is a *GenAI-ready* enterprise, and the Data Modeler is the person best positioned to make that true.

## Learning Objectives

By the end of this lesson, you should be able to:

1. Explain, at a conceptual level, what LLMs are, how the transformer architecture works (attention, tokens, context window), and use core GenAI terminology (temperature, top-p, hallucination, grounding) correctly and confidently.
2. Design effective prompts for data modeling tasks — including zero-shot, few-shot, chain-of-thought, and structured-JSON-output techniques — and recognize common prompt engineering failure modes.
3. Explain what embeddings and vector databases are, compute/reason about cosine similarity, and describe how semantic search and similarity-based schema matching apply to a data catalog.
4. Describe the end-to-end RAG (Retrieval-Augmented Generation) pipeline, design a sensible chunking strategy for structured metadata, and articulate the RAG vs. fine-tuning vs. long-context decision framework.
5. Apply GenAI concretely to core data modeling deliverables: draft ER/dimensional models from requirements, auto-generate schema documentation and DDL, generate mapping/transformation code, produce referentially-correct synthetic test data, and draft data quality rules.
6. Evaluate GenAI integration options (prompting vs. RAG vs. fine-tuning), identify and mitigate hallucination risk in schema/data contexts, reason about data privacy considerations when using LLMs on enterprise data, and describe how to evaluate LLM output quality for data modeling tasks.
7. Answer senior-level interview questions on all of the above with concrete, defensible, example-backed answers — not generic AI enthusiasm.

## How to Use This Lesson

- Read the six chapters **in order** — each builds vocabulary and concepts the next one assumes (foundations → prompting → embeddings → RAG → applied workflows → governance/risk).
- Every chapter ends with a **Key Interview Talking Points** section (soundbite-level framing to have ready) and **5–8 Likely Interview Questions & Model Answers** (full, senior-level answers you should be able to reproduce in your own words, not memorize verbatim).
- The four Jupyter notebooks are **hands-on companions** to Chapters 2, 3, 4, and 5. They are fully runnable offline — no internet access or API key required — using local techniques (TF-IDF vectorization, cosine similarity, rule-based/template "simulated LLM" functions) that mirror what a real hosted LLM or embedding API would do. Where a notebook shows real `anthropic` SDK usage, it is wrapped in a try/except that gracefully falls back to a simulated response, so you can run every cell top-to-bottom with zero setup, and optionally re-run with a real `ANTHROPIC_API_KEY` set to see live model output instead.
- Treat the notebooks as things to actually run and modify, not just read — changing the mock schemas, queries, and business rules is the fastest way to build real intuition before the interview.

## Table of Contents

### Chapters

| File | Description |
|---|---|
| [`01-genai-foundations.md`](./01-genai-foundations.md) | What generative AI and LLMs are; the transformer architecture at a conceptual level (attention, tokens, context window); foundation vs. fine-tuned models; core terminology glossary (temperature, top-p, hallucination, grounding); the GPT/Claude/Gemini/Llama model landscape. |
| [`02-prompt-engineering.md`](./02-prompt-engineering.md) | Prompt design principles; zero-shot vs. few-shot vs. chain-of-thought prompting; system vs. user prompts; structured JSON output prompting; reusable prompt patterns for data/schema tasks; common prompt engineering pitfalls. |
| [`03-embeddings-and-vector-databases.md`](./03-embeddings-and-vector-databases.md) | What embeddings are and how they capture semantic meaning; cosine similarity; vector databases (Pinecone, Chroma, Weaviate, FAISS, pgvector); semantic search over data catalogs and similarity-based schema matching/deduplication. |
| [`04-rag-architecture.md`](./04-rag-architecture.md) | The end-to-end RAG pipeline (ingestion, chunking, embedding, retrieval, generation); chunking strategies for structured/semi-structured metadata; RAG applied to enterprise data catalogs; RAG vs. fine-tuning vs. long-context tradeoffs. |
| [`05-genai-for-data-modeling-workflows.md`](./05-genai-for-data-modeling-workflows.md) | Concrete applications: auto-generating draft ER/dimensional models, schema documentation and data dictionaries, natural-language-to-SQL/DDL generation, mapping/transformation code generation, synthetic test data generation, and GenAI-assisted data quality rule generation. |
| [`06-llm-integration-governance-and-risk.md`](./06-llm-integration-governance-and-risk.md) | The prompting vs. RAG vs. fine-tuning decision framework; responsible/ethical AI considerations; hallucination risk in schema contexts and mitigation strategies; data privacy considerations for LLMs on enterprise data; evaluating LLM output quality. |

### Notebooks

| File | Description |
|---|---|
| [`01-prompt_engineering_examples.ipynb`](./01-prompt_engineering_examples.ipynb) | Runnable examples of zero-shot, few-shot, and structured-JSON-output prompting for data modeling tasks (requirements-to-schema, column documentation, DDL-to-data-dictionary), each with a guarded live `anthropic` API call and an offline simulated-response fallback. |
| [`02-embeddings_similarity_search.ipynb`](./02-embeddings_similarity_search.ipynb) | Builds an in-memory semantic search and cross-schema similarity-matching demo over a mock table/column metadata catalog using scikit-learn TF-IDF vectorization and cosine similarity, including a deliberately tricky false-positive case (shipping vs. billing address). |
| [`03-rag_pipeline_for_data_catalog.ipynb`](./03-rag_pipeline_for_data_catalog.ipynb) | A minimal, fully offline end-to-end RAG pipeline over a mock data dictionary: per-table chunking, TF-IDF embedding, top-k retrieval, and grounded answer composition (template-based by default, with a guarded live-LLM option) — including a demonstration of the system correctly refusing to answer an out-of-scope question. |
| [`04-synthetic_data_generation_with_genai.ipynb`](./04-synthetic_data_generation_with_genai.ipynb) | Generates synthetic dimension and fact table rows for a small star schema (customers, products, sales) that respect referential integrity and business rules (e.g., ship date ≥ order date), with a worked example and discussion of how a real LLM enhances edge-case generation beyond pure procedural generation. |

## Where This Fits in the 5-Lesson Curriculum

This is Lesson 2 of 5. It assumes familiarity with core data modeling concepts (covered in Lesson 1) and sets up the GenAI vocabulary and applied patterns that later lessons build on — particularly governance/architecture topics (Lesson 3) and leadership/stakeholder communication scenarios (Lesson 5) where you may need to explain GenAI tradeoffs to non-technical stakeholders or justify governance decisions to a technical panel.

---
**Start here:** [Chapter 1 — GenAI Foundations](./01-genai-foundations.md)
