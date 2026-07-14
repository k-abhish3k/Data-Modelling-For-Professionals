# Chapter 7: Mock Interview and Final Preparation Checklist

## 7.1 How to use this mock interview

This is a full ~45-minute panel interview script for the Accenture Data Modeler role, structured the way this JD's mix of technical depth and leadership responsibility is typically screened: two interviewers (a Technical Lead / Architect, and a Delivery Manager focused on stakeholder/leadership fit), one candidate (you). Read it once for structure, then run it again out loud — ideally with someone else reading the interviewer parts — covering the answer text with your hand and only revealing it after you've attempted your own answer. The "ideal candidate responses" are deliberately built from the frameworks in Chapters 1–6; notice how they reuse the same 2-3 stories from different angles rather than needing a dozen unique anecdotes.

---

## 7.2 Full Script

### Part 1: Introduction and Experience Overview (5 minutes)

**Interviewer (Delivery Manager):** "Thanks for joining us today. To start, can you walk us through your background and how it's prepared you for this Data Modeler role?"

**Ideal candidate response:** "I have [X] years of experience in data modeling across [relational, dimensional, and NoSQL contexts], with the last [Y] years increasingly focused on leading modeling efforts rather than just executing them — owning design decisions, working directly with business stakeholders to translate requirements into models, and mentoring junior modelers. Over the last [Z] years I've also built hands-on depth in Generative AI applied to data work specifically — things like using LLMs to accelerate metadata documentation and building RAG-based search over data catalogs — which I know is a specific must-have for this role. I'm particularly drawn to this position because it explicitly combines deep technical modeling work with SME-level ownership and cross-team leadership, which is the direction my career has been moving toward."

*Coaching note: keep this to 90 seconds. Name specific technologies/platforms relevant to the JD (cloud data warehouse, whichever you have), and land explicitly on the GenAI must-have skill early — don't make them dig for it.*

---

### Part 2: Technical Deep Dive (10 minutes)

**Interviewer (Technical Lead):** "Let's get into some technical depth. Can you explain the difference between a Kimball-style dimensional model and a Data Vault model, and when you'd choose one over the other?"

**Ideal candidate response:** *(See Chapter 6, B7 for the core content.)* "Kimball dimensional modeling organizes data into facts and dimensions optimized for direct business-user query performance and usability. Data Vault decomposes into Hubs, Links, and Satellites, optimized for auditability and resilience to source system change, at the cost of more complex queries. In practice, I've used them together — Data Vault as a durable, auditable integration layer close to source systems, with a Kimball star schema built on top specifically for BI consumption. I'd lean toward Data Vault-first when the business has strong audit/history requirements and volatile source systems, and go straight to Kimball when the primary need is fast, clean reporting over relatively stable sources."

**Interviewer:** "Good. Now, walk me through how you'd approach designing a fact table's grain when stakeholders haven't been explicit about it."

**Ideal candidate response:** *(Draws on Chapter 2 elicitation technique + Chapter 6 B2.)* "I'd never assume grain from a requirements document alone — I'd ask directly, 'what's the lowest level of detail you ever need to see this at,' and I'd ask for an example of a report or spreadsheet they currently use, because that reveals their actual mental model of grain even if they can't articulate it in modeling terms. If ambiguity remains, I'll document my working assumption explicitly in a decision log so it's visible and revisitable, rather than silently picking one and finding out it's wrong after implementation — that's exactly the situation I described in [reference your Case Study 1 grain story from Chapter 4/5]."

**Interviewer:** "How do you handle Slowly Changing Dimensions, and how do you decide which type to use for a given attribute?"

**Ideal candidate response:** *(Chapter 6 B3.)* "It comes down to a business question: does anyone need to see what this looked like in the past? If not, Type 1 overwrite is simplest and cheapest. If yes, Type 2 with effective/expiry dates and a current-flag preserves full history — that's the default I reach for whenever a stakeholder describes needing point-in-time accuracy, even if they don't use the words 'history' or 'SCD.' Type 3 I use rarely, only when there's a bounded need to compare exactly one prior value to the current one."

