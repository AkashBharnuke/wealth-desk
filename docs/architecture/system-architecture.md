# System Architecture — WealthDesk

**Owner:** `docs/architecture/`. Technical design, with the reasoning and
trade-offs behind each decision. What is required is in `../specs/`; why it is
wanted is in `../product/`.

**Status:** the technology stack, backend layering, logging strategy and
authentication bootstrap are **owner-approved**. Remaining design is Proposed.
No code exists.

| Element | Status |
|---|---|
| Stack and versions (`ARCH-1`) | **Approved** — §1.1 |
| Backend language JavaScript (`ARCH-2`) | **Approved** |
| Independent npm projects (`ARCH-3`) | **Approved** |
| Layered MVC-style backend (§4) | **Approved** |
| Pino centralized logging (`ARCH-18`, §8) | **Approved** |
| Auth bootstrap `isReady` (`ARCH-19`) | **Approved** — auth design §9 |
| Ledger-derived holdings (`ARCH-15`) | **Approved, conditions** |
| Everything else | Proposed / unresolved |

---

## 1.1 Approved stack

Versions verified against the npm registry, not assumed. Full rationale and the
compatibility findings: `../specs/project-specification.md` §4.0.

| Layer | Technology | Pin |
|---|---|---|
| Frontend | Angular + TypeScript | `^22.3.0` |
| Backend runtime | Node.js 24 LTS | `>=24.15.0 <25` |
| Backend framework | Express.js — **JavaScript, not TypeScript** | `^5.3.0` |
| Database | PostgreSQL | `17` |
| Database access | `pg`, raw parameterized SQL, **no ORM** | `^8.23.1` |
| Validation | Zod | `^4.6.7` |
| Logging | Pino + `pino-http` | `^10.4.0` / `^11.0.0` |
| Reverse proxy | Nginx | — |
| Infrastructure | Docker + Docker Compose | — |

Two constraints worth repeating here because they affect Phase 1 directly:

- **Angular 22 requires Node `^24.15.0`** on the 24 line. Node 24.0–24.14 is
  rejected, so `node:24-alpine` must resolve at or above 24.15.0 and `engines`
  must say `>=24.15.0`. Node 24 is selected to satisfy Angular, which is the
  tightest constraint in the stack.
- **The host toolchain cannot build this stack as installed** (Angular CLI
  17.3.17 on Node 22.19.0, reported unsupported by the CLI). Phase 1 begins with
  a host upgrade — `R-14`.

**No npm workspaces.** `frontend/` and `backend/` are independent npm projects
with separate `package.json` files and separate lockfiles.

---

## 1. Architectural style (Proposed)

A single-page frontend talking to a stateless REST API over a relational
database, fronted by a reverse proxy, all containerized.

Chosen because it is the simplest shape that satisfies the requirements. Per
`CON-9`, alternatives were rejected for lack of present need, not merit:

| Rejected | Why not |
|---|---|
| Microservices | No independent scaling or deployment requirement. Would add network failure modes and distributed-transaction problems where a single database transaction suffices (`NFR-14`). |
| Server-rendered templates | The brief specifies Angular. |
| GraphQL | One known client. Would complicate per-resource authorization (`FR-53`), since field-level resolvers multiply the places ownership must be enforced. |
| Event sourcing | Tempting for `BR-24` (append-oriented history), but the transaction table already *is* the event log for this domain. Adding a framework around it is overengineering. |

---

## 2. Component view (Proposed)

```text
                    ┌──────────────┐
                    │   Browser    │
                    └──────┬───────┘
                           │ HTTPS
                    ┌──────▼───────┐
                    │    Nginx     │  single published port
                    │ reverse proxy│  TLS, rate limiting (SEC-8)
                    └──┬────────┬──┘
              /        │        │   /api
         ┌─────────────▼┐    ┌──▼─────────────┐
         │  Frontend    │    │   Backend      │
         │  Angular SPA │    │ Express + pg   │
         │  static files│    │  stateless     │
         └──────────────┘    └──┬─────────────┘
                                │ TCP, pooled
                         ┌──────▼───────┐
                         │  PostgreSQL  │
                         └──────────────┘
```

### Why Nginx fronts both (`ARCH-9`)

