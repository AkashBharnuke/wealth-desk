# Database Design — WealthDesk

**Owner:** `docs/architecture/`. Schema design, relationships, constraints and
indexes.

**Status: no DDL exists, and none may be written in Phase 0.**

| Element | Status |
|---|---|
| Design rules (§1) | Confirmed |
| Holdings — ledger-derived (§3.1) | **Approved** — `ARCH-15` |
| SELL concurrency and locking (§3.2) | **Approved** — `ARCH-20` |
| Refresh-token table shape (§2.3) | **Approved** — `SEC-1`, `SEC-3`, `SEC-4` |
| Core entity model (§2) | **Blocked** on `OQ-1` and `OQ-6` |

`OQ-1` (is a client a user?) and `OQ-6` (cost basis method) determine **table
structure, not function bodies** — guessing either means a data migration
later. This document therefore records confirmed rules and the shape of each
decision, not a schema.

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
| Transaction | A BUY or SELL event — **the authoritative ledger** | Blocked by `OQ-6`, `OQ-7`, `OQ-9` |
| Holding | Net position per account and security | **Not a table.** Derived from the ledger per `ARCH-15` |
| Refresh token | Opaque session credential | **Settled by `SEC-1`** — hashed, with a lineage column. See §2.3 |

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

### 2.3 Refresh-token table — APPROVED shape (`SEC-1`, `SEC-3`, `SEC-4`)

The `SEC-1` approval settles this table's structure, so it is no longer
blocked:

| Requirement | Column consequence |
|---|---|
| Tokens stored **hashed** (`SEC-3`) | Store a hash of the opaque token, never the token itself. A leaked dump yields no usable tokens. |
| **Rotation** | A used token is marked rotated and cannot be presented again. |
| **Family lineage** (`SEC-4`) | A lineage column — `family_id`, or `replaced_by` forming a chain. |

Why lineage is not optional: rotation alone does not detect theft. Detection
comes from noticing a **reused** token, and the only meaningful response is
distrusting everything descended from it.

**This column must exist when the table is first created in Phase 1.** Adding
it later means migrating a table holding live sessions — all of which would
have no family, forcing either a mass sign-out or a nullable column that
weakens the check permanently.

---

## 3. Design approaches — holdings and concurrency (approved)

### 3.1 Holdings — ledger-derived (APPROVED, `ARCH-15`)

**Approved: holdings are derived from the transaction ledger. There is no
stored holdings table.** `OQ-12` is closed.

Design principles, all owner-approved:

| Principle | Consequence |
|---|---|
| Transactions are the authoritative financial ledger | Nothing else is a source of truth for position |
| Holdings are derived from **committed** transaction records | A derivation never sees uncommitted rows |
| Financial transaction records are immutable | No `UPDATE` or `DELETE` path to reconcile (confirm `OQ-9`) |
| A SELL must not exceed available holdings | `BR-23` (confirm `OQ-8`) |
| Concurrent SELLs must not oversell | `FR-40`, `R-5` |
| Validation and insertion are atomic | `NFR-14` |

| Approach | Correct by construction | Fast | Can drift |
|---|---|---|---|
| **Derived (approved)** | Yes | Slower as history grows | **No** |
| Maintained table (rejected) | Only if every writer is correct | Yes | **Yes** |

A maintained table is a cache, and a cache of financial positions that drifts
from its source is a defect that surfaces as "the numbers are wrong" long after
the cause, with no way to tell which value was ever right. The ledger cannot
drift from itself.

Accepted cost: `R-17`. Derivation scans transaction rows, so cost grows with
ledger size. Mitigated by an index on `(account_id, security_id)`; `NFR-19`
targets 500 ms at 10,000 transactions. Per `CON-9`, measure before optimizing —
and a stored holdings table is not the optimization available, since
`ARCH-15` rejects it.

---

### 3.2 Concurrent SELL safety — APPROVED (`ARCH-15`, `ARCH-20`)

#### 3.2.1 The failure being prevented

The naive implementation reads the position, compares, then inserts. Under
PostgreSQL's default READ COMMITTED isolation:

```text
T1: SELECT sum(...) -> 100        T2: SELECT sum(...) -> 100
T1: 60 <= 100, OK                 T2: 60 <= 100, OK
T1: INSERT SELL 60                T2: INSERT SELL 60
T1: COMMIT                        T2: COMMIT
                 net position = -20
```

Both transactions were atomic and both were correct in isolation. **Atomicity
was never the missing property — mutual exclusion was.** This is `R-5`, and it
is the kind of defect that passes every sequential test and fails in
production.

