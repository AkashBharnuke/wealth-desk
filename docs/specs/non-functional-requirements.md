# Non-Functional Requirements — WealthDesk

**Owner:** `docs/specs/`. Quality attributes stated as expected system
behavior. Technical means of achieving them belong to `../architecture/`.

**ID namespace owned here:** `NFR-n`.

Many values below are **Proposed** because the brief sets no targets. A
Proposed threshold is a starting point for approval, not an approved target. An
unapproved NFR must not be used to justify optimization work — see `CON-9`.

---

## 1. Security

| ID | Requirement | Status | Related |
|---|---|---|---|
| `NFR-1` | Authorization is enforced server-side on every protected operation. Client-side controls are never the only barrier. | Confirmed | `CON-4`, `FR-53` |
| `NFR-2` | All database access uses parameterized queries, so no user input can alter query structure. | Confirmed | `CON-3` |
| `NFR-3` | Passwords are stored only as salted one-way hashes using an approved algorithm and cost. | Confirmed | `SEC-6` |
| `NFR-4` | Refresh tokens are not readable from stored form. A database disclosure yields no usable tokens. | **Confirmed** | `SEC-3` |
| `NFR-5` | Access tokens are short-lived, bounding the window of a stolen token. | Confirmed | `SEC-2` |
| `NFR-6` | Secrets are supplied by environment configuration and never committed to version control. | Confirmed | `CON-7`, `R-12` |
| `NFR-7` | The application fails to start rather than running with missing or invalid security configuration. | Proposed | — |
| `NFR-8` | Cross-tenant access attempts do not disclose resource existence. | Proposed | `SEC-9` |
| `NFR-9` | Authentication endpoints are rate-limited against credential stuffing. | Blocked | `SEC-8` |
| `NFR-10` | Error responses disclose no stack traces, SQL, internal paths, or dependency versions. | Confirmed | `FR-52` |
| `NFR-11` | All traffic is served over HTTPS in production, and cookies are marked `Secure`. | **Confirmed** | `SEC-1` |

## 2. Data integrity

| ID | Requirement | Status | Related |
|---|---|---|---|
| `NFR-12` | Monetary and quantity values are exact decimals from storage through API to display. No stage introduces floating-point representation. | Confirmed | `CON-2`, `R-3`, `R-4` |
| `NFR-13` | Invariants are enforced by database constraints in addition to application validation, so direct database access cannot create invalid state. | Confirmed | `CON-5` |
| `NFR-14` | Multi-step operations are atomic. A partial failure leaves no partially applied state. | Confirmed | `CON-6`, `FR-39` |
| `NFR-15` | Concurrent operations on the same resource cannot produce state that violates a business rule. Atomicity alone is insufficient. | Confirmed | `R-5`, `FR-40` |
| `NFR-16` | Timestamps are stored in UTC and are unambiguous about timezone. | Confirmed | `R-13`, `ARCH-8` |
| `NFR-17` | All schema change reaches any environment through versioned migrations only. | Confirmed | `R-9`, `ARCH-4` |

## 3. Performance

> **All Proposed.** The brief sets no performance targets. These exist so there
> is something to measure against, and to prevent speculative optimization.

| ID | Requirement | Status |
|---|---|---|
| `NFR-18` | A read endpoint returning a single resource responds within 200 ms at the 95th percentile under expected local load. | Proposed |
| `NFR-19` | A portfolio view responds within 500 ms at the 95th percentile for a portfolio of up to 100 holdings and 10,000 transactions. | Proposed |
| `NFR-20` | List endpoints are paginated, so response size does not grow without bound. | Proposed |
| `NFR-21` | Any query supporting an authorization filter or a sort order is index-supported. | Proposed |

Scale assumption for all of the above: single-instance local deployment, tens
of concurrent users, not a production trading venue. Optimization beyond these
targets requires measurement first.

## 4. Reliability

| ID | Requirement | Status |
|---|---|---|
| `NFR-22` | A failed request leaves no partial data change. | Confirmed (`NFR-14`) |
| `NFR-23` | The API reports its own health in a form a container orchestrator can poll. | Proposed |
| `NFR-24` | The backend starts successfully only when the database is reachable, and reports the failure clearly otherwise. | Proposed |
| `NFR-25` | Database connections are pooled and bounded, so load cannot exhaust database connection limits. | Proposed |
| `NFR-26` | A transient database failure surfaces as a server error, never as a silent empty result. | Proposed |

## 5. Usability and accessibility

| ID | Requirement | Status |
|---|---|---|
| `NFR-27` | A session expiring mid-use recovers without user-visible interruption or data loss. | Confirmed (`FR-8`) |
| `NFR-28` | A rejected operation explains what was wrong in terms the user can act on. | Proposed |
| `NFR-29` | Interactive elements are keyboard-reachable and labelled for assistive technology. | Proposed |
| `NFR-30` | Monetary values display with consistent precision and an identified currency. | Proposed |

## 6. Maintainability

