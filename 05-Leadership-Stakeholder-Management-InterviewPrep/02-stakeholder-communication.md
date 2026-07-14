# Chapter 2: Stakeholder Communication & Requirements Elicitation

## 2.1 Why this is a modeling skill, not a "soft skill" side-quest

The JD states: *"Facilitate communication between technical teams and business stakeholders to ensure alignment and clarity in data requirements."* Treat this literally — miscommunication between a business stakeholder and a technical team almost always shows up later as a modeling defect: wrong grain, missing attribute, an entity that conflates two business concepts because nobody asked "do you mean the same thing by 'customer' as the sales team does?" The data model is downstream of the conversation. If the conversation is bad, the model will be wrong no matter how technically sound the schema design is.

## 2.2 Translating business language into a data model

Business stakeholders speak in outcomes and processes ("I need to see revenue by region and product, and I need returns netted out"). Your job is to convert that into modeling primitives without losing meaning:

| Business statement | Modeling translation |
|---|---|
| "I need to see revenue by region and product" | Candidate dimensions: `dim_region`, `dim_product`. Candidate fact: revenue, at a grain that supports both (likely order-line). |
| "...and I need returns netted out" | Signals either a `transaction_type` degenerate dimension on the same fact, or a separate `fact_returns` that nets against `fact_sales` in a semantic layer — a decision, not a given. |
| "A customer can have multiple accounts, but I think of them as one customer" | Signals a Customer 360 / MDM golden-record need (see Chapter 4, Case Study 3) — the business's mental model of "customer" is an entity resolution problem, not just a schema. |
| "I need last year's numbers to still show the old sales rep, even though he's since been reassigned" | A textbook Slowly Changing Dimension Type 2 requirement — the business rarely says "SCD Type 2," they describe the *symptom*. |

**The core discipline:** never let a stakeholder's exact words become a column name without first asking "what decision or report depends on this, and what does it mean when two records disagree?" Vague nouns ("customer," "active," "order") are where data models silently go wrong.

## 2.3 Requirements elicitation techniques

### Stakeholder interviews (1:1)
Best for: extracting tacit knowledge from a single subject-matter owner (e.g., the finance controller who knows exactly how revenue recognition works but has never written it down).
- Prepare targeted questions in advance; don't wing it — for a modeling interview specifically ask about grain ("what's the lowest level of detail you ever need to see this at?"), history ("do you need to see how this looked in the past, or only today's state?"), and exceptions ("what's a real example that broke the last report you had?").
- Ask for a real report or spreadsheet they currently use — it is a far more reliable requirements artifact than a verbal description, because it shows the actual grain, actual dimensions, and actual data quality issues (blank cells, manual overrides) they're already living with.

### Joint Application Design (JAD) / requirements workshops
Best for: reconciling multiple stakeholders' views in one room so contradictions surface immediately instead of after each group has been interviewed separately and everyone assumes their view is the shared one.
- Bring a strawman model (even a rough whiteboard ER diagram) — a blank page produces vague discussion, a strawman produces specific corrections, which are much faster to extract.
- Explicitly timebox topics and park unresolved debates ("parking lot") rather than letting one disagreement consume the workshop.
- Assign a scribe who is *not* the facilitator — running the room and capturing precise decisions simultaneously loses fidelity on both.

### Data discovery / profiling sessions
Best for: validating that what stakeholders *believe* about the data is actually true. Business assumptions and the real data frequently diverge (e.g., "email is always unique" — profiling shows 4% duplicate emails from account merges).
- Run profiling (nulls, cardinality, distinct value counts, referential integrity checks) on real source data before finalizing the model, not after.
- Bring profiling findings back to stakeholders as *questions*, not accusations: "I found 4% of customer records share an email address — is that expected (shared family accounts) or a data quality issue we should clean up?"

### Document/artifact review
Best for: fast-moving engagements where stakeholder time is scarce. Existing reports, source system schemas, and old requirements docs give a first-pass model that you then validate faster in a shorter interview or workshop, rather than starting from zero.

## 2.4 Facilitating alignment between technical teams and business

Technical teams and business stakeholders often talk past each other because they're optimizing for different things: business wants correctness and speed of insight; engineering wants maintainability and performance. Your job as the translator:

- **Reflect business language back as model language, and check it.** "So when you say 'active customer,' you mean someone who purchased in the last 90 days, not someone who just has an open account — is that right?" This single habit prevents more modeling defects than any technical review.
- **Reflect technical constraints back as business trade-offs, not jargon.** Instead of "we can't do real-time CDC on this legacy mainframe," say "we can refresh this data every 4 hours instead of instantly — does that still support the decisions you're making with it?" Let the business make the trade-off call on their own terms.
- **Maintain a shared glossary.** A living business glossary (ties directly into Lesson 3's data governance/metadata content) that defines terms like "customer," "active," "revenue" once, in business language, mapped to their model representation, prevents the same argument from recurring every quarter.

## 2.5 Handling conflicting stakeholder requirements

Conflicting requirements are not a failure state — they're the default state in any organization with more than one department, and resolving them is a core SME responsibility (Chapter 4's third case study is a full worked example: finance vs. marketing on Customer 360). A repeatable resolution framework:

