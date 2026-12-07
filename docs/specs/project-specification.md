# Project Specification — WealthDesk

**Owner:** `docs/specs/`. This document is the **single source of truth for
open questions, decisions and risks**. Other documents reference these IDs and
must not restate the question text.

**ID namespaces owned here:** `OQ-n` (open product questions), `ARCH-n` (open
architecture decisions), `SEC-n` (open security decisions), `R-n` (technical
risks), `CON-n` (constraints).

---

## 1. Project definition (Confirmed)

WealthDesk is a full-stack wealth management application supporting
Administrator, Advisor and Client roles, covering authentication, user and
client management, investment accounts, BUY/SELL transactions, holdings and
portfolio valuation against mock prices.

Product context: `../product/product-overview.md`.

### 1.1 Development philosophy (Confirmed)

Specification-driven. The approved specification is the source of truth. An
unspecified business requirement is never assumed to be approved. Ambiguity is
identified, explained, offered alternatives, and escalated — never resolved
silently.

### 1.2 Technology stack (Confirmed — versions approved, see §4.0)

| Layer | Technology | Version |
|---|---|---|
| Frontend | Angular + TypeScript | 22.x |
| Backend runtime | Node.js | 24 LTS (`>=24.15.0`) |
| Backend framework | Express.js, **JavaScript** | 5.x |
| Database | PostgreSQL | 17 |
| Database access | `pg`, raw parameterized SQL, **no ORM** | 8.x |
| Validation | Zod | 4.x |
| Logging | Pino + `pino-http` | 10.x / 11.x |
| Auth | JWT access tokens + opaque refresh tokens | — |
| Reverse proxy | Nginx | — |
| Infrastructure | Docker + Docker Compose | — |
| Install model | Monorepo, independent npm projects, **no workspaces** | — |

No additional frameworks, ORMs or infrastructure components without stated
reasoning and approval.

### 1.3 Out of scope (Confirmed)

Real brokerage integration. Actual financial transactions. Real market data.

---

## 2. Constraints (Confirmed)

| ID | Constraint | Source |
|---|---|---|
| `CON-1` | Direct SQL via `pg`. No ORM without approval. | Brief §2 |
| `CON-2` | Financial data uses appropriate PostgreSQL numeric types, never floating-point. | Brief §6 |
| `CON-3` | All SQL is parameterized. | Brief §6 |
| `CON-4` | Authorization is enforced on the backend. | Brief §6 |
| `CON-5` | Data integrity is enforced with database constraints. | Brief §6 |
| `CON-6` | Operations requiring atomicity use transactions. | Brief §6 |
| `CON-7` | No hardcoded secrets; environment-based configuration. | Brief §6 |
| `CON-8` | Consistent API error responses. | Brief §6 |
| `CON-9` | No unnecessary abstractions or overengineering. | Brief §6 |
| `CON-10` | Docker Compose, Nginx and database container configuration live under `infra/`, never in the repository root. | Amendment §3 |
| `CON-11` | Development environment is Windows 11. The repository path contains spaces. | Observed |
| `CON-12` | Prices are mock data. No external market data provider. | Brief §4 |

---

## 3. Open product questions (`OQ-n`)

**UNRESOLVED except where marked CLOSED.** Each changes schema or behavior if
guessed wrong. Ordered roughly by impact. Resolution deadlines are in §7.3;
phase numbers there use the implementation plan's current numbering.

### 3.1 Identity and client model

**`OQ-1` · Is a Client a user, or a record about a person?**
Highest-impact question in the project.

- **A** — `clients` is a profile row with a nullable `user_id`. A client can
  exist before being invited to log in.
- **B** — every client is a `users` row with role `client`; `clients` holds
  only advisory metadata.

*Implications:* A supports advisors onboarding clients who never log in, which
is realistic, but makes "is this my data?" a two-hop question. B is simpler but
means creating a client requires creating credentials. This propagates into
every authorization check and into `FR` ownership rules.
*Blocks:* `PR-11`, database design, all ownership scoping.

**`OQ-2` · Can one client have more than one advisor?**
`clients.advisor_id` (one-to-many) versus an `advisor_clients` join table
(many-to-many). The brief says "assigned clients", which does not settle the
reverse direction.
*Blocks:* database design, `PR-9`.

**`OQ-3` · Is advisor-assignment history required?**
If an advisor leaves or a client is reassigned, must past transactions still
show who recorded them? If yes, `transactions` needs a `created_by_user_id`
that is never reassigned, distinct from the current advisor.
*Blocks:* database design, `J-2`.

### 3.2 Registration and bootstrap

**`OQ-4` · Who may self-register?**
The brief says "registration where permitted" and leaves it undefined.
Options: nobody (administrator creates all), clients only, or open registration
with administrator approval. Determines whether a public
`POST /auth/register` exists at all.
*Blocks:* `PR-5`, API contracts, auth implementation.

**`OQ-5` · How does the first administrator exist?**
Seed script, environment-driven bootstrap, or a one-time CLI command. Without
an answer the system is unusable after a fresh migration.
*Blocks:* Phase 1 (users table and identity).

**`OQ-22` · How are credentials delivered to a new user?**
Administrator-set initial password, or an invitation flow. An invitation flow
requires email delivery, which is currently out of scope. If
administrator-set, is a password change forced at first login?
*Blocks:* `J-1`.

