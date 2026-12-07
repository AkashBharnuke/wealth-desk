# Acceptance Criteria — WealthDesk

**Owner:** `docs/specs/`. Verification conditions for the functional
requirements in `functional-specification.md`. Written so a test can be
derived directly from each one.

**ID namespace owned here:** `AC-n.m`, where `n` matches the `FR-n` being
verified.

Format: **Given** precondition · **When** action · **Then** observable outcome.

An `AC` for a Blocked `FR` states what is verifiable now and names what the
open question must supply. **A blocked criterion is not a passing criterion.**

---

## 1. Authentication

### `AC-1.1` — Valid credentials authenticate (`FR-1`)
Given an active user with a known password · When they submit correct
credentials · Then authentication succeeds and both an access token and a
refresh token are issued.

### `AC-1.2` — Invalid password is rejected (`FR-1`, `BR-1`)
Given an active user · When they submit an incorrect password · Then
authentication fails, and the response is byte-identical to the response for an
unknown identifier.

### `AC-1.3` — Unknown identifier is rejected indistinguishably (`FR-1`, `BR-1`)
Given no user with the submitted identifier · When credentials are submitted ·
Then the failure response, status code and timing class match `AC-1.2`.

### `AC-3.1` — Passwords are never stored in plaintext (`FR-3`)
Given a user created with a known password · When the stored record is
inspected directly in the database · Then no field contains the plaintext, and
the stored hash differs from the plaintext.

### `AC-3.2` — Equal passwords produce different hashes (`FR-3`, `NFR-3`)
Given two users set the same password · When their stored hashes are compared ·
Then the hashes differ, proving per-user salting.

### `AC-4.1` — Refresh rotates (`FR-4`, `BR-2`)
Given a valid refresh token · When it is exchanged · Then a new access token
and a **new** refresh token are issued, and the new refresh token differs from
the presented one.

### `AC-4.2` — A rotated refresh token no longer works (`FR-4`, `BR-2`)
Given a refresh token already exchanged once · When it is presented again ·
Then the request is rejected.

### `AC-5.1` — Reuse is treated as compromise (`FR-5`, `BR-5`)
Given a refresh token that has already been rotated · When it is presented
again · Then the response follows the approved reuse policy.
**Blocked by `SEC-4`** — which must state whether only that token is rejected,
or the whole token family is revoked. If family revocation is approved, this
criterion extends to: and the currently valid descendant refresh token also
stops working.

### `AC-6.1` — Sign-out revokes (`FR-6`)
Given an authenticated session · When the user signs out · Then the session
refresh token cannot be exchanged afterward.

### `AC-7.1` — Expired access token is rejected (`FR-7`)
Given an access token past its expiry · When a protected endpoint is called ·
Then the request is rejected with a status the client can distinguish from an
authorization failure.

### `AC-7.2` — Expired refresh token requires re-authentication (`FR-7`)
Given a refresh token past its expiry · When it is exchanged · Then the request
is rejected distinguishably from an expired access token, so the client knows
to prompt for sign-in rather than retry.

### `AC-8.1` — Concurrent refresh rotates exactly once (`FR-8`, `NFR-27`)
Given one valid refresh token and N concurrent requests that all encounter an
expired access token · When all N proceed · Then exactly one rotation occurs,
every request ultimately succeeds, and the session remains valid.
**Blocked by `SEC-5`** for the mechanism. The criterion itself is final, and
this is the single most important auth test in the project — it is the scenario
the brief calls out explicitly.

### `AC-10.1` — Deactivated user cannot authenticate (`FR-10`)
Given a user whose account is inactive · When correct credentials are submitted
· Then authentication fails.

### `AC-11.1` — Mid-session deactivation (`FR-11`)
Given a user with a valid unexpired access token · When an administrator
deactivates the account · Then subsequent requests behave per the approved
revocation policy.
**Blocked by `SEC-10`** — immediate rejection, or honored until expiry. These
are opposite outcomes and cannot both be tested.

### `AC-14.1` — Fresh installation is usable (`FR-14`)
Given a freshly migrated database · When the documented bootstrap procedure is
followed · Then an administrator can authenticate and reach administrative
functions.
**Blocked by `OQ-5`.**

---

## 2. User management

### `AC-15.1` — Administrator creates a user (`FR-15`)
Given an authenticated administrator · When a user is created with a valid
identifier, password and role · Then the user exists, is active, and can
authenticate.

### `AC-15.2` — Duplicate identifier is rejected (`BR-6`)
Given an existing user · When a second user is created with the same identifier
· Then creation fails, and the failure is produced by a database uniqueness
constraint, not only by application validation.

