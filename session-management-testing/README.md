# Session Management Testing — Lifecycle Analysis & Cookie/Token Manipulation

**Category:** Web Application Security — Session Management (Broken Authentication)
**Platform:** TryHackMe

## Overview

Session management bugs are rarely a single obvious flaw — they're usually a pattern of small weaknesses across the session's full lifecycle: how it's created, how it's tracked across requests, how (and when) it expires, and how it's terminated. This write-up documents a structured, lifecycle-based approach to testing session management, applied against a target using a hybrid cookie/token scheme, along with the practical manipulation techniques used to probe each phase.

## Methodology — Testing Across the Session Lifecycle

### 1. Session Creation

**What to check:**
- Is the session mechanism cookie-based, token-based, or a hybrid of both?
- Is a genuinely **new** session value issued on every login, or is a stale value reused?
- Is the session value **sufficiently random** (high entropy), or does it follow a predictable pattern (sequential, timestamp-derived, weakly encoded)?

**Findings in this target:**
- A combination of cookie- and token-based session management is in use.
- A new session value is issued for every login attempt (good practice — prevents session fixation via a reused pre-auth identifier).
- The session value itself appears sufficiently random on inspection.

### 2. Session Tracking

**What to check:**
- Are unauthenticated (pre-login) actions tracked via a session at all, or only authenticated ones?
- Is the session cookie actually sent and validated on every request, or only on some?
- Can requests succeed **without** the cookie present at all — and if so, which ones, and what does that imply about which endpoints enforce session checks?
- Where do **token values loaded post-authentication** get used — do they directly control what information becomes visible to the client?

**Findings in this target:**
- Unauthenticated actions are not tracked via a session (expected/acceptable for pre-login flows).
- The cookie is sent with each request for tracking purposes.
- **Several requests can be completed successfully without the cookie present at all** — a potential sign of inconsistent server-side session enforcement across endpoints, worth testing further to see exactly which endpoints this applies to and what data/actions they expose.
- The token values loaded immediately after authentication directly dictate what information the application surfaces to the client — meaning if an attacker can manipulate or substitute these tokens (e.g. via local storage, as tested below), they may be able to influence what data is returned.

### 3. Session Expiry

**What to check:**
- Does the **client-side** expiry (e.g. a cookie's `Expires`/`Max-Age` attribute, or a JS-enforced timeout) match the actual **server-side** session lifetime?
- Is the expiry window reasonable for the sensitivity of the application, or needlessly long?

**Findings in this target:**
- There is a **mismatch between client-side and server-side expiry times** — meaning the client may believe a session has expired (or still has time left) when the server's actual enforcement differs. This kind of mismatch can be abused to use a session the client-side UI suggests should be dead, or conversely can create UX confusion that masks a real security gap.
- The session expiry time itself is **incredibly long** — increasing the window during which a stolen or leaked session token/cookie remains usable by an attacker.

### 4. Session Termination

**What to check:**
- Can a user explicitly and forcibly terminate (log out of) their own session?
- When a session is terminated server-side, is the old session value **actually invalidated**, or does it continue to be silently accepted?

**Findings in this target:**
- Users can forcibly terminate their own session (logout functionality exists).
- Sessions **are** terminated server-side as expected — but reusing an old, already-terminated session triggers an **internal server error** rather than a clean, expected "unauthorized"/"session expired" response. This is itself worth flagging: an internal server error on reuse of a dead session can indicate the server-side invalidation logic isn't handling the terminated state gracefully (e.g. a null-reference or unhandled exception path), which is both an information-disclosure risk (stack traces) and a sign the termination logic may have edge cases not yet fully tested.

## Manual Manipulation Techniques Used

- **Remove the cookie entirely** from a request and observe which actions/endpoints still succeed without it.
- **Replace the current cookie with an old (previously valid, now logically expired/terminated) one** and observe the server's response — confirms whether old sessions are properly invalidated or still silently honored.
- **Change values directly in browser local storage** (where post-auth tokens are stored) to test whether the client blindly trusts locally-stored values to determine what data/UI state to display, independent of what the server would actually authorize.

## Key Takeaways

- **Session testing is a lifecycle exercise, not a single test case.** Creation, tracking, expiry, and termination each need to be checked independently — a session scheme can get three of the four right and still be exploitable through the fourth.
- **"Some requests succeed without a cookie" is a finding worth chasing down specifically**, not just noting — it points to inconsistent authorization enforcement across endpoints, which is exactly the kind of gap that becomes an IDOR or broken-access-control finding on closer inspection.
- **Client-side vs. server-side expiry mismatches are a common, easy-to-miss class of bug** — testers should never assume the client-visible expiry reflects the server's actual session lifetime; this has to be verified directly against the backend's behavior.
- **An internal server error on expired/terminated session reuse is itself a signal**, not just a cosmetic bug — it suggests the termination code path isn't cleanly handling the "already dead" state, which can sometimes be pushed further (error-based information disclosure, or in rarer cases, inconsistent partial invalidation).
- **Local storage should never be treated as a trusted source of authorization state** — if client-controlled, locally-stored token values influence what the application displays or permits, that's effectively client-side access control, which is trivially bypassable.

## Mitigation

- Enforce session/cookie validation **consistently across every endpoint**, including ones that might seem low-risk — don't let any authenticated action succeed without a valid, server-checked session.
- Align client-side and server-side session expiry exactly, and set a session lifetime proportional to the application's actual sensitivity (shorter for high-value actions/financial or admin interfaces).
- Return a clean, generic "unauthorized" or "session expired" response for any reuse of an invalidated session — never leak an internal server error (or any stack trace) in this path.
- Never make authorization or sensitive data-visibility decisions based on client-side/local-storage values alone — the server must independently re-verify permissions for every request, regardless of what a token stored client-side claims.
- Regenerate the session value on privilege-level changes (e.g. login, logout, elevation) to prevent session fixation.

## Tools Used

- Browser Developer Tools (Application/Storage tab) — cookie removal/replacement, local storage inspection and modification
- Manual HTTP request manipulation — testing lifecycle phases directly

---
*Write-up by Fathy Nasef — Red Team / Penetration Testing practice notes.*