Frontend and API share one origin. This is not cosmetic:

- A same-origin API means the refresh cookie under `SEC-1` needs no
  cross-origin cookie handling, which browsers increasingly restrict.
- No CORS configuration to get wrong, and no behavior difference between
  development and production (`R-7`).
- Rate limiting (`SEC-8`) sits in Nginx, so application code carries no
  counters or stores.
- TLS terminates in one place (`NFR-11`).

Trade-off: Nginx in front during development complicates Angular hot reload on
Windows (`R-8`). Mitigation is to run the dev server on the host and
containerize only production builds.

### Why the backend is stateless

No session state in process memory. Every request is authorized from its token
plus a database lookup. This keeps `SEC-10` (immediate revocation) a database
question rather than a cache-invalidation question, and avoids making
`NFR-25` (connection pooling) interact with per-instance state.

---

## 3. Responsibility split (Proposed)

| Concern | Frontend | Backend |
|---|---|---|
| Authentication | Collects credentials, holds the access token in memory, triggers refresh | Verifies credentials, issues and rotates tokens |
| Authorization | Hides unusable UI (UX only) | **Sole enforcement point** (`CON-4`, `FR-53`) |
| Validation | Immediate feedback (UX) | **Authoritative** (`FR-50`) |
| Business rules | None | All (`BR-*`) |
| Money arithmetic | Display formatting only | All computation (`BR-22`, `R-4`) |
| Data integrity | None | Application checks plus database constraints (`CON-5`) |

The rule behind the table: **the frontend is never a security or correctness
boundary.** Anything the browser enforces, an attacker skips with `curl`.

Money arithmetic sits entirely in the backend for a second reason: JavaScript
in the browser has only IEEE-754 doubles, so client-side totals would
reintroduce `R-3` even if the backend were exact.

---

## 4. Backend internal structure (Proposed)

Feature-sliced, not layer-sliced.

```text
backend/src/
├── server.js         bootstrap + listen() only
├── app.js            Express assembly, no listen()
├── config/           env parsing + validation, fail fast (NFR-7)
├── db/
│   ├── pool.js       pg Pool (NFR-25)
│   └── migrations/   NNNN_name.sql, forward-only (ARCH-4)
├── middleware/       auth, rbac, validate, error handler
├── modules/
│   ├── auth/         routes · controller · service · repository
│   ├── users/
│   ├── clients/
│   ├── securities/
│   ├── accounts/
│   ├── transactions/
│   └── portfolio/
└── lib/              errors, money helpers, logger
```

Layout is illustrative, pending `ARCH-2` (file extensions depend on the
TypeScript decision).

### Why feature slices

Layer-slicing (`controllers/`, `services/`, `models/`) means one feature change
touches four distant directories. Feature-slicing keeps a change local: a
transactions change lives in `modules/transactions/`.

The four-file pattern inside each module still enforces separation of concerns
(`NFR-31`), but vertically:

| File | Responsibility | Must not |
|---|---|---|
| `routes` | Path to handler, attach middleware | Contain logic |
| `controller` | Parse request, call service, shape response | Contain business rules or SQL |
| `service` | Business rules, transactions, orchestration | Write SQL or touch HTTP |
| `repository` | **All SQL** | Contain business rules |

**The rule that makes this hold: only `repository` contains SQL.** If a service
builds a query string, the layering has leaked and authorization becomes
untestable in isolation.

### Why `app.js` and `server.js` are separate

Not ceremony. Integration tests need an Express app object they can drive
in-process; it must not bind a port. Merging them forces every test to open a
real socket, which makes tests slow and flaky under parallelism.

---

## 5. Authorization architecture (Proposed)

Detail: `security/authentication-and-authorization.md`. The structural point
belongs here because it shapes the repository layer.

Three layers, each necessary:

1. **Authentication middleware** — resolves the token to an identity. Rejects
   anonymous requests.
2. **Role middleware** — rejects a role lacking the capability
   (coarse-grained).
3. **Repository-level ownership scoping** — every query reaching a
   client-scoped resource carries its ownership predicate in the `WHERE`
   clause.

Layer 3 is the load-bearing one. A middleware check is *consulted*; a `WHERE`
clause is *structural*. A forgotten middleware check fails open and returns
another advisor data. A query that reads