### `AC-16.1` — Role change takes effect (`FR-16`)
Given a user with role Client · When an administrator changes the role to
Advisor · Then the user gains advisor-permitted operations and loses
client-only scoping on their next authenticated request.

### `AC-17.1` — Deactivation is reversible (`FR-17`)
Given a deactivated user · When an administrator reactivates them · Then the
user can authenticate again.

### `AC-18.1` — Non-administrator cannot list users (`FR-18`, `FR-53`)
Given an authenticated advisor and, separately, an authenticated client · When
each requests the user list · Then both are denied.

### `AC-f.1` — An unauthenticated request is rejected (`FR-53`)
Given no credentials · When any protected endpoint is called · Then the request
is rejected and no data is returned. Applied to **every** protected endpoint.

### `AC-f.2` — A role-forbidden request is rejected (`FR-53`)
Given an authenticated user whose role lacks a capability · When they attempt
it · Then the request is denied by the backend, regardless of what the UI
offered.

### `AC-f.3` — Administrator cannot lock out the deployment (`BR-8`)
Given the only active administrator · When they attempt to deactivate or demote
themselves · Then the operation is rejected.
**Proposed** — depends on approving `BR-8`.

---

## 3. Client management and isolation

> These criteria are the core of the authorization model. They verify that
> access is **denied**, which is the property that matters; verifying that
> authorized access works is necessary but far weaker.

### `AC-25.1` — Advisor sees only assigned clients (`FR-25`, `PR-15`)
Given advisor A with assigned clients and advisor B with different assigned
clients · When advisor A lists clients · Then only A clients are returned, and
no client of B appears.

### `AC-27.1` — Cross-advisor access does not disclose existence (`FR-27`, `SEC-9`)
Given a client assigned to advisor B · When advisor A requests that client by
its identifier · Then the response is identical to the response for an
identifier that does not exist at all.
**Blocked by `SEC-9`** for the status code. The indistinguishability
requirement is final regardless of which code is chosen.

### `AC-27.2` — Isolation holds on every client-scoped route (`FR-27`, `FR-49`)
Given a client assigned to advisor B · When advisor A attempts each
client-scoped operation — retrieve, update, list accounts, list transactions,
view portfolio — Then every one is denied.
Rationale: a single guarded route proves nothing about the others, and this is
exactly how access-control bugs reach production.

### `AC-27.3` — Client cannot reach another client data (`PR-18`, `FR-49`)
Given clients C1 and C2 · When C1 requests C2 accounts, transactions or
portfolio by identifier · Then every request is denied indistinguishably from
non-existence.

### `AC-26.1` — Reassignment moves visibility (`FR-26`)
Given a client assigned to advisor A · When an administrator reassigns them to
advisor B · Then the client appears for B, and A access follows the approved
history policy.
**Blocked by `OQ-3`.**

### `AC-24.1` — Administrator sees all clients (`FR-24`)
Given clients assigned across multiple advisors, and at least one unassigned ·
When an administrator lists clients · Then all are returned.

### `AC-b.1` — Ownership is not client-supplied (`BR-10`)
Given an authenticated advisor · When a request includes a body or query
parameter naming a different advisor as owner · Then the parameter is ignored
and scoping is derived from the authenticated identity.

---

## 4. Transactions

### `AC-36.1` — BUY is recorded (`FR-36`)
Given an advisor and an assigned client investment account · When a BUY is
recorded with valid security, quantity, price and trade date · Then it appears
in that account transaction history with values exactly as submitted.

### `AC-36.2` — Values survive without precision loss (`BR-22`, `NFR-12`)
Given a BUY with a quantity and price at the maximum approved scale · When it
is recorded and retrieved · Then returned values equal submitted values
exactly, with no rounding or representation change.
**Blocked by `ARCH-7`** for the scale. **Partially blocked by `R-4`** for the
API representation.

### `AC-37.1` — SELL reduces the position (`FR-37`, `BR-26`)
Given an account holding 100 units of a security · When a SELL of 40 is
recorded · Then net holding becomes exactly 60.

### `AC-38.1` — Overselling is rejected (`FR-38`, `BR-23`)
Given an account holding 100 units · When a SELL of 101 is attempted · Then it
is rejected with a specific actionable error, and the position remains exactly
100.
**Blocked by `OQ-8`** for confirmation that rejection is the approved behavior.

### `AC-38.2` — Selling an unheld security is rejected (`FR-38`)
Given an account with no position in a security · When a SELL is attempted ·
Then it is rejected and no transaction is recorded.

### `AC-39.1` — A failed recording leaves no trace (`FR-39`, `NFR-14`)
Given a transaction recording that fails partway · When the account is
inspected afterward · Then neither the transaction nor any derived effect is
present.

