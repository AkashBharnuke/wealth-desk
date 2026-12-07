# Functional Specification — WealthDesk

**Owner:** `docs/specs/`. Defines **what the system must do**, precisely enough
to implement and test against. How it is built is
`../architecture/`; why it is wanted is `../product/`.

**ID namespaces owned here:** `FR-n` (functional requirements), `BR-n`
(business rules).

Open question text is **not** restated here. See
`project-specification.md`.

---

## How to read status

| Status | Meaning |
|---|---|
| **Confirmed** | Derived directly from the approved brief. Implementable. |
| **Proposed** | A recommendation. Requires approval before implementation. |
| **Blocked** | Cannot be specified until the named `OQ`/`SEC` is answered. The requirement exists; its behavior does not yet. |

A **Blocked** requirement must not be implemented from a guess.

---

## 1. Authentication

| ID | Requirement | Status | Satisfies | Blocked by |
|---|---|---|---|---|
| `FR-1` | The system authenticates a user from an identifier and password, and rejects invalid credentials without revealing which element was wrong. | Confirmed | `PR-1` | — |
| `FR-2` | On successful authentication the system issues a short-lived JWT access token and an opaque refresh token. | Confirmed | `PR-1`, `PR-3` | `SEC-2` |
| `FR-3` | The system stores passwords only as a salted one-way hash. Plaintext passwords are never persisted or logged. | Confirmed | `PR-1` | `SEC-6` |
| `FR-4` | The system exchanges a valid refresh token for a new access token and a new refresh token, invalidating the presented refresh token (rotation). | Confirmed | `PR-3` | `SEC-2` |
| `FR-5` | The system detects presentation of an already-rotated refresh token and treats it as compromise, revoking the token family. | Confirmed | `PR-3` | — (`SEC-4`) |
| `FR-6` | Sign-out revokes the refresh token so it cannot be reused. | Confirmed | `PR-2` | — |
| `FR-7` | The system rejects expired access tokens and expired refresh tokens distinguishably, so a client can tell "refresh me" from "sign in again". | Confirmed | `PR-3` | — |
| `FR-8` | Multiple concurrent requests that each encounter an expired access token result in exactly one refresh-token rotation. | Confirmed | `PR-4` | `SEC-5` |
| `FR-9` | Self-registration is permitted only for the roles the firm allows. | Blocked | `PR-5` | `OQ-4` |
| `FR-10` | A deactivated user cannot authenticate. | Confirmed | `PR-6` | — |
| `FR-11` | An already-issued access token for a user deactivated mid-session is handled per the approved revocation policy. | Blocked | `PR-6` | `SEC-10` |
| `FR-12` | The system enforces a password policy on any password set or changed. | Blocked | `PR-1` | `SEC-7` |
| `FR-13` | The system limits the rate of authentication and refresh attempts. | Blocked | `PR-1` | `SEC-8` |
| `FR-14` | A deployment has at least one administrator available after a fresh installation. | Blocked | `PR-7` | `OQ-5` |

### Business rules — authentication

| ID | Rule | Status |
|---|---|---|
| `BR-1` | Authentication failure responses are indistinguishable between "unknown user" and "wrong password". | Confirmed |
| `BR-2` | A refresh token is single-use. Using it invalidates it. | Confirmed |
| `BR-3` | Refresh tokens are opaque — they carry no readable claims and are validated by server-side lookup. | Confirmed |
| `BR-4` | Access tokens are never persisted to durable browser storage; they live in Angular memory only. | **Confirmed** (`SEC-1`) |
| `BR-5` | Detected refresh-token reuse revokes the whole token family for that user. | **Confirmed** (`SEC-4`) |

---

## 2. User management

| ID | Requirement | Status | Satisfies | Blocked by |
|---|---|---|---|---|
| `FR-15` | An administrator can create a user with an identifier, a password, and a role. | Confirmed | `PR-7` | `OQ-22` |
| `FR-16` | An administrator can change a user role. | Confirmed | `PR-7` | `OQ-18` |
| `FR-17` | An administrator can activate and deactivate a user account. | Confirmed | `PR-7` | — |
| `FR-18` | An administrator can list and retrieve users. | Confirmed | `PR-7` | — |
| `FR-19` | A user can retrieve their own profile. | Confirmed | `PR-1` | — |
| `FR-20` | A user can update their own profile details. | Blocked | `PR-1` | `OQ-20` |
| `FR-21` | User removal follows the approved deletion policy. | Blocked | `PR-7` | `OQ-17` |

