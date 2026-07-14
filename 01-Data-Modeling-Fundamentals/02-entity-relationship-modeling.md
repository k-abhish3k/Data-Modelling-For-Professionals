# Chapter 2: Entity-Relationship Modeling

> Lesson 1 of 5 — *Data Modeling Fundamentals*
> Track: Accenture "Data Modeler" Interview Prep

## Learning Objectives

By the end of this chapter you will be able to:

- Define entities, attributes, and relationships, and classify attributes by type.
- Explain cardinality and optionality and read/draw them in Crow's Foot notation.
- Distinguish primary, candidate, natural, surrogate, and foreign keys, and argue for surrogate vs. natural keys in an interview.
- Compare the three major ER notations: Crow's Foot, Information Engineering (IE), and Chen.
- Build a complete worked ER model for an order management domain from scratch.
- Recognize and avoid the most common ER modeling pitfalls.

---

## 1. The Building Blocks

### 1.1 Entities

An **entity** is a distinguishable "thing" the business needs to hold data about — a person, place, object, event, or concept. In a model, an entity becomes a table (in the relational world). Entities are named as **singular nouns** by modeling convention (`Customer`, not `Customers`) because the entity represents *one instance* conceptually, even though it holds many rows physically.

- **Entity type** — the definition/template (e.g., `Customer`).
- **Entity instance** — one occurrence (e.g., the specific customer "Jane Doe").

Entities fall into rough categories that are useful for organizing a large model:
- **Strong / independent entities** — exist on their own (e.g., `Customer`, `Product`).
- **Weak / dependent entities** — cannot exist without a parent entity; their identifier depends (partially or fully) on the parent's key (e.g., `OrderLine` cannot exist without `Order`).
- **Associative / junction entities** — resolve a many-to-many relationship into two one-to-many relationships, and often carry their own attributes (e.g., `Enrollment` between `Student` and `Course`, carrying `EnrollmentDate` and `Grade`).

### 1.2 Attributes

An **attribute** is a property of an entity that the business wants to track. Attribute types worth knowing by name (interviewers sometimes test this vocabulary directly):

| Attribute type | Description | Example |
|---|---|---|
| Simple | Cannot be decomposed further | `Email` |
| Composite | Can be broken into sub-parts | `Address` → `Street`, `City`, `PostalCode` |
| Single-valued | One value per instance | `DateOfBirth` |
| Multi-valued | Potentially many values per instance (modeled as a separate entity in relational design) | `PhoneNumbers` for a Customer |
| Derived | Computed from other attributes, not stored (or stored as a cache) | `Age` derived from `DateOfBirth` |
| Key attribute | Uniquely identifies an instance | `CustomerID` |

### 1.3 Relationships

A **relationship** describes how two (or more) entities are associated. Relationships are named with verbs/verb phrases, ideally readable in both directions: "Customer *places* Order" / "Order *is placed by* Customer."

- **Degree** — how many entities participate: unary/recursive (an `Employee` manages another `Employee`), binary (most common — two entities), ternary (three entities in one relationship, e.g., `Supplier`-`Part`-`Project`).
- **Cardinality** — the *maximum* number of instances on each side (1 or many).
- **Optionality (a.k.a. modality)** — the *minimum* number of instances on each side (0 = optional, 1 = mandatory).

Cardinality and optionality are often described together as a pair, e.g., "zero-or-many," "one-and-only-one," "one-or-many."

---

## 2. Cardinality and Optionality in Depth

Consider the relationship between `Customer` and `Order`.

- **Cardinality (max):** One customer can place *many* orders; one order belongs to exactly *one* customer → this is a **one-to-many (1:N)** relationship.
- **Optionality (min) on the Customer side:** Can an order exist without a customer? Typically no → **mandatory** (minimum 1).
- **Optionality (min) on the Order side:** Can a customer exist without ever placing an order? Typically yes (a newly registered customer) → **optional** (minimum 0).