```sql
WHERE c.advisor_id = $1
```

cannot return another advisor row even if every middleware is absent. It also
delivers `SEC-9` indistinguishability for free: a non-matching row and a
non-existent row both yield zero rows, so the handler cannot accidentally leak
existence.

Trade-off: the ownership predicate is repeated across queries, which looks like
duplication. The alternative — a generic scoping abstraction — would be an
abstraction over three roles with different shapes, and would hide the security
property it implements. Per `CON-9`, explicit repetition is preferred here;
`AC-27.2` tests every route to catch omissions.

---

## 6. Frontend architecture (Proposed)

```text
frontend/src/app/
├── core/        interceptors, guards, auth service, API clients, models
├── shared/      presentational reusable components
└── features/    auth · admin · advisor · client · portfolio
```

Two pieces carry real complexity:

**HTTP interceptor.** Attaches the access token, and on a 401 triggers a single
shared refresh while queuing the requests that arrived during it. `FR-8` and
`AC-8.1` make this mandatory, and `SEC-5` must settle the mechanism. Getting it
wrong produces `R-6`: users randomly signed out, hard to reproduce.

**Application bootstrap.** Under `SEC-1`, the access token lives in memory, so a
page reload starts with no token and must silently refresh before the first
protected call. This requires a defined readiness state, and the choice of how
the UI behaves during it is a product-feel decision — see §9.

**Route guards are UX only** (`FR-54`, `AC-54.1`). Every guard has a
corresponding backend check; the guard exists so users do not see views that
would fail.

---

## 7. Infrastructure architecture (Proposed)

All implementation config under `infra/` per `CON-10`. See `infra/README.md`.

| Service | Role | Published |
|---|---|---|
| `nginx` | Reverse proxy, TLS, static assets, rate limiting | **Only published port** |
| `backend` | Express API | Internal only |
| `frontend` | Build-time only in production; dev server in development | Internal / host |
| `db` | PostgreSQL with a named volume | Internal; host port for `psql` convenience only |

Backend and database are not published publicly. Narrowing the attack surface
to one port is the cheapest security win available, and it forces the
same-origin arrangement §2 depends on.

---

## 8. Cross-cutting design

| Concern | Approach | Reference |
|---|---|---|
| Error contract | One shape, all errors | `api/api-contracts.md`, `CON-8` |
| Money | `NUMERIC` in the database, string across the API, arithmetic in SQL | `R-3`, `R-4`, `ARCH-7` |
| Time | `TIMESTAMPTZ` in UTC | `NFR-16`, `ARCH-8` |
| Migrations | Forward-only numbered SQL, applied in a transaction | `ARCH-4`, `NFR-17` |
| Config | Validated at startup, fail fast | `NFR-7`, `CON-7` |
| Concurrency | Explicit row locking or database constraints, never read-then-write | `R-5`, `FR-40` |

### On forward-only migrations

No down-migrations. In production, rollback is almost always "roll forward with
a fix," because a down-migration that drops a column destroys data. Writing
down-migrations that will never be run is work that produces a false sense of
safety.

---

## 9. Open design question for project-owner decision

**Application bootstrap behavior** — depends on `SEC-1`, and is a product-feel
judgment rather than a technical one.

Under the recommended `SEC-1` (access token in memory only), every page reload
begins unauthenticated and must silently refresh. Three options:

| Option | Experience | Cost |
|---|---|---|
| Block rendering until refresh resolves | No flicker, no wrong view | A blank or splash screen on every reload |
| Render immediately, guards wait on a readiness signal | Fast first paint | Needs careful guard sequencing or the login page flashes |
| Render a shell, swap in the authenticated view | Perceived speed | Most moving parts |

This determines whether users see a flash of the login page on every reload.
It is recorded here, and the decision belongs in an ADR once made.

---

## 10. Related documents

| Document | Purpose |
|---|---|
| `implementation-plan.md` | Phases and their blockers |
| `api/api-contracts.md` | Endpoint and error contracts |
| `database/database-design.md` | Schema design |
| `security/authentication-and-authorization.md` | Auth design |
| `decisions/README.md` | ADR process |
| `../specs/project-specification.md` | `ARCH-n`, `SEC-n`, `R-n` |
