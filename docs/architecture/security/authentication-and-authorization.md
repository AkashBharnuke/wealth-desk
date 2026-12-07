# Authentication and Authorization Architecture — WealthDesk

**Owner:** `docs/architecture/`. Technical design of the security model.

**Status: Proposed. No security decision is approved, and no auth code exists.**
Required behavior is `FR-1`–`FR-14` and `FR-53`; open decisions are `SEC-1`–
`SEC-12`.

---

## 1. Confirmed foundations

From the brief, not open to design:

| Element | Requirement |
|---|---|
| Access token | Short-lived JWT |
| Refresh token | **Opaque**, not a JWT |
| Rotation | Refresh tokens rotate on use |
| Revocation | Refresh tokens can be revoked |
| Password storage | Hashed, never plaintext |
| Enforcement | Backend (`CON-4`) |
| Model | Role permissions **and** resource-level access |

### Why the access token is a JWT but the refresh token is not

They solve different problems.

An **access token** is checked on every request. Self-contained signed claims
mean verification needs no database round trip, which is what makes a stateless
backend viable (`system-architecture.md` §2). The cost is that it cannot be
revoked before expiry — which is precisely why it must be short-lived, and why
`SEC-10` is a genuine architectural question.

A **refresh token** is presented rarely and must be revocable
(`FR-6`, `BR-2`). Revocability requires server-side state, so there is no
benefit to self-contained claims — a random opaque string checked against a
table is simpler and strictly more capable. Making it a JWT would add claims
nobody reads while keeping the lookup anyway.

---

## 2. Token storage — `SEC-1`, the decisive choice

| Option | XSS | CSRF | Reload survival | Complexity |
|---|---|---|---|---|
| Refresh in `localStorage` | **Exposed** — any XSS anywhere yields a 7-day credential | None | Automatic | Lowest |
| Refresh in `httpOnly` cookie | Protected — script cannot read it | **Requires defense** | Needs silent refresh | Medium |

### Recommendation

- **Refresh token:** `httpOnly`, `Secure`, `SameSite=Strict` cookie, `Path`
  scoped to the refresh endpoint only.
- **Access token:** held **in memory only**. Never `localStorage`,
  `sessionStorage`, or a non-`httpOnly` cookie (`BR-4`).

### Reasoning

`localStorage` is readable by any script on the origin. That means one XSS
anywhere in the Angular application — including in a dependency — hands an
attacker a long-lived credential they can use from their own machine. An
`httpOnly` cookie is not readable by script at all, so the same XSS can only
act *through the user browser while they are present*, which is a strictly
smaller blast radius.

`SameSite=Strict` combined with a narrow `Path` is what makes the cookie
approach cheap: the browser will not attach the cookie to cross-site requests,
so the classic CSRF scenario cannot reach the refresh endpoint, and no
double-submit token scheme is needed. Scoping `Path` to the refresh endpoint
also means the cookie is not sent on ordinary API calls, so it is not exposed
in logs or proxies handling normal traffic.

### Accepted costs

1. A page reload begins with no access token and must silently refresh before
   the first protected call. This needs a defined bootstrap and readiness state
   — see `system-architecture.md` §9.
2. `Secure` requires HTTPS, so local development needs either TLS or a
   documented exception (`NFR-11`).
3. `SameSite=Strict` would block a refresh triggered by following an external
   inbound link. Acceptable here; a future "click an email link into the app"
   flow would need `Lax` and a re-examination.

---

## 3. Refresh-token lifecycle (Proposed)

### Storage (`SEC-3`)

Store a **SHA-256 hash** of the opaque token, never the token itself. A leaked
database dump then yields no usable tokens, matching `NFR-4`.

A fast hash is correct here, unlike for passwords: the token is
high-entropy random, so brute force is infeasible regardless, and it is checked
on every refresh where a deliberately slow hash would be a latency cost for no
security gain. Passwords are low-entropy and need `SEC-6` slowness; random
tokens do not.

### Rotation and reuse detection (`SEC-4`)

Rotation alone does not detect theft. If an attacker steals a refresh token and
uses it, the legitimate user next refresh fails — but the system cannot tell
that from an ordinary expiry.

Detection comes from noticing **reuse of an already-rotated token**. That is an
unambiguous signal: a correctly behaving client never presents a rotated token
twice.

**Recommendation: revoke the entire token family.**

```text
login ──> T1
T1 used ──> T2    (T1 marked rotated)
T2 used ──> T3    (T2 marked rotated)

T1 presented again ──> theft detected
                   ──> revoke T1, T2, T3 — the whole family
```

Rejecting only T1 leaves whoever holds T3 authenticated, and the system has
just been told that the family is compromised without acting on it. Revoking
the family signs out both parties; the legitimate user re-authenticates, the
attacker cannot.

**This requires a lineage column** (`family_id`, or `replaced_by` forming a
chain) in the refresh-token table. It is therefore a schema decision, not a
logic decision — see `../database/database-design.md` §2.3.

### Concurrent refresh (`SEC-5`) — called out explicitly in the brief

Two tabs, one expired access token, two simultaneous refreshes with the same
token. Strict rotation means the second is a reuse, which under family
revocation signs the user out — a false positive on entirely legitimate
behavior (`J-6`, `R-6`).

Defense is needed on **both** sides:

**Frontend (required):** single-flight refresh. The first 401 starts a refresh;
concurrent requests subscribe to that same in-flight result rather than
starting their own. In Angular this is naturally a shared observable in the
interceptor. This handles the common case of multiple requests within one tab.