### 3.3 Transactions and holdings

**`OQ-6` · Cost basis method.** Average cost, FIFO, or LIFO?
*Implications:* Average cost needs one `avg_cost` per holding, updated on BUY.
FIFO requires individual tax lots with remaining quantities, and a SELL
consumes lots oldest-first. **These are different schemas, not different
functions.** Deciding later means a data migration.
*Blocks:* `PR-13`, `PR-20`, database design, holdings logic.

**`OQ-7` · Are fractional shares allowed?**
`NUMERIC` with a fractional scale versus integer quantities. Affects column
types and every quantity constraint.
*Blocks:* database design, `ARCH-7`.

**`OQ-8` · May a SELL exceed holdings?**
The brief implies no. "No" must be stated as a business rule and enforced
correctly under concurrency — see `R-5`.
*Blocks:* `J-4`, business rules, transaction logic.

**`OQ-9` · Can a transaction be edited or deleted after recording?**
Financial systems normally forbid this and use reversing entries. If edits are
permitted, holdings must be fully recomputable and an audit trail becomes
mandatory.
*Blocks:* `PR-23`, API contracts, database design.

**`OQ-10` · Is cash tracked?**
Does an investment account hold a cash balance that a BUY debits, or are BUYs
recorded without funding checks? Cash tracking adds deposits and withdrawals —
a real scope increase.
*Blocks:* `PR-12`, database design.

**`OQ-11` · Multi-currency?**
Assumed single currency unless stated. Mixing currencies without an FX model
produces silently wrong portfolio totals.
*Blocks:* database design, portfolio valuation.

> **`OQ-12` is CLOSED — RESOLVED by `ARCH-15`.** Holdings are derived from the
> transaction ledger. No stored holdings table. The ID is retained, not reused.
> Remaining concurrency question moved to `ARCH-20`.

### 3.4 Securities and prices

**`OQ-13` · Who manages the securities master?** Administrator only, or
advisors too?
*Blocks:* permission matrix, API contracts.

**`OQ-14` · Mock price source.**
A static column on `securities`, a `security_prices` time-series table, or a
deterministic generator. A price history table is required for any time-series
view later.
*Blocks:* `PR-20`, database design.

### 3.5 Portfolio definitions

**`OQ-15` · Exact formulas.** Needed because small differences change the
numbers users see:

- Does **invested value** subtract proceeds of sales, or sum only BUY cost?
- Is **allocation** by market value or by cost?
- Is **unrealized gain** in scope? **Realized gain**?
- Are **net holdings** per account, per client, or both?

*Blocks:* `PR-19`, `PR-20`, `PR-21`, acceptance criteria.

### 3.6 Lifecycle and roles

> **`OQ-16` is intentionally unused.** The number was vacated during drafting
> and is left as a gap rather than reassigned. IDs are stable identifiers: if
> `OQ-16` were reused for a different question, any note or review comment
> referring to the original would silently point at the wrong thing.

**`OQ-17` · Hard delete or soft delete?**
Financial records normally never hard-delete. Applies to users, clients,
accounts and securities independently.
*Blocks:* `PR-7`, `PR-23`, database design.

**`OQ-18` · Can a user hold multiple roles?**
A single `role` column versus a `user_roles` join table. Relevant if, for
example, an advisor is also a client of the firm.
*Blocks:* database design, authorization design.

**`OQ-19` · May an administrator record transactions?**
The brief grants administrators read access to all portfolio information and
lists transaction recording only under Advisor. Segregation of duties argues
read-only; practical correction argues otherwise.
*Blocks:* permission matrix, API contracts.

**`OQ-20` · Can a client update their own profile?**
*Blocks:* permission matrix.

**`OQ-21` · When an advisor creates a client, is self-assignment automatic?**
*Blocks:* `PR-11`, `J-2`.

---

## 4. Architecture decisions (`ARCH-n`)

§4.0 records **owner-approved** decisions. Everything from `ARCH-4` onward
remains open.

---

### 4.0 Approved decisions

Approved by the project owner. Recorded as ADRs in
`../architecture/decisions/`. These are **Confirmed**, not recommendations.

#### `ARCH-1` · Component versions — APPROVED

| Component | Approved | Pin | Verified |
|---|---|---|---|
| Node.js | **24 LTS** | `>=24.15.0 <25` | Latest 24.x is 24.23.0 |
| Express | **5.x** | `^5.3.0` | `engines: node >= 18` ✓ |
| PostgreSQL | **17** | `postgres:17-alpine` | Server version; see host-client note |
| Angular | **22.x** | `^22.3.0` | `engines: node ^22.22.3 \|\| ^24.15.0 \|\| >=26.0.0` |
| TypeScript (frontend only) | Angular 22 default | per Angular | — |
| `pg` | **8.x** | `^8.23.1` | `engines: node >= 8` ✓ |
| Zod | **4.x** | `^4.6.7` | No engines constraint |
| Pino | **10.x** | `^10.4.0` | No engines constraint |
| `pino-http` | **11.x** | `^11.0.0` | Express 5 compatible |

**Compatibility verified** against the npm registry on 2026-12-07, not assumed.
Two findings materially affect Phase 1:

1. **Angular 22 requires Node `^24.15.0` on the 24 line**, not merely "Node
   24". Node 24.0–24.14 is rejected by the caret. Any Dockerfile or `engines`
   field must pin `>=24.15.0`, and `node:24-alpine` must be confirmed to
   resolve at or above that patch. This is the tightest constraint in the
   stack, so Node 24 is selected to satisfy Angular rather than the reverse.
2. **The local toolchain cannot build this stack as installed.** The host has
   Angular CLI 17.3.17 on Node 22.19.0, and the CLI itself reports
   `Node: 22.19.0 (Unsupported)`. Phase 1 must begin by upgrading the host Node
   to 24.15.0+ and installing Angular CLI 22. Recorded as `R-14`.

Express 5 is chosen over 4 because async errors propagate to the error handler
without a wrapper, removing a whole class of boilerplate and a common source of
unhandled rejections.

**Host PostgreSQL client note (supersedes part of `R-2`):** the host `psql`
15.17 does **not** change the approved server version. Database administration
and migration commands run a PostgreSQL 17 client **inside the database
container** (`docker compose exec db psql ...`). A host client upgrade is
therefore optional convenience, not a prerequisite. `R-2` is reduced from a
version conflict to an operational convention.

#### `ARCH-2` · Backend language — APPROVED: **JavaScript**

The backend is JavaScript with Express 5. Not TypeScript.

This reverses the earlier recommendation of TypeScript on both sides. The
consequence is accepted deliberately: request and response shapes are **not**
compile-checked across the frontend/backend boundary, so that contract is held
by `../architecture/api/api-contracts.md`, Zod schemas at the boundary
(`ARCH-5`), and integration tests — not by the type system.

Also approved, to prevent scope drift: **no NestJS**, no alternative backend
framework, and **no ORM** (`CON-1`). Raw parameterized SQL via `pg`.

#### `ARCH-3` · Repository install model — APPROVED

Monorepo with **independent npm projects** in `frontend/` and `backend/`.

**npm workspaces are explicitly not used.** Each project has its own
`package.json` and its own `node_modules`. Rationale: workspace hoisting
interacts awkwardly with Docker layer caching, and independent installs let
each service be built in isolation with its own lockfile.

#### `ARCH-17` · Validation library — APPROVED: **Zod**

Supersedes the open recommendation previously under `ARCH-5`. Zod owns request
body, parameter and query validation at the trust boundary (`FR-50`). Schemas
live in `backend/src/validators/`.

Note the interaction with `ARCH-2`: with a JavaScript backend, Zod provides
runtime validation only — there is no compile-time type derivation. Its value
here is a single declarative rejection point before business logic, not typing.

#### `ARCH-18` · Logging — APPROVED: **Pino**

Supersedes the open recommendation previously under `ARCH-10`
("start with `console`"). Centralized structured logging is now a project-wide
requirement, not a deferred optimization.

Full design: `../architecture/system-architecture.md` §8.
Requirements: `NFR-41`–`NFR-46`, `FR-56`–`FR-58`.

#### `ARCH-19` · Authentication bootstrap — APPROVED: **`isReady` gate**

The Angular application exposes an `isReady` state; protected navigation waits
for authentication initialization to settle. Resolves the bootstrap question
previously left open in `../architecture/system-architecture.md` §9.

Full lifecycle:
`../architecture/security/authentication-and-authorization.md` §8.

#### `ARCH-15` · Holdings and concurrent SELL safety — APPROVED with conditions

Holdings are **derived from the transaction ledger**. No stored holdings table.
Concurrency is handled by locking inside the write transaction.

This resolves the conflict previously recorded here between deriving holdings
and constraining a stored position row. The project owner approved
ledger-derived holdings; the `CHECK`-constraint option is therefore rejected,
and `OQ-12` is closed in favour of derivation.

**Conditions attached — this is not unconditionally settled:**

- The MVP locking strategy is recommended, not yet owner-approved — see
  `ARCH-20`.
- Correctness depends on integration tests with genuinely simultaneous SELL
  requests (`AC-40.1`). Until those exist and pass, the concurrency guarantee
  is designed but unproven.

Full analysis, locking options and the `CHECK`-constraint explanation:
`../architecture/database/database-design.md` §3.2.

---

#### `SEC-1` · Token storage — APPROVED

**Access token in Angular application memory; refresh token in an HttpOnly
cookie.** Supersedes the open recommendation; `SEC-1` is closed.

Binding principles:

| Principle | Consequence |
|---|---|
| Access token held in Angular memory only | Never `localStorage`, `sessionStorage`, or a readable cookie (`BR-4`). A reload has no token and must silently refresh — this is why `ARCH-19` exists. |
| Refresh token delivered via HttpOnly cookie | Script cannot read it, so an XSS cannot exfiltrate a long-lived credential |
| Refresh tokens stored **hashed** server-side | A database disclosure yields no usable tokens (`SEC-3` recommendation now load-bearing) |
| Refresh-token **rotation** | Each use issues a new token and invalidates the presented one (`FR-4`, `BR-2`) |
| **Token-family lineage** with reuse detection and revocation | Requires a lineage column; reuse of a rotated token revokes the family (`SEC-4` recommendation now load-bearing) |
| Documented Angular bootstrap lifecycle preserved | `ARCH-19`; three states, protected routes wait |
| Concurrent refresh must not storm | Single-flight on the frontend plus backend tolerance (`SEC-5`, still open) |
| Cookie security, CSRF defense, Origin validation, production `Secure` | Per the security specification |

