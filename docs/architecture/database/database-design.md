# Database Design — WealthDesk

**Owner:** `docs/architecture/`. Schema design, relationships, constraints and
indexes.

**Status: No schema is approved. No DDL exists, and none may be written in
Phase 0.**

The core entity model is blocked on `OQ-1` (is a client a user?) and `OQ-6`
(cost basis method). Both determine **table structure, not function bodies** —
guessing either means a data migration later. This document therefore records
confirmed design rules and the shape of each decision, not a schema.

---

## 1. Confirmed design rules

Binding regardless of how the open questions resolve.

| Rule | Source |
|---|---|
| Direct SQL via `pg`. No ORM without approval. | `CON-1` |
| All queries parameterized. No string-built SQL, ever. | `CON-3`, `NFR-2` |
| Monetary and quantity columns are `NUMERIC`. **Never** `REAL`, `DOUBLE PRECISION`, `FLOAT`, or `MONEY`. | `CON-2`, `NFR-12` |
| Invariants enforced by database constraints in addition to application validation. | `CON-5`, `NFR-13` |
| Timestamps are `TIMESTAMPTZ`, stored UTC. | `NFR-16` |
| All schema change through forward-only numbered migrations, applied inside a transaction. | `NFR-17`, `ARCH-4` |
| Multi-step writes are atomic. | `CON-6`, `NFR-14` |
| Contended read-then-write uses explicit locking or a constraint. Atomicity is not mutual exclusion. | `R-5`, `NFR-15` |
| Every column supporting an authorization filter or sort order is index-supported. | `NFR-21` |

### Why not `MONEY`

PostgreSQL has a `MONEY` type and it is the wrong choice here: its fractional
precision is fixed by a database-wide locale setting, which makes it both
locale-dependent and unsuitable for per-security precision. `NUMERIC` with an
explicit precision and scale is exact and portable.

### Why constraints as well as application validation

Application validation produces good error messages; constraints make invalid
state **unrepresentable**. A migration, a manual `psql` session, or a future
code path that forgets a check cannot create a negative quantity if a `CHECK`
forbids it. `AC-15.2` and `AC-b.2` explicitly require constraint-level
enforcement, not just application-level.

---

## 2. Entity model — blocked

Entities are known; their relationships are not.

| Entity | Purpose | Status |
|---|---|---|
| User | Authenticated principal with a role and status | Shape blocked by `OQ-18` (single role or join table) |
| Client | Person whose wealth is managed | **Blocked by `OQ-1`** |
| Advisor assignment | Links advisor to client | **Blocked by `OQ-2`, `OQ-3`** |
| Security | Tradable instrument | Mostly settled; price storage blocked by `OQ-14` |
| Investment account | Container owned by a client | Blocked by `OQ-10` (cash balance) |
| Transaction | A BUY or SELL event | Blocked by `OQ-6`, `OQ-7`, `OQ-9` |
| Holding | Net position per account and security | **Blocked by `OQ-12`** (derived or stored) |
| Refresh token | Opaque session credential | **Blocked by `SEC-3`, `SEC-4`** |

### 2.1 `OQ-1` — the structural fork

| Option | Shape | Consequence |
|---|---|---|
| **A** — client is a record | `clients` with a nullable `user_id` | A client can exist before having credentials. Ownership checks become two-hop: token → user → client. |
| **B** — client is a user | Every client is a `users` row; `clients` holds advisory metadata only | Simpler joins, one identity. Creating a client requires creating credentials. |

Every ownership predicate in the repository layer differs between these. This
is why `OQ-1` is named the highest-impact open question.

### 2.2 `OQ-6` — different schemas, not different code

| Method | Storage requirement |
|---|---|
| Average cost | One running average per position. A single `avg_cost` column suffices. |
| FIFO / LIFO | Individual tax lots, each with an original and remaining quantity. A SELL consumes lots in order and must record which lots it consumed. |

FIFO needs at least one additional table and lot-consumption records. Choosing
average cost now and FIFO later is a data migration that must reconstruct lot
history from existing transactions — possible, but exactly the kind of avoidable
work `R-10` warns about.

### 2.3 `SEC-4` — lineage is a schema requirement

If family revocation is approved, the refresh-token table needs a lineage
column (`family_id`, or `replaced_by` forming a chain). Rotation alone does not
detect theft; detection comes from noticing a **reused** token, and the only
meaningful response is distrusting everything descended from it.

Deciding this after Phase 3 means migrating a table that holds live sessions.

---

## 3. Design approaches pending approval

### 3.1 Holdings — derive first (`OQ-12`)

**Recommendation: derive from transactions via a SQL view.**