1. **Separate the stated position from the underlying need.** Finance says "I need one row per legal entity." Marketing says "I need one row per household." These sound incompatible, but the underlying needs (accurate billing vs. accurate targeting) are both legitimate and can often be served by different *views* over a shared, more granular golden model.
2. **Find the lowest common grain that serves both.** Usually there is a finer-grained entity (e.g., an individual, deduplicated "party" or "account") from which both the finance view and the marketing view can be derived, rather than trying to force one single flat table to satisfy both.
3. **Make the trade-off visible and let the business own it when technical compromise is unavoidable.** If truly no model can serve both without compromise, lay out the two (or three) options with concrete consequences and ask the business owners to jointly decide — don't silently pick a side, because that erodes trust with whichever side you didn't pick.
4. **Use data, not opinion, to break ties.** Where possible, bring profiling evidence ("70% of accounts already resolve to a single household with high confidence") to make the disagreement about facts rather than preferences.
5. **Document the resolution and revisit it on a cadence.** Org needs change; a resolution that worked at 50,000 customers may not work at 5 million — put a review trigger in place.

## Key Interview Talking Points

- Have a specific example of turning a vague stakeholder statement ("I need to see our best customers") into a precise modeling requirement (grain, time window, definition of "best") through direct questioning.
- Be ready to name the elicitation techniques you've actually used (interviews, workshops, profiling, artifact review) and *when* you chose one over another — interviewers value judgment about technique selection, not just technique awareness.
- Have one story about catching a business assumption that data profiling proved wrong, and how you handled that conversation diplomatically.
- Be ready to describe your process for resolving conflicting requirements between two departments — this maps directly to the JD phrase "facilitate communication... to ensure alignment."
- Mention GenAI as an elicitation accelerant where appropriate: e.g., using an LLM to draft interview question banks tailored to a domain, to summarize lengthy legacy requirements documents before a workshop, or to generate a first-draft glossary from meeting transcripts for stakeholders to correct — always framed as augmenting your judgment, never replacing stakeholder validation.

## Q&A

**Q1: Walk me through how you'd gather requirements for a new data model from stakeholders who don't speak "data."**
A: I start by asking for artifacts they already use — a report, spreadsheet, or dashboard — because it shows their actual mental model of grain and dimensions without requiring them to learn modeling vocabulary. Then I run a structured interview asking about the lowest level of detail they need, whether history matters, and for a real example that broke a past report. I translate their answers into a strawman model and bring it back to them in a workshop for correction rather than asking them to validate abstract concepts cold.

**Q2: How do you handle a stakeholder who insists on a requirement that you know will cause modeling or performance problems?**
A: I separate their stated requirement from the underlying business need — often the literal ask ("give me a single flat table with everything") is a proxy for a real need ("I don't want to write joins"), which can be solved differently, e.g., a curated reporting view or semantic layer on top of a well-normalized model. If the underlying need genuinely requires the problematic approach, I lay out the concrete cost (performance, maintenance, data quality risk) in business terms and let them make an informed trade-off rather than unilaterally overriding them or silently complying.

**Q3: Describe a time data profiling revealed that a business assumption was wrong. How did you communicate that?**
A: I profiled a "customer email" field a stakeholder assumed was unique and found meaningful duplication from shared family accounts. I brought it to them as a question, not a correction — "is this expected or a data quality issue?" — with the actual numbers, which let them recognize the pattern themselves and make an informed call on whether to model it as a genuine one-to-many relationship rather than forcing uniqueness.

**Q4: Two departments want contradictory things from the same data model. How do you resolve it?**
A: I look for the finer grain that both needs can be derived from rather than treating it as a binary choice — usually the apparent conflict is really "the same underlying entity, viewed at two different levels of aggregation." If a genuine trade-off remains after that, I present the concrete consequences of each option to both stakeholder groups jointly and let them co-own the decision, so neither side feels overridden by IT.

**Q5: How do you keep technical and business teams aligned throughout a long-running data modeling engagement, not just at kickoff?**
A: I maintain a living business glossary that ties business terms to their model representation, so the same definitional argument doesn't resurface every sprint, and I run periodic short review sessions (not just a single upfront requirements phase) so the model can absorb business changes incrementally instead of drifting silently out of sync until a painful reconciliation.

**Q6: What's the biggest mistake you've seen in requirements gathering for data models, and how do you avoid it?**
A: The biggest mistake is taking a stakeholder's exact words and turning them directly into column names or table structures without probing what they mean — words like "active," "customer," or "current" hide assumptions that differ between departments. I avoid it by explicitly reflecting definitions back for confirmation before they're encoded into the model, and by validating with real data profiling wherever the definition affects join keys or grain.