Two consequences the owner should see stated plainly:

1. **This decision promotes `SEC-3` and `SEC-4` from recommendations to
   requirements.** Hashed storage and family lineage are named in the approval,
   so they are no longer open — both are recorded as closed below. `SEC-4` in
   particular adds a **lineage column** to the refresh-token schema, which must
   exist before Phase 1 writes that table.
2. **`SEC-5` remains open and is now the only unresolved piece of the refresh
   path.** The approval requires that concurrent refresh "must not create
   refresh storms", but frontend single-flight cannot coordinate across browser
   tabs. The backend tolerance mechanism — grace window or atomic
   single-winner — is still a decision. Without it, two tabs refreshing
   simultaneously can trip family revocation and sign the user out
   (`R-6`, `AC-8.1`).

Design detail: `../architecture/security/authentication-and-authorization.md`.

#### `ARCH-20` · SELL locking strategy — APPROVED

**Parent investment account row locking.** Option B (advisory locks) is
rejected.

Approved workflow, in this exact order:

```text
1. BEGIN
2. Lock the parent investment account row (SELECT ... FOR UPDATE)
3. Derive available quantity from the transaction ledger
4. Validate the requested SELL quantity
5. INSERT the transaction if valid
6. COMMIT on success
7. ROLLBACK on failure
```

Binding implementation requirements:

| Requirement | Why it is binding |
|---|---|
| All operations use the **same explicit `pg` client** and one database transaction | A repository that takes its own pooled connection holds the lock on a different connection from the insert — the lock then protects nothing, and every single-threaded test still passes |
| The lock is acquired **before** reading the ledger | Locking after the read leaves the original race intact |
| **Do not** substitute advisory locks | Rejected: a hashed key can collide or diverge between call sites and still succeed, silently disabling mutual exclusion |
| **Do not** move the lock after the ledger read | Same as above, stated separately because it is the most likely refactoring mistake |
| A **genuine parallel** integration test validates oversell prevention | `AC-40.1`, `NFR-47`. A sequential test passes against code that oversells. |

**Accepted trade-off, documented rather than hidden:** account-level locking
serializes *all* transactions within one account, **including transactions
involving different securities**. A SELL of security X blocks a concurrent SELL
of security Y in the same account. This reduced concurrency is an accepted MVP
trade-off (`R-16`); at the expected scale (`NFR-19`: single instance, tens of
users) it is not a practical constraint. Revisit only on measurement.

Rationale and the full Option A/B comparison:
`../architecture/database/database-design.md` §3.2.

#### `ARCH-21` · Git branch strategy — APPROVED

**`dev` is the active development and integration branch. `main` is the stable
baseline.**

| Rule | Detail |
|---|---|
| Active branch | `dev` — ongoing development and integration |
| Stable baseline | `main` — preserved; not the working branch |
| History | **Never** rewrite, reset, amend, or force-push existing history |
| Before changes | Inspect actual repository state; never assume a prior report still holds |
| Uncommitted work | Never overwrite uncommitted changes |
| Merges and disruptive operations | Require **explicit owner approval** |

Observed state at approval time: `main`, `dev` and `origin/main` all point at
`c561420`, so the branches have not yet diverged.

Full workflow: `../../CLAUDE.md` §7.

### 4.1 Open architecture decisions

**UNRESOLVED from `ARCH-4` onward.**

> **`ARCH-1`, `ARCH-2`, `ARCH-3` are APPROVED.** Their text has moved to §4.0
> below. They are no longer open and must not be re-litigated without a
> superseding ADR.

**`ARCH-4` · Migration runner.**
Hand-rolled (read `migrations/*.sql`, compare against a `schema_migrations`
table, apply inside a transaction) versus a library.
*Recommendation:* hand-rolled. No dependency, and more instructive.
*Related:* forward-only migrations, no down-migrations — a down-migration that
drops a column destroys data and is never run in practice.

> **`ARCH-5` is CLOSED — superseded by `ARCH-17` (Zod approved).** The ID is
> retained rather than reused, so existing references remain valid.

**`ARCH-6` · Test framework and integration strategy.**
`node:test` (built in, zero dependencies) versus Vitest or Jest.
*Recommendation:* `node:test` plus Supertest. For integration tests, a separate
test database with each test wrapped in a transaction that is rolled back at
teardown — fast, and no extra infrastructure.

**`ARCH-7` · Numeric precision and scale.**
*Recommendation:* `NUMERIC(19,4)` for money and `NUMERIC(18,6)` for quantity,
pending `OQ-7` and `OQ-11`. Also needs a decision on the API representation of
`NUMERIC` — see `R-4`.

**`ARCH-8` · Trade date type.**
Business `DATE` versus `TIMESTAMPTZ`. A trade date is arguably a business date
with no time component; mixing the two causes off-by-one-day bugs across
timezones.

**`ARCH-9` · Nginx in development.**
Does the Angular dev server sit behind Nginx (realistic, complicates HMR), or
does development bypass Nginx with only production using it?
*Recommendation:* Nginx in front from the first phase, so cookie paths, origins
and CORS behave identically in both environments.

> **`ARCH-10` is CLOSED — superseded by `ARCH-18` (Pino approved).** The
> earlier recommendation to start with `console` is withdrawn: centralized
> structured logging is now a project-wide requirement from Phase 1.

