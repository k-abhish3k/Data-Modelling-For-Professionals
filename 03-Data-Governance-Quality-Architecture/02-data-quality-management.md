# Chapter 2: Data Quality Management

## 2.1 Why data quality is a modeling concern, not just an ops concern

It's tempting to think of data quality as something that happens downstream — in an ETL job or a BI dashboard. In practice, the highest-leverage place to prevent bad data is **the model itself**: a well-designed model with the right keys, constraints, and domains rejects entire categories of quality problems before they ever occur. A Data Modeler who treats quality as "someone else's problem" is missing one of the biggest levers they actually control.

## 2.2 The six core dimensions of data quality

These six dimensions are the backbone of virtually every DQ framework (DAMA's is the most cited) and you should be able to define each with a crisp example on the spot.

| Dimension | Definition | Example of a violation | How a Data Modeler mitigates it |
|---|---|---|---|
| **Accuracy** | Data correctly reflects the real-world object or event it represents | A customer's address in the system is `123 Main St` but they moved two years ago | Not fully solvable by modeling alone, but supported by requiring authoritative sources, effective-dating, and validation against reference data (e.g., valid postal codes) |
| **Completeness** | All required data is present — no missing values where a value is expected | `email` is `NULL` for 15% of customer records that need email marketing | `NOT NULL` constraints on required attributes; mandatory vs. optional attribute design; default handling policy |
| **Consistency** | Data agrees with itself across records, tables, and systems | `order.customer_id = 42` but no row exists in `customer` with `id = 42`; or `country = 'USA'` in one table and `country = 'US'` in another | Foreign key constraints, conformed reference data/domains, shared code lists (Chapter 3) |
| **Timeliness** | Data is available and up to date within the window the business needs | A "current inventory" report is built from data refreshed only weekly, but the business needs daily | Effective-dated / SCD (slowly changing dimension) modeling, clear `as_of`/`last_updated` attributes, freshness SLAs tied to the model's grain |
| **Validity** | Data conforms to the required format, type, or range (syntactic correctness) | A `phone_number` field contains `"call me"` instead of a phone number; an `order_date` in the future | Data type constraints, check constraints, valid-value/domain lists, regex-validated formats |
| **Uniqueness** | No unwanted duplication of entities or facts | The same physical customer exists as three separate `customer_id` rows due to separate signups | Primary/unique key design, surrogate key + natural key/business key strategy, dedup logic and MDM (Chapter 3) |

> **Interview shorthand**: Accuracy = "is it *true*?" Completeness = "is anything *missing*?" Consistency = "does it *agree with itself*?" Timeliness = "is it *fresh enough*?" Validity = "is it in the *right shape*?" Uniqueness = "is it *duplicated*?"

Note the important distinction between **accuracy** and **validity**: a phone number `"555-0100"` can be perfectly *valid* (correct format) while being completely *inaccurate* (wrong number for that customer, or disconnected). Validity is checkable with a rule against the value itself; accuracy generally requires comparison against a trusted external source or ground truth — which is why accuracy is usually the hardest and most expensive dimension to fully guarantee.

## 2.3 Data profiling techniques

Profiling is the process of **examining data to understand its actual structure, content, and quality**, as opposed to what documentation *claims* it should be. It's almost always the first step of any data quality or modeling engagement — you profile before you model, and you profile again after to validate the model held.

| Profiling technique | What it tells you | Example finding |
|---|---|---|
| **Column statistics** | Min/max/mean/stddev, null count, distinct count | `order_amount` has a max of 9,999,999 — almost certainly a data entry error or unit mismatch |
| **Pattern/format analysis** | What format(s) values actually appear in | `phone` field contains a mix of `(555) 123-4567`, `555.123.4567`, and `5551234567` — three formats, no enforced standard |
| **Frequency distribution** | Most/least common values, cardinality | `country` has 47 distinct spellings of "United States" |
| **Cross-column dependency analysis** | Whether one column's values are functionally determined by another | Every row where `state = 'CA'` should have `country = 'USA'` — flags rows that violate this |
| **Referential/relationship profiling** | Whether foreign-key-like relationships actually hold in the data | 3% of `order.customer_id` values have no matching `customer.id` |
| **Uniqueness/duplicate profiling** | Whether a presumed key is actually unique | `email` was assumed unique but has 200 duplicate values |
| **Temporal profiling** | Distribution and gaps across time | `created_at` has a suspicious spike of records all timestamped exactly midnight Jan 1, 1970 (classic null-epoch bug) |

**Practical workflow**: profile the raw source → compare findings against the assumed/documented model → adjust the model (nullable vs. not, key design, domain constraints) or flag the source system for correction → define quality rules based on what profiling revealed, not just what the requirements doc said. (Chapter 7's first notebook, `01-data_quality_profiling.ipynb`, walks through this hands-on with completeness, uniqueness, validity, and consistency checks on a mock dataset.)

## 2.4 Defining and implementing data quality rules

A good DQ rule has four properties: it's **specific** (references an exact attribute/entity), **testable** (produces a pass/fail or a numeric score), **owned** (a steward is accountable for it), and **traceable to a dimension** (you know which of the six it protects).

### Anatomy of a DQ rule

```
Rule ID:        DQ-CUST-014
Dimension:      Validity
Entity/Attr:    customer.email
Rule:           Value must match a valid email regex pattern
Severity:       High (blocks load) 
Threshold:      99.5% of records must pass
Owner:          Customer Data Steward
Remediation:    Reject row to quarantine table; notify source system owner
```

### Where rules get implemented (in order of preference, strongest to weakest)

1. **Structural constraints in the model** — `NOT NULL`, `PRIMARY KEY`/`UNIQUE`, `FOREIGN KEY`, `CHECK` constraints, and enumerated/domain types. These make violations *impossible* rather than merely *detected*.
2. **Pipeline-level validation gates** — a dbt test, a Great Expectations suite, a custom validation step that runs before data is promoted (e.g., bronze → silver in a medallion architecture, see Chapter 5), quarantining failures.
3. **Post-load monitoring/scorecards** — rules that can't be enforced at write time (e.g., cross-system consistency, statistical outlier detection) are monitored continuously and reported.

A senior modeler's instinct should be: **push as many rules as possible up into layer 1 (structural)**, because a constraint the database enforces can never be "forgotten" by a future pipeline change the way a downstream check can.

### Example rules across the six dimensions

| Dimension | Example rule |
|---|---|
| Completeness | `customer.email IS NOT NULL` for records where `marketing_opt_in = true` |
| Uniqueness | `customer.tax_id` must be unique across all active (non-deleted) records |
| Validity | `order.order_date` must be between `2000-01-01` and `current_date` |
| Consistency | `order.currency_code` must exist in the governed `reference_currency` code list |
| Timeliness | `inventory_snapshot.snapshot_ts` must be no older than 24 hours at query time |
| Accuracy | `customer.country` must match a third-party address-verification service on a sampled basis (accuracy usually needs an external reference, unlike the other five) |

## 2.5 Data quality scorecards and metrics

A DQ scorecard aggregates individual rule results into a metric that's meaningful to both engineers and business stakeholders. A typical structure:

| Level | Metric | Example |
|---|---|---|
| **Rule level** | Pass rate for a single rule | 99.2% of `customer.email` values are valid format |
| **Dimension level** | Aggregate score across all rules for one dimension | Completeness score for `customer` domain = 97.5% |
| **Entity/domain level** | Weighted composite across all dimensions | Overall `customer` domain DQ score = 94.1% |
| **Enterprise level** | Trend across domains over time | Overall enterprise DQ index trending from 88% → 93% over two quarters |

A common formula for a composite score is a **weighted average of dimension pass rates**, where weights reflect business criticality:

```
DQ_score = Σ (dimension_weight_i × dimension_pass_rate_i)
```

For example, if `accuracy` and `completeness` matter twice as much as `timeliness` for a compliance-critical `customer` table, weight them 2x when rolling up. The exact formula matters less in an interview than showing you understand that **a single "100% or 0%" quality gate is usually wrong** — quality is a graded, monitored, trending metric with severity tiers (block vs. warn vs. informational), not a binary.

### Practical scorecard design tips worth mentioning in an interview

- Tie every scorecard metric back to a **specific entity/attribute in the model** — a scorecard that just says "data quality: 91%" with no traceability is not actionable.
- Separate **blocking** rules (bad enough to halt a pipeline / quarantine records) from **monitoring** rules (trend-worthy but not load-blocking).
- Track **trend over time**, not just a point-in-time snapshot — a steward needs to know if quality is improving or degrading.
- Make scorecards **visible to data owners**, not just engineers — quality is a governance accountability issue (Chapter 1), and owners need to see it to act on it.

## 2.6 Root cause analysis for quality issues

Finding a quality problem is easy; finding *why* it's happening is the actual value-add. A structured RCA approach:

1. **Characterize the defect** — which dimension, which attribute, what percentage of records, since when (use profiling + trend data to pin down onset).
2. **Trace it through lineage** (Chapter 4) — is the defect present at the source system, or introduced by a transformation? This single question eliminates half of all false leads.
3. **Classify the cause**:
   - **Source system defect** — e.g., a UI form allows free-text entry into what should be a dropdown.
   - **Integration/transformation defect** — e.g., a join is dropping rows, or a type cast is silently truncating values.
   - **Model design defect** — e.g., a column was made nullable when it shouldn't be, or a natural key was used as a primary key and later collided.
   - **Process/organizational defect** — e.g., no one owns keeping a reference code list current, so new valid values keep failing validation.
4. **Fix at the earliest point in the chain** — the general principle is to correct data as close to its source as possible, because every downstream copy multiplies the cost of a fix (a concept often called the "1-10-100 rule": prevention costs 1x, correction downstream costs 10x, failure that reaches a decision-maker costs 100x).
5. **Add a regression rule** — once fixed, add (or tighten) a DQ rule and, where possible, a structural constraint so the same defect can't silently recur.

### Worked example

> **Symptom**: Completeness score for `order.shipping_zip` drops from 99% to 91% starting three weeks ago.
> **Trace**: Lineage shows `order` is populated by an ETL job joining `raw_orders` (source system) to `address_master` (MDM golden record). Profiling `raw_orders` directly shows zip is still 99% populated at the source.
> **Root cause**: A recent change to the `address_master` matching logic (Chapter 3) started producing more "no match found" cases, and the join is a `LEFT JOIN` that leaves `shipping_zip` null when no match is found instead of falling back to the raw source value.
> **Classification**: Integration/transformation defect (specifically, a fallback/survivorship gap in the MDM matching logic).
> **Fix**: Add a `COALESCE` fallback to `raw_orders.zip` when no MDM match exists, and add a new DQ rule + alert on the MDM "no match" rate itself so this is caught proactively next time instead of via a downstream completeness drop.

## Key Interview Talking Points

- Recite the **six dimensions** fluently with a one-line definition and example each — this is asked in almost every governance/quality-focused interview.
- Explicitly distinguish **validity** (right format) from **accuracy** (actually true) — this trips up a lot of candidates and shows real depth when you get it right.
- Emphasize that the **strongest place to enforce a rule is the model itself** (structural constraints), not a downstream dashboard — this connects quality directly back to your core skill as a modeler.
- Describe a scorecard as **graded and trended**, with severity tiers, not a single binary pass/fail number.
- Have a **root cause story ready**: a time you traced a quality issue through lineage to its actual source rather than patching the symptom downstream.

## Practice Interview Questions

**Q1: What are the six core dimensions of data quality? Give a one-line example of each.**
> Accuracy (does it reflect reality — a stale address), completeness (is anything missing — a null required email), consistency (does it agree with itself — an order referencing a customer_id that doesn't exist), timeliness (is it fresh enough — a weekly-refreshed "current" inventory report), validity (is it in the right format/range — a phone field containing text), and uniqueness (is it duplicated — the same customer with three different IDs).

**Q2: What's the difference between validity and accuracy? Why does that distinction matter?**
> Validity is about format and structural correctness — does the value look right (right type, right pattern, right range)? Accuracy is about whether the value is actually true in the real world. A phone number can be perfectly valid in format and still be completely wrong for that customer. It matters because validity is cheap to check with a rule against the value alone, while accuracy usually requires an external, trusted reference to verify against — which is why accuracy is typically the hardest and most expensive dimension to fully guarantee, and why teams often settle for sampling-based accuracy checks rather than 100% verification.

**Q3: How would you design data quality rules for a new customer table, and where would you implement them?**
> I'd start by profiling similar existing data to understand real-world patterns rather than guessing. Then for each critical attribute I'd write a specific, testable rule tied to one of the six dimensions — e.g., completeness on `email` for opted-in customers, uniqueness on `tax_id`, validity on `phone` format. I'd implement as many as possible as structural constraints in the model itself (NOT NULL, UNIQUE, CHECK, foreign keys), because those make violations impossible rather than just detected. Anything that can't be enforced structurally — cross-system consistency, statistical outliers — goes into pipeline-level validation gates or continuous monitoring, with severity tiers so I'm not treating every failure as equally urgent.

**Q4: How do you build a data quality scorecard that's actually useful to business stakeholders, not just engineers?**
> I'd roll individual rule pass-rates up to dimension-level scores, then to a weighted composite score per domain, weighting dimensions by business criticality rather than treating them equally. Every number on the scorecard has to trace back to a specific entity and attribute in the model — an unexplained "91%" isn't actionable. I'd separate blocking rules from monitoring-only rules, and most importantly show trend over time, not just a snapshot, and make it visible to the data owner, not just the engineering team, since quality is ultimately a governance accountability question.

**Q5: Walk me through how you'd do root cause analysis on a data quality issue — say, a sudden drop in completeness for a key field.**
> First I'd characterize the defect precisely — which field, what percentage, and when it started, using profiling and trend data to pin the onset. Then I'd trace it through lineage to determine if the defect exists at the source system or was introduced by a transformation — that single step eliminates most false leads. Once I find where it's introduced, I'd classify it as a source defect, an integration/transformation defect, a model design defect, or a process/ownership gap, and fix it as close to the origin as possible rather than patching downstream, since the cost of a fix multiplies with every layer it passes through uncorrected. Finally, I'd add a regression rule — ideally a structural constraint — so the same issue can't silently recur.

**Q6: Why is it usually better to enforce data quality rules as structural constraints in the model rather than in downstream validation scripts?**
> A structural constraint — like NOT NULL, a foreign key, or a CHECK constraint — makes a violation *impossible*: the database itself rejects the bad write. A downstream validation script only makes a violation *detectable*, and it depends on someone remembering to run it, keep it updated, and act on its output. Every layer of "detect and alert" instead of "prevent" is a place the rule can silently stop being enforced when a pipeline changes. As a modeler, pushing rules as far upstream and as structurally as possible is one of the highest-leverage things I can do for quality.

**Q7: How do you handle a data quality rule that can't realistically be enforced structurally — for example, verifying a customer's address is truly accurate?**
> Accuracy in particular often can't be verified from the data alone — it requires comparison against a trusted external source, like an address-verification API, or cross-checking against another system of record. In those cases I'd implement it as a monitoring rule: sample records, compare against the external reference, and score the result rather than trying to gate every write on an external call. I'd also look for cheaper proxies — for instance, requiring that `state` and `zip` are at least internally consistent with each other via reference data, which catches a meaningful chunk of accuracy problems even without full external verification.

**Q8: How would you prioritize which data quality issues to fix first when you find dozens during a profiling exercise?**
> I'd prioritize by business impact and blast radius, not by how easy the fix is. Criteria I'd weigh: how many downstream consumers/reports depend on the affected attribute (via lineage), whether the issue affects a compliance-sensitive field like PII, whether it's a structural/model-level fix that prevents recurrence versus a one-time data cleanup, and how far upstream the fix can be applied. A low-visibility field with a data quality issue matters far less than a core conformed dimension attribute that feeds twenty reports — I'd fix the latter first even if it's technically harder.