| Approach | Correct by construction | Fast | Can drift |
|---|---|---|---|
| Derived view | Yes | Slower as history grows | No |
| Maintained table | Only if every writer is correct | Yes | **Yes** |

A maintained table is a cache, and a cache of financial positions that drifts
from its source is a serious defect that surfaces as "the numbers are wrong"
long after the cause. `R-11` is real, but `NFR-19` sets a target of 500 ms for
up to 10,000 transactions, which a well-indexed aggregate meets comfortably.
Per `CON-9`: measure first.

### 3.2 Overselling — constraint over check (`OQ-8`, `R-5`)

The naive implementation reads the position, compares, then inserts. Under
PostgreSQL's default READ COMMITTED isolation, two concurrent SELLs both read
100, both approve 60, and both commit — leaving −20. The transaction gave
atomicity, which was never the missing property.

Three viable approaches, in increasing order of robustness:

1. `SELECT ... FOR UPDATE` on the position row inside the transaction,
   serializing concurrent sellers.
2. `SERIALIZABLE` isolation with retry on serialization failure.
3. A maintained position row with a `CHECK (quantity >= 0)`, making the bad
   state unrepresentable.

Option 3 is strongest but conflicts with §3.1 (derived holdings), since there
is no position row to constrain. This tension is a genuine design decision for
`OQ-8` and `OQ-12` together, not an implementation detail — and `AC-40.1` must
be tested with real concurrency whichever is chosen.

### 3.3 Soft delete (`OQ-17`)

**Recommendation: soft delete via `deleted_at`, for financial records.**
Trade-off: every query must filter it, and a forgotten filter leaks deleted
rows. Mitigation is to apply the filter in the repository layer alongside the
ownership predicate, since both are per-query and omitting either is the same
class of bug.

### 3.4 Identifier type (`ARCH-11`)

| Type | For | Against |
|---|---|---|
| UUID | No enumeration of resources by sequential guessing; client-side generation possible | 16 bytes, wider indexes, unreadable in logs |
| `BIGSERIAL` | Compact, fast, readable | Sequential identifiers are guessable, which raises the cost of any authorization gap |

Note the interaction with `SEC-9`: with correct repository scoping, enumeration
yields only 404s, so UUID is defense in depth rather than the primary control.

---

## 4. Indexing principles (Proposed)

No index is created without a query that needs it (`CON-9`). The categories
expected to need them:

| Category | Reason |
|---|---|
| Foreign keys used for authorization scoping | Every scoped query filters on them (`NFR-21`) |
| Unique business keys (user identifier, security symbol) | Enforces `BR-6`, `BR-13` and serves lookup |
| Transaction history ordering | `AC-41.1` requires deterministic order; the sort must not be a sequential scan |
| Refresh-token lookup | Hit on every refresh; must be fast and unique |

PostgreSQL does **not** automatically index foreign key columns — only the
referenced primary key. Scoping queries filter on the referencing side, so
those indexes must be created explicitly. This is the most commonly missed
index in a schema like this.

---

## 5. Migration conventions (Proposed, pending `ARCH-4`)

| Convention | Rule |
|---|---|
| Naming | `NNNN_short_description.sql`, zero-padded, sequential |
| Direction | **Forward only.** No down-migrations. |
| Atomicity | Each migration applies inside a single transaction |
| Tracking | A `schema_migrations` table records applied versions |
| Immutability | An applied migration is never edited; corrections are new migrations |
| Idempotence of the runner | Re-running applies nothing already recorded |

**Why no down-migrations:** in production, recovery is almost always rolling
forward with a fix. A down-migration that drops a column destroys data, so it
is never actually run — writing them produces a false sense of safety and
unexercised code.

---

## 6. Open decisions owned here

| ID | Decision | Blocks |
|---|---|---|
| `ARCH-7` | `NUMERIC` precision and scale for money and quantity | `AC-36.2` |
| `ARCH-8` | Trade date as business `DATE` or `TIMESTAMPTZ` | `FR-36` |
| `ARCH-11` | Identifier type | All tables |
| `ARCH-15` | Does a derived-holdings view coexist with a constrained position row? (§3.2) | `FR-40` |
| `ARCH-16` | Naming convention for constraints and indexes | All migrations |

---

## 7. Next step

This document becomes a schema once `OQ-1`, `OQ-2`, `OQ-6`, `OQ-7`, `OQ-10`,
`OQ-12`, `OQ-17`, `OQ-18` and `SEC-3`, `SEC-4` are answered. Each resolution
should be recorded as an ADR (`../decisions/`) before the corresponding
migration is written.
