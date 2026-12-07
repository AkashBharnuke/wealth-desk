# Authentication and Authorization Architecture — WealthDesk

**Owner:** `docs/architecture/`. Technical design of the security model.

**Status: the token model is approved. No auth code exists.**
Required behavior is `FR-1`–`FR-14`, `FR-53` and `FR-59`–`FR-63`.

| Element | Status |
|---|---|
| **Token storage** (§2) | **APPROVED** — `SEC-1` |
| **Hashed server-side storage** (§3) | **APPROVED** — `SEC-3`, closed by `SEC-1` |
| **Family lineage and reuse revocation** (§3) | **APPROVED** — `SEC-4`, closed by `SEC-1` |
| **Bootstrap `isReady` lifecycle** (§8) | **APPROVED** — `ARCH-19` |
| **Concurrent refresh — backend tolerance** (§3) | **OPEN** — `SEC-5`, needed in Phase 1 |
| Lifetimes, hashing, policy, rate limiting, 403/404, deactivation, audit | Proposed or unresolved (§9) |

`SEC-1` and `ARCH-19` are mutually reinforcing: the `isReady` gate exists
**because** the access token lives in memory only, so a reload has no token and
must silently refresh. Both are now approved, so the bootstrap phase is not
optional.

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

## 2. Token storage — APPROVED (`SEC-1`)

| Option | XSS | CSRF | Reload survival | Complexity |
|---|---|---|---|---|
| Refresh in `localStorage` | **Exposed** — any XSS anywhere yields a 7-day credential | None | Automatic | Lowest |
| Refresh in `httpOnly` cookie | Protected — script cannot read it | **Requires defense** | Needs silent refresh | Medium |

### Approved decision

- **Access token:** held in **Angular application memory only**. Never
  `localStorage`, `sessionStorage`, or a script-readable cookie (`BR-4`).
- **Refresh token:** delivered through an **HttpOnly** cookie, `Secure` in
  production, `SameSite=Strict`, `Path` scoped to the refresh endpoint only.
- Cookie security, CSRF defense, Origin validation and production `Secure`
  settings follow this specification.

The options table above is retained as historical context for why this was
chosen, not as a live question.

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
   — see `system-architecture.md` §10 and §8 below.
2. `Secure` requires HTTPS, so local development needs either TLS or a
   documented exception (`NFR-11`).
3. `SameSite=Strict` would block a refresh triggered by following an external
   inbound link. Acceptable here; a future "click an email link into the app"
   flow would need `Lax` and a re-examination.

---

## 3. Refresh-token lifecycle — storage and rotation APPROVED

### Storage — APPROVED (`SEC-3`)

Store a **hash** of the opaque token, never the token itself. A leaked database
dump then yields no usable tokens, matching `NFR-4`. Named in the `SEC-1`
approval, so this is a requirement rather than a recommendation.

A fast hash is correct here, unlike for passwords: the token is
high-entropy random, so brute force is infeasible regardless, and it is checked
on every refresh where a deliberately slow hash would be a latency cost for no
security gain. Passwords are low-entropy and need `SEC-6` slowness; random
tokens do not.

### Rotation and reuse detection — APPROVED (`SEC-4`)

Rotation alone does not detect theft. If an attacker steals a refresh token and
uses it, the legitimate user next refresh fails — but the system cannot tell
that from an ordinary expiry.

Detection comes from noticing **reuse of an already-rotated token**. That is an
unambiguous signal: a correctly behaving client never presents a rotated token
twice.

**Approved: revoke the entire token family.** Named in the `SEC-1` approval.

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
chain) in the refresh-token table. It is therefore a schema requirement, not a
logic detail, and the column must exist when the table is first created in
Phase 1 — see `../database/database-design.md` §2.3.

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

**`SEC-5` is still open**, and the `SEC-1` approval makes it consequential
rather than optional: the approval requires that concurrent refresh not create
refresh storms, and frontend single-flight alone cannot deliver that across
browser tabs. The reason both layers are needed is worth stating plainly —
frontend coordination is an optimization, backend tolerance is the correctness
guarantee. `AC-8.1` verifies it. Needed in Phase 1.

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

## 8. Authentication bootstrap — APPROVED (`ARCH-19`)

The Angular application exposes an `isReady` state and protected navigation
waits for authentication initialization to settle.

### 8.1 Why a bootstrap phase exists at all

A direct consequence of `SEC-1`. The access token lives **in memory only**, so
a page reload — or opening a bookmarked deep link — starts with no token even
when the user has a perfectly valid session. The only evidence of that session
is the `httpOnly` refresh cookie, which script cannot read.

So the application cannot know whether it is authenticated until it has
attempted a silent refresh. Rendering anything role-dependent before that
completes means guessing.

### 8.2 Approved lifecycle

```text
1. Angular application starts
2. Authentication initialization begins       -> state: initializing
3. Silent refresh attempted via the HttpOnly refresh cookie
4. Protected routes WAIT on initialization    (guards do not resolve yet)
5. isReady exposed when initialization settles
6. Refresh succeeded -> authenticated user state established
7. Refresh failed (absent | expired | invalid | revoked)
                     -> unauthenticated state
8. Login experience presented
```

