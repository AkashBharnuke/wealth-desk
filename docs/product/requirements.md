# Product Requirements — WealthDesk

**Owner:** `docs/product/`. Business-level needs only. The precise behavior
that satisfies each requirement is in
`../specs/functional-specification.md`; verification is in
`../specs/acceptance-criteria.md`.

Each requirement carries a stable ID (`PR-n`). Reference requirements by ID,
never by heading text.

**Traceability:** `PR-n` → `FR-n` → `AC-n.m`

---

## Status summary

| Status | Count | Meaning |
|---|---|---|
| Confirmed | 14 | Stated in the approved project brief |
| Proposed | 2 | Inferred, awaiting approval |
| Blocked | — | See the "Open questions" column |

---

## 1. Authentication and session

| ID | Requirement | Status | Open questions |
|---|---|---|---|
| `PR-1` | A user can sign in with credentials and receive access to the parts of the product their role permits. | Confirmed | — |
| `PR-2` | A user can sign out, and the signed-out session cannot be reused afterward. | Confirmed | — |
| `PR-3` | A user stays signed in across normal use without re-entering credentials, while a lost or stolen session remains useful to an attacker for only a short period. | Confirmed | `SEC-1`, `SEC-2` |
| `PR-4` | A user can continue working in multiple browser tabs without being unexpectedly signed out. | Confirmed | `SEC-5` |
| `PR-5` | Self-registration is available only where the firm permits it. | Confirmed | `OQ-4` — "where permitted" is undefined |
| `PR-6` | A deactivated user cannot access the product. | Confirmed | `SEC-10` — immediate vs. on-expiry |

## 2. Administration

| ID | Requirement | Status | Open questions |
|---|---|---|---|
| `PR-7` | An administrator can manage users: create them, assign roles, and activate or deactivate accounts. | Confirmed | `OQ-17` — deletion semantics |
| `PR-8` | An administrator can view and manage all clients and access all portfolio information. | Confirmed | — |
| `PR-9` | An administrator can assign clients to advisors. | Confirmed | `OQ-2`, `OQ-3` |
| `PR-10` | The firm can trace who performed privileged actions. | Proposed | `SEC-11` — audit logging not in the brief |

## 3. Advisory work

| ID | Requirement | Status | Open questions |
|---|---|---|---|
| `PR-11` | An advisor can manage the clients assigned to them, including creating and updating client records. | Confirmed | `OQ-1` |
| `PR-12` | An advisor can open and manage investment accounts for their assigned clients. | Confirmed | `OQ-10` |
| `PR-13` | An advisor can record BUY and SELL activity against a client investment account. | Confirmed | `OQ-6`–`OQ-9` |
| `PR-14` | An advisor can review holdings and transaction history for their assigned clients. | Confirmed | — |
| `PR-15` | An advisor cannot access clients assigned to another advisor, and cannot discover that such clients exist. | Confirmed | `SEC-9` — 403 vs. 404 |

## 4. Client self-service

| ID | Requirement | Status | Open questions |
|---|---|---|---|
| `PR-16` | A client can view their own investment accounts, holdings and transaction history. | Confirmed | — |
| `PR-17` | A client cannot modify transactions or manage users. | Confirmed | — |
| `PR-18` | A client cannot access any other client data. | Confirmed | `SEC-9` |

## 5. Portfolio insight

| ID | Requirement | Status | Open questions |
|---|---|---|---|
| `PR-19` | A user permitted to view a portfolio sees its net holdings per security. | Confirmed | — (`OQ-12` resolved by `ARCH-15`) |
| `PR-20` | A user permitted to view a portfolio sees how much was invested and what the holdings are currently worth. | Confirmed | `OQ-6`, `OQ-14`, `OQ-15` |
| `PR-21` | A user permitted to view a portfolio sees how it is allocated across holdings. | Confirmed | `OQ-15` — by market value or by cost |

## 6. Data integrity

| ID | Requirement | Status | Open questions |
|---|---|---|---|
| `PR-22` | Monetary and quantity figures shown to users are exact, never subject to rounding drift. | Proposed | `ARCH-7` — precision and scale |
| `PR-23` | Recorded transaction history is a dependable record of what happened. | Confirmed | `OQ-9`, `OQ-17` |

---

## Blocking relationships

These product requirements cannot be built until the named question is
answered, because the answer changes the data model rather than the code:

| Requirement | Blocked by | Why it is structural |
|---|---|---|
| `PR-11` | `OQ-1` | Whether a client is a user determines how every ownership check resolves |
| `PR-13`, `PR-20` | `OQ-6` | Average cost and FIFO are different schemas, not different functions |
| `PR-3`, `PR-4` | `SEC-1` | Refresh-token storage shapes the whole frontend auth layer |

Full question text, implications and alternatives:
`../specs/project-specification.md`.