#### 3.2.2 Approved transaction flow

```text
1. BEGIN
2. Lock the parent investment account row                   <- ARCH-20
     SELECT id FROM investment_accounts WHERE id = $1 FOR UPDATE
3. Derive the available quantity from the transaction ledger
4. Validate the requested SELL quantity against it
5. INSERT the SELL transaction
6. COMMIT on success
7. ROLLBACK on validation or execution failure
```

Step 2 before step 3 is the whole design. Locking *after* reading leaves the
same race; the lock must be held across the read-validate-insert sequence so no
concurrent writer can interleave. Step 4 failing produces a rollback and a
`BUSINESS_RULE_VIOLATION` (422), not a 400 — the request was well-formed and
rejected on state.

**Binding implementation requirements** (`ARCH-20`):

| Requirement | Why |
|---|---|
| Every step uses the **same explicit `pg` client** and one transaction | A repository that takes its own pooled connection holds the lock on a *different* connection from the insert. The lock then protects nothing, the transaction still commits, and every single-threaded test passes. This is the most dangerous failure mode in the design. |
| The lock is acquired **before** the ledger read | Locking afterward leaves the original race intact |
| **No advisory locks** | Rejected — see §3.2.4 |
| The lock is **not** moved after the ledger read | Stated separately because it is the most likely refactoring mistake |
| A **genuinely parallel** integration test proves oversell prevention | `AC-40.1`, `NFR-47` |

#### 3.2.3 Why a `CHECK` constraint cannot do this

Required explanation, because "use a database constraint" is the normal advice
and it does not apply here.

A PostgreSQL `CHECK` constraint is evaluated **per row, against that row's own
values**. It cannot reference other rows, run an aggregate, or issue a
subquery. The invariant needed here is:

```text
SUM(buy.quantity) - SUM(sell.quantity) >= 0   -- across many rows
```

That is an **aggregate over a set of rows**, which is categorically outside what
`CHECK` can express. A `CHECK (quantity > 0)` on a single transaction row is
valid and will be used (`BR-19`); a `CHECK` on the *net position* is not
expressible.

Adjacent mechanisms and why each is rejected:

| Mechanism | Why not |
|---|---|
| `CHECK` with a subquery | Not permitted by PostgreSQL. Even if it were, it would not be evaluated against concurrent uncommitted rows. |
| `EXCLUDE` constraint | Prevents overlapping rows; cannot express a running sum. |
| Trigger running an aggregate | Runs inside the transaction and sees the same READ COMMITTED snapshot, so it reproduces the identical race. A trigger is not a lock. |
| `MATERIALIZED VIEW` with a constraint | Refreshed out of band; stale by definition at the moment of validation. |
| Stored holdings row with `CHECK (quantity >= 0)` | **Would work**, and is the strongest option in isolation — but requires the stored holdings table that `ARCH-15` rejects. |

The owner-approved position is explicit: **do not introduce a stored holdings
table merely to make a `CHECK` constraint possible.**

**Explicitly rejected: introducing a stored holdings table merely to make a
`CHECK` constraint possible.** That trades a guaranteed-correct ledger for a
cache that can drift, to gain a constraint that application-level locking
already achieves. The drift risk is permanent; the locking cost is bounded and
measurable.

The honest consequence: **the no-oversell invariant is enforced by application
logic holding a lock, not by the database schema.** That is weaker than an
unrepresentable-bad-state design, and it is why `AC-40.1` integration tests with
genuine concurrency are a condition of `ARCH-15` rather than a nice-to-have.
Without them the guarantee is designed but unproven.

#### 3.2.4 Locking strategy comparison (`ARCH-20` — decided)

**Option A — parent account row lock**

```sql
-- Serializes every SELL for this account.
SELECT id FROM investment_accounts WHERE id = $1 FOR UPDATE;
```

| | |
|---|---|
| **Granularity** | Whole account |
| **Concurrency** | One SELL at a time per account; different accounts proceed in parallel |
| **Pros** | Simple and obvious. Uses an ordinary row lock with no key scheme. Released automatically on commit or rollback. Locks a row that provably exists, so a bad identifier fails as a missing account rather than a silent no-lock. Trivially correct to review. |
| **Cons** | Over-serializes: a SELL of security X blocks an unrelated SELL of security Y in the same account (`R-16`). Requires the account row to exist and be lockable. |

**Option B — transaction-level advisory lock**

