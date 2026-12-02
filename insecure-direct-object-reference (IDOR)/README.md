# IDOR (Insecure Direct Object Reference) — Identification Schemes, Hunting Methodology & Parameter Mining

**Category:** Web Application Security — Broken Access Control (OWASP Top 10)
**Platform:** TryHackMe / General Methodology

## Overview

IDOR vulnerabilities occur when an application exposes a reference to an internal object (a user ID, file, invoice, order) and fails to verify that the requesting user is actually authorized to access that specific object. This write-up covers IDOR across three identifier schemes (encoded, hashed, and unpredictable), the systematic two-account testing methodology, and an advanced **parameter mining** technique for surfacing hidden, IDOR-vulnerable parameters that never appear in the UI.

## Part 1 — IDOR Across Different Identifier Schemes

### Encoded IDs (e.g. Base64)
1. Decode the value from the request (`echo 'value' | base64 -d`, or an online decoder).
2. Modify the decoded output to reference a different object (e.g. change a user ID from `5` to `1`).
3. Re-encode the modified value (`echo 'value' | base64`).
4. Substitute the re-encoded string back into the request and submit.

### Hashed IDs (e.g. MD5)
If an application hashes sequential integer IDs (e.g. MD5(`123`) = `202cb962ac59075b964b07152d234b70`), the hash alone reveals nothing. But an attacker who suspects sequential integers are being hashed can precompute MD5 hashes for `1, 2, 3, 4...` and compare them against hashes observed in real application requests. A match confirms the scheme — and once confirmed, **every object becomes reachable** by precomputing further hashes.

### Unpredictable IDs (e.g. UUIDs)
A UUID like `d3b07384-d9a0-4e9b-8b3c-2f1a6c7e4a90` has no exploitable relationship to other users' IDs — incrementing or hashing sequential guesses won't produce valid references. **However, unpredictability only removes the enumeration attack path — it does not eliminate IDOR itself.** If the server still fails to verify ownership of the referenced object, the vulnerability exists; the attacker just needs to obtain a valid identifier through a different channel (leaked in another response, shared link, etc.).

**The Two-Account Technique (works regardless of ID format):**
1. Create two accounts: Account A and Account B.
2. Log into Account A and record its resource identifiers (profile IDs, order references, document paths).
3. Log into Account B and substitute Account A's identifiers into Account B's requests.
4. If the server returns Account A's data to Account B, the endpoint lacks a proper authorization check — regardless of whether the ID was sequential, hashed, or a UUID. **The identifier format is irrelevant; what matters is whether ownership is validated server-side.**

## Part 2 — Systematic Testing Methodology for Background Requests

1. **Environment setup:** Launch Burp Suite, route browser traffic through the proxy, enable **Proxy → Intercept**.
2. **Mapping the application:** Log in with User A and User B, perform identical actions with both (viewing profiles, editing details, fetching invoices), and review **HTTP History** to capture the background API calls each action triggers.
3. **Identifying sensitive identifiers** in:
   - URL path/query — e.g. `/api/v1/user/105/profile`
   - JSON/XML request body — e.g. `{"account_id": 105}`
   - Request headers — occasionally custom headers like `X-User-ID` or `X-Account-ID`
4. **Manipulation and testing:** Send User A's request to **Repeater**, swap the identifier for User B's known value, and observe the response.
5. **Analyzing the outcome:**
   - **Secure:** `403 Forbidden` / `401 Unauthorized` / `404 Not Found` — session is being validated against the requested resource.
   - **Vulnerable:** `200 OK` containing User B's private data — IDOR confirmed.
   - **Additional edge cases to test:** remove the parameter entirely (does the backend default to the owner's record, or leak the database's first record?); try boundary values (`0`, `-1`, `null`); attempt **admin escalation** by guessing a likely admin ID (often `1`).

### Analyzing JavaScript Files for Hidden Endpoints
Frontend `.js` files often hardcode the API paths used for background requests.
- Use the browser's **Network tab**, filter by "JS"/"Script", and reload the page.
- Search for `API_URL`, `/api/`, `v1/`, `v2/`, or endpoint-looking paths (e.g. `/user/settings/update`).
- Automate extraction with **LinkFinder** or **JSParser**, then feed discovered paths into the proxy history for IDOR testing.

## Part 3 — Parameter Mining: Surfacing Hidden IDOR Vectors

Many endpoints silently accept parameters that never appear in the UI — `admin=true`, `debug=true`, `role=manager`, `user_id` — and these are often where IDOR and **mass assignment / privilege escalation** bugs hide.

