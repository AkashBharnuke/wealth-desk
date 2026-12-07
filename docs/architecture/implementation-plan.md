# Implementation Plan — WealthDesk

**Owner:** `docs/architecture/`. **This file is the source of truth for the
complete project roadmap.**

It stays concise and readable: four phase definitions with objectives, scope,
exclusions, dependencies, acceptance criteria and status. Implementation-level
detail lives in separate plans under `plans/`, created **only** when a phase
becomes active.

---

## Active phase

| | |
|---|---|
| **Active phase** | **Phase 0 — Foundation and decisions** |
| **Status** | **OPEN — on hold, awaiting owner review.** Closure **not** approved. |
| **Next phase** | Phase 1 — Application foundation and identity (**not started, not planned**) |
| **Blocking Phase 1** | Phase 0 closure approval (outstanding), plus the `R-14` host toolchain upgrade |

**Phase 0 is not closed.** The owner is reviewing additional matters before
granting closure approval. Until that approval is given:

- Phase 0 is **not** marked complete or closed.
- **Phase 1 planning has not begun** — no detailed plan exists in `plans/`.
- No application implementation may start.

**Only one phase is worked at a time.** See §"Sequential execution policy".

---

## Roadmap at a glance

| Phase | Name | Outcome | Status |
|---|---|---|---|
| **0** | Foundation and decisions | Documented architecture, specifications and approved decisions | **OPEN — on hold, awaiting owner review** |
| **1** | Application foundation and identity | Users can authenticate and reach protected functionality per role | Not started |
| **2** | Wealth-management domain foundation | Advisors, clients, securities and accounts with correct ownership | Not started |
| **3** | Investment lifecycle and portfolio | BUY/SELL, ledger-derived holdings, portfolio valuation | Not started |

Four phases, deliberately. Each ends in something demonstrable, so progress is
visible without a long tail of partially wired work.

---

## Phase 0 — Foundation and decisions

**Status: OPEN — on hold, awaiting owner review. Closure not approved.**

**Objective:** establish the engineering foundation — repository, documentation,
specifications, architecture and explicit decisions — before any code.

### Scope

- Repository and documentation foundation.
- Product vision and requirements (`PR-n`).
- Functional and non-functional specifications (`FR-n`, `BR-n`, `NFR-n`).
- System architecture, including backend layering and logging.
- Database design rules.
- API and security architecture.
- Architecture decision records and the decision register.
- Git strategy.
- Development environment readiness assessment.
- This roadmap.

### Exclusions

**No application implementation belongs to Phase 0.** No source code, no
`package.json`, no dependencies, no Dockerfiles, no Compose configuration, no
Nginx configuration, no migrations, no database tables.

### Dependencies

None.

### Acceptance criteria

Documentation criteria are met. **Owner closure approval is itself a criterion
and is outstanding**, so the phase remains open.

| Criterion | State |
|---|---|
| Documentation structure product → specs → architecture, single-owned | Met |
| All approved decisions recorded with rationale | Met — 12 approved |
| Open questions recorded as open, with resolution deadlines | Met — 21 open |
| Requirement IDs traceable `PR-n` → `FR-n` → `AC-n.m` | Met — 0 dangling |
| Markdown links and cross-references resolve | Met |
| Git strategy documented | Met — `ARCH-21` |
| Environment readiness assessed | Met — `R-14` identified |
| Four-phase roadmap defined | Met — this file |
| Docker image strategy defined for Phase 1 | Met — Phase 1 scope |
| No application code present | Met |
| **Explicit owner closure approval** | **OUTSTANDING** |

### Closure notes — phase remains open

The owner has **not** approved closure and is reviewing additional matters.
Status stays on hold; do not request closure approval again until the owner
signals that review is complete.

Items carried forward into Phase 1 planning once closure is granted:

- Host toolchain upgrade required (`R-14`) — Node 24.15.0+, Angular CLI 22.
- 11 recommendations awaiting approval, most needed at Phase 1 (§7.2 of the
  project specification).
- 21 genuinely unresolved product and security questions, each with a phase
  deadline (§7.3) — including **`SEC-5`**, which the owner has deferred to
  Phase 1 planning with a required options presentation.

---

## Phase 1 — Application foundation and identity

**Objective:** a running application where users authenticate and reach
protected functionality according to their role.

### Scope

| Area | Deliverable |
|---|---|
| Frontend bootstrap | Angular 22 application, independent npm project |
| Backend bootstrap | Express 5 application, layered structure, `app.js` / `server.js` split |
| Infrastructure | Docker Compose with PostgreSQL 17 and Nginx |
| **Container images** | **Multi-stage Dockerfiles for frontend and backend, built optimized from the start** — see "Container image strategy" below |
| Configuration | Centralized env config, validated at startup, fail fast |
| Database | Connection pool and migration foundation |
| Logging | Centralized Pino, correlation IDs, redaction |
| Health | Health check endpoint proving the full request path |
| Errors | Global error handling and the documented error envelope |
| Authentication | Sign-in, sign-out, session management |
| Tokens | Refresh-token rotation, family lineage, reuse revocation, session revocation |
| Middleware | Authentication and authorization middleware |
| Identity | User and role management |
| Tests | Essential automated tests (see acceptance criteria) |

### Container image strategy — required from the start

Image optimization is **in scope for Phase 1**, not deferred. Retrofitting a
multi-stage build means rewriting the Dockerfile and re-testing the whole
runtime, so the structure is established when the images are first written.

Design and rationale: `system-architecture.md` §7.1. Requirements:
`../specs/non-functional-requirements.md` §7b (`NFR-48`–`NFR-55`).

**Multi-stage builds**

- Multi-stage Dockerfiles from the beginning; build and runtime stages
  separated.
- No build tools or development dependencies carried into runtime images.
- Frontend and backend get **different** image strategies, because their
  runtime requirements genuinely differ — see below.

**Frontend**

- Build the Angular application in a Node-based build stage.
- Serve the compiled production assets through a lightweight **Nginx** runtime
  image.
- The final frontend runtime image contains **no Node build environment** — the
  browser runs the code, so Node is a build-time tool only.

**Backend**

- An appropriate Node 24 runtime image (`>=24.15.0`, per `ARCH-1`).
- Install **only production dependencies** in the final runtime stage.
- Exclude development tools, test artifacts and build-only dependencies.
- Preserve the required runtime configuration — the process must still fail
  fast on missing config (`NFR-7`).

**Image optimization**

- Select suitable lightweight base images.
- Evaluate image size and unnecessary layers.
- Use `.dockerignore` appropriately; do not copy unnecessary files into build
  contexts.
- Run containers as **non-root** users where practical.
- **Never** place secrets in image layers or Docker build arguments — both are
  readable from the image afterward.
- Prefer reproducible, maintainable builds.
- Evaluate security, compatibility **and** size together. Do not optimize size
  at the expense of safety.

**Verification during Phase 1**

- Build both images.
- Inspect image sizes.
- Inspect layers and dependencies for anything unnecessary.
- Verify the production images run **independently of build-stage
  dependencies**.
- Verify application startup and health checks.
- Document important optimization choices.

No additional image-analysis tooling unless its value justifies the complexity
(`CON-9`). `docker image history` and `docker image inspect` are already
available.

### Exclusions

No clients, advisors, securities, investment accounts, transactions, holdings
or portfolio functionality. Those are Phases 2 and 3.

Production deployment infrastructure remains out of project scope. Optimized
images are a build-quality concern, not a deployment pipeline.

### Dependencies

