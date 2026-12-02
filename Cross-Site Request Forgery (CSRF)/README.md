# Exploitation Over Weak Tokens — Predictable CSRF Tokens Leading to Privilege Abuse

**Category:** Web Application Security — Cross-Site Request Forgery (CSRF) / Broken Access Control
**Platform:** TryHackMe
**Target:** StaffHub application (`staffhub.thm:8080`)

## Overview

CSRF protection is only as strong as the unpredictability of its token. This write-up demonstrates how a role-update feature in the **StaffHub** application, despite being "protected" by a CSRF token, is actually trivial to bypass — because the token is not a random, session-bound secret but simply the **base64-encoded value of the user's own role**. Once that pattern is identified, an attacker can forge a valid token for any target role without ever seeing a real session's token.

## 1. Initial Access & Discovery

Logged in to StaffHub using provided low-privilege credentials (`user`/`user`) and navigated to the **Settings** page, which exposes a feature to update the role of the currently logged-in user. This action is protected by what appears to be a standard anti-CSRF token:

```html
<input type="hidden" name="csrf_token" value="YWRtaW4=">
```

## 2. Breaking the Token — It's Not Random

Decoding the token value (via CyberChef or any base64 decoder) reveals:

```
YWRtaW4= → admin
```

The "CSRF token" is nothing more than the **base64 encoding of the role name itself** — not a cryptographically random, session-tied value. This means:
- The token is **fully predictable**: any attacker can generate a valid token for any role simply by base64-encoding the role name they want (e.g. `staff` → `c3RhZmY=`).
- The token provides **zero actual CSRF protection**, since it doesn't need to be stolen or guessed from a live session — it can be computed offline, ahead of time, for any target value.

## 3. Weaponizing the Flaw — Forged CSRF Page

With a reproducible, forgeable token in hand, a malicious page can be built that triggers the role-update request using the victim's own authenticated session (the browser automatically attaches session cookies to cross-origin requests unless `SameSite` protections are in place).

**Payload page (`role.html`), hosted on the attacker's server:**
```html
<html>
<body>
<h2>StaffHub Internal Notice</h2>
<p>Move your mouse over the banner below to load the latest role updates.</p>
<img src="http://staffhub.thm:8080/one.png"
     onmouseover="window.location='http://staffhub.thm:8080/update_role.php?role=staff&csrf_token=YWRtaW4='"
     width="400">
</body>
</html>
```

**How it works:**
- The page looks like an innocuous internal notice with a banner image.
- The `onmouseover` JavaScript event — triggered the moment the victim's mouse passes over the image — redirects the browser to the StaffHub role-update endpoint.
- Because the victim is already authenticated to StaffHub, their browser automatically includes their session cookie with the forged request.
- The request also carries a **valid-looking CSRF token** (`YWRtaW4=`), pre-computed by the attacker using the known encoding scheme — so the server's CSRF check passes.

## 4. Delivery & Impact

The page is hosted (e.g. `http://10.129.118.176:81/role.html`) and delivered to the victim through any social-engineering channel (email, chat). If the victim — already logged in to StaffHub — opens the link and simply hovers over the image, their browser silently sends the role-update request on their behalf. The result: **the victim's role is changed (e.g. from `admin` to `staff`) without their knowledge or consent.**

This demonstrates a privilege-manipulation CSRF: rather than stealing data, the attack directly abuses a sensitive state-changing action (role assignment) via a forged, authenticated request.

## Key Takeaways

- **A token's presence is not protection — its unpredictability is.** "Does this form have a CSRF token?" is the wrong question; "can this token be derived or guessed without a live session?" is the right one.
- **Deterministic, data-derived tokens (hashes/encodings of known values) are not CSRF tokens**, no matter how they're labeled in the code — true CSRF tokens must be cryptographically random and bound to the specific user session.
- **State-changing GET requests make CSRF trivially exploitable** via simple HTML (an `<img>` tag, a link, an auto-submitting form) — no JavaScript execution or XSS is even required, just the victim's browser and an authenticated session.
- Social-engineering delivery (an innocuous-looking "internal notice") plus a one-click/one-hover trigger is enough to weaponize this class of bug.

## Mitigation

- Generate CSRF tokens using a **cryptographically secure random number generator**, never derived from predictable user/application data.
- Bind each CSRF token to the user's **session** server-side, and validate it against that session on every state-changing request.
- Require state-changing actions (like role updates) to use **POST** (or another non-idempotent method) rather than GET, and never allow them to be triggered by a simple link or image load.
- Set the **`SameSite=Strict`** (or at minimum `Lax`) attribute on session cookies to prevent them from being sent on cross-site requests in the first place.
- Apply **re-authentication or step-up verification** for sensitive actions like privilege/role changes, regardless of token validity.

## Tools Used

- Browser developer tools — inspecting the hidden CSRF token field
- CyberChef / base64 decoder — reversing the token to reveal its predictable derivation
- Basic HTML/JavaScript — crafting the CSRF exploit page

---
*Write-up by Fathy Nasef — Red Team / Penetration Testing practice notes.*