### Business rules — user management

| ID | Rule | Status |
|---|---|---|
| `BR-6` | A user identifier is unique across the system. | Confirmed |
| `BR-7` | Every user has exactly one account status: active or inactive. | Confirmed |
| `BR-8` | An administrator cannot deactivate or demote their own account, so a deployment cannot be locked out. | Proposed |
| `BR-9` | A role is one of a closed, system-defined set. A client-supplied role value is never trusted. | Confirmed |

---

## 3. Client management

| ID | Requirement | Status | Satisfies | Blocked by |
|---|---|---|---|---|
| `FR-22` | An authorized user can create a client record. | Blocked | `PR-11` | `OQ-1`, `OQ-21` |
| `FR-23` | An authorized user can update a client record. | Blocked | `PR-11` | `OQ-1` |
| `FR-24` | An administrator can list all clients. | Confirmed | `PR-8` | — |
| `FR-25` | An advisor listing clients receives only clients assigned to them. | Confirmed | `PR-11`, `PR-15` | — |
| `FR-26` | An administrator can assign an advisor to a client, and reassign. | Confirmed | `PR-9` | `OQ-2`, `OQ-3` |
| `FR-27` | A request by an advisor for a client not assigned to them does not disclose whether that client exists. | Confirmed | `PR-15` | `SEC-9` |
| `FR-28` | A client can retrieve their own client record. | Blocked | `PR-16` | `OQ-1` |

### Business rules — client management

| ID | Rule | Status |
|---|---|---|
| `BR-10` | Resource ownership is evaluated server-side from the authenticated identity, never from a client-supplied owner identifier. | Confirmed |
| `BR-11` | An advisor can only be assigned a user who holds the Advisor role. | Proposed |
| `BR-12` | A client record is visible to exactly: administrators, its assigned advisor(s), and the client themselves. | Confirmed |

---

## 4. Securities

| ID | Requirement | Status | Satisfies | Blocked by |
|---|---|---|---|---|
| `FR-29` | An authorized user can create and update a security, identified by a unique symbol. | Blocked | `PR-13` | `OQ-13` |
| `FR-30` | Any authenticated user can list securities for selection. | Proposed | `PR-13` | — |
| `FR-31` | The system holds a mock price per security for valuation. | Blocked | `PR-20` | `OQ-14` |

### Business rules — securities

| ID | Rule | Status |
|---|---|---|
| `BR-13` | A security symbol is unique. | Confirmed |
| `BR-14` | A security referenced by any transaction cannot be removed. | Proposed |

---

## 5. Investment accounts

| ID | Requirement | Status | Satisfies | Blocked by |
|---|---|---|---|---|
| `FR-32` | An advisor can create an investment account for an assigned client. | Confirmed | `PR-12` | `OQ-10` |
| `FR-33` | An advisor can list and retrieve investment accounts for assigned clients. | Confirmed | `PR-12` | — |
| `FR-34` | A client can list and retrieve their own investment accounts. | Confirmed | `PR-16` | — |
| `FR-35` | An administrator can access any investment account. | Confirmed | `PR-8` | — |

### Business rules — investment accounts

| ID | Rule | Status |
|---|---|---|
| `BR-15` | Every investment account belongs to exactly one client. | Confirmed |
| `BR-16` | Access to an investment account is derived from access to its owning client (`BR-12`). | Confirmed |
| `BR-17` | An account holding any transaction cannot be removed. | Proposed |

---

## 6. Transactions

