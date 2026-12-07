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

**All UNRESOLVED.** Each changes schema or behavior if guessed wrong. Ordered
roughly by impact.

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
*Blocks:* Phase 2 of the implementation plan.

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
`../architecture/security/authentication-and-authorization.md` §9.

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

**`ARCH-20` · SELL locking strategy.** UNRESOLVED — recommendation pending
approval.

Which lock serializes concurrent SELL validation:

- **A** — parent account row lock (`SELECT ... FOR UPDATE` on the account).
- **B** — transaction-level advisory lock keyed on account + security.

*Recommendation:* **Option A for MVP.** Full comparison, key-generation
concerns and the upgrade path:
`../architecture/database/database-design.md` §3.2.
*Blocks:* Phase 9 implementation of `FR-40`.
*Must be resolved by:* Phase 9.

### 4.1 Delegated architecture decisions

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
| `ARCH-19` | Auth bootstrap — `isReady` | **Approved** | §4.0; auth design §9 |
| `ARCH-20` | SELL locking strategy | Open — recommendation | §4.1; DB design §3.2 |

---

## 5. Open security decisions (`SEC-n`)

**All UNRESOLVED.** Several are expensive to change after implementation.

**`SEC-1` · Where does the refresh token live?** Highest-impact security
decision.

| Option | XSS exposure | CSRF exposure | Complexity |
|---|---|---|---|
| `localStorage` | **Exposed** — any XSS steals a long-lived credential | None | Lowest |
| `httpOnly` cookie | Protected | **Needs CSRF defense** | Medium |

*Recommendation:* `httpOnly`, `Secure`, `SameSite=Strict` cookie scoped to the
refresh endpoint path, with the access token held **in memory only**, never
persisted. `SameSite=Strict` on a narrow path neutralizes CSRF there without a
token-pairing scheme.
*Cost:* a page reload loses the in-memory access token and must silently
refresh during application bootstrap, which requires a defined loading state.
*Blocks:* `PR-3`, frontend auth architecture, API contracts.

**`SEC-2` · Token lifetimes.** *Recommendation:* 15-minute access token,
7-day refresh token with rotation.

**`SEC-3` · Refresh token storage format.** *Recommendation:* store a SHA-256
hash of the opaque token, never the token itself, so a leaked database dump
yields no usable tokens.

**`SEC-4` · Rotation reuse detection.** Presenting an already-rotated refresh
token indicates theft. *Recommendation:* revoke the **entire token family** for
that user, not just the one token. This forces a lineage column
(`family_id` or `replaced_by`) into the schema — rotation alone does not detect
theft; detection comes from noticing reuse.

**`SEC-5` · Concurrent refresh.** Called out explicitly in the brief. Two
parallel 401s must not trigger two rotations, or one tab logs the user out.
Needs both a frontend mechanism (a shared in-flight refresh, or a request
queue) and a server-side decision on whether a token rotated moments ago still
works once (a grace window).
*Blocks:* `PR-4`, `J-6`.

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
| `OQ-12` | Closed — resolved by `ARCH-15` |

**Phase 1 is unblocked.**

### 7.2 Recommendation awaiting approval

A recommendation is **not** approval. These may be built against only once the
owner confirms, or where the phase has not yet been reached.

| ID | Recommendation | Needed by |
|---|---|---|
| `ARCH-20` | Option A — parent account row lock for MVP | Phase 9 |
| `ARCH-4` | Hand-rolled forward-only migration runner | Phase 2 |
| `ARCH-6` | `node:test` + Supertest; transaction-rollback integration tests | Phase 2 |
| `ARCH-7` | `NUMERIC(19,4)` money, `NUMERIC(18,6)` quantity | Phase 2 |
| `ARCH-9` | Nginx in front in development too | Phase 1 |
| `SEC-1` | `httpOnly` `SameSite=Strict` refresh cookie, access token in memory | Phase 3 |
| `SEC-2` | 15-minute access, 7-day refresh | Phase 3 |
| `SEC-3` | SHA-256 hash of the opaque token | Phase 2 |
| `SEC-4` | Revoke the whole token family on reuse | Phase 2 (schema) |
| `SEC-6` | bcrypt cost 12 | Phase 3 |
| `SEC-7` | Minimum 12 characters, no composition rules | Phase 3 |
| `SEC-8` | Rate limit login and refresh, in Nginx | Phase 3 |
| `SEC-9` | 404 for cross-tenant access | Phase 4 |
| `SEC-12` | `.env` plus committed `.env.example` | Phase 1 |