**Backend (still required):** the frontend cannot coordinate across *separate
browser tabs* or processes, which do not share the in-memory refresh promise.
Two options:

| Option | Mechanism | Trade-off |
|---|---|---|
| Grace window | A token rotated within N seconds may be reused once, returning the same successor | Small window where a stolen token works; simple |
| Atomic single-winner | A conditional update means exactly one request rotates; losers wait and receive the successor | No weakened window; more intricate |

Open for decision. The reason both layers are needed is worth stating plainly:
frontend coordination is an optimization, backend tolerance is the correctness
guarantee. `AC-8.1` verifies it.

---

## 4. Authorization model (Proposed)

Three layers, each required. Detail of why layer 3 is load-bearing is in
`system-architecture.md` §5.

| Layer | Enforces | Failure mode if omitted |
|---|---|---|
| 1 · Authentication middleware | Identity resolved from the access token | Anonymous access |
| 2 · Role middleware | Role holds the capability | Privilege escalation across roles |
| 3 · **Repository ownership predicate** | The caller may see *this* row | **Cross-tenant data disclosure** |

### Layer 3 in practice

Ownership lives in the `WHERE` clause, never in a post-fetch comparison:

```sql
-- Scoping is part of the query, not a check after it.
SELECT ... FROM clients c
WHERE c.id = $1 AND c.advisor_id = $2;
```

Three properties follow, and none requires anyone to remember anything:

1. A non-matching row and a non-existent row both return zero rows, delivering
   `SEC-9` indistinguishability automatically.
2. No forbidden row is ever loaded into process memory, so it cannot be leaked
   by a logging statement or a serialization mistake.
3. A new code path cannot forget the check, because there is no separate check
   to forget — the query itself is scoped.

A post-fetch comparison fails all three.

### Role scoping differences

| Role | Predicate shape |
|---|---|
| Administrator | No ownership predicate; role check is the whole control |
| Advisor | Predicate on advisor assignment (`OQ-1`, `OQ-2` determine the join) |
| Client | Predicate on the caller own client identity (`OQ-1`) |

The honest cost: the predicate is repeated across queries, which looks like
duplication. A generic abstraction over three structurally different predicates
would hide the security property it implements, which is worse than repetition
(`CON-9`). `AC-27.2` compensates by testing isolation on **every** scoped
route.

---

## 5. Deactivation (`SEC-10`)

| Option | Behavior | Cost |
|---|---|---|
| Honored until expiry | Access token keeps working for up to its TTL | Free; a deactivated user keeps access briefly |
| Immediate revocation | Access rejected at once | A per-request database check, or a token-version counter compared on each request |

Immediate revocation partly undoes the stateless design that makes the JWT
worthwhile (§1). A middle path is a cached user-status lookup with a short TTL,
trading a bounded window for far fewer queries.

The decision depends on business expectation, not technical preference:
`J-7` and `AC-11.1` cannot be written until it is settled, and the two options
require **opposite** assertions.

---

## 6. Password handling (`SEC-6`, `SEC-7`)

**Recommendation: bcrypt, cost 12.**

Argon2id is the stronger current recommendation, but requires native
compilation, which interacts badly with Alpine-based images and adds a build
dependency. bcrypt at cost 12 is well understood and sufficient for this
threat model. If Argon2id is preferred, the Docker base image choice must
account for it.

Policy recommendation: minimum 12 characters, no composition rules. Composition
rules measurably push users toward predictable patterns (`P@ssw0rd1`) while
length is what actually raises cracking cost. A breached-password list check
only if approved.

### Timing

`AC-1.3` requires that an unknown identifier and a wrong password be
indistinguishable, including in timing class. The natural implementation leaks:
when no user is found, there is nothing to hash, so the response is
conspicuously faster. Defense is to always perform a hash comparison — against
a fixed dummy hash when no user exists.

---

## 7. Rate limiting (`SEC-8`)

**Recommendation: Nginx, not application code.**

Login without rate limiting is credential-stuffable (`NFR-9`). Implementing it
in Nginx keeps counters and shared state out of the application entirely, which
matters because an application-level limiter in a stateless backend needs an
external store to be correct across instances. Nginx already has the
primitive.

Applies to the login and refresh endpoints at minimum.

---

## 8. Open decisions summary

All text and alternatives: `../../specs/project-specification.md`.

| ID | Decision | Blocks |
|---|---|---|
| `SEC-1` | Refresh token storage | Phase 3, Phase 5, `PR-3` |
| `SEC-2` | Token lifetimes | Phase 3 |
| `SEC-3` | Token storage format | Schema |
| `SEC-4` | Reuse response | **Schema** (lineage column) |
| `SEC-5` | Concurrent refresh mechanism | `AC-8.1`, Phase 5 |
| `SEC-6` | Hash algorithm and cost | Phase 3, base image |
| `SEC-7` | Password policy | `FR-12` |
| `SEC-8` | Rate limiting scope | `NFR-9` |
| `SEC-9` | 403 or 404 cross-tenant | API contract, `AC-27.1` |
| `SEC-10` | Deactivation semantics | `AC-11.1` |
| `SEC-11` | Audit logging | `PR-10`, `FR-55` |
| `SEC-12` | Development secret management | Phase 1 |

Each resolution should be recorded as an ADR in `../decisions/` before the
corresponding code is written.