**Methodology:**
1. **Baseline:** capture a clean, working request (e.g. `/api/user/profile`) that returns `200 OK` using only the session cookie.
2. **Automated fuzzing ("mining"):** use Burp's **Param Miner** extension (right-click → "Guess params") or the standalone tool **Arjun**. These append hundreds of common parameter names to the request and observe the server's response for changes in:
   - Response length (more/less data returned)
   - Status code (e.g. `200` → `400`/`500`)
   - Response content (new fields appearing in the JSON body, e.g. `is_admin`, `email`)
3. **Cross-user validation:** once a hidden parameter is confirmed (e.g. `user_id`), swap its value for another known user's ID. Receiving their data confirms IDOR.
4. **Integrity & privilege escalation:** if a discovered parameter controls a security-sensitive field (`isAdmin`, `role`, `org_id`), try flipping its value (`false` → `true`). This is **Mass Assignment** — the application trusting client-supplied input to set internal security roles.
5. **Removal testing:** remove the parameter entirely and observe whether the server falls back safely to the current session's own data, or leaks the first record in the database.

**Why hidden parameters are a "gold mine":** if an endpoint normally ignores `user_id` from the session but silently honors it when explicitly supplied, that's a clear sign the backend **trusts client input over server-side session state** — the root cause of the entire IDOR class.

## The IDOR Coverage Checklist

| Location | Why It Matters | Testing Strategy |
|---|---|---|
| URL Query Strings | Common for navigation/filtering | Change the ID, observe if content changes |
| POST Body Data | Used in JSON/XML updates or actions | Modify values inside the body object |
| HTTP Headers | Custom logic (e.g. `X-Account-ID`) | Scan Burp's history for unconventional headers |
| Cookies | Often carry session/state identifiers | Swap your cookie value with another user's |
| REST API Paths | Numeric/UUID segments in the URL | Change the ID segment of the path |
| Background (XHR/Fetch) Requests | "Hidden" API calls not visible in the UI | Intercept all XHR/Fetch traffic with Burp/ZAP |

## Best Practices — The "Intercept Everything" Mindset

- **Standardize proxying:** keep Intercept active, clear HTTP history, then perform exactly one UI action (e.g. click "View Order") and observe every request it fires — a single click often triggers 3–5 background requests, and **each one is a testable endpoint**.
- **Focus on data reflection:** for any ID seen in a request, ask: *does this ID determine WHICH resource I see, or WHOSE resource I see?* — the latter is the IDOR-relevant case.
- **Use the Repeater workflow:** once a suspicious request is found, send it to Repeater rather than modifying it live in the browser — this allows rapid, isolated iteration on IDs, headers, and parameters.
- **Watch for ID fields with no visible UI control:** an endpoint might expect `{"id": 123}` in the body even with no ID in the URL — omitting it entirely can either error out or silently return the first database record, itself a telling misconfiguration.

## Key Takeaways

- **IDOR is fundamentally an authorization failure, not an identifier-format problem.** Switching from sequential IDs to UUIDs removes enumeration but does nothing if ownership checks are still missing server-side.
- **The two-account technique is the single most reliable universal test for IDOR**, regardless of ID scheme.
- **Parameter mining turns invisible attack surface into testable attack surface** — many of the most severe IDOR and mass-assignment bugs exist on parameters that never appear in any form or URL the user sees.
- **A single user action can trigger multiple background API calls**, each independently testable — thorough IDOR hunting requires intercepting and reviewing all of them, not just the primary visible request.

## Mitigation

- Enforce **server-side authorization checks on every object access**, validating that the requesting session actually owns (or is permitted to access) the referenced object — never rely on an identifier being hard to guess as a security control.
- Apply **indirect reference maps** (e.g. per-session, opaque tokens mapped server-side to real object IDs) where feasible, in addition to — not instead of — proper authorization checks.
- Explicitly allow-list which fields a client is permitted to set on write operations, to prevent **mass assignment** (e.g. never let client input set `role`, `isAdmin`, or `org_id` directly).
- Apply the same authorization logic consistently across **every channel** an identifier can travel through — URL, body, headers, and cookies alike.
- Log and alert on authorization failures (unexpected `403`s following ID manipulation patterns) as a detection signal for active IDOR probing.

## Tools Used

- **Burp Suite** (Proxy, Repeater, HTTP History, Param Miner extension) — request interception, manipulation, and hidden-parameter fuzzing
- **Arjun** — standalone hidden-parameter discovery
- **LinkFinder / JSParser** — extracting API endpoints from JavaScript files
- Browser Developer Tools (Network tab) — identifying frontend-to-backend API calls

---
*Write-up by Fathy Nasef — Red Team / Penetration Testing practice notes.*
