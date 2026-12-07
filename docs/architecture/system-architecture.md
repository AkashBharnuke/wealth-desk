# System Architecture — WealthDesk

**Owner:** `docs/architecture/`. Technical design, with the reasoning and
trade-offs behind each decision. What is required is in `../specs/`; why it is
wanted is in `../product/`.

**Status:** the technology stack, backend layering, logging strategy,
authentication model and SELL concurrency design are **owner-approved**.
Remaining design is Proposed. No code exists.

| Element | Status |
|---|---|
| Stack and versions (`ARCH-1`) | **Approved** — §0 |
| Backend language JavaScript (`ARCH-2`) | **Approved** |
| Independent npm projects (`ARCH-3`) | **Approved** |
| Layered MVC-style backend (§4) | **Approved** |
| Pino centralized logging (`ARCH-18`, §8) | **Approved** |
| Auth bootstrap `isReady` (`ARCH-19`) | **Approved** — §10; auth design §8 |
| Token storage (`SEC-1`, `SEC-3`, `SEC-4`) | **Approved** — auth design §2, §3 |
| Ledger-derived holdings (`ARCH-15`) | **Approved, conditions** |
| SELL locking (`ARCH-20`) | **Approved** — account row lock; DB design §3.2 |
| Git strategy (`ARCH-21`) | **Approved** — `dev` active; `../../CLAUDE.md` §7 |
| Everything else | Proposed / unresolved |

---

## 0. Approved stack

Approved by the project owner. Versions verified against the npm registry, not
assumed. Full rationale and compatibility findings:
`../specs/project-specification.md` §4.0.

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

## 4. Backend internal structure — APPROVED

**Layered MVC-style architecture adapted for REST APIs.** Organized by
technical layer, with one file per feature inside each layer.

This supersedes the earlier feature-sliced proposal. The trade-off is explicit:
a layered structure means one feature change touches several directories
(`routes/`, `controllers/`, `services/`, `repositories/`), where a feature slice
would keep it local. It is chosen anyway because the layer boundaries — and
especially **where SQL may live** — become visible in the directory tree rather
than being a convention inside each module. For a codebase where authorization
correctness depends on SQL staying in one layer, making that structural is
worth the extra navigation.

### 4.1 Target structure

Target architecture. **Not created in Phase 0** — no directories or source
files exist.

```text
backend/
├── src/
│   ├── config/
│   │   ├── env.js                         env parsing + validation, fail fast
│   │   ├── database.js                    pg Pool configuration
│   │   └── logger.js                      Pino initialization
│   │
│   ├── routes/
│   │   ├── index.js                       router assembly
│   │   ├── auth.routes.js
│   │   ├── users.routes.js
│   │   ├── clients.routes.js
│   │   └── ...
│   │
│   ├── controllers/
│   │   ├── auth.controller.js
│   │   ├── users.controller.js
│   │   ├── clients.controller.js
│   │   └── ...
│   │
│   ├── services/
│   │   ├── auth.service.js
│   │   ├── users.service.js
│   │   ├── clients.service.js
│   │   └── ...
│   │
│   ├── repositories/                      ALL SQL lives here
│   │   ├── auth.repository.js
│   │   ├── users.repository.js
│   │   ├── clients.repository.js
│   │   └── ...
│   │
│   ├── models/                            domain representations, no ORM
│   │   ├── auth/
│   │   ├── users/
│   │   └── clients/
│   │
│   ├── middlewares/
│   │   ├── authenticate.middleware.js
│   │   ├── authorize.middleware.js
│   │   ├── validate.middleware.js
│   │   ├── request-context.middleware.js
│   │   └── error-handler.middleware.js
│   │
│   ├── validators/                        Zod schemas
│   │   ├── auth.validator.js
│   │   ├── users.validator.js
│   │   ├── clients.validator.js
│   │   └── ...
│   │
│   ├── utils/
│   │   ├── errors.js
│   │   ├── responses.js
│   │   └── ...
│   │
│   ├── constants/                         roles, statuses, error codes
│   │
│   ├── app.js                             Express assembly, no listen()
│   └── server.js                          HTTP listener only
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── helpers/
│
└── README.md
```

Migrations are not shown; their location follows `ARCH-4`.

### 4.2 Layer responsibilities