> **`ARCH-20` is APPROVED and CLOSED.** Parent investment account row locking.
> Full text in §4.0 (`ARCH-20`). Option B (advisory locks) is rejected; the
> comparison is retained in
> `../architecture/database/database-design.md` §3.2.4 as historical context.

### 4.1a Delegated architecture decisions

These `ARCH-n` IDs are registered here to keep the namespace single-owned, but
their full text lives with the design they belong to. This index is
authoritative for **which IDs exist**; the linked document is authoritative for
**what each one says**.

| ID | Decision | Full text |
|---|---|---|
| `ARCH-11` | Identifier type — UUID or `BIGSERIAL` | `../architecture/api/api-contracts.md` §7, `../architecture/database/database-design.md` §3.4 |
| `ARCH-12` | Are role change and activation separate endpoints from profile update? | `../architecture/api/api-contracts.md` §7 |
| `ARCH-13` | Default and maximum collection `limit` | `../architecture/api/api-contracts.md` §7 |
| `ARCH-14` | `PATCH` partial-update versus `PUT` full-replacement semantics | `../architecture/api/api-contracts.md` §7 |
| `ARCH-16` | Naming convention for constraints and indexes | `../architecture/database/database-design.md` §6 |

`ARCH-15` was previously listed here as a delegated open decision. It is now
**approved with conditions** and recorded in §4.0 above; its full analysis
remains in `../architecture/database/database-design.md` §3.2.

### 4.2 `ARCH-n` namespace index

Single-owned by this document. One row per ID, no gaps unexplained.

| ID | Subject | Status | Authoritative text |
|---|---|---|---|
| `ARCH-1` | Component versions | **Approved** | §4.0 |
| `ARCH-2` | Backend language — JavaScript | **Approved** | §4.0 |
| `ARCH-3` | Install model — independent npm projects | **Approved** | §4.0 |
| `ARCH-4` | Migration runner | Open | §4.1 |
| `ARCH-5` | *(closed — superseded by `ARCH-17`)* | Closed | §4.1 |
| `ARCH-6` | Test framework and integration strategy | Open | §4.1 |
| `ARCH-7` | Numeric precision and scale | Open | §4.1 |
| `ARCH-8` | Trade date type | Open | §4.1 |
| `ARCH-9` | Nginx in development | Open | §4.1 |
| `ARCH-10` | *(closed — superseded by `ARCH-18`)* | Closed | §4.1 |
| `ARCH-11` | Identifier type | Open | API contracts §7, DB design §3.4 |
| `ARCH-12` | Role change endpoint shape | Open | API contracts §7 |
| `ARCH-13` | Collection `limit` defaults | Open | API contracts §7 |
| `ARCH-14` | `PATCH` versus `PUT` semantics | Open | API contracts §7 |
| `ARCH-15` | Ledger-derived holdings + locking | **Approved, conditions** | §4.0; DB design §3.2 |
| `ARCH-16` | Constraint and index naming | Open | DB design §6 |
| `ARCH-17` | Validation library — Zod | **Approved** | §4.0 |
| `ARCH-18` | Logging — Pino | **Approved** | §4.0 |
| `ARCH-19` | Auth bootstrap — `isReady` | **Approved** | §4.0; auth design §8 |
| `ARCH-20` | SELL locking — parent account row lock | **Approved** | §4.0; DB design §3.2 |
| `ARCH-21` | Git branch strategy — `dev` active, `main` baseline | **Approved** | §4.0; `CLAUDE.md` §7 |

### 4.3 `SEC-n` namespace index

| ID | Subject | Status | Authoritative text |
|---|---|---|---|
| `SEC-1` | Token storage — memory + HttpOnly cookie | **Approved** | §4.0 |
| `SEC-2` | Token lifetimes | Open — recommendation | §5 |
| `SEC-3` | Token storage format — hashed | **Closed by `SEC-1`** | §5 |
| `SEC-4` | Reuse response — family revocation | **Closed by `SEC-1`** | §5 |
| `SEC-5` | Concurrent refresh — backend tolerance | **Open** | §5 |
| `SEC-6` | Password hashing | Open — recommendation | §5 |
| `SEC-7` | Password policy | Open — recommendation | §5 |
| `SEC-8` | Rate limiting | Open — recommendation | §5 |
| `SEC-9` | 403 or 404 cross-tenant | Open — recommendation | §5 |
| `SEC-10` | Deactivation semantics | **Open** | §5 |
| `SEC-11` | Audit logging scope | **Open** | §5 |
| `SEC-12` | Development secret management | Open — recommendation | §5 |

---

## 5. Open security decisions (`SEC-n`)

**All UNRESOLVED.** Several are expensive to change after implementation.

> **`SEC-1` is APPROVED and CLOSED.** Access token in Angular memory; refresh
> token in an HttpOnly cookie. Full text in §4.0 (`SEC-1`). The options
> comparison that led here is retained in
> `../architecture/security/authentication-and-authorization.md` §2 as
> historical context.

**`SEC-2` · Token lifetimes.** *Recommendation:* 15-minute access token,
7-day refresh token with rotation.