So the full statement is: *"Each Order must have exactly one Customer. Each Customer may have zero, one, or many Orders."*

### The three cardinality patterns

```
ONE-TO-ONE (1:1)                ONE-TO-MANY (1:N)              MANY-TO-MANY (M:N)
┌──────────┐                    ┌──────────┐                   ┌──────────┐
│ Employee │                    │ Customer │                   │ Student  │
└────┬─────┘                    └────┬─────┘                   └────┬─────┘
     │ 1                             │ 1                            │ M
     │                               │                               │
     │ 1                             │ N                            │ N
┌────┴─────┐                    ┌────┴─────┐                   ┌────┴─────┐
│ Employee │                    │  Order   │                   │  Course  │
│  Badge   │                    └──────────┘                   └──────────┘
└──────────┘
Rare in practice;               Most common relationship        Must be resolved into
often signals the two           type in OLTP models.             two 1:N relationships
entities should be                                                via an associative
merged, or one is a                                               entity for relational
true subtype/extension.                                           implementation.
```

**Many-to-many resolution** — relational databases cannot directly implement M:N relationships; they must be decomposed:

```
Student  1───N  Enrollment  N───1  Course
                 (EnrollmentDate,
                  Grade)
```

`Enrollment` is the associative entity; its primary key is typically a composite of (`StudentID`, `CourseID`) or a surrogate key, and it can carry attributes that belong to the *relationship itself* (like `EnrollmentDate`), not to either `Student` or `Course` alone.

---

## 3. Keys

Keys are one of the most heavily interview-tested topics in this chapter. Know every row of this table cold.

| Key type | Definition | Example |
|---|---|---|
| **Candidate key** | Any attribute (or minimal combination of attributes) that could uniquely identify a row | `CustomerID`, `Email`, `SSN` — all could uniquely identify a `Customer` |
| **Primary key (PK)** | The candidate key chosen as the *official* unique identifier for the table | `CustomerID` chosen as PK |
| **Alternate key** | A candidate key *not* chosen as the primary key, often still enforced with a unique constraint | `Email` (if `CustomerID` is PK) |
| **Natural key** | A key made of real-world, business-meaningful attribute(s) that already exist in the data | `ISBN` for a Book, `SSN` for a Person, `VIN` for a Vehicle |
| **Surrogate key** | A system-generated identifier with no business meaning, usually an auto-incrementing integer or a UUID | `CustomerID = 100482`, or a UUID |
| **Composite key** | A primary key made of two or more attributes together | `(OrderID, ProductID)` on `OrderLine` |
| **Foreign key (FK)** | An attribute (or set of attributes) in one table that references the primary key of another table, implementing a relationship | `Order.CustomerID` referencing `Customer.CustomerID` |

### Natural vs. surrogate keys — the classic debate