| Layer | Owns | Must not |
|---|---|---|
| **Routes** | HTTP endpoint definitions; wiring to controllers and middleware | Business logic, SQL |
| **Controllers** | HTTP request/response concerns; read validated input, call a service, translate the result to a response | Database queries, substantial business rules |
| **Services** | Application workflows, business rules, repository coordination, **transaction boundaries** | SQL; any dependency on Express `req`/`res` |
| **Repositories** | **All PostgreSQL queries**, parameterized; resource-scoped `WHERE` conditions; accept an explicitly passed client for transactions | Business rules; any dependency on controllers or Express |
| **Models** | Domain representations and data-shaping functions | Fake ORM entities; duplicated validation schemas |
| **Validators** | Zod schemas for body, params and query | Business rules that need database state |
| **Middlewares** | Authentication, authorization, validation integration, request context, centralized error handling | Feature-specific business logic |
| **Utils** | Reusable cross-cutting helpers | Feature business logic — not a dumping ground |
| **Config** | Environment configuration, pool configuration, logger initialization, startup validation | Anything feature-specific |
| **Constants** | Role names, status values, error codes | Magic strings scattered elsewhere |

### 4.3 The rule that makes layering real

**Only `repositories/` contains SQL** (`NFR-31`). A service that builds a query
has leaked the layering, and resource-scoped authorization becomes untestable
in isolation — because the `WHERE` clause that enforces it is no longer in a
single, reviewable place.

This is why a layered structure was chosen over feature slices: `grep -r` for
SQL outside `repositories/` is a mechanical check, where "SQL belongs in the
repository file of each module" is a convention someone has to remember.

### 4.4 The `models/` layer without an ORM

There is no ORM (`CON-1`), so `models/` must not imitate one. No active-record
classes, no fake entities with `save()` methods, no lazy-loading proxies.

Its purpose is to make three distinct shapes explicit, because conflating them
is a common source of bugs:

| Shape | What it is | Example difference |
|---|---|---|
| **Database record** | A row as `pg` returns it | `snake_case`; `NUMERIC` arrives as a **string** (`R-4`) |
| **Domain model** | The shape business logic reasons about | Derived fields; no transport concerns |
| **API payload** | What crosses the HTTP boundary | Internal fields removed — never leak a password hash |

Mapping functions live here. The highest-value one is the API payload mapper:
it is the single place that decides what is *never* serialized, which is
easier to review than hoping no handler spreads a full record into a response.

Validation schemas stay in `validators/` and are not duplicated here.

### 4.5 Dependency boundaries

```text
Routes
  ↓
Middleware
  ↓
Controllers
  ↓
Services
  ↓
Repositories
  ↓
PostgreSQL
```

| Rule | Reason |
|---|---|
| Controllers may depend on services | Normal direction |
| Services may depend on repositories | Normal direction |
| Routes may reference controllers and middleware | Wiring only |
| Repositories must not depend on controllers or Express | Keeps data access testable without HTTP |
| Services must not depend on `req`/`res` | A service callable from a test, a script or a job, not only a route |
| Utils must not import feature business logic | Otherwise `utils/` becomes a second service layer with no boundaries |
| SQL must not appear in controllers or services | §4.3 |
| Transaction clients are passed explicitly | §4.6 |
| No circular dependencies | — |

These are boundaries, **not** a mandate for interfaces or dependency-injection
containers. Per `CON-9`: no interface with one implementation, no factory for
one product. Modules import what they need directly.

### 4.6 Transaction boundaries belong to services

Services define transaction boundaries; repositories execute within them. The
mechanism is an explicitly passed client:

- A repository function takes a database client (a pooled connection or a
  transaction client) as a parameter rather than reaching for the pool itself.
- A service opening a transaction acquires a client, passes it to each
  repository call, and commits or rolls back.

This is what makes the `ARCH-15` SELL flow expressible: lock, derive, validate
and insert must share one transaction, which means they must share one client.
A repository that silently used the pool would obtain a *different* connection
and silently break the lock — the lock would be held on one connection while
the insert happened on another. That failure is invisible in testing and
catastrophic in production, which is why explicit client passing is a rule
rather than a preference.

### 4.7 Application initialization

- `app.js` creates and configures the Express application. **No `listen()`.**
- `server.js` starts the HTTP listener.

Not ceremony. Integration tests must import the application and drive it
in-process without binding a port; merging the two forces every test to open a
real socket, which makes tests slow and flaky under parallelism. `NFR-32` and
the Phase 3+ integration tests depend on this split.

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

### 7.1 Container image strategy — Phase 1 scope

**Multi-stage builds from the start**, not a later optimization pass.

Why this is not deferred: a single-stage image and a multi-stage image have
different runtime contents, so converting one into the other means rewriting
the Dockerfile and re-verifying startup, health checks and permissions. Doing
it once, at the point the images are first written, is strictly cheaper than
doing it twice. It also avoids the common end state where "optimize later"
never happens and production ships a build toolchain.

Requirements: `../specs/non-functional-requirements.md` §7b
(`NFR-48`–`NFR-55`). Phase 1 scope:
`implementation-plan.md`. No Dockerfiles exist in Phase 0.

