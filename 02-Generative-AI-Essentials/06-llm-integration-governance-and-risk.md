# Chapter 6: LLM Integration, Governance, and Risk

> **Lesson 2 of 5 — Generative AI Essentials for the Accenture Data Modeler role**
> This closing chapter is where "I know how GenAI works" turns into "I can be trusted to deploy it responsibly inside an enterprise." For a consulting-firm Data Modeler role, this chapter is arguably as important to interview performance as Chapters 1–5 combined — clients are increasingly asking *"how do we do this safely,"* not just *"can we do this."*

## 6.1 The Decision Framework: Prompt Engineering vs. RAG vs. Fine-Tuning

This consolidates and extends the comparison from Chapter 4 into a decision-making framework you can apply live in an interview to a novel scenario.

```
                    ┌─────────────────────────────────────────┐
                    │  Does the task need NEW FACTUAL KNOWLEDGE │
                    │  the model doesn't have (your schema,     │
                    │  your data, your current catalog)?        │
                    └───────────────┬───────────────────────────┘
                                     │
                    ┌────────────────┴────────────────┐
                   YES                                 NO
                    │                                   │
                    ▼                                   ▼
     ┌──────────────────────────────┐     ┌─────────────────────────────┐
     │ Does the knowledge change      │     │ Is the task really just about │
     │ often / is it large?           │     │ getting the FORMAT, STYLE,    │
     └───────────────┬─────────────────┘     │ or REASONING PATTERN right?   │
             ┌────────┴────────┐              └───────────────┬───────────────┘
            YES                NO                              │
             │                  │                    ┌─────────┴─────────┐
             ▼                  ▼                   YES                  NO
          Use RAG      Consider long-context          │                   │
                        stuffing if it fits            ▼                   ▼
                        comfortably and is       Improve prompt      Prompt engineering
                        a one-off/stable case    (few-shot, CoT,     alone is likely
                                                  structured output)  sufficient
                                                  first; fine-tune
                                                  only if prompting
                                                  can't hit required
                                                  consistency at scale
```

| Scenario | Recommended Approach | Why |
|---|---|---|
| "Explain what this table does" | Prompting + grounding (paste DDL) | Small, one-off, no need for retrieval infrastructure |
| "Let users search our 2,000-table catalog in plain English" | RAG | Large, frequently changing knowledge base; needs retrieval at scale |
| "Always generate DDL in our exact house style with our exact abbreviation dictionary, thousands of times, with zero drift" | Fine-tuning (or heavily-constrained prompting with strict output validation as a first attempt) | Consistent behavioral/format change at scale is fine-tuning's strength; prompting can drift over many calls |
| "Answer questions about last week's schema changes" | RAG with a re-ingestion pipeline | Currency matters; RAG updates without retraining |
| "Summarize this one 10-page requirements doc" | Prompting with the doc pasted directly (long-context, no retrieval needed) | Small, stable, single-use — a retrieval pipeline would be overengineering |

**Interview soundbite**: *"I default to prompt engineering plus grounding first because it's cheapest and fastest to iterate; I reach for RAG when the knowledge is large or changes often; I only reach for fine-tuning when the problem is genuinely about changing model behavior or output consistency at scale, not about adding facts — and even then I'd usually try hard with prompting and validation first, because fine-tuning has real ongoing maintenance cost."*

## 6.2 Responsible and Ethical AI Considerations