### `AC-40.1` — Concurrent SELLs cannot oversell (`FR-40`, `NFR-15`, `NFR-47`, `R-5`)
Given an account holding exactly 100 units · When two SELL requests of 60 each
are submitted concurrently · Then exactly one succeeds, one is rejected with
`BUSINESS_RULE_VIOLATION`, and the final net holding derived from the ledger is
exactly 40 — never negative.

Rationale: this fails under a naive read-then-write even inside a transaction,
because READ COMMITTED lets both reads see 100.

**This criterion is a condition of `ARCH-15`.** Ledger-derived holdings place
the no-oversell guarantee in application logic holding a lock rather than in a
schema constraint, so until this test exists and passes with **genuine
parallelism**, the guarantee is designed but unproven. A sequentially executed
version of this test passes against code that oversells in production, which
makes it worse than no test.

### `AC-40.2` — Independent accounts are not serialized (`FR-40`, `R-16`)
Given two different accounts each holding 100 units · When a SELL is submitted
concurrently against each · Then both succeed.
Confirms the lock scope does not extend beyond the account it protects.
**Pending `ARCH-20`** — under Option A, a companion test asserting that two
*securities within one account* also proceed concurrently would fail by design,
and must not be written as though it should pass.

### `AC-b.2` — Non-positive quantity is rejected (`BR-19`)
Given a valid account and security · When a transaction is attempted with
quantity zero, and separately with a negative quantity · Then both are
rejected, and the rejection is also enforced by a database constraint.

### `AC-b.3` — Negative price is rejected (`BR-20`)
Given a valid account and security · When a transaction is attempted with a
negative unit price · Then it is rejected.

### `AC-b.4` — Invalid type is rejected (`BR-18`)
Given a valid account and security · When a transaction type other than BUY or
SELL is submitted · Then it is rejected.

### `AC-41.1` — History is deterministically ordered (`FR-41`)
Given an account with multiple transactions, including two sharing a trade date
· When history is retrieved repeatedly · Then the order is identical every
time.

### `AC-42.1` — Amendment policy (`FR-42`)
**Blocked by `OQ-9`.** Cannot be written until amendment, reversal or
immutability is approved; these imply different endpoints and opposite
assertions.

---

## 5. Holdings and portfolio

### `AC-44.1` — Net holdings aggregate correctly (`FR-44`, `BR-26`)
Given an account with BUY 100, BUY 50 and SELL 30 of one security · When
holdings are retrieved · Then net quantity is exactly 120.

### `AC-48.1` — A closed position leaves current holdings (`FR-48`)
Given an account where total SELL equals total BUY for a security · When
holdings are retrieved · Then that security does not appear in current
holdings, and its transactions remain in history.

### `AC-45.1` — Invested value (`FR-45`)
**Blocked by `OQ-6` and `OQ-15`.** Average cost and FIFO produce different
correct answers for the same transaction sequence, so no assertion can be
written. Once settled, this criterion must include a worked example with
explicit expected figures.

### `AC-46.1` — Valuation uses mock prices (`FR-46`)
Given holdings and a known mock price per security · When the portfolio is
retrieved · Then each holding value equals net quantity × mock price, computed
exactly.
**Blocked by `OQ-14`** for the price source.

### `AC-47.1` — Allocation sums to the whole (`FR-47`)
Given a portfolio with multiple holdings · When allocation is retrieved · Then
the shares sum to 100% within the documented rounding tolerance, and the
rounding treatment is stated rather than incidental.
**Blocked by `OQ-15`** for market-value versus cost basis.

### `AC-49.1` — Portfolio respects access boundaries (`FR-49`)
Given a portfolio belonging to a client of advisor B · When advisor A requests
it · Then it is denied, matching `AC-27.1`.

---

## 6. Cross-cutting

### `AC-50.1` — Malformed input is rejected before use (`FR-50`)
Given any endpoint accepting a body · When a field is missing, of the wrong
type, or out of range · Then the request is rejected with a validation error
and no state changes.

### `AC-50.2` — Injection attempts are inert (`NFR-2`, `CON-3`)
Given any endpoint accepting a string · When the value contains SQL
metacharacters · Then it is treated as literal data, no query structure
changes, and no error reveals SQL text.

### `AC-51.1` — Error shape is consistent (`FR-51`, `CON-8`)
Given each error class — validation, authentication, authorization, not found,
conflict, internal — When each is triggered · Then every response conforms to
the single documented error shape.

### `AC-52.1` — Errors disclose nothing internal (`FR-52`, `NFR-10`)
Given an unexpected server-side failure · When the response is inspected · Then
it contains no stack trace, SQL text, file path or dependency version.