| ID | Requirement | Status | Satisfies | Blocked by |
|---|---|---|---|---|
| `FR-36` | An advisor can record a BUY against an assigned client investment account, specifying security, quantity, unit price and trade date. | Confirmed | `PR-13` | `OQ-7`, `ARCH-8` |
| `FR-37` | An advisor can record a SELL with the same inputs. | Confirmed | `PR-13` | `OQ-7`, `OQ-8` |
| `FR-38` | A SELL that would reduce a position below zero is rejected with a clear, specific error. | Confirmed | `PR-13`, `PR-23` | `OQ-8` |
| `FR-39` | Recording a transaction is atomic: either the transaction and all derived effects are recorded, or nothing is. | Confirmed | `PR-23` | — |
| `FR-40` | Concurrent SELL requests against the same position cannot together oversell it. | Confirmed | `PR-23` | `R-5` |
| `FR-41` | An authorized user can retrieve transaction history for an investment account, ordered deterministically. | Confirmed | `PR-14`, `PR-16` | — |
| `FR-42` | Transaction amendment or reversal follows the approved policy. | Blocked | `PR-23` | `OQ-9` |
| `FR-43` | Recording a transaction captures which user recorded it. | Proposed | `PR-23` | `OQ-3`, `SEC-11` |

### Business rules — transactions

| ID | Rule | Status |
|---|---|---|
| `BR-18` | Transaction type is exactly BUY or SELL. | Confirmed |
| `BR-19` | Quantity is strictly greater than zero. A direction is expressed by the type, never by a negative quantity. | Confirmed |
| `BR-20` | Unit price is greater than or equal to zero. | Confirmed |
| `BR-21` | A transaction references exactly one investment account and one security. | Confirmed |
| `BR-22` | Monetary and quantity values are exact decimals. Floating-point representation is prohibited end to end. | Confirmed (`CON-2`) |
| `BR-23` | A position may not go negative. Short selling is not supported. | Proposed (`OQ-8`) |
| `BR-24` | Transaction history is append-oriented; it is a record of what happened, not current state. | Proposed (`OQ-9`) |
| `BR-25` | A trade date may not be in the future. | Proposed |

---

## 7. Holdings and portfolio

| ID | Requirement | Status | Satisfies | Blocked by |
|---|---|---|---|---|
| `FR-44` | The system computes net holdings per security by deriving them from the recorded transaction ledger. | Confirmed | `PR-19` | — (`ARCH-15`) |
| `FR-45` | The system computes invested value per holding and per portfolio. | Blocked | `PR-20` | `OQ-6`, `OQ-15` |
| `FR-46` | The system values holdings using mock prices. | Blocked | `PR-20` | `OQ-14`, `OQ-15` |
| `FR-47` | The system computes portfolio allocation across holdings. | Blocked | `PR-21` | `OQ-15` |
| `FR-48` | A holding whose net quantity is zero is excluded from current holdings but remains in history. | Proposed | `PR-19` | — |
| `FR-49` | Portfolio figures respect the same access boundaries as the underlying accounts. | Confirmed | `PR-15`, `PR-18` | — |

### Business rules — holdings

| ID | Rule | Status |
|---|---|---|
| `BR-26` | Net holding quantity = total BUY quantity − total SELL quantity, per account and security. | Confirmed |
| `BR-27` | Cost basis follows one approved method applied consistently. | Blocked (`OQ-6`) |
| `BR-28` | A valuation is only as current as its mock price, and the price basis is identified wherever a valuation is shown. | Proposed |

---

## 8. Cross-cutting requirements

| ID | Requirement | Status | Blocked by |
|---|---|---|---|
| `FR-50` | Every external input is validated at the trust boundary before use. | Confirmed | — (`ARCH-17`: Zod) |
| `FR-51` | Every API error response uses one consistent documented shape. | Confirmed (`CON-8`) | — |
| `FR-52` | Error responses never disclose stack traces, SQL text, or internal paths. | Confirmed | — |
| `FR-53` | Every protected API endpoint enforces both role and resource-level authorization server-side. | Confirmed (`CON-4`) | — |
| `FR-54` | Angular routes are protected so unauthorized users are not shown views they cannot use. Route guards are UX, not a security boundary. | Confirmed | — |
| `FR-55` | Privileged actions are recorded for audit. | Blocked | `SEC-11` |

## 8a. Observability

Created by `ARCH-18`. Design:
`../architecture/system-architecture.md` §8.

