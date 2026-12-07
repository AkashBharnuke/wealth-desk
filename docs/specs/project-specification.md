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

### 1.2 Technology stack (Confirmed)

Angular + TypeScript · Node.js + Express · PostgreSQL · `pg` with direct SQL ·
JWT access tokens + opaque refresh tokens · Nginx · Docker and Docker Compose.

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

**`OQ-12` · Are holdings stored or derived?**
Derived from transactions (always correct, slower) versus a maintained
`holdings` table (fast, can drift).
*Recommendation:* derive first via a SQL view; optimize only on measured need,
per `CON-9`.
*Blocks:* `PR-19`, database design.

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

## 4. Open architecture decisions (`ARCH-n`)

**All UNRESOLVED.** `ARCH-1`, `ARCH-2` and `ARCH-3` block Phase 0 sign-off and
all later phases.

**`ARCH-1` · Component versions.**

| Component | Recommendation | Reason |
|---|---|---|
| Node.js | 24 LTS | Active LTS. Host currently has 22.19.0, so host/container drift must be resolved either way. |
| Express | 5.x | Async errors reach the error handler without a wrapper, removing a class of boilerplate. |
| PostgreSQL | 17 | Current stable. **Conflicts with the host `psql` 15.17** — see `R-2`. |
| Angular | Pin the installed major | CLI version banner was truncated during discovery; verify before scaffolding. |
| `pg` | 8.x | Standard. |

*Decision needed:* PostgreSQL 15 (matches the host client, zero friction) or 17
(current, requires a host client upgrade). Recommendation: **17 plus a host
client upgrade**, so the real situation is practised rather than avoided.

**`ARCH-2` · Is the backend TypeScript or JavaScript?**
The brief names TypeScript only for the frontend. A mixed-language repository
is a notable decision.
*Recommendation:* TypeScript on both sides, so request and response types are
shared and compile-checked.

**`ARCH-3` · Repository install model.**
npm workspaces monorepo versus independent `backend/` and `frontend/` installs.
Workspaces hoist `node_modules`, which interacts awkwardly with Docker layer
caching.
*Recommendation:* independent installs — simpler, and Docker-friendly.

**`ARCH-4` · Migration runner.**
Hand-rolled (read `migrations/*.sql`, compare against a `schema_migrations`
table, apply inside a transaction) versus a library.
*Recommendation:* hand-rolled. No dependency, and more instructive.
*Related:* forward-only migrations, no down-migrations — a down-migration that
drops a column destroys data and is never run in practice.

**`ARCH-5` · Validation library.**
Zod, express-validator, or manual. Requires approval per `CON-9` and the
no-new-dependency rule.
*Recommendation:* Zod — one dependency, and schemas double as types under
`ARCH-2`.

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

**`ARCH-10` · Logging.**
`console` plus a request-ID middleware versus a structured logger.
*Recommendation:* start with `console`; add a logger when logs are actually
being read.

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
| `ARCH-15` | Does a derived-holdings view coexist with a constrained position row? | `../architecture/database/database-design.md` §3.2, §6 |
| `ARCH-16` | Naming convention for constraints and indexes | `../architecture/database/database-design.md` §6 |

`ARCH-15` is the notable one: it records a genuine conflict between two
otherwise sound recommendations — deriving holdings (§3.1 of the database
design) versus constraining a stored position row to prevent overselling
(`R-5`). It cannot be resolved by preference and needs a project-owner
decision alongside `OQ-8` and `OQ-12`.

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
| `R-2` | Host `psql` 15.17 versus a containerized PostgreSQL 17 | `pg_dump` refuses across major versions; subtle client/server mismatches | Pin the server version in compose and document it. Upgrade the host client, or run all `psql` work via `docker compose exec`. |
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

---

## 7. Phase 0 sign-off blockers

Phase 0 is complete as documentation, but the following must be answered before
Phase 1 begins:

| Blocker | Question |
|---|---|
| 1 | `ARCH-1` — PostgreSQL 15 or 17? Node 22 or 24? |
| 2 | `ARCH-2` — TypeScript or JavaScript backend? |
| 3 | `ARCH-3` — npm workspaces or independent installs? |

Strongly recommended before Phase 2 and Phase 3, because each determines a
schema rather than a function: **`OQ-1`**, **`OQ-6`**, **`SEC-1`**.

---

## 8. Related documents

| Document | Purpose |
|---|---|
| `functional-specification.md` | Functional requirements and business rules |
| `non-functional-requirements.md` | Quality attributes |
| `acceptance-criteria.md` | Verification conditions |
| `../architecture/implementation-plan.md` | Phases and their blockers |
| `../architecture/decisions/README.md` | ADR process; records resolved decisions |