#### Frontend — Node builds it, Nginx serves it

```text
Stage 1 (build)    node:24-alpine   npm ci  ->  ng build --configuration production
Stage 2 (runtime)  nginx:alpine     COPY --from=build  dist/  ->  /usr/share/nginx/html
```

The final image contains **no Node runtime at all**. This is not merely a size
saving — Angular compiles to static files that the *browser* executes, so Node
is a build-time tool with no runtime role. Shipping it would add an interpreter,
a package manager and their CVE surface to an image that only needs to serve
files.

#### Backend — Node runtime, production dependencies only

```text
Stage 1 (build)    node:24-alpine   npm ci                (all dependencies)
Stage 2 (runtime)  node:24-alpine   npm ci --omit=dev     (production only)
                                    COPY src/
```

The backend genuinely needs Node at runtime, so the base image stays. What is
excluded is development dependencies, test files and build artifacts.

A caveat worth stating, because it is where naive multi-stage backend builds go
wrong: **do not copy `node_modules` from the build stage.** If any dependency
compiles native bindings, those are built against the build stage and may not
match the runtime stage. Install production dependencies in the runtime stage
instead. With the approved stack this is low-risk — `pg`, `zod` and `pino` are
pure JavaScript, and bcrypt (`SEC-6`, still open) is the one candidate that
would compile natively, which is part of why bcrypt-vs-Argon2id interacts with
the base image choice.

#### Image optimization principles

| Principle | Reason |
|---|---|
| Lightweight base images | Smaller attack surface, faster pulls |
| Evaluate size **and** unnecessary layers | A small image with a leaked secret in layer 3 is not optimized |
| `.dockerignore` for both projects | Keeps `node_modules`, `.git`, `.env` and test output out of the build context entirely |
| Do not copy unnecessary files | A narrow `COPY` is also better layer caching |
| **Non-root user** where practical | A container process running as root is one escape away from host root |
| **Never** secrets in layers or build arguments | Both are readable from the finished image. `docker history` shows build args; a deleted file persists in the layer that added it |
| Reproducible builds | `npm ci` against a committed lockfile, pinned base image tags |
| Security, compatibility and size evaluated **together** | Size is the least important of the three |

The secrets rule deserves emphasis because the failure is silent: removing a
file in a later layer does not remove it from the image — the earlier layer
still contains it, and anyone with the image can extract it. Secrets reach
containers at **runtime** via environment configuration (`CON-7`, `SEC-12`).

#### Verification, not assertion

Phase 1 must actually build both images and record: image sizes, layer
inspection, confirmation that runtime images work without build-stage
dependencies, and successful startup plus health checks. Optimization choices
get documented.

No extra image-analysis tooling unless it earns its complexity (`CON-9`).
`docker image history` and `docker image inspect` are already present and
sufficient for layer and size inspection.

---

## 8. Logging architecture — APPROVED (`ARCH-18`)

**Pino + `pino-http`, centralized.** This supersedes the earlier "start with
`console`, add a logger when logs are read" recommendation: centralized
structured logging is a Phase 1 requirement.

Requirements: `NFR-41`–`NFR-46`, `FR-56`–`FR-58`. Not implemented in Phase 0.

### 8.1 Why Pino

| Criterion | Assessment |
|---|---|
| Structured JSON | Native; JSON is the default output, not a formatter add-on |
| Performance | Minimal in-process work; serialization is cheap and can be moved out of process via transports |
| Redaction | **First-class `redact` option** — the deciding factor, see §8.4 |
| Child loggers | `logger.child({ ... })` carries context without threading it manually — how request IDs reach service and repository logs |
| Express integration | `pino-http` provides request/response logging and per-request loggers |
| Levels | `trace`/`debug`/`info`/`warn`/`error`/`fatal` covers the required set |

Redaction is the reason this is a library decision rather than a thin wrapper
over `console`. A hand-rolled logger would need its own redaction, and
redaction implemented late is redaction that has already leaked credentials to
a log aggregator with long retention (`R-18`).

### 8.2 Centralization

The logger is initialized once in `config/logger.js` and imported where needed.

**No `console.log()` in application code.** Scattered `console` calls are
unstructured, unredacted, unleveled and uncorrelated — they bypass every
guarantee in this section. The only acceptable `console` use is before the
logger exists (a configuration failure during startup that prevents logger
initialization).

### 8.3 Request correlation

A `request-context.middleware.js` runs early in the chain and:

1. **Generates or validates a request ID.** If the incoming request carries one
   (`X-Request-Id`), it is validated and reused so a request can be traced
   across a proxy hop; otherwise a new one is generated. Validation matters —
   an unvalidated client-supplied value is attacker-controlled data that lands
   in logs, which is a log-injection vector.