> **`SEC-3` is CLOSED — RESOLVED by the `SEC-1` approval**, which names
> "refresh tokens stored hashed server-side". Store a hash of the opaque token,
> never the token itself, so a leaked database dump yields no usable tokens.
> A fast hash is correct here: the token is high-entropy random, so a
> deliberately slow hash would add refresh latency for no security gain —
> unlike passwords, which need `SEC-6` slowness.

> **`SEC-4` is CLOSED — RESOLVED by the `SEC-1` approval**, which names
> "token-family lineage and reuse detection/revocation". Reuse of an
> already-rotated token indicates theft; the response is to revoke the
> **entire token family**, not just that token. Rotation alone does not detect
> theft — detection comes from noticing reuse.
> **Schema consequence:** this requires a lineage column (`family_id`, or
> `replaced_by` forming a chain) on the refresh-token table. It must exist when
> that table is first created in Phase 1, not added later to a table holding
> live sessions.

**`SEC-5` · Concurrent refresh.** UNRESOLVED — **deferred to Phase 1 planning
by owner decision.**

Two tabs, one expired access token, two simultaneous refreshes with the same
token. Under strict rotation the second is a reuse, which under `SEC-4` family
revocation signs the user out — a false positive on entirely legitimate
behavior (`J-6`, `R-6`).

**Neither approach is approved. Neither may be implemented** until the owner
approves one explicitly.

| Option | Mechanism | Trade-off |
|---|---|---|
| Grace window | A token rotated within N seconds may be reused once, returning the same successor | Small window in which a stolen token works; simple |
| Atomic single-winner | A conditional update means exactly one request rotates; losers wait and receive the successor | No weakened window; more intricate |

Why this is consequential rather than optional: the approved `SEC-1` requires
that concurrent refresh not create refresh storms. Frontend single-flight
handles multiple requests **within one tab**, but separate tabs do not share an
in-memory refresh promise, so backend tolerance is the only mechanism that can
deliver the approved requirement. Frontend coordination is an optimization;
backend tolerance is the correctness guarantee.

**Phase 1 planning must present**, for owner decision:

| Required in the presentation |
|---|
| Grace-window approach |
| Atomic single-winner approach |
| Cross-tab concurrency implications |
| Security implications |
| Implementation complexity |
| Failure and recovery scenarios |
| Recommended MVP approach, with justification |

*Blocks:* `PR-4`, `FR-8`, `AC-8.1`, `J-6`.
*Must be resolved by:* **Phase 1**, with explicit owner approval before
implementation.


**`SEC-6` · Password hashing.** bcrypt versus Argon2id. Argon2id is the current
recommendation but needs native compilation, which interacts badly with Alpine
images. *Recommendation:* bcrypt with cost 12 — well understood, no native
build pain.

**`SEC-7` · Password policy.** *Recommendation:* minimum 12 characters, no
composition rules. A breached-password check only if approved.

**`SEC-8` · Rate limiting.** Login without rate limiting is credential-
stuffable. *Recommendation:* in scope for login and refresh, implemented in
Nginx rather than application code — fewer moving parts.

**`SEC-9` · 403 or 404 for another advisor client?**
Returning 403 confirms the resource exists, which is information disclosure.
*Recommendation:* **404** for cross-tenant access.
*Blocks:* `PR-15`, `PR-18`, API contracts.

**`SEC-10` · Deactivation semantics.** When a user is deactivated, are existing
access tokens honored until expiry, or revoked immediately? Immediate
revocation requires a database check on every request, or a token-version
counter — a real architectural cost.
*Blocks:* `PR-6`, `J-7`.

**`SEC-11` · Audit logging.** Is an audit trail of privileged actions (role
changes, deactivations, transaction entry) in the initial scope?
*Blocks:* `PR-10`.

**`SEC-12` · Development secret management.** *Recommendation:* `.env` plus a
committed `.env.example`, with `.env` gitignored from the first commit.
*Status:* implemented in Phase 0 as the working assumption; confirm.

---

## 6. Technical risks (`R-n`)

