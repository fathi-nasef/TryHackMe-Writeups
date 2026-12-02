# Fingerprinting the MERN Stack & Exploiting Prototype Pollution

**Category:** Web Application Security — Reconnaissance & Server-Side Prototype Pollution
**Platform:** TryHackMe
**Target:** Node.js/Express app on port 3000 (MongoDB-backed, "MERN" stack)

## Overview

This write-up covers two connected phases: first, **fingerprinting a MERN stack** (MongoDB, Express, React, Node.js) purely from HTTP response characteristics, and second, **weaponizing that fingerprint** into a full privilege escalation via a **JavaScript prototype pollution** vulnerability — turning a regular user into an admin by polluting `Object.prototype` itself.

## Part 1 — Fingerprinting the Stack

| Fingerprint Observed | Technical Analysis | Potential Vulnerability |
|---|---|---|
| `X-Powered-By: Express` | Precisely identifies the backend framework | Enables targeted search for CVEs specific to the detected Express version |
| `Set-Cookie: connect.sid=s%3A...` | Indicates use of `express-session` | If the `HttpOnly` flag isn't set, the session cookie can be stolen via XSS |
| `Cannot GET /nonexistent` (plain text) | Default Express error handling, unhandled route | Can leak information about system paths / directory structure |
| Frontend root element in HTML body | React SPA mounting point visible | Confirms a React frontend (the "R" in MERN) |

**Recon methodology applied:**

1. **Reconnaissance** — `curl` and/or `nmap` used to identify the Express fingerprint (headers, default error pages).
2. **Enumeration** — `ffuf` / `gobuster` used to discover API routes (e.g. `/api/v1/users`).
3. **Injection hypothesis** — since the backend is MongoDB-based, a natural next step is probing for **NoSQL Injection** by submitting JSON objects instead of plain strings in API inputs.
4. **Authentication bypass hypothesis** — given the `connect.sid` session cookie, session-based weaknesses become a prime target for privilege escalation.

## Part 2 — Exploiting MERN: Prototype Pollution → Admin Takeover

The application exposes two relevant endpoints on port 3000:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/user/update` | POST | Accepts JSON and **merges** it into the current session's user object |
| `/api/admin/flag` | GET | Returns a flag only if the requesting user has admin access |

The `update` endpoint's merge logic becomes the exploitation vector: by submitting a crafted JSON payload targeting `__proto__`, it's possible to inject an `isAdmin: true` property directly onto `Object.prototype` — the shared ancestor of **every** plain JavaScript object in the running process — rather than onto the current user object alone.

### Why the Attack Works — Technical Breakdown

The success of this attack rests on three pillars of JavaScript's runtime behavior:

1. **The Prototype Chain.** In JavaScript, objects don't necessarily own every property they appear to have. If the application checks `currentUser.isAdmin` and doesn't find it directly on the object, the JS engine automatically walks up to the object's **prototype** to look there instead. By injecting directly into that prototype, the attacker effectively grants the property to every object that doesn't already define its own.

2. **Lack of Filtering in the Merge Function.** The `merge` operation used by `/api/user/update` is a textbook unsafe **sink**: it recursively copies keys from attacker-controlled JSON into a target object with no check for dangerous key names like `__proto__`, `constructor`, or `prototype`. Any of these, if not explicitly blocked, lets an attacker step outside the intended target object and reach shared, global structures.

3. **Shared Process Space in Node.js.** Node.js runs the server as a **single long-lived process**. Once `isAdmin: true` is injected into `Object.prototype` globally, **every object in the entire running application** — not just the attacker's own session — inherits that property, until the process is restarted. This means a single crafted request against one endpoint can silently flip access-control checks application-wide.

**Resulting impact:** after polluting the prototype, any subsequent check like `if (currentUser.isAdmin)` anywhere in the app resolves to `true` — even for objects that never had `isAdmin` explicitly set — so a call to `/api/admin/flag` succeeds and returns the admin-only flag, despite the requesting session never having been granted admin rights directly.

## Key Takeaways

- **Fingerprinting is cheap and high-value.** A handful of default headers (`X-Powered-By`, `Set-Cookie` naming conventions, default error text) can reveal the exact framework, session library, and ORM/database family in use — all before a single exploit attempt.
- **"Merge"/"extend"/"assign"-style utility functions are classic prototype-pollution sinks** whenever they recursively copy attacker-controlled keys without an explicit deny-list for `__proto__`, `constructor`, and `prototype`.
- **Prototype pollution in Node.js has application-wide blast radius**, not per-request — because the server process (and therefore `Object.prototype`) is shared across every concurrent user until restart. This makes it dramatically more severe than a typical per-session vulnerability.
- **A seemingly unrelated "update profile" feature can become a full authentication-bypass primitive** when its data-merging logic is unsafe — authorization checks (`isAdmin`) are only as trustworthy as every write path that can influence the objects they inspect.

## Mitigation

- Never use user-controlled keys to recursively merge into objects without an explicit allow-list or a block-list for `__proto__`, `constructor`, and `prototype`.
- Use `Object.create(null)` for objects that don't need a prototype chain, or `Map` instead of plain objects for user-controllable key/value data.
- Freeze critical prototypes at startup (`Object.freeze(Object.prototype)`) to prevent runtime pollution, where application logic allows it.
- Use vetted, patched utility libraries (e.g. current versions of Lodash's `merge`/`defaultsDeep`, which have patched known prototype-pollution CVEs) rather than hand-rolled or outdated merge implementations.
- Avoid deriving authorization decisions (`isAdmin`, roles, permissions) from properties that can be influenced by generic object-merge operations — fetch privilege flags from a trusted, isolated source (e.g. a fresh database lookup) rather than trusting in-memory session object state.
- Suppress verbose default framework error pages (`X-Powered-By`, default Express 404/error text) in production to reduce fingerprinting surface.

## Tools Used

- `curl`, `nmap` — HTTP header / framework fingerprinting
- `ffuf` / `gobuster` — API endpoint enumeration
- Manual JSON payload crafting — prototype pollution via `__proto__` injection

---
*Write-up by Fathy Nasef — Red Team / Penetration Testing practice notes.*