2. **Attaches it to the request context**, along with the authenticated user and
   role once available.
3. **Creates a child logger** bound to that ID, so every log line from the
   request carries it without being passed through each function signature.
4. **Returns it in a response header**, so a user-reported failure can be traced
   to exact log lines.
5. **Supports tracing across controller, service and repository operations** via
   the child logger.

Why this is worth a middleware: with concurrent requests, interleaved log lines
are unattributable without a correlation ID. Debugging a production failure
then means guessing which lines belong together — and `NFR-40` exists precisely
to prevent that.

### 8.4 Sensitive-data protection

**Never logged**, at any level, in any environment:

passwords · access tokens · refresh tokens · cookies · `Authorization`
headers · secret environment variables · unnecessary personal information

Enforced by Pino's `redact` configuration, declared at logger initialization
**before the first log call** — not added after a leak is noticed. The paths to
redact include request headers (`authorization`, `cookie`), response headers
(`set-cookie`), and request body fields (`password`, `token`, `refreshToken`).

Two rules that matter more than the configuration:

- **Never log a whole request or response object.** `logger.info({ req })`
  defeats redaction the moment a new sensitive field is added anywhere, because
  the redact list is a denylist and a denylist only covers what it knows about.
  Log named fields.
- **Error objects need care.** A database error can carry the failing
  statement and its parameter values; logging it whole can write a password
  into the log. Log the message and stack, not arbitrary attached properties.

This is `R-18`, and `AC-57.1` verifies it.

### 8.5 Environment behavior

| | Development | Production |
|---|---|---|
| Format | Human-readable, pretty-printed | **Structured JSON**, one object per line |
| Default level | `debug` | `info` |
| Destination | stdout | stdout (collected by the container runtime) |
| Stack traces | Full | Logged, but **never** returned in an API response (`FR-52`) |
| Request bodies | Named fields only, redacted | Named fields only, redacted |

Pretty-printing is a development-only transport. It must not be enabled in
production, where it costs performance and breaks log parsing.

Logging to stdout rather than files is deliberate: in a containerized
deployment the runtime collects stdout, and a process writing its own log files
inside a container produces logs that vanish with the container.

### 8.6 What logging is not

Logs are not an audit trail. `SEC-11` (audit logging of privileged actions) is
a separate, still-unresolved decision with different retention and integrity
requirements — an audit record is a business record, while a log line is
operational telemetry that may be sampled or expired.

---

## 9. Cross-cutting design

| Concern | Approach | Reference |
|---|---|---|
| Error contract | One shape, all errors | `api/api-contracts.md`, `CON-8` |
| Money | `NUMERIC` in the database, string across the API, arithmetic in SQL | `R-3`, `R-4`, `ARCH-7` |
| Time | `TIMESTAMPTZ` in UTC | `NFR-16`, `ARCH-8` |
| Migrations | Forward-only numbered SQL, applied in a transaction | `ARCH-4`, `NFR-17` |
| Config | Validated at startup, fail fast | `NFR-7`, `CON-7` |
| Validation | Zod schemas at the trust boundary, in `validators/` | `ARCH-17`, `FR-50` |
| Logging | Centralized Pino, correlation IDs, redaction | `ARCH-18`, §8 |
| Holdings | Derived from the transaction ledger; no stored holdings table | `ARCH-15` |
| Concurrency | Lock the parent **account row**, then derive, validate, insert — one explicit client | `R-5`, `FR-40`, `ARCH-20` |

### On forward-only migrations

No down-migrations. In production, rollback is almost always "roll forward with
a fix," because a down-migration that drops a column destroys data. Writing
down-migrations that will never be run is work that produces a false sense of
safety.

---

## 10. Authentication bootstrap — APPROVED (`ARCH-19`)

Resolves the bootstrap question previously open here. The project owner
approved **initialization with an `isReady` state before protected
navigation**: protected routes wait for authentication initialization rather
than reading an unpopulated auth state.

Three states are distinguished — `initializing`, `authenticated`,
`unauthenticated` — because a single `isAuthenticated` boolean conflates "not
yet known" with "known anonymous", and that conflation is what produces a
login-page flash on reload.

Full lifecycle, required behavior, termination guarantees and the interaction
with concurrent refresh:
`security/authentication-and-authorization.md` §8.
Frontend consequences: `../../frontend/README.md`.

---

## 11. Related documents

| Document | Purpose |
|---|---|
| `implementation-plan.md` | Phases and their blockers |
| `api/api-contracts.md` | Endpoint and error contracts |
| `database/database-design.md` | Schema design |
| `security/authentication-and-authorization.md` | Auth design |
| `decisions/README.md` | ADR process |
| `../specs/project-specification.md` | `ARCH-n`, `SEC-n`, `R-n` |