`SEC-1` is the most consequential: it shapes the entire frontend auth layer,
and `ARCH-19` already assumes it (the `isReady` gate exists **because** the
access token is memory-only and a reload must silently refresh).

### 7.3 Genuinely unresolved product questions

Not guessed, not silently decided. Each carries the phase by which it must be
answered.

| ID | Decision required | Why it matters | Resolve by |
|---|---|---|---|
| `OQ-1` | Is a client a user, or a record about a person? | Changes every ownership predicate in the repository layer | **Phase 6** |
| `OQ-2` | One advisor per client, or many? | `advisor_id` column versus join table | **Phase 6** |
| `OQ-3` | Is advisor-assignment history required? | Needs an immutable `created_by_user_id` on transactions | **Phase 6** |
| `OQ-4` | Who may self-register? | Determines whether a public register endpoint exists | **Phase 3** |
| `OQ-5` | First-administrator bootstrap | System is unusable after a fresh migration without it | **Phase 2** |
| `OQ-6` | Average cost, FIFO or LIFO? | **Different schemas**, not different functions | **Phase 9** |
| `OQ-7` | Fractional shares? | Quantity column type and every quantity constraint | **Phase 2** |
| `OQ-8` | May a SELL exceed holdings? | `BR-23`; the rule `ARCH-15` enforces | **Phase 9** |
| `OQ-9` | Are transactions editable after recording? | Immutability assumed by `ARCH-15`; confirm | **Phase 9** |
| `OQ-10` | Is cash tracked? | Adds deposits, withdrawals, funding validation — real scope increase | **Phase 8** |
| `OQ-11` | Multi-currency? | Mixing currencies without FX silently corrupts totals | **Phase 8** |
| `OQ-13` | Who manages the securities master? | Permission matrix, API surface | **Phase 7** |
| `OQ-14` | Mock price source — column, history table, or generator? | A history table is needed for any time-series view later | **Phase 7** |
| `OQ-15` | Exact portfolio formulas | Determines what the correct numbers even are | **Phase 10** |
| `OQ-17` | Hard or soft delete? | Financial records normally never hard-delete | **Phase 2** |
| `OQ-18` | Multiple roles per user? | `role` column versus join table | **Phase 2** |
| `OQ-19` | May an administrator record transactions? | Segregation of duties | **Phase 9** |
| `OQ-20` | May a client update their own profile? | Permission matrix | **Phase 6** |
| `OQ-21` | Advisor self-assignment on client creation? | `FR-22` behavior | **Phase 6** |
| `OQ-22` | How are credentials delivered to a new user? | Invitation flow would need email, currently out of scope | **Phase 6** |
| `SEC-5` | Backend concurrent-refresh tolerance | `ARCH-19` handles the frontend half only | **Phase 3** |
| `SEC-10` | Deactivation — immediate or on expiry? | `AC-11.1` needs opposite assertions per option | **Phase 3** |
| `SEC-11` | Audit logging in initial scope? | `PR-10`, `FR-55` | **Phase 6** |

**`OQ-16` remains intentionally vacant** (§3.6). Not reused.

### 7.4 Implementation details — decide at implementation time

No architectural weight; recorded so they are not mistaken for open
architecture. `ARCH-11` (identifier type) is the exception — it touches every
table and should be settled by Phase 2.

`ARCH-12`, `ARCH-13`, `ARCH-14`, `ARCH-16`.

---

## 7a. Immediate Phase 1 prerequisite

Not a decision — an environment task. See `R-14`:

The host has Angular CLI 17.3.17 on Node 22.19.0, which the Angular CLI itself
reports as unsupported. Phase 1 must begin by upgrading host Node to 24.15.0 or
later and installing Angular CLI 22. The approved stack cannot be scaffolded on
the toolchain as currently installed.

---

## 8. Related documents

| Document | Purpose |
|---|---|
| `functional-specification.md` | Functional requirements and business rules |
| `non-functional-requirements.md` | Quality attributes |
| `acceptance-criteria.md` | Verification conditions |
| `../architecture/implementation-plan.md` | Phases and their blockers |
| `../architecture/decisions/README.md` | ADR process; records resolved decisions |