| | Natural Key | Surrogate Key |
|---|---|---|
| Business meaning | Yes — recognizable to users | No — purely technical |
| Stability | Can change (people change emails, companies change tax IDs, products get re-SKU'd) | Immutable by design |
| Storage/index efficiency | Often wider (strings, composites) | Narrow, typically a single integer/bigint — efficient joins and indexes |
| Uniqueness guarantee | Depends on source system discipline; can collide across source systems in an integration scenario | Guaranteed unique by generation logic |
| Debuggability | Easy to eyeball in raw data | Requires a join/lookup to make sense of |
| Use case fit | Fine for small, stable reference data | Preferred for OLTP primary keys and (almost always) for dimensional model dimension keys |

**Interview-ready position:** *"I default to surrogate keys for primary keys in both OLTP entities and dimensional models, because business keys change over time and surrogate keys decouple the physical join structure from business volatility. But I always retain the natural/business key as an attribute (often with a uniqueness constraint) so the data stays traceable back to source systems — this is especially critical in dimensional modeling, where the natural key from the source system is what lets you match incoming records to the correct dimension row during a Slowly Changing Dimension update (see Chapter 4)."*

### A note on foreign keys and referential integrity

A foreign key doesn't just "point" to another table — it *enforces* the relationship's optionality. A `NOT NULL` foreign key encodes a mandatory relationship (every order **must** reference a customer); a nullable foreign key encodes an optional one. This is a small detail that signals precision when you mention it in an interview: cardinality/optionality decisions made on the whiteboard have direct, testable consequences in the physical schema (`NOT NULL` constraints, `ON DELETE` behavior, etc.).

---

## 4. ER Notations

There are three notations you should be able to at least read, because different clients/teams standardize on different ones.

### 4.1 Crow's Foot Notation (most common in industry tools — ERwin, ER/Studio, Lucidchart, dbdiagram.io)

Uses line endings that look like a bird's foot to show "many," and marks (circle/bar) to show optionality.

```
Customer ||──────o{ Order
         one          zero-or-many

Legend:
  ||   = exactly one (mandatory, max 1)
  o|   = zero or one (optional, max 1)
  |{   = one or many (mandatory, max many)
  o{   = zero or many (optional, max many)
```

Reading the example: "One Customer relates to zero-or-many Orders" and (reading the other end, not shown) "One Order relates to exactly one Customer."

### 4.2 Information Engineering (IE) Notation

Very similar visually to Crow's Foot (in fact, "Crow's Foot" is often used as shorthand for the whole IE family) — uses a similar dash/circle/crow's-foot vocabulary, but classic IE emphasizes the entity box further with attribute compartments and PK/FK markers explicitly:

```
┌───────────────────┐          ┌───────────────────┐
│ Customer           │          │ Order              │
├───────────────────┤          ├───────────────────┤
│ PK  CustomerID      │ 1    * │ PK  OrderID          │
│     CustomerName    ├────────┤ FK  CustomerID       │
│     Email            │        │     OrderDate        │
└───────────────────┘          └───────────────────┘
```

### 4.3 Chen Notation (academic / conceptual, less common in commercial tooling but common in textbooks and some conceptual-model deliverables)

Uses diamonds for relationships (making the relationship a first-class visual object, not just a line) and explicit cardinality labels on the connecting lines:

```
┌──────────┐          ┌──────────┐          ┌──────────┐
│ Customer │───(1,N)──◇ Places  ◇──(1,1)───│  Order   │
└──────────┘          └──────────┘          └──────────┘
```

Chen notation is especially good for teaching and for ternary relationships because the diamond can connect to three or more entities cleanly, but it's rarely what you'll draw day-to-day in ERwin/ER/Studio.

### Notation comparison

| | Crow's Foot | IE | Chen |
|---|---|---|---|
| Relationship shown as | Line with foot symbols | Line with foot symbols + entity compartments | Diamond node |
| Cardinality/optionality | Symbols on the line ends | Symbols on the line ends | Numeric labels (1,1), (0,N) |
| Best for | Logical/physical models, tool-generated diagrams | Logical/physical models with heavy attribute detail | Conceptual/academic models, ternary relationships |
| Common tools | ERwin, ER/Studio, Lucidchart, dbdiagram.io, MySQL Workbench | Classic CASE tools, some legacy IE-shop standards | Textbooks, some conceptual whiteboarding |
| Interview relevance | High — know it fluently | Medium — recognize it | Low-medium — know the vocabulary (diamonds = relationships) |

---

## 5. Worked Example: Order Management Domain

Let's build a logical ER model end-to-end for a simplified e-commerce order management domain, the same domain used in the accompanying notebook `01-er_modeling_examples.ipynb`.

### 5.1 Requirements gathered from stakeholders (illustrative)

- A **Customer** has a name, email, and signup date. Email must be unique.
- A **Product** has a name, category, and unit price. Price can change over time (we'll only model current price here; historical pricing is a dimensional modeling concern, see Chapter 4).
- A **Customer** can place many **Orders**; every Order belongs to exactly one Customer.
- An **Order** has an order date and a status (`PENDING`, `SHIPPED`, `CANCELLED`, `DELIVERED`).
- An **Order** contains one or more **Order Items**; each Order Item references exactly one Product and records the quantity and the price *at the time of order* (price is captured redundantly here on purpose — see the "historical accuracy" pitfall in section 6).
- A **Product** can appear on many different Orders (via Order Items) — this is the many-to-many relationship between `Order` and `Product`, resolved by `OrderItem`.

### 5.2 Conceptual model

```
   [Customer] ───places───< [Order] >───contains───< [Product]
```

### 5.3 Logical model (Crow's Foot)

```
┌────────────────────┐
│ CUSTOMER            │
├────────────────────┤
│ PK CustomerID        │
│    CustomerName      │
│    Email (AK, unique)│
│    SignupDate        │
└──────────┬──────────┘
           │ 1
           │
           │ 0..N
┌──────────┴──────────┐
│ ORDER                │
├────────────────────┤
│ PK OrderID            │
│ FK CustomerID         │
│    OrderDate          │
│    OrderStatus        │
└──────────┬──────────┘
           │ 1
           │
           │ 1..N
┌──────────┴──────────┐          ┌────────────────────┐
│ ORDER_ITEM            │  N   1  │ PRODUCT              │
├────────────────────┤─────────┤├────────────────────┤
│ PK OrderItemID        │         │ PK ProductID          │
│ FK OrderID             │         │    ProductName        │
│ FK ProductID           │         │    Category           │
│    Quantity            │         │    UnitPrice          │
│    UnitPriceAtOrder    │         └────────────────────┘
└────────────────────┘
```

Reading the relationships:
- `CUSTOMER` (1, mandatory) ───< `ORDER` (0..N, optional): "A Customer may place zero to many Orders; every Order must belong to exactly one Customer."
- `ORDER` (1, mandatory) ───< `ORDER_ITEM` (1..N, mandatory): "An Order must contain at least one Order Item; every Order Item must belong to exactly one Order." (An order with zero items shouldn't exist as a placed order — draft/cart state would be a separate concern.)
- `ORDER_ITEM` (N) >─── `PRODUCT` (1): "Many Order Items can reference the same Product; every Order Item must reference exactly one Product."

### 5.4 Keys chosen

| Entity | PK | FK(s) | Natural/business key retained as attribute? |
|---|---|---|---|
| Customer | `CustomerID` (surrogate) | — | `Email` kept as alternate/unique key |
| Order | `OrderID` (surrogate) | `CustomerID` → Customer | Often no separate natural key; source system order number could be retained as an attribute for traceability |
| Product | `ProductID` (surrogate) | — | `SKU` often retained as alternate key |
| OrderItem | `OrderItemID` (surrogate) *or* composite (`OrderID`, `ProductID`) | `OrderID` → Order, `ProductID` → Product | Composite key is a legitimate natural choice here since an order typically shouldn't have the same product listed twice as separate lines |

This is exactly the schema implemented and queried in `01-er_modeling_examples.ipynb`.

---

## 6. Common ER Modeling Pitfalls

| Pitfall | Why it happens | How to avoid it |
|---|---|---|
| **Assuming 1:N when it's really M:N** | Modeler asks "can an order have many products?" but forgets to ask the reverse question ("can a product be on many orders?") | Always validate cardinality in *both* directions with the SME, explicitly |
| **Modeling a relationship as an attribute** | E.g., putting `CustomerName` directly on `Order` instead of a proper FK to `Customer` | Ask "is this a fact about THIS entity, or a fact about a related entity?" for every attribute |
| **Fan traps** | Two 1:N relationships radiate from the same entity in a way that creates ambiguous many-to-many paths when queried (e.g., Department 1:N Employee, Department 1:N Project — you cannot correctly ask "which employees work on which projects" from this model alone) | Recognize the pattern; add the direct relationship or resolving entity that's actually needed (e.g., an `Assignment` entity linking Employee and Project directly) |
| **Chasm traps** | A relationship path exists between two entities via an intermediate entity, but the path doesn't guarantee a connection for every instance, causing missing rows in joins (e.g., Branch 1:N Agent, Agent 0:N PropertyListing — a Branch with an Agent who has no listings makes it look like the Branch has no listings) | Verify optionality carefully along multi-hop paths; consider a direct relationship if the business needs one |
| **Forgetting historical accuracy** | Storing only current `UnitPrice` on `Product` and joining it into old orders retroactively changes historical revenue figures | Snapshot values that must remain historically accurate at the point of the transaction (like `UnitPriceAtOrder` in the worked example above) |
| **Over-normalizing a conceptual model** | Adding PK/FK detail and resolving M:N relationships at the conceptual stage, losing the business audience | Keep conceptual models attribute-free and resolve M:N only at the logical stage |
| **Under-specifying optionality** | Only capturing cardinality ("many") and skipping optionality ("must every order have a customer?") | Explicitly ask and document the minimum, not just the maximum, on every relationship |
| **Recursive relationship blind spots** | Missing self-referencing relationships, e.g., `Employee` reports to `Employee` (a manager) | Explicitly check every entity for "can one instance relate to another instance of the same entity?" |
| **Treating a subtype as a full separate entity** | E.g., modeling `IndividualCustomer` and `CorporateCustomer` as entirely unrelated entities and duplicating shared attributes | Use supertype/subtype (generalization/specialization) modeling: a `Customer` supertype with shared attributes, and subtypes for type-specific attributes |
| **Ignoring the associative entity's own attributes** | Resolving M:N with a junction table but forgetting that the *relationship itself* might have facts to record (dates, quantities, statuses) | Ask "does this relationship, itself, have any facts the business tracks?" |

---

## Key Interview Talking Points

- **Recite the cardinality/optionality distinction precisely** — "cardinality is the max, optionality is the min" is a crisp, correct one-liner that separates strong candidates from weak ones.
- **Always resolve many-to-many into an associative entity** when asked to "design a schema" live — interviewers watch for this reflex.
- **Justify surrogate vs. natural key choices** with the stability/index-efficiency/traceability argument, and mention retaining the natural key as an attribute.
- **Know fan traps and chasm traps by name** — these come up in more senior interviews as a way to test whether you've actually validated complex models against real query patterns, not just drawn boxes.
- **Bring the historical-accuracy pitfall up proactively** if the conversation touches pricing, rates, or anything that changes over time — it previews your dimensional modeling knowledge (SCDs, Chapter 4) without derailing this chapter's scope.
- **Use both notations' vocabulary interchangeably** but default to Crow's Foot since it's what 90% of modern tooling uses.

---

## Likely Interview Questions & Model Answers

**Q1. What's the difference between cardinality and optionality (modality)?**
> A: Cardinality defines the maximum number of instances that can participate in a relationship on one side — one or many. Optionality defines the minimum — zero (optional) or one (mandatory). They're independent: a relationship can be "zero-to-many" (optional and many), "one-and-only-one" (mandatory and single), and so on. In Crow's Foot notation, cardinality is the crow's-foot symbol and optionality is the circle-or-bar next to it. I always capture both explicitly, because optionality directly determines whether a foreign key should be nullable.

**Q2. How would you model a many-to-many relationship in a relational database?**
> A: Relational databases can't directly represent many-to-many relationships, so I decompose it into two one-to-many relationships via an associative (junction) entity. For example, Student and Course are many-to-many, so I'd introduce an Enrollment entity with foreign keys to both Student and Course. If the relationship itself carries facts — like enrollment date or grade — that's additional confirmation the associative entity is the right modeling choice, not just a workaround.

**Q3. When would you use a natural key vs. a surrogate key?**
> A: My default for primary keys, especially in anything that will be joined frequently or evolve over time, is a surrogate key — it's stable, narrow, and index-friendly, and it decouples the physical model from business key volatility (business keys can change: emails, SKUs, tax IDs). That said, I always retain the natural/business key as an attribute with a uniqueness constraint, both for traceability back to source systems and because it's often needed for lookups during data integration — for instance, matching an incoming source record to the correct row during a Slowly Changing Dimension update depends on the natural key, even though the table's primary key is surrogate.

**Q4. What is a fan trap, and how do you avoid one?**
> A: A fan trap happens when two separate one-to-many relationships fan out from the same entity in a way that makes it impossible to correctly answer a question that spans both branches. A classic example is Department to Employee and Department to Project, both one-to-many — you cannot correctly determine which employees are working on which projects from that model, because there's no direct relationship between Employee and Project. I avoid it by explicitly testing the model against real query/reporting requirements during review, not just checking that each individual relationship makes sense in isolation, and adding the direct relationship or resolving entity the business actually needs.

**Q5. Walk me through designing an ER model for an order management system.**
> A: (Use the worked example.) I'd start conceptually: Customer places Order, Order contains Product. Then I'd validate cardinality in both directions with the business — can an order have multiple products, and can a product appear on multiple orders? Both yes, which means Order-to-Product is many-to-many, so I resolve it with an OrderItem associative entity carrying quantity and the price at the time of order. Then logically, I'd add keys — surrogate primary keys on Customer, Order, and Product, with Email as an alternate key on Customer — and mark optionality: every Order must reference exactly one Customer (mandatory FK), every OrderItem must reference exactly one Order and one Product. I'd also flag the historical-pricing question early, since UnitPrice on Product will change over time and Order Items need to preserve the price at the moment of purchase.

**Q6. What's the difference between Crow's Foot and Chen notation?**
> A: Crow's Foot notation represents relationships as a line directly connecting two entities, with symbols at each end showing cardinality and optionality — it's compact and is what almost all modern modeling tools (ERwin, ER/Studio, Lucidchart) use by default. Chen notation represents the relationship itself as a diamond-shaped node connecting to the entities, with cardinality shown as numeric labels like (1,N). Chen is more common in academic contexts and is genuinely useful for ternary relationships involving three or more entities, since the diamond can connect to all of them cleanly, but day-to-day tooling in industry is almost always Crow's Foot.

**Q7. What is a weak entity, and can you give an example?**
> A: A weak entity is one that cannot exist, or cannot be uniquely identified, without a related parent (strong) entity — its identifier depends fully or partially on the parent's key. OrderItem is a good example: it doesn't make sense without an Order, and depending on the design, its identity might be partially defined by OrderID plus a line-item sequence. In ER diagrams weak entities are sometimes drawn with a double-outlined box, and their relationship to the parent is a mandatory, "identifying" relationship rather than just a regular foreign key.

**Q8. How do you handle a situation where a business rule seems to contradict itself, e.g., "every order needs a customer" but also "we support guest checkout with no customer account"?**
> A: That tells me "Customer" as I've modeled it is conflating two concepts — a registered account holder and "whoever is purchasing." I'd go back to the SME and clarify whether guest checkout should still create a lightweight Customer record (even without login credentials), which keeps the FK mandatory and simplifies downstream reporting, or whether the FK genuinely needs to be optional to represent orders with no associated customer record at all. This is exactly the kind of contradiction that's cheap to resolve at the conceptual/logical stage and expensive to discover after checkout code has already shipped.

---

**Previous:** [Chapter 1 — Introduction to Data Modeling](./01-intro-to-data-modeling.md)
**Next:** [Chapter 3 — Normalization & Denormalization](./03-normalization-denormalization.md)