| ID | Requirement | Status |
|---|---|---|
| `NFR-31` | Clear separation of concerns. Only the data access layer contains SQL. | Confirmed |
| `NFR-32` | Business rules in `functional-specification.md` are covered by automated tests. | Confirmed |
| `NFR-33` | Authorization boundaries are covered by tests proving cross-tenant access is denied, not merely that authorized access works. | Proposed |
| `NFR-34` | No abstraction is introduced without a present, concrete need. | Confirmed (`CON-9`) |
| `NFR-35` | Significant technical decisions are recorded as ADRs with their trade-offs. | Confirmed |
| `NFR-47` | Concurrency guarantees are covered by integration tests issuing genuinely simultaneous requests. A sequentially executed test does not verify a concurrency property. | **Confirmed** (condition of `ARCH-15`) |

## 7. Portability and operability

| ID | Requirement | Status |
|---|---|---|
| `NFR-36` | The full stack runs locally via container orchestration with a documented single-command start. | Confirmed |
| `NFR-37` | Configuration differs between environments only by environment variables, never by code changes. | Confirmed (`CON-7`) |
| `NFR-38` | The development environment works on Windows, including paths containing spaces. | Confirmed (`CON-11`, `R-1`) |
| `NFR-39` | Component versions are pinned and documented, so environments are reproducible. | **Confirmed** (`ARCH-1`); extended to base image tags by `NFR-55` |
| `NFR-40` | Request logs carry enough context to trace a single request end to end. | **Confirmed** (`ARCH-18`) |

## 7a. Observability

Created by `ARCH-18`. Design:
`../architecture/system-architecture.md` §8.

| ID | Requirement | Status |
|---|---|---|
| `NFR-41` | Application logs are structured, machine-parseable records with a timestamp, a level and a message — not free-form text. | Confirmed |
| `NFR-42` | Logging supports at least the levels debug, info, warn and error, and the active level is configurable per environment. | Confirmed |
| `NFR-43` | Log records carry request and service context sufficient to attribute them to a single request among concurrent requests. | Confirmed |
| `NFR-44` | Log output never contains credentials, tokens, cookies, authorization headers, or secret configuration values. | Confirmed |
| `NFR-45` | Errors are logged with enough detail to diagnose them, without that detail reaching any API response. | Confirmed |
| `NFR-46` | Logs are written to standard output so the container runtime collects them. The application does not manage its own log files. | Confirmed |

Rationale for `NFR-43`: without a correlation identifier, interleaved log lines
from concurrent requests cannot be attributed, so diagnosing a production
failure becomes guesswork about which lines belong together.

Rationale for `NFR-46`: a process writing log files inside a container produces
logs that disappear when the container is replaced.

---

## 7b. Container images

Created by the owner decision to treat image optimization as initial Phase 1
scope rather than later work. Design:
`../architecture/system-architecture.md` §7.1.

| ID | Requirement | Status |
|---|---|---|
| `NFR-48` | Container images are built with multi-stage Dockerfiles that separate build from runtime. | Confirmed |
| `NFR-49` | A runtime image contains no build tools, development dependencies, test artifacts, or build-only files. | Confirmed |
| `NFR-50` | The frontend runtime image serves pre-compiled static assets and contains no Node runtime. | Confirmed |
| `NFR-51` | The backend runtime image contains a supported Node 24 runtime and production dependencies only. | Confirmed |
| `NFR-52` | Build contexts exclude files the image does not need, enforced by `.dockerignore`. | Confirmed |
| `NFR-53` | Container processes run as a non-root user wherever practical. | Confirmed |
| `NFR-54` | No secret appears in any image layer or build argument. Secrets reach containers only at runtime. | Confirmed |
| `NFR-55` | Image builds are reproducible: pinned base image tags and lockfile-based dependency installation. | Confirmed |

Rationale for `NFR-54`: a layer is immutable. Deleting a file in a later layer
does not remove it from the image — the earlier layer still carries it, and
anyone holding the image can extract it. Build arguments are likewise visible
via image history. This is why `CON-7` runtime configuration is the only
acceptable path for secrets.

Rationale for `NFR-50`: Angular compiles to static files executed by the
browser, so Node has no runtime role in the frontend. Including it would add an
interpreter and package manager — and their vulnerability surface — to an image
whose only job is serving files.

**Size is explicitly the least important of the three concerns.** `NFR-48`–
`NFR-55` are evaluated together with security and compatibility; a smaller
image that runs as root, or that omits a dependency the application needs, has
not met these requirements.

---

## 8. Explicit non-goals

Stated so they are not inferred as requirements:

- High availability, clustering, failover.
- Horizontal scaling or load balancing beyond a single backend instance.
- Disaster recovery, backup scheduling, point-in-time recovery.
- Regulatory compliance certification (SOC 2, PCI DSS, GDPR tooling).
- Penetration testing or formal security audit.
- Internationalization and localization.
- Browser support beyond current evergreen browsers.