| Concern | What it means in a data modeling context | Mitigation |
|---|---|---|
| **Bias** | Historical data or training data biases reflected in AI-generated business rules, classifications, or synthetic data | Review AI-proposed classifications (e.g., DQ thresholds, PII flags) against actual business/legal requirements, not just model output; involve diverse SME review |
| **Transparency/explainability** | Stakeholders should know when an artifact (schema, documentation, DDL) was AI-drafted | Maintain provenance/audit trail — tag AI-generated artifacts as "draft, AI-assisted, pending review" until human sign-off |
| **Accountability** | Someone human must be accountable for a deployed schema/data quality rule, not "the AI decided" | Formal review/approval gate before AI-drafted artifacts reach production — this is a process control, not a technology control |
| **Intellectual property / data leakage** | Sending proprietary schema/business logic to a third-party LLM API may raise IP or contractual concerns | Use enterprise-tier API agreements with no-training-on-your-data guarantees; prefer private/VPC-hosted deployments for sensitive engagements; know your client's specific data handling contract |
| **Environmental/cost considerations** | Excessive, unnecessary LLM calls (e.g., re-embedding an entire catalog on every minor change) have real compute cost | Design efficient pipelines — incremental re-embedding, appropriate model sizing (don't use the largest/most expensive model for a task a smaller one handles fine) |

## 6.3 Hallucination Risk in Data/Schema Contexts

This deserves dedicated treatment because it is the single most concrete, high-stakes risk in this role's use of GenAI, and it is very likely to come up as a scenario question.

### 6.3.1 What hallucination looks like specifically in schema work

| Hallucination Type | Example | Why it's dangerous |
|---|---|---|
| **Fabricated columns** | LLM documents a `CUSTOMER` table and includes a `loyalty_tier` column that doesn't actually exist in the DDL provided | If published as documentation, downstream developers/analysts may write code assuming a column that isn't real |
| **Fabricated relationships** | LLM infers a foreign key relationship between two tables that share a similarly-named column but aren't actually related | Could lead to incorrect joins in generated SQL, silently producing wrong query results |
| **Plausible-but-wrong business rules** | LLM asserts "status codes are A/I/D" when the real enumeration is different, because that's a common pattern it's seen elsewhere | Generates incorrect `CHECK` constraints or DQ rules |
| **Confident misclassification** | LLM confidently labels a column "Not PII" when it actually contains indirectly identifying information | Compliance/legal exposure if trusted without review |
| **Silent scope invention** | Asked to "document this schema," the model documents tables not in scope, or omits tables that were provided, without flagging the discrepancy | Creates a false sense of completeness |

### 6.3.2 Mitigation strategies (this is the part interviewers most want to hear)

1. **Grounding**: always provide the actual source-of-truth material (DDL, `information_schema`, validated requirements) rather than relying on the model's parametric knowledge. This is the single highest-leverage mitigation and connects directly to Chapters 2 and 4.
2. **Explicit "don't invent" instructions**: prompt-level negative constraints ("only reference columns present in the provided DDL; if information is missing, say so explicitly") measurably reduce fabrication.
3. **Programmatic validation layers**: after generation, run automated checks — e.g., parse the LLM's output and verify every column/table name mentioned actually exists in the source schema before the output is shown to a user or persisted anywhere. This is a genuinely buildable, valuable piece of engineering (a simple regex/AST check against the real catalog) and a great thing to describe in an interview as something you'd actually implement.
4. **Structured output + schema validation**: constrain output format (Chapter 2) so it's mechanically checkable rather than free text that's harder to audit.
5. **Human-in-the-loop review gates**: no AI-drafted schema element, DDL, or DQ rule reaches production without a named human reviewer's sign-off — a process control, not just a technical one.
6. **Citations/source attribution**: for RAG-based systems (Chapter 4), require the model to cite which retrieved chunk supports each claim, so a reviewer can spot-check quickly rather than re-deriving everything from scratch.
7. **Lower temperature for factual/schema tasks**: reduces (but does not eliminate) variance and speculative completions (Chapter 1).
8. **Confidence/uncertainty framing in prompts**: explicitly instruct the model to distinguish "stated in source" from "inferred" from "uncertain," so reviewers know where to focus scrutiny.

## 6.4 Data Privacy Considerations When Using LLMs on Enterprise Data

| Consideration | Detail |
|---|---|
| **What data leaves your network** | Public API calls to hosted LLMs (OpenAI, Anthropic, Google) send prompt content to the vendor's servers. Even with no-training-on-your-data agreements, data still transits and is processed externally. |
| **Enterprise/private deployment options** | Cloud-provider "private" offerings (e.g., Azure OpenAI Service, AWS Bedrock, Google Vertex AI) typically offer contractual and network-level guarantees (VPC endpoints, no data retention/training) more aligned with enterprise compliance needs than consumer-facing endpoints. |
| **Self-hosted/open-weight models** | Open-weight models (e.g., Llama family) can be deployed entirely within a client's own infrastructure, so no data leaves the network at all — the strongest option for the most sensitive data residency requirements, at the cost of self-managing infrastructure and typically trading away some frontier-model capability. |
| **PII/sensitive data minimization** | Even when using an approved enterprise LLM channel, avoid sending raw sensitive values (actual customer PII, real account numbers) when only structure/metadata is needed — e.g., send column names and data types for documentation tasks, not actual row-level sensitive data, unless the specific task genuinely requires it and is authorized. |
| **Contractual/regulatory context** | Different clients (banking, healthcare, government) have different regulatory regimes (e.g., data residency laws, HIPAA, financial services regulation) that determine which of the above options are even permissible — this is exactly the kind of client-specific due diligence a consulting engagement requires before any GenAI tool is used on real client data. |
| **Prompt/output logging** | Be aware that many enterprise LLM gateways log prompts and completions for audit/monitoring purposes — treat those logs as sensitive artifacts subject to the same access controls as the underlying data. |

**Interview framing**: you're not expected to be a privacy lawyer, but you should be able to say, credibly: *"Before using any LLM on client schema or data, I'd confirm which deployment tier we're authorized to use — public API, enterprise/private cloud endpoint, or self-hosted — based on the client's data classification and contractual terms, and I'd default to sending only the metadata necessary for the task rather than raw sensitive data, even on an approved channel."*

## 6.5 Evaluating LLM Output Quality for Data Modeling Tasks

A practical, tiered evaluation approach:

| Tier | What it checks | Example for schema/DDL output | Automatable? |
|---|---|---|---|
| **Syntactic validity** | Does the output parse/compile? | Does the generated DDL actually execute without error against the target platform? | Yes — fully automatable |
| **Structural/schema conformance** | Does structured output match the expected schema/contract? | Does the JSON entity extraction match the required schema (Chapter 2)? | Yes — via `jsonschema` or similar |
| **Grounding fidelity** | Does every claim/element trace back to the actual source material? | Does every column mentioned in generated documentation actually exist in the source DDL? | Largely automatable (name-matching against source catalog) |
| **Business rule correctness** | Are constraints and rules an accurate reflection of actual business requirements? | Is the `CHECK` constraint's enumerated list actually complete and correct per the business? | Requires human/SME review |
| **Modeling quality** | Does it reflect sound normalization/dimensional design judgment? | Is the M:N relationship correctly resolved with a junction table, with relationship attributes placed correctly (Chapter 5)? | Requires human review (modeling expertise) |
| **Style/convention adherence** | Does it match house naming standards, formatting conventions? | snake_case, `_id` suffixes, required audit columns present | Partially automatable (linting rules) |

**Key point for interviews**: the first three tiers (syntax, structure, grounding) are genuinely automatable and should be built into any production GenAI-assisted data modeling workflow as a fast, cheap first-pass filter. The last three tiers (business correctness, modeling quality, house style) still require human review — and that division is exactly the right way to scale GenAI-assisted data modeling responsibly: automate what's mechanically checkable, route everything else to a qualified human.

## 6.6 Putting It Together: A Governance Checklist for GenAI in Data Modeling Work

A concrete artifact you could describe building or contributing to:

1. Source-of-truth policy: what counts as authoritative input for grounding (approved catalog export, not ad hoc notes).
2. Approved deployment tier per client/engagement (public API vs. enterprise private endpoint vs. self-hosted), based on data classification.
3. Standard system prompts / prompt templates version-controlled like code, with negative constraints against fabrication baked in.
4. Automated validation layer: schema/structure conformance + grounding fidelity checks before any AI output is surfaced.
5. Mandatory human review/sign-off gate before AI-drafted schema elements, DDL, or DQ rules reach production.
6. Provenance tagging: AI-assisted artifacts marked as such until reviewed and approved.
7. Periodic evaluation: sample AI outputs against known-good gold standards to monitor drift/quality over time.

## 6.7 Key Interview Talking Points

- Have the **decision framework (6.1)** ready to apply live to a hypothetical the interviewer invents on the spot — practice narrating it out loud, not just recognizing it on the page.
- The **hallucination mitigation list (6.3.2)** is your single most reusable interview asset in this whole lesson — you can adapt it to almost any "how would you ensure quality/safety" question across the entire interview, not just GenAI-specific ones.
- On privacy, show that you know **the right question to ask is "which deployment tier are we authorized to use for this client's data classification,"** not a vague "we'd be careful with the data" — specificity here signals real experience.
- Close strong by tying governance back to business value: **"None of this is about being anti-AI — it's about making GenAI adoption durable and trusted enough that the organization actually keeps using it, instead of one bad hallucinated schema eroding confidence and killing the initiative."** This kind of framing signals consulting-appropriate business judgment, not just technical knowledge.
- If asked to summarize the whole lesson in one line: *"GenAI is now core tooling for a Data Modeler — it accelerates drafting of models, DDL, documentation, and test data, and it depends on well-modeled metadata to work well (via embeddings and RAG) — but every output needs grounding, validation, and human sign-off before it touches production, especially given the hallucination and privacy risks specific to schema and enterprise data work."*

## 6.8 Likely Interview Questions & Model Answers

**Q1: How do you decide between prompt engineering, RAG, and fine-tuning for a given GenAI use case?**
> I start by asking whether the task needs new factual knowledge the base model doesn't have — like our specific schema or current catalog. If not, good prompting alone, with few-shot examples and structured output constraints, is usually sufficient. If it does need new knowledge, I check whether that knowledge is large or changes often — if so, RAG is the right fit because you can update the retrieval index without retraining anything. I only consider fine-tuning when the actual goal is changing the model's behavior, tone, or output consistency at scale — not adding facts — and even then I'd usually push hard on prompting and output validation first, since fine-tuning carries real ongoing maintenance cost as your data and requirements evolve.

**Q2: What's the biggest risk of using GenAI in schema and data modeling work, and how do you mitigate it?**
> Hallucination — the model generating a confident but fabricated column, relationship, or business rule. In a schema context that's especially dangerous because it can look completely plausible; a fabricated `loyalty_tier` column reads just as naturally as a real one. I mitigate it primarily through grounding — always feeding the model the actual DDL or catalog metadata rather than letting it rely on general knowledge — combined with explicit "don't invent" instructions in the prompt, a programmatic validation layer that checks every column or table name in the output actually exists in the source schema, and a mandatory human review gate before anything reaches production.

**Q3: How would you handle a client that's very sensitive about their data being sent to a third-party LLM API?**
> First I'd clarify their actual data classification and regulatory requirements, since that determines which deployment options are even on the table. If a private enterprise endpoint — like Azure OpenAI or a VPC-hosted offering — meets their contractual and compliance requirements, that's usually the pragmatic middle ground, since it gets you frontier-model quality with stronger data handling guarantees than a public consumer API. If their requirements are stricter than that, an open-weight model like Llama deployed entirely within their own infrastructure is the strongest option, accepting some tradeoff in raw capability for full data control. I'd also default to minimizing what's actually sent — metadata and structure rather than raw sensitive values — regardless of which channel we're authorized to use.

**Q4: Describe how you'd build an automated quality check for AI-generated DDL before it's trusted.**
> I'd build a tiered check. First, syntactic validity — actually attempt to execute or at least parse the DDL against the target platform's grammar and catch failures immediately. Second, grounding fidelity — verify every table and column referenced traces back to something actually present in the approved source requirements or existing schema, catching fabricated elements. Third, constraint completeness — check that expected constraint types implied by the requirements, like NOT NULL or CHECK constraints for enumerated values, are actually present. Anything that passes those automated checks still goes to a human reviewer for business-rule correctness and modeling quality — normalization, cardinality, naming convention adherence — since those genuinely require domain judgment that isn't mechanically checkable.

**Q5: What does "human-in-the-loop" mean in practice for a GenAI-assisted data modeling workflow, and why not just automate fully?**
> In practice it means no AI-drafted schema element, generated DDL, or proposed data quality rule is treated as final or deployed to production without a named human reviewer signing off on it — the AI's output is explicitly treated as a draft, tagged as such, until that review happens. I wouldn't automate fully because several categories of judgment genuinely require domain expertise the model doesn't reliably have — like whether a proposed 50% discount threshold is anomalous or normal given a legitimate seasonal clearance event. Full automation there risks either false-positive noise or, worse, silently accepting an incorrect business rule into a production data quality pipeline.

**Q6: How would you explain the tradeoff between RAG and fine-tuning to a client who's asking "why can't we just fine-tune a model on all our documentation"?**
> I'd explain that fine-tuning bakes knowledge into the model's weights at a point in time, so every time documentation changes — which for an active data catalog is constantly — you'd need to retrain, which is slow and expensive to do continuously. RAG instead retrieves the current, relevant documentation at the moment of the question, so updating the knowledge is as simple as re-indexing changed content, with no retraining involved, and it also grounds answers in retrievable, citable source material, which reduces hallucination risk more reliably than fine-tuning does. Fine-tuning is genuinely the right tool when you need to change how the model behaves or formats output consistently, but for "answer questions about our current documentation," RAG is almost always the better fit.

**Q7: What's the difference between a retrieval failure and a model simply hallucinating, and does your mitigation strategy differ?**
> A retrieval failure means the wrong or irrelevant source material was fetched in the first place — so even a perfectly honest model is working from the wrong context. A hallucination, in the strict sense, is the model fabricating something not supported by the context it was actually given, even correct context. The mitigations differ: retrieval failures are fixed by improving chunking, embedding quality, or metadata filtering, while hallucination given correct context is fixed by prompt-level grounding instructions, lower temperature, structured output constraints, and post-generation validation against the source. In practice I check both — did we retrieve the right thing, and did the model actually stick to what we gave it — because a good validation layer that checks output against source material catches both categories.

**Q8: How would you pitch the value of GenAI in data modeling to a skeptical stakeholder worried about accuracy risk?**
> I'd acknowledge the risk directly rather than downplay it — GenAI can hallucinate columns or relationships that don't exist, and that's a real risk in schema work. Then I'd explain the guardrails that make it safe to adopt anyway: everything is grounded in actual source material, structured output is validated programmatically before anyone sees it, and nothing reaches production without human review and sign-off. Framed that way, GenAI isn't replacing the modeler's judgment or the governance process — it's removing the blank-page problem and repetitive drafting work, so the human's time goes toward reviewing and refining instead of typing out documentation and boilerplate DDL from scratch. That's a much easier sell than asking someone to simply "trust the AI."

---
**Previous:** [Chapter 5 — GenAI for Data Modeling Workflows](./05-genai-for-data-modeling-workflows.md) | **Back to:** [Lesson README](./README.md)