| Dependency | Note |
|---|---|
| Phase 0 closure | Formal owner approval |
| `R-14` host upgrade | Node 24.15.0+, Angular CLI 22 — **blocking** |
| Decisions needed | `ARCH-4`, `ARCH-6`, `ARCH-7`, `ARCH-9`, `ARCH-11`, `SEC-2`, `SEC-6`, `SEC-7`, `SEC-8`, `SEC-12` |
| Questions needed | `OQ-4` (self-registration), `OQ-5` (first admin), `OQ-17` (delete policy), `OQ-18` (multi-role), **`SEC-5`** (concurrent refresh), `SEC-10` (deactivation) |

#### `SEC-5` — deferred to Phase 1 planning by owner decision

`SEC-5` is **unresolved**. Neither the grace-window nor the atomic
single-winner approach is approved, and neither may be implemented until the
owner approves one explicitly.

It is consequential rather than optional: the approved `SEC-1` requires that
concurrent refresh not create refresh storms, and frontend single-flight cannot
coordinate across separate browser tabs. So this is the unresolved remainder of
an approved requirement, not a nice-to-have.

Phase 1 planning must present, for owner decision:

| Required in the presentation |
|---|
| Grace-window approach |
| Atomic single-winner approach |
| Cross-tab concurrency implications |
| Security implications |
| Implementation complexity |
| Failure and recovery scenarios |
| Recommended MVP approach, with justification |

**Explicit owner approval is required before implementation.**

### Acceptance criteria

| Criterion | Verified by |
|---|---|
| Health endpoint reachable only through Nginx; backend port unpublished | Manual + integration |
| Process refuses to start with required config absent | `NFR-7` |
| Migrations apply to an empty database and are idempotent | `NFR-17` |
| Unique user identifier enforced by database constraint | `AC-15.2` |
| Administrator exists after a fresh install | `AC-14.1` |
| Credentials authenticate; failures indistinguishable | `AC-1.1`–`AC-1.3` |
| Passwords stored salted and hashed, never plaintext | `AC-3.1`, `AC-3.2` |
| Refresh rotates; a rotated token is rejected | `AC-4.1`, `AC-4.2` |
| Reuse of a rotated token revokes the family | `AC-5.1` |
| Sign-out revokes the session | `AC-6.1` |
| Expired access vs. refresh distinguishable | `AC-7.1`, `AC-7.2` |
| **Concurrent refresh rotates exactly once** | **`AC-8.1` — genuine parallelism** |
| Deactivated user cannot authenticate | `AC-10.1` |
| Unauthenticated and role-forbidden requests denied | `AC-f.1`, `AC-f.2` |
| Correlation ID returned and present in logs | `AC-56.1`–`AC-56.3` |
| **No credential ever reaches the logs** | **`AC-57.1`** |
| Error envelope consistent; no internals disclosed | `AC-51.1`, `AC-52.1`, `AC-52.2` |
| Bootstrap: no login flash, no premature protected render, always settles | `AC-59.1`–`AC-63.2` |
| **Both images build; sizes and layers inspected and recorded** | `AC-48.1`-class checks, `NFR-48`–`NFR-55` |
| **Runtime images contain no build-stage dependencies** | Frontend has no Node runtime; backend has no dev dependencies |
| **Containers run as non-root where practical** | `NFR-53` |
| **No secret present in any image layer or build argument** | `NFR-54` |

### Expected outcome

A functioning application foundation where users can authenticate and access
protected functionality according to their roles.

---

## Phase 2 — Wealth-management domain foundation

**Objective:** represent advisors, clients, securities and investment accounts
with correct ownership and access restrictions.

### Scope

- Client management.
- Advisor–client assignments.
- Securities master.
- Investment accounts.
- Domain database relationships, constraints and indexes.
- Resource-level authorization.
- Admin and advisor workflows for managing these entities.
- Client read-only access boundaries.
- API and integration tests.

### Exclusions

No transactions, holdings, portfolio valuation or dashboards. Phase 3.

### Dependencies