```sql
-- Serializes only this account/security pair.
SELECT pg_advisory_xact_lock($1, $2);   -- (account_key, security_key)
```

| | |
|---|---|
| **Granularity** | Account + security |
| **Concurrency** | Independent securities in the same account proceed in parallel |
| **Pros** | Matches the true contention boundary — the invariant is per account **and** security, so this is the minimal correct lock. No table row needs to exist. |
| **Cons** | **Key generation is the real hazard.** The two-argument form takes two 32-bit integers, so UUID identifiers (`ARCH-11`) must be hashed down — and a hash collision silently serializes two unrelated pairs, or worse, is indistinguishable from correct behavior in testing. The single-argument form takes one 64-bit key, requiring two identifiers packed into it. Advisory locks are invisible to the usual `FOR UPDATE` reasoning and do not appear in foreign-key or row-lock diagnostics, making contention harder to debug. Correctness depends on every writer agreeing on the key derivation, forever — one divergent call site silently disables the protection. |

#### 3.2.5 Decision — APPROVED: Option A

**Parent investment account row locking.** Option B (advisory locks) is
**rejected**.

Justification:

1. **Correctness is easier to verify.** The lock is an ordinary row lock on a
   row that must exist. There is no key derivation to get wrong, and no
   failure mode where the lock silently does nothing — which is Option B's
   worst case and is extremely hard to detect in tests.
2. **The concurrency cost is not yet real.** Over-serializing SELLs within one
   account matters only under concurrent trading on the same account, which at
   the expected scale (`NFR-19`: single instance, tens of users) does not
   occur. Per `CON-9`, this is a measurable concern, not a present one.
3. **The upgrade path is cheap and local.** Option B replaces one statement
   inside one repository method. Nothing else in the design depends on the lock
   mechanism, so adopting B later is not a migration — unlike the holdings
   decision, which would be.
4. **Option B's cost is permanent and distributed.** Every future writer must
   derive the key identically. That is a standing correctness obligation on all
   future code, traded for throughput that is not currently needed.

**Accepted trade-off, recorded explicitly rather than hidden.** Account-level
locking serializes *all* transactions within one account, **including
transactions involving different securities**: a SELL of security X blocks a
concurrent SELL of security Y in the same account. This reduced concurrency is
an accepted MVP trade-off (`R-16`). At the expected scale (`NFR-19`: single
instance, tens of users) it is not a practical constraint.

`AC-40.2` tests that *independent accounts* are not serialized. A companion
test asserting that two securities within one account proceed concurrently
would fail **by design** under Option A, and must not be written as though it
should pass.

Revisit when measurement shows lock wait time on a single account is a real
constraint — `R-16` records this. The upgrade path is Option B, replacing one
statement inside one repository method.

Interaction with `ARCH-11`: if UUID identifiers are approved, Option B's key
hashing becomes materially worse, further strengthening Option A.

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
| **`transactions (account_id, security_id)`** | **Required by `ARCH-15`.** Every SELL validation and every holdings derivation aggregates on this pair. Without it, each becomes a sequential scan over the whole ledger — `R-17` |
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

| ID | Decision | Status | Blocks |
|---|---|---|---|
| `ARCH-15` | Ledger-derived holdings, locking for concurrency (§3.1, §3.2) | **Approved, conditions** | — |
| `ARCH-20` | SELL locking — parent account row lock (§3.2.5) | **Approved** | — |
| `ARCH-7` | `NUMERIC` precision and scale for money and quantity | Open | `AC-36.2` |
| `ARCH-8` | Trade date as business `DATE` or `TIMESTAMPTZ` | Open | `FR-36` |
| `ARCH-11` | Identifier type — also affects `ARCH-20` key hashing | Open | All tables |
| `ARCH-16` | Naming convention for constraints and indexes | Open | All migrations |

`ARCH-15` remaining condition (from `../../specs/project-specification.md`
§4.0): `ARCH-20` is now approved, but the concurrency guarantee is still
**unproven** until `AC-40.1` integration tests with genuinely simultaneous SELL
requests exist and pass. The guarantee lives in application logic holding a
lock, not in a schema constraint.

---

## 7. Next step

This document becomes a schema once `OQ-1`, `OQ-2`, `OQ-6`, `OQ-7`, `OQ-10`,
`OQ-17`, `OQ-18` and `SEC-3`, `SEC-4` are answered. (`OQ-12` is closed —
resolved by `ARCH-15`.) Each resolution should be recorded as an ADR
(`../decisions/`) before the corresponding migration is written.