| ID | Risk | Impact | Mitigation |
|---|---|---|---|
| `R-1` | Repository path contains spaces (`Practice Projects`, `Portfolio POrojs`, …) | Unquoted shell arguments and some Docker bind mounts fail on Windows | Quote every path. If mounts misbehave, relocate the repository to a space-free path. |
| `R-2` | Host `psql` 15.17 versus the approved PostgreSQL 17 server | **Reduced to an operational convention.** A host 15 client cannot `pg_dump` a 17 server | **Resolved by convention:** all administration and migration commands run a PostgreSQL 17 client inside the container (`docker compose exec db psql ...`). A host client upgrade is optional convenience. The approved server version is unaffected. |
| `R-3` | Floating-point money | Silent, compounding monetary error | `NUMERIC` per `CON-2` and `ARCH-7`. Never JavaScript `number` arithmetic for money. |
| `R-4` | `pg` returns `NUMERIC` as a string | Developers `parseFloat` it and reintroduce `R-3` | Keep `NUMERIC` as strings across the API boundary. Do arithmetic in SQL or an approved decimal library. Decide and document under `ARCH-7`. |
| `R-5` | Race condition on SELL | Two concurrent SELLs both pass a holdings check and oversell | A transaction gives atomicity, not mutual exclusion. Under READ COMMITTED both can read quantity 100 and both approve selling 60. Requires `SELECT ... FOR UPDATE` on the position, or a database-level constraint. |
| `R-6` | Concurrent refresh storm | Users randomly signed out; hard to reproduce | Explicit design under `SEC-5`, plus a test firing parallel refreshes. |
| `R-7` | Cookie and origin mismatch between development and production | Auth works locally, breaks in production | Nginx in front from the first phase (`ARCH-9`); identical origin in both environments. |
| `R-8` | Angular hot reload inside Docker on Windows | Filesystem events do not propagate into containers; slow development loop | Run the Angular dev server on the host during development; containerize only for production builds. Or enable polling. |
| `R-9` | Migration drift | Local schema diverges from migration files | Migrations are the only path to schema change. Rebuild from scratch as a routine check. |
| `R-10` | Scope creep from unresolved questions | Guessed business rules get baked in, then need migrations | Answer each `OQ` before the phase that depends on it starts. |
| `R-11` | Holdings recomputation cost | Portfolio views slow as transactions accumulate | Derive via a SQL view first; measure before adding a materialized table (`OQ-12`). |
| `R-12` | Secrets committed to Git | Credential leak, permanent in history | `.gitignore` present in the first commit, before any `.env` exists. |
| `R-13` | Timezone handling | Transaction dates shift across boundaries | `TIMESTAMPTZ` in UTC; resolve `ARCH-8` for trade dates. |
| `R-14` | **Host toolchain cannot build the approved stack.** Angular CLI 17.3.17 on Node 22.19.0; the CLI reports `Node: 22.19.0 (Unsupported)`. Angular 22 requires Node `^24.15.0` on the 24 line — 24.0–24.14 is rejected | Phase 1 fails at the first scaffold command | Upgrade host Node to 24.15.0+ and install Angular CLI 22 as the first Phase 1 task. Pin `>=24.15.0` in `engines` and confirm `node:24-alpine` resolves at or above it. |
| `R-15` | **No compile-time contract between frontend and backend** — a consequence of `ARCH-2` (JavaScript backend) | A response shape change breaks the Angular client silently; TypeScript on the frontend infers nothing about the real payload | Accepted deliberately. Contract held by `../architecture/api/api-contracts.md`, Zod schemas at the boundary, and integration tests. Frontend interfaces are hand-written and must be updated with the contract. |
| `R-16` | **Lock contention on a busy account** under `ARCH-20` Option A — the account row lock serializes all SELLs for that account, including different securities | Throughput ceiling per account; a slow transaction blocks unrelated sells | Acceptable at expected scale (`NFR-19`). Measure before changing. Upgrade path is Option B (advisory lock keyed on account + security), documented in the database design §3.2. |
| `R-17` | **Derived holdings scan cost grows with ledger size** — a consequence of `ARCH-15` | Portfolio and SELL validation slow as transactions accumulate | Index `(account_id, security_id)`. `NFR-19` targets 500 ms at 10,000 transactions. Measure before introducing any cache; a stored holdings table is explicitly rejected by `ARCH-15`. |
| `R-18` | **Secrets reaching logs** via Pino (`ARCH-18`) | Passwords, tokens, cookies or `Authorization` headers in log output is a credential leak with long retention | Pino `redact` configured before the logger is first used, not afterward. `NFR-44`, `FR-57`, `AC-57.1`. |

---

## 7. Decision status and resolution deadlines

Four distinct categories. Conflating them is what allows a guess to be built
on as though approved.

### 7.1 Owner-approved — Confirmed, build against these

| ID | Decision |
|---|---|
| `ARCH-1` | Node 24 LTS (`>=24.15.0`), PostgreSQL 17, Express 5, Angular 22, `pg` 8 |
| `ARCH-2` | JavaScript backend; no NestJS, no ORM |
| `ARCH-3` | Monorepo, independent npm projects, no workspaces |
| `ARCH-15` | Ledger-derived holdings (conditions in §4.0) |
| `ARCH-17` | Zod validation |
| `ARCH-18` | Pino centralized logging |
| `ARCH-19` | `isReady` authentication bootstrap |
| `ARCH-20` | SELL locking — parent investment account row lock |
| `ARCH-21` | Git strategy — `dev` active, `main` stable baseline |
| `SEC-1` | Access token in Angular memory; refresh token in HttpOnly cookie |
| `SEC-3` | Refresh tokens stored hashed — closed by `SEC-1` |
| `SEC-4` | Token-family lineage with reuse revocation — closed by `SEC-1` |
| `OQ-12` | Closed — resolved by `ARCH-15` |

**Phase 1 is unblocked** on decisions. The remaining prerequisite is the host
toolchain upgrade (`R-14`).

### 7.2 Recommendation awaiting approval

A recommendation is **not** approval. These may be built against only once the
owner confirms. Phase numbers refer to the four-phase roadmap in
`../architecture/implementation-plan.md`.

| ID | Recommendation | Needed by |
|---|---|---|
| `ARCH-4` | Hand-rolled forward-only migration runner | **Phase 1** |
| `ARCH-6` | `node:test` + Supertest; transaction-rollback integration tests | **Phase 1** |
| `ARCH-7` | `NUMERIC(19,4)` money, `NUMERIC(18,6)` quantity | **Phase 1** |
| `ARCH-9` | Nginx in front in development too | **Phase 1** |
| `ARCH-11` | Identifier type — UUID or `BIGSERIAL` | **Phase 1** |
| `SEC-2` | 15-minute access, 7-day refresh | **Phase 1** |
| `SEC-6` | bcrypt cost 12 | **Phase 1** |
| `SEC-7` | Minimum 12 characters, no composition rules | **Phase 1** |
| `SEC-8` | Rate limit login and refresh, in Nginx | **Phase 1** |
| `SEC-9` | 404 for cross-tenant access | **Phase 2** |
| `SEC-12` | `.env` plus committed `.env.example` | **Phase 1** |