| Dependency | Note |
|---|---|
| Phase 1 closure | Authentication and authorization must exist first |
| Questions needed | **`OQ-1`** (client as user or record), `OQ-2` (advisors per client), `OQ-3` (assignment history), `OQ-10` (cash tracking), `OQ-11` (multi-currency), `OQ-13` (securities ownership), `OQ-14` (price source), `OQ-20`, `OQ-21`, `OQ-22` |
| Decisions needed | `SEC-9` (403 vs. 404) |

**`OQ-1` is the gating question.** It determines whether a client is a user or
a record about a person, and therefore the shape of every ownership predicate
written in this phase.

### Acceptance criteria

| Criterion | Verified by |
|---|---|
| Advisor sees only assigned clients | `AC-25.1` |
| **Cross-advisor access does not disclose existence** | **`AC-27.1`** |
| **Isolation holds on every client-scoped route** | **`AC-27.2`** |
| A client cannot reach another client's data | `AC-27.3` |
| Administrator sees all clients | `AC-24.1` |
| Reassignment moves visibility | `AC-26.1` |
| Ownership is never taken from client-supplied input | `AC-b.1` |
| Security symbol uniqueness enforced | `BR-13` |
| Account access derives from client access | `BR-16` |
| Role changes take effect; non-admins cannot manage users | `AC-16.1`, `AC-18.1` |

Authorization tests must prove access is **denied**. Proving authorized access
works is far weaker evidence — access-control defects are typically "this one
route has no scoping", not "the scoping logic is wrong".

### Expected outcome

The application can represent advisors, clients, securities and investment
accounts with correct ownership and access restrictions.

---

## Phase 3 — Investment lifecycle and portfolio

**Objective:** the core wealth-management workflow, from recording transactions
to deriving holdings and displaying portfolio information.

### Scope

- BUY transaction workflow.
- SELL transaction workflow.
- Immutable transaction ledger.
- Database transactions with account-level row locking (`ARCH-20`).
- Oversell prevention.
- Ledger-derived holdings (`ARCH-15`).
- Portfolio calculation per the explicitly approved cost-basis rule.
- Portfolio valuation using mock security prices.
- Advisor and client dashboards.
- Transaction history.
- End-to-end and concurrency integration tests.

### Exclusions

Out of project scope entirely: real brokerage integration, live trading, real
payment processing, bank integrations, live market data, production deployment
infrastructure, unapproved advanced financial functionality.

### Dependencies

| Dependency | Note |
|---|---|
| Phase 2 closure | Accounts and securities must exist |
| Questions needed | **`OQ-6`** (cost basis), `OQ-7` (fractional shares), `OQ-8` (oversell rule), `OQ-9` (immutability), `OQ-15` (portfolio formulas), `OQ-19` (admin may record?), `ARCH-8` (trade date type) |

**`OQ-6` is the gating question.** Average cost and FIFO are different
schemas, not different functions — choosing after the table exists means a data
migration that reconstructs lot history.

**`OQ-15` is the second gate:** without the exact formulas, there is no
definition of a correct portfolio number to test against.

### Acceptance criteria

| Criterion | Verified by |
|---|---|
| BUY recorded with exact submitted values | `AC-36.1` |
| **Monetary precision survives a round trip** | **`AC-36.2`** |
| SELL reduces the derived position | `AC-37.1` |
| Overselling rejected; position unchanged | `AC-38.1`, `AC-38.2` |
| A failed recording leaves no trace | `AC-39.1` |
| **Concurrent SELLs cannot oversell — genuine parallelism** | **`AC-40.1`** |
| Independent accounts are not serialized | `AC-40.2` |
| Quantity, price and type constraints enforced at the database | `AC-b.2`–`AC-b.4` |
| History deterministically ordered | `AC-41.1` |
| Net holdings aggregate correctly | `AC-44.1` |
| Closed positions leave current holdings | `AC-48.1` |
| Invested value, valuation and allocation correct | `AC-45.1`, `AC-46.1`, `AC-47.1` |
| Portfolio respects access boundaries | `AC-49.1` |