**Interviewer:** "Tell me about a data quality issue you've had to design around, not just detect."
**Ideal candidate response:** References the currency code / go-live example from Chapter 5, Q9, tying it to the DQ dimensions from Chapter 6 C1.

---

### Part 3: Generative AI Proficiency Check (8 minutes)

**Interviewer (Technical Lead):** "This role lists Generative AI as a must-have skill with a 5-year minimum. Tell me concretely how you've applied GenAI in a data modeling context — not just that you've used ChatGPT."

**Ideal candidate response:** *(Chapter 6 D5 + Chapter 4 Case Study 2.)* "The most substantial example is building a GenAI-assisted metadata catalog with RAG search for a client with 400+ undocumented tables. I modeled the metadata schema first — tables, columns, business glossary, lineage — then used an LLM to draft missing business definitions from column names and sample values, with every AI-drafted definition routed through mandatory data steward approval before it became searchable. The RAG layer then answered natural-language questions grounded only in verified metadata, always citing the source table so users could verify rather than blindly trust it. I've also used LLMs more tactically — generating first-draft SQL for edge-case load logic that I then reviewed against our documented grain and key decisions, and summarizing lengthy legacy requirements docs before stakeholder workshops."

**Interviewer:** "How do you make sure GenAI output doesn't introduce errors into a data model, especially in a regulated environment?"

**Ideal candidate response:** *(Chapter 6 D4 and D7.)* "I treat every GenAI output as an unverified first draft — the same discipline I'd apply to a junior teammate's work product. Concretely: nothing AI-generated becomes 'authoritative' metadata or is used to auto-merge records without an explicit human approval gate, especially for anything with compliance consequence like billing-entity merges. I also make the AI's involvement visible — a 'pending review' badge, a cited source — so consumers can calibrate their trust rather than assuming everything in the system is equally verified."

**Interviewer:** "What's a limitation of RAG that people often don't anticipate?"

**Ideal candidate response:** *(Chapter 6 D2/D6.)* "RAG is only as good as the underlying knowledge base — if the metadata you're retrieving from is itself inconsistent or ungoverned, RAG just retrieves and confidently repeats that inconsistency faster than a human search would have. That's why in the catalog project I insisted on building and governing the metadata model *before* adding the RAG layer, not the other way around. Retrieval quality also degrades if chunking or embedding choices don't match how users actually phrase questions, so it needs real user-query testing, not just technical validation."

---

### Part 4: Whiteboard-Style Data Modeling Exercise (12 minutes)

**Interviewer (Technical Lead):** "Let's do a design exercise together. Imagine we're building a data model for a subscription billing system — customers subscribe to plans, plans have prices that can change over time, customers can upgrade/downgrade, and we need to support prorated billing and usage-based add-ons. Talk me through how you'd approach designing this, thinking out loud."

*This is intentionally the same exercise as Notebook 02 in this lesson. Practice narrating your thinking exactly like the ideal response below — pacing, structure, and the habit of asking a clarifying question before diving into DDL are as important as the schema itself.*

**Ideal candidate response (talk-through structure):**

1. *"Before I draw anything, a quick clarifying question: when a customer upgrades mid-cycle, do we need to preserve the history of what plan they were on and when, or only the current plan?"* (Simulating stakeholder elicitation — always ask this before designing SCD behavior.)
2. *"Assuming we need history — I'd start with the core entities: `customer`, `plan` (with a `plan_price` history table since prices change over time — this is a classic Type 2 pattern), `subscription` (linking a customer to a plan over a specific time range, since a customer can have sequential subscriptions), and `subscription_event` to capture upgrade/downgrade/cancel events explicitly rather than only inferring them from subscription date ranges."*
3. *"For billing, I'd model `invoice` and `invoice_line_item` at line-item grain, because proration and usage-based add-ons both need line-level detail — a single invoice might have a base plan line, a proration adjustment line, and one or more usage add-on lines."*
4. *"For usage-based add-ons, I'd add a `usage_event` fact table capturing raw usage (e.g., API calls, storage-GB-hours) at a fine grain, aggregated into invoice line items at billing time — keeping the raw events separate from the billing artifact protects us if the pricing/proration logic changes and we need to recompute."*
5. *"I'd flag two things I'd want to validate with stakeholders before finalizing: how far back proration needs to be recalculable (affects whether we need full historical price snapshots or just current), and whether refunds/credits need their own entity or can be modeled as negative invoice lines."*