### `AC-54.1` — Frontend route protection (`FR-54`)
Given an unauthenticated visitor · When a protected route URL is entered
directly · Then they are redirected to sign-in, **and** the corresponding API
call would have been denied independently.

### `AC-n.1` — Startup fails on missing security configuration (`NFR-7`)
Given a required security environment variable is absent · When the backend
starts · Then it exits with a clear error rather than starting in an insecure
state.
**Proposed.**

---

## 6a. Observability

### `AC-56.1` — Every response carries a correlation ID (`FR-56`)
Given any API request without a correlation header · When the response is
inspected · Then it carries a correlation identifier header, and that same
identifier appears in the log records produced by the request.

### `AC-56.2` — An inbound correlation ID is reused (`FR-56`, `FR-58`)
Given a request carrying a valid correlation header · When it is processed ·
Then the same identifier is used in logs and returned in the response, so the
request can be traced across a proxy hop.

### `AC-56.3` — A malformed inbound correlation ID is not trusted (`BR-29`)
Given a request whose correlation header contains newlines, control characters
or an over-long value · When it is processed · Then the value is rejected or
replaced rather than written verbatim into log output.

### `AC-57.1` — Credentials never reach the logs (`FR-57`, `NFR-44`, `R-18`)
Given a sign-in request with a known password, and an authenticated request
carrying a bearer token and a cookie · When the log output produced by both is
inspected · Then it contains none of: the password, the access token, the
refresh token, the cookie value, or the `Authorization` header value.

### `AC-57.2` — A database error does not leak parameters (`BR-31`)
Given a query that fails with a driver error carrying the statement and its
parameter values · When the failure is logged · Then the log contains the
message and stack but not the parameter values.

### `AC-58.1` — A request is traceable across layers (`FR-58`)
Given a request that passes through a controller, a service and a repository ·
When its log records are collected by correlation identifier · Then records
from all three layers are present and attributable to that one request.

### `AC-52.2` — Error detail is logged but not returned (`NFR-45`)
Given an unexpected server-side failure · When both the response and the log
output are inspected · Then the log contains the stack trace and the response
contains none of it.

---

## 6b. Authentication initialization

### `AC-59.1` — No login flash while restoring a session (`FR-59`, `BR-32`)
Given a user with a valid refresh session · When the application is reloaded ·
Then the login experience is never presented at any point before the
authenticated view appears.

### `AC-60.1` — Protected content waits for initialization (`FR-60`)
Given a reload directly onto a protected route · When rendering is observed
from application start · Then no content requiring an authenticated identity
is rendered before initialization settles.

### `AC-61.1` — Initialization always settles (`FR-61`)
Given each of: refresh succeeds · refresh returns an invalid-token error ·
refresh returns a server error · refresh never responds · When the application
starts in each case · Then initialization settles into either authenticated or
unauthenticated in every case, and the application is never left indefinitely
pending.

### `AC-62.1` — The three states are distinguishable (`FR-62`)
Given the application at start, after a successful refresh, and after a failed
refresh · When the exposed authentication state is inspected at each point ·
Then the three are distinct, and initialization-pending is not reported as
unauthenticated.

### `AC-63.1` — All refresh failures resolve identically (`FR-63`)
Given a refresh attempt that fails because the session is absent, expired,
invalid, revoked, or unreachable · When each case is exercised · Then every one
resolves to the unauthenticated state and presents the login experience.

### `AC-63.2` — Bootstrap does not race an early request (`BR-33`, `AC-8.1`)
Given an application start that triggers a bootstrap refresh while an early
protected request also triggers one · When both proceed · Then exactly one
refresh-token rotation occurs and the user is not signed out.

---

## 7. Coverage status

| Area | Writable now | Blocked | Blocking IDs |
|---|---|---|---|
| Authentication | 12 | 3 | `SEC-4`, `SEC-5`, `SEC-10`, `OQ-5` |
| Authentication initialization | 6 | 0 | — |
| User management | 6 | 0 | — |
| Client isolation | 6 | 1 | `SEC-9`, `OQ-3` |
| Transactions | 10 | 2 | `OQ-8`, `OQ-9`, `ARCH-7`, partially `ARCH-20` |
| Portfolio | 2 | 3 | `OQ-6`, `OQ-14`, `OQ-15` |
| Observability | 6 | 0 | — |
| Cross-cutting | 6 | 0 | — |

The portfolio area remains the least verifiable, because `OQ-6` and `OQ-15`
govern what the correct numbers even are. It is therefore the area where
guessing would be most expensive.

The authentication-initialization and observability criteria are fully writable:
`ARCH-18` and `ARCH-19` are approved, so nothing blocks them.