**`AC-40.1` is a condition of `ARCH-15`.** Ledger-derived holdings place the
no-oversell guarantee in application logic holding a lock, not in a schema
constraint. Until a genuinely parallel test passes, that guarantee is designed
but unproven — and a sequentially executed version of the test passes against
code that oversells in production.

### Expected outcome

The core wealth-management workflow works end to end: recording investment
transactions, deriving holdings, and displaying portfolio information.

---

## Sequential execution policy

**Defining the roadmap does not authorize planning or implementing all phases
upfront.** All four phases are defined above; only one is worked at a time, and
its entire lifecycle completes before the next begins.

### Governing workflow

```text
Plan -> Review -> Approve -> Implement -> Test -> Review -> Close -> Next Phase
```

No phase may skip a step. **Never plan, implement, or close multiple phases
together.**

### Lifecycle per phase

| Step | Action | Gate |
|---|---|---|
| **1 · Select and define** | Take only the next phase from this file. Review its objectives, scope, exclusions, dependencies and acceptance criteria. Confirm the previous phase is formally closed. | Previous phase closed |
| **2 · Plan** | Inspect specifications, architecture, decision records, existing code and repository state. Use the relevant installed planning skill to produce a detailed plan for the **active phase only**, stored in `plans/phase-N-implementation-plan.md`. | — |
| **3 · Review and approve** | Present the plan for owner review: specification fit, architecture, database design, API contracts, security and authorization coverage, unnecessary complexity, omissions, unresolved decisions, test sufficiency. | **Owner approval required before any implementation** |
| **4 · Implement** | Implement only the active phase, following the approved plan. Small reviewable increments. No silent new features. No pulling future-phase work forward. Report material deviations. Stop and ask if a new architectural, security, database or business-rule decision is needed. | — |
| **5 · Test and review** | Run automated and integration tests. Validate API behavior, database constraints and transaction behavior, authorization boundaries, error handling and failure cases. Review against the approved plan. Check regressions. Fix failures before requesting closure. | Tests actually executed and passing |
| **6 · Close** | Produce a phase completion report: scope completed, files created or modified, important technical decisions, tests executed with real results, acceptance-criteria status, known limitations, deferred work, remaining risks, documentation updates. Update this file's status and closure notes. | **Explicit owner approval required** |
| **7 · Next phase** | Only after explicit closure, select the next phase and repeat from step 1. | — |

Step 5 carries a specific prohibition: **do not mark work complete merely
because the application appears to work manually.** A manual check exercises
the path the developer thought of; the acceptance criteria exercise the paths
that break.

If a required planning skill is unavailable, say so and propose an
alternative. **Never claim to have used a skill that was not available.**

### Detailed plans

| Location | Contents |
|---|---|
| This file | The central roadmap — all four phases, concise |
| `plans/phase-N-implementation-plan.md` | Implementation-level detail for one phase |

A detailed plan is created **only when its phase becomes active**. Plans for
Phases 1, 2 and 3 are deliberately not written yet.

---

## Scope restrictions — project-wide

Not included, and not to be added without discussing with the owner:

real brokerage integration · live securities trading · real payment
processing · bank integrations · live market-data integrations · production
deployment infrastructure · unapproved advanced financial functionality

---

## Related documents

| Document | Purpose |
|---|---|
| `../specs/project-specification.md` | Approved decisions, open questions, risks, resolution deadlines |
| `../specs/acceptance-criteria.md` | Full `AC-n.m` text |
| `system-architecture.md` | Backend layering, logging, component design |
| `database/database-design.md` | Schema rules, ledger-derived holdings, locking |
| `security/authentication-and-authorization.md` | Token design, bootstrap lifecycle |
| `decisions/README.md` | Decision register and ADR process |
| `plans/` | Detailed per-phase implementation plans |