Step 4 is the load-bearing step. Guards must **await** readiness rather than
reading a not-yet-populated auth state and concluding "unauthenticated" — which
is exactly what produces the login-page flash.

### 8.3 Three distinct states

Two booleans cannot express this. An `isAuthenticated` flag alone conflates
"not yet known" with "known to be anonymous", and that conflation **is** the
bug.

| State | Meaning | UI |
|---|---|---|
| `initializing` | Silent refresh in flight. Authentication unknown. | Neutral loading state. **Never** the login page, **never** protected content. |
| `authenticated` | Refresh succeeded; user and role established. | Requested protected view. |
| `unauthenticated` | Refresh settled as no valid session. | Login experience. |

`isReady` is true for `authenticated` and `unauthenticated`, false for
`initializing`. It means "initialization has settled", not "a user is signed
in".

### 8.4 Required behavior

| Requirement | Why | Spec |
|---|---|---|
| Do **not** flash the login page while a valid session is being restored | The most visible symptom of treating `initializing` as `unauthenticated` | `FR-59`, `AC-59.1` |
| Do **not** render protected content before initialization finishes | Role-dependent UI rendered on unknown state can briefly show the wrong role's view | `FR-60`, `AC-60.1` |
| Do **not** leave the application indefinitely loading | A hung or failed refresh must settle, not spin forever | `FR-61`, `AC-61.1` |
| Distinguish the three states explicitly | See §9.3 | `FR-62` |
| Handle refresh failure consistently | All four failure causes end in the same `unauthenticated` state | `FR-63` |
| Coordinate concurrent refresh attempts | Prevents a refresh storm and the false-positive sign-out of §3 | `FR-8`, `AC-8.1` |

### 8.5 Termination is a requirement, not an implementation detail

"Do not leave the application indefinitely loading" needs explicit design,
because the natural implementation does not guarantee it. If the refresh
request hangs — a dead backend, a network black hole, a proxy swallowing the
request — `initializing` never settles and the user sees a permanent spinner
with no way forward.

Initialization must therefore settle on **every** path:

- Refresh succeeds → `authenticated`.
- Refresh returns `REFRESH_TOKEN_INVALID` → `unauthenticated`.
- Refresh returns any other error, including a network or 5xx failure →
  `unauthenticated`, with the login experience presented. A failed refresh is
  not evidence of a valid session, so the safe resolution is anonymous.
- Refresh does not respond within a bounded time → `unauthenticated`.

A bounded timeout is required. Its value is an implementation detail; the
guarantee that one exists is not.

### 8.6 Interaction with concurrent refresh (`SEC-5`)

Bootstrap refresh and interceptor-driven refresh are the same operation and
must share one coordination point. If application start fires a refresh while
an early protected request also triggers one, two rotations race — and under
`SEC-4` family revocation the second may be read as token theft, signing the
user out during startup. This is `R-6` reached by a second route.

The single-flight mechanism of §3 must therefore cover the bootstrap call too,
not only post-401 refreshes.

### 8.7 What this does not change

`FR-54` still holds: **route guards are UX, not security.** Waiting for
`isReady` prevents a flash and a wrong-role render; it does not protect data.
Every protected route still corresponds to a backend check that is the real
enforcement (`CON-4`).

---

## 9. Open decisions summary

All text and alternatives: `../../specs/project-specification.md`.

Phase numbers refer to the four-phase roadmap in
`../implementation-plan.md`.

### Approved — build against these

| ID | Decision |
|---|---|
| `SEC-1` | Access token in Angular memory; refresh token in HttpOnly cookie |
| `SEC-3` | Refresh tokens stored hashed server-side |
| `SEC-4` | Token-family lineage; reuse revokes the family |
| `ARCH-19` | `isReady` bootstrap lifecycle |

### Still open

| ID | Decision | Blocks | Needed by |
|---|---|---|---|
| **`SEC-5`** | **Concurrent refresh — backend tolerance** | `AC-8.1`, `FR-8` | **Phase 1** |
| `SEC-2` | Token lifetimes | — | Phase 1 |
| `SEC-6` | Hash algorithm and cost | `FR-3`, base image | Phase 1 |
| `SEC-7` | Password policy | `FR-12` | Phase 1 |
| `SEC-8` | Rate limiting scope | `NFR-9` | Phase 1 |
| `SEC-10` | Deactivation semantics | `AC-11.1` | Phase 1 |
| `SEC-12` | Development secret management | — | Phase 1 |
| `SEC-9` | 403 or 404 cross-tenant | API contract, `AC-27.1` | Phase 2 |
| `SEC-11` | Audit logging | `PR-10`, `FR-55` | Phase 2 |

`SEC-5` is the notable one: it is no longer an optional hardening step but the
unresolved remainder of an approved requirement. `SEC-1` requires that
concurrent refresh not create storms, and frontend single-flight cannot deliver
that across browser tabs.

Each resolution should be recorded as an ADR in `../decisions/` before the
corresponding code is written.