Phase 1 now carries most of these, because it owns authentication, the database
foundation and the container stack. They should be resolved during the Phase 1
planning step rather than discovered mid-implementation.

### 7.3 Genuinely unresolved product questions

Not guessed, not silently decided. Each carries the phase by which it must be
answered.

| ID | Decision required | Why it matters | Resolve by |
|---|---|---|---|
| `OQ-1` | Is a client a user, or a record about a person? | Changes every ownership predicate in the repository layer | **Phase 2** |
| `OQ-2` | One advisor per client, or many? | `advisor_id` column versus join table | **Phase 2** |
| `OQ-3` | Is advisor-assignment history required? | Needs an immutable `created_by_user_id` on transactions | **Phase 2** |
| `OQ-4` | Who may self-register? | Determines whether a public register endpoint exists | **Phase 1** |
| `OQ-5` | First-administrator bootstrap | System is unusable after a fresh migration without it | **Phase 1** |
| `OQ-6` | Average cost, FIFO or LIFO? | **Different schemas**, not different functions | **Phase 3** |
| `OQ-7` | Fractional shares? | Quantity column type and every quantity constraint | **Phase 1** |
| `OQ-8` | May a SELL exceed holdings? | `BR-23`; the rule `ARCH-15` enforces | **Phase 3** |
| `OQ-9` | Are transactions editable after recording? | Immutability assumed by `ARCH-15`; confirm | **Phase 3** |
| `OQ-10` | Is cash tracked? | Adds deposits, withdrawals, funding validation — real scope increase | **Phase 2** |
| `OQ-11` | Multi-currency? | Mixing currencies without FX silently corrupts totals | **Phase 2** |
| `OQ-13` | Who manages the securities master? | Permission matrix, API surface | **Phase 2** |
| `OQ-14` | Mock price source — column, history table, or generator? | A history table is needed for any time-series view later | **Phase 2** |
| `OQ-15` | Exact portfolio formulas | Determines what the correct numbers even are | **Phase 3** |
| `OQ-17` | Hard or soft delete? | Financial records normally never hard-delete | **Phase 1** |
| `OQ-18` | Multiple roles per user? | `role` column versus join table | **Phase 1** |
| `OQ-19` | May an administrator record transactions? | Segregation of duties | **Phase 3** |
| `OQ-20` | May a client update their own profile? | Permission matrix | **Phase 2** |
| `OQ-21` | Advisor self-assignment on client creation? | `FR-22` behavior | **Phase 2** |
| `OQ-22` | How are credentials delivered to a new user? | Invitation flow would need email, currently out of scope | **Phase 2** |
| `SEC-5` | Backend concurrent-refresh tolerance | `ARCH-19` handles the frontend half only | **Phase 1** |
| `SEC-10` | Deactivation — immediate or on expiry? | `AC-11.1` needs opposite assertions per option | **Phase 1** |
| `SEC-11` | Audit logging in initial scope? | `PR-10`, `FR-55` | **Phase 2** |

**`OQ-16` remains intentionally vacant** (§3.6). Not reused.

### 7.4 Implementation details — decide at implementation time

No architectural weight; recorded so they are not mistaken for open
architecture: `ARCH-12`, `ARCH-13`, `ARCH-14`, `ARCH-16`.

`ARCH-11` (identifier type) is **not** in this category — it touches every
table and is listed in §7.2 as a Phase 1 decision.

---

## 7a. Immediate Phase 1 prerequisite — environment, not a decision

See `R-14`. Verified 2026-12-07:

| Component | Installed | Required | Status |
|---|---|---|---|
| Node.js | 22.19.0 | `>=24.15.0 <25` (`ARCH-1`) | **Fails** |
| Angular CLI | 17.3.17 | 22.x | **Fails** |
| npm | 10.9.3 | bundled with Node 24 | Will update with Node |
| Docker Engine | 29.9.3 | any current | OK |
| Docker Compose | v5.7.0 | v2+ | OK |
| Host `psql` | 15.17 | not required | OK — `R-2` convention |

Angular 22 declares `node: ^22.22.3 || ^24.15.0 || >=26.0.0`. The installed
22.19.0 fails **both** viable branches: it is below `22.22.3` on the 22 line,
and not on the 24 line at all. `ARCH-1` approves Node 24, so the target is
**24.15.0 or later**.

Phase 1 must therefore begin with a host upgrade: Node to 24.15.0+ and Angular
CLI 22. The approved stack cannot be scaffolded on the toolchain as installed.
No software is installed or upgraded as part of Phase 0.

---

## 8. Related documents

| Document | Purpose |
|---|---|
| `functional-specification.md` | Functional requirements and business rules |
| `non-functional-requirements.md` | Quality attributes |
| `acceptance-criteria.md` | Verification conditions |
| `../architecture/implementation-plan.md` | Phases and their blockers |
| `../architecture/decisions/README.md` | ADR process; records resolved decisions |