| ID | Requirement | Status | Satisfies |
|---|---|---|---|
| `FR-56` | Every request is assigned a correlation identifier, either generated or validated from an inbound request header, and that identifier is returned to the caller in a response header. | Confirmed | `NFR-40` |
| `FR-57` | Log output never contains passwords, access tokens, refresh tokens, cookies, authorization headers, or secret configuration values. | Confirmed | `NFR-44` |
| `FR-58` | A single request can be traced across its controller, service and repository operations using its correlation identifier. | Confirmed | `NFR-40` |

### Business rules — observability

| ID | Rule | Status |
|---|---|---|
| `BR-29` | An inbound correlation identifier is validated before use. An unvalidated client-supplied value reaching the logs is a log-injection vector. | Confirmed |
| `BR-30` | Application logging goes through the centralized logger. Direct console output is not application logging. | Confirmed |
| `BR-31` | Whole request, response and error objects are never logged. Redaction is a denylist and covers only known fields. | Confirmed |

## 8b. Authentication initialization

Created by `ARCH-19`. Design:
`../architecture/security/authentication-and-authorization.md` §8.

| ID | Requirement | Status | Satisfies |
|---|---|---|---|
| `FR-59` | While a session is being restored, the application does not present the login experience. | Confirmed | `PR-3`, `NFR-27` |
| `FR-60` | The application does not render content requiring an authenticated identity before authentication initialization has settled. | Confirmed | `PR-3` |
| `FR-61` | Authentication initialization always settles into a definite state. It never remains pending indefinitely, including when the refresh request fails or does not respond. | Confirmed | `NFR-27` |
| `FR-62` | The application distinguishes three states: initialization pending, authenticated, and unauthenticated. | Confirmed | `PR-3` |
| `FR-63` | All refresh failure causes — absent, expired, invalid, revoked, or unreachable — resolve to the unauthenticated state. | Confirmed | `PR-3` |

### Business rules — authentication initialization

| ID | Rule | Status |
|---|---|---|
| `BR-32` | Initialization-pending is not equivalent to unauthenticated. Treating them as one state is what causes a login-page flash on reload. | Confirmed |
| `BR-33` | Bootstrap refresh and request-triggered refresh share one coordination point, so application start cannot race an early request into a double rotation. | Confirmed |

---

## 9. Traceability

Forward chain `PR-n` → `FR-n` → `AC-n.m`. Verification conditions are in
`acceptance-criteria.md`.

| Product requirement | Functional requirements |
|---|---|
| `PR-1` | `FR-1`, `FR-2`, `FR-3`, `FR-12`, `FR-19` |
| `PR-2` | `FR-6` |
| `PR-3` | `FR-2`, `FR-4`, `FR-5`, `FR-7` |
| `PR-4` | `FR-8` |
| `PR-5` | `FR-9` |
| `PR-6` | `FR-10`, `FR-11` |
| `PR-7` | `FR-14`–`FR-18`, `FR-21` |
| `PR-8` | `FR-24`, `FR-35` |
| `PR-9` | `FR-26` |
| `PR-10` | `FR-55` |
| `PR-11` | `FR-22`, `FR-23`, `FR-25` |
| `PR-12` | `FR-32`, `FR-33` |
| `PR-13` | `FR-29`, `FR-36`, `FR-37`, `FR-38` |
| `PR-14` | `FR-41` |
| `PR-15` | `FR-25`, `FR-27`, `FR-49` |
| `PR-16` | `FR-28`, `FR-34`, `FR-41` |
| `PR-17` | `FR-53` |
| `PR-18` | `FR-27`, `FR-49` |
| `PR-19` | `FR-44`, `FR-48` |
| `PR-20` | `FR-45`, `FR-46` |
| `PR-21` | `FR-47` |
| `PR-22` | `BR-22` |
| `PR-23` | `FR-39`, `FR-40`, `FR-42`, `FR-43` |

Requirements created by the Phase 0 architecture reconciliation, which serve
existing product requirements rather than new ones:

| Product requirement | Added functional requirements |
|---|---|
| `PR-3` | `FR-59`, `FR-60`, `FR-61`, `FR-62`, `FR-63` |
| `PR-10` (operability, not a new product need) | `FR-56`, `FR-57`, `FR-58` |
