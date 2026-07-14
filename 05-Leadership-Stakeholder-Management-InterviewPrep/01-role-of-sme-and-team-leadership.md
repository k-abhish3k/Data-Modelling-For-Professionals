# Chapter 1: The Role of the SME and Team Leadership

## 1.1 What "SME" actually means in this job description

The job description says: *"Expected to be an SME, collaborate and manage the team to perform. Responsible for team decisions."* It is easy to read "SME" (Subject Matter Expert) as simply "the person who knows the most about data modeling." That's necessary but not sufficient. In an Accenture delivery context, SME carries three additional, very concrete expectations:

1. **You are a decision owner, not just a decision contributor.** Junior and mid-level modelers propose options and escalate. An SME is expected to *make the call* — pick the grain of the fact table, decide whether an entity is Type 1 or Type 2 SCD, decide whether a Data Vault Satellite splits by rate-of-change — and stand behind that decision when a stakeholder pushes back six weeks later.
2. **Your scope is not your ticket.** "Provide solutions to problems for their immediate team and across multiple teams" means an SME is expected to notice when a data quality issue in the CRM team's ingestion pipeline is actually going to break the finance team's reporting model two sprints from now, and to raise it before it becomes an incident, even though it is not "your" Jira ticket.
3. **You plan for a business need that hasn't been stated yet.** "Lead efforts to ensure data models meet both current and future business needs through proactive planning and design" is the difference between a modeler who satisfies today's requirements document and an SME who asks "what happens to this schema when the business adds a second brand, a second currency, or a subscription pricing tier in 18 months?" and designs enough extensibility now to avoid a rebuild later — without over-engineering for hypotheticals that will never happen.

## 1.2 Decision ownership in practice

Decision ownership is a skill, not a personality trait, and it has a repeatable shape:

| Step | What an SME does | What a junior modeler does instead |
|---|---|---|
| Frame the decision | States the decision explicitly: "We need to decide the grain of the Orders fact — order line, or order header." | Waits for someone else to notice the ambiguity. |
| Surface the trade-offs | Lists 2–3 options with concrete consequences (storage, join complexity, reporting flexibility) in business language. | Picks one option silently, or lists every possible option with no recommendation. |
| Make a recommendation | "I recommend order-line grain because promotions and returns are line-level and finance needs line-level margin." | Presents options and asks the room to vote without a point of view. |
| Own the consequence | If the decision turns out to be wrong, revisits it openly, explains why the new information changes the calculus, and re-decides — without deflecting blame. | Treats a wrong decision as someone else's fault ("the requirements changed on me"). |
| Document it | Writes the decision and rationale into a model decision log or ADR (Architecture Decision Record) so it survives staff turnover. | Keeps the rationale in their head or in a Slack thread that gets deleted. |

**Interview-relevant point:** interviewers specifically probe for step 3 (making a recommendation) and step 4 (owning consequences). A candidate who only ever "facilitated a discussion" without a documented point of view reads as a coordinator, not an SME.

## 1.3 Providing solutions across multiple teams

At the SME level you will regularly be pulled into problems that are not squarely "data modeling" — a downstream BI team's dashboard numbers don't reconcile, a data engineering team's pipeline is timing out, a security team is asking whether PII is properly masked in a staging schema. The behavior that separates an SME from a specialist is **triage discipline**:

1. **Diagnose before you design.** Is this actually a modeling problem (wrong grain, missing surrogate key, ambiguous relationship cardinality), a data quality problem (duplicate source records, late-arriving dimensions), or a pipeline/orchestration problem? Misdiagnosing wastes everyone's time.
2. **Solve at the right altitude.** A quick workaround (a `COALESCE` and a caveat in the dashboard footnote) might be right for a P1 incident today; a schema change (adding a proper `is_current` flag and effective-dating) is right for the underlying fix. State both, and be explicit about which one you're doing and why.
3. **Hand off cleanly.** If the root cause belongs to another team (e.g., a source system emitting duplicate primary keys), don't just report it — bring a proposed fix, and offer to pair with their engineer to validate it lands correctly in the model.
4. **Close the loop.** Cross-team fixes fail organizationally more often than technically, because nobody confirms the fix actually resolved the original symptom. An SME follows up.

## 1.4 Proactive, future-proof design without over-engineering

"Lead efforts to ensure data models meet both current and future business needs" is a direct instruction to avoid two failure modes:

- **Under-designing**: modeling only the literal fields in today's requirements doc, producing a schema that needs a breaking migration the moment the business adds a new product line, region, or channel.
- **Over-designing**: building an infinitely generic EAV (entity-attribute-value) or "just in case" schema with 40 unused extensibility columns that nobody can query efficiently and nobody understands.

The proactive-but-disciplined middle path an SME takes:

- Ask "what is the business likely to do in the next 12–24 months?" (new geography, new product, M&A, new channel) and design *seams* for that — nullable/extensible structures, conformed dimensions, surrogate keys instead of natural keys, bridge tables for anticipated many-to-many relationships — without building out entities that don't exist yet.
- Prefer patterns that are cheap to extend (adding a new dimension attribute, a new Satellite in Data Vault, a new fact table at a compatible grain) over patterns that are expensive to extend (a denormalized wide table with business logic baked into column names).
- Validate future-proofing assumptions with the business, not just the architect's imagination — this is where Chapter 2 (stakeholder communication) becomes directly relevant.

## Key Interview Talking Points

- Have one story ready where you **made a modeling decision and it was later challenged** — walk through how you defended it, or revised it, with data and stakeholder input rather than authority alone.
- Have one story ready where you **solved a problem outside your immediate team's remit** — this directly answers "provide solutions... across multiple teams."
- Be able to describe your **personal framework for evaluating a modeling trade-off** (e.g., "I weigh query performance, storage cost, change frequency, and stakeholder query patterns before I choose grain or normalization level") — interviewers want a repeatable method, not a one-off anecdote.
- Be ready to explain a time you designed for **future scale/change** and how you avoided over-engineering — this shows judgment, which is what "SME" really means at the decision level.
- Mention Generative AI as a tool you use *in service of* these responsibilities (e.g., using an LLM to draft a first-pass ER diagram from a requirements doc, or to generate documentation for a legacy schema so a junior teammate can onboard faster) — not as a novelty, but as an SME's force multiplier.

## Q&A

**Q1: How do you define "being an SME" beyond just having deep technical knowledge?**
A: Technical depth is the entry ticket, not the differentiator. Being an SME means I'm expected to make and own decisions others escalate to me, to notice and fix problems outside my immediate ticket when they threaten other teams, and to design today's model with next year's business changes in mind. It's a combination of judgment, accountability, and communication — not just knowing normalization rules or Kimball vs. Data Vault trade-offs.

**Q2: Describe a time you had to make a data modeling decision without complete information.**
A: I look for the smallest piece of missing information that would actually change the decision, get that from the fastest available source (a quick stakeholder call rather than a formal requirements cycle), and if it's still unavailable, I make a reversible, well-documented decision and flag the assumption explicitly so it's cheap to revisit. For example, when a source system's SLA for currency conversion timing was unclear, I modeled the fact table with a conformed date dimension and an explicit `fx_rate_asof_date` column rather than hard-coding an assumption, so the ambiguity became a queryable attribute instead of a hidden risk.

**Q3: How do you handle a situation where you're responsible for a team decision but the team disagrees with your call?**
A: I make sure disagreement happened *before* the decision, not after — I actively solicit dissent during the discussion so nobody is surprised by the outcome. Once the decision is made, I document the trade-offs considered and the reasoning, and I commit to revisiting it on a specific trigger (e.g., "if reporting query times exceed 5 seconds after go-live, we revisit the grain"), which turns "I disagree and was overruled" into "I disagree and we have an objective checkpoint."

**Q4: Give an example of solving a problem that wasn't technically your responsibility.**
A: In a previous engagement a downstream analytics team's dashboard numbers didn't reconcile with finance's monthly close. It wasn't my pipeline, but I recognized the symptom (duplicate fact rows from a re-processed batch) as a modeling/idempotency issue. I traced it, proposed a natural-key-based deduplication rule in the load pattern, and paired with the owning team's engineer to implement it, because leaving it unresolved would have eroded trust in every model I owned downstream of that data.

**Q5: How do you balance building for future business needs against the risk of over-engineering?**
A: I anchor future-proofing to concrete, business-stated trajectories — an announced new market, a roadmap item, a known seasonal pattern — rather than open-ended hypotheticals. I prefer cheap-to-extend patterns (surrogate keys, conformed dimensions, additive fact grains) over expensive general-purpose ones (EAV, mega denormalized tables), and I explicitly ask stakeholders to validate my 12–24 month assumptions rather than guessing alone.

**Q6: What does "leading proactive planning and design" look like day to day, not just in theory?**
A: Concretely: reviewing upcoming product/roadmap notes even when I'm not asked to, flagging modeling implications early (e.g., "if we're adding a loyalty tier next quarter, I want to add a nullable tier attribute now rather than migrate later"), and building a lightweight decision log so future-facing choices are visible and revisitable rather than tribal knowledge.

**Q7: How do you know when to escalate a decision versus make it yourself?**
A: I escalate when the decision has cross-team budget, compliance, or irreversible-migration implications beyond the modeling layer itself; I own it myself when the blast radius is contained to the model and its immediate consumers and I have enough context to defend it. The test I use: "if this is wrong, can we fix it in a sprint, or does it require a multi-team, multi-week remediation?" — the latter gets escalated even if I'm confident.