*(Full worked SQLite implementation of this exact exercise, plus sample queries, is in `02-whiteboard_exercise_practice.ipynb`.)*

---

### Part 5: Behavioral / Leadership Round (7 minutes)

**Interviewer (Delivery Manager):** "This role expects you to act as an SME responsible for team decisions, and to mentor junior team members. Give me an example of leading a team through a decision you owned."

**Ideal candidate response:** Uses the order-grain story from Chapter 5, Q1.

**Interviewer:** "Tell me about resolving a disagreement between two stakeholder groups."

**Ideal candidate response:** Uses the Customer 360 finance-vs-marketing story from Chapter 5, Q2 / Chapter 4, Case Study 3.

**Interviewer:** "How do you approach mentoring someone more junior than you?"

**Ideal candidate response:** Uses the SCD mentoring story from Chapter 5, Q3.

---

### Part 6: Candidate Questions for the Interviewer (3 minutes)

Always come with genuine, specific questions — it signals engagement and lets you evaluate fit too. Good questions for this specific role:

- "What does the current data landscape look like in terms of how many domains or business units this modeling work spans — is this a single centralized team or closer to a data mesh structure?"
- "How is Generative AI currently being used on this account, and is there an existing pattern/tooling I'd be building on, or would I be helping establish that from scratch?"
- "What does success look like for this role at the 6-month and 12-month mark?"
- "How are data modeling decisions currently documented and governed across teams — is there an existing decision log or ADR practice I'd plug into?"
- "What's the biggest current friction point between the technical and business stakeholders on this account that you'd want this role to help resolve?"

Avoid asking about compensation, benefits, or WFH policy in this round — save those for HR/recruiter conversations.

---

## 7.3 Final Preparation Checklist

### Day-before checklist

- [ ] Re-read Chapters 1–3 once, out loud, focusing on your own phrasing rather than the templates.
- [ ] Rehearse all 3 case studies from Chapter 4 out loud, timed to under 2 minutes each.
- [ ] Rehearse at least 6 of the 10 STAR stories from Chapter 5 out loud without reading — confirm you can hit Situation/Task/Action/Result crisply.
- [ ] Do one full pass of Chapter 6's technical Q&A bank; flag any category where you hesitated and re-review just that section.
- [ ] Run through the mock interview script in Chapter 7 once, ideally with a friend or colleague playing the interviewer.
- [ ] Run `01-case_study_walkthrough.ipynb` and `02-whiteboard_exercise_practice.ipynb` yourself, end to end, so the schema decisions are muscle memory.
- [ ] Prepare 3–5 tailored questions for the interviewer (see 7.2 Part 6) — customize at least one to the specific client/account if you know it.
- [ ] Confirm interview logistics: time, time zone, format (video link or in-person address in Chennai), and who's on the panel if known.
- [ ] Prepare your own concise 90-second introduction and say it out loud at least twice.
- [ ] Get a full night's sleep — do not cram past a reasonable hour.

### Day-of checklist

- [ ] Review this chapter's mock interview script one final time, skimming rather than deep-reading.
- [ ] Re-read your 3 case study STAR summaries and your 90-second intro one last time.
- [ ] Test your video/audio setup (or confirm commute time and route) at least 30 minutes before the interview.
- [ ] Have a notepad and pen ready for the whiteboard-style exercise, plus a glass of water nearby.
- [ ] Have your own clarifying questions ready to ask *before* diving into any design exercise — don't start drawing until you've asked at least one scoping question, as modeled in Chapter 7.2 Part 4.
- [ ] Bring specific numbers/metrics from your real projects to mind (not memorized to the decimal, but roughly) so your STAR "Results" sound concrete rather than vague.
- [ ] Arrive (or log in) 5–10 minutes early, not more — excessive early arrival can create awkward waiting, but don't be late.
- [ ] Breathe, and remember: they already think you're a plausible fit or you wouldn't be in this room — the interview is a conversation to confirm and clarify, not an interrogation to survive.
