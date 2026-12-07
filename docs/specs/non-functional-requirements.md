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
| `NFR-4` | Refresh tokens are not readable from stored form. A database disclosure yields no usable tokens. | Proposed | `SEC-3` |
| `NFR-5` | Access tokens are short-lived, bounding the window of a stolen token. | Confirmed | `SEC-2` |
| `NFR-6` | Secrets are supplied by environment configuration and never committed to version control. | Confirmed | `CON-7`, `R-12` |
| `NFR-7` | The application fails to start rather than running with missing or invalid security configuration. | Proposed | — |
| `NFR-8` | Cross-tenant access attempts do not disclose resource existence. | Proposed | `SEC-9` |
| `NFR-9` | Authentication endpoints are rate-limited against credential stuffing. | Blocked | `SEC-8` |
| `NFR-10` | Error responses disclose no stack traces, SQL, internal paths, or dependency versions. | Confirmed | `FR-52` |
| `NFR-11` | All traffic is served over HTTPS in production, and cookies are marked `Secure`. | Proposed | `SEC-1` |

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

## 7. Portability and operability

| ID | Requirement | Status |
|---|---|---|
| `NFR-36` | The full stack runs locally via container orchestration with a documented single-command start. | Confirmed |
| `NFR-37` | Configuration differs between environments only by environment variables, never by code changes. | Confirmed (`CON-7`) |
| `NFR-38` | The development environment works on Windows, including paths containing spaces. | Confirmed (`CON-11`, `R-1`) |
| `NFR-39` | Component versions are pinned and documented, so environments are reproducible. | Blocked (`ARCH-1`) |
| `NFR-40` | Request logs carry enough context to trace a single request end to end. | Proposed (`ARCH-10`) |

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
