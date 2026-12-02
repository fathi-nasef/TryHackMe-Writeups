# SSRF (Server-Side Request Forgery) — Discovery Vectors, Real-World Impact & Filter Bypasses

**Category:** Web Application Security — Server-Side Request Forgery (OWASP Top 10)
**Platform:** TryHackMe / General Methodology

## Overview

SSRF occurs when an attacker can make the server itself issue an HTTP (or other protocol) request to a destination of the attacker's choosing — reaching internal services, cloud metadata endpoints, or local files that would otherwise never be reachable from outside the network. This write-up covers the four core discovery patterns, five real-world application features that commonly hide SSRF, and the deny-list/allow-list bypass techniques that defeat naive input-validation defenses.

## Part 1 — Discovery Patterns

### 1. Full URL in a Parameter
The application accepts a complete URL as input and uses it directly to make a server-side request.

| Input | Resulting Server-Side Request |
|---|---|
| `server=api` | `https://server.website.thm/api/item?id=2` |
| `server=server.website.thm/flag?id=9&x=` | `https://server.website.thm/flag?id=9&x=/api/item?id=2` |

### 2. Partial URL (Hostname or Path Only)
Some applications accept only a hostname/path fragment, constructing the rest of the request server-side — a pattern developers sometimes mistakenly assume limits the attack surface. In practice, an attacker can simply supply a hostname they control:
```
https://website.thm/stock?server=api.internal     (intended server request)
https://website.thm/stock?server=attacker.com      (attacker-controlled request)
```
If the response is reflected back to the attacker, internal service data can be exfiltrated directly. If the SSRF is **blind** (no reflection), the attacker can still confirm the vulnerability simply by checking whether their own server received the connection.

### 3. Path Traversal in the URL
When only a path segment is attacker-controlled, directory traversal sequences reach endpoints outside the intended path entirely:
```
https://website.thm/stock?url=/item/123/details    (intended)
```
Supplying `/../admin` causes the actual server-side request to become:
```
https://website.thm/admin
```

### 4. Hidden Form Fields
Not every SSRF vector is visible in the address bar. A hidden form field — e.g. an avatar/image-path field — may feed directly into a server-side fetch:
```html
<input type="hidden" name="avatar" value="/images/avatars/default.png">
```
If the server fetches whatever resource that field names, modifying the value (via browser dev tools or a proxy like Burp Suite) to point at an internal resource creates a direct SSRF path. **Thorough testing requires inspecting all form fields and API request bodies, not just visible URL parameters.**

## Part 2 — Features That Commonly Hide SSRF

| Feature | Why It's Relevant |
|---|---|
| Webhook configuration | App makes a request to a user-supplied URL to verify the endpoint |
| PDF/report generation | Server fetches content from a supplied URL to render into a document |
| URL preview/unfurling | App retrieves metadata (title, thumbnail) from a user-provided link |
| File import by URL | Server downloads a file from a remote location specified by the user |
| Integration settings | Third-party service URLs are stored and queried server-side |

### 1. Webhook Configuration
**Exploitation:** Instead of a legitimate callback URL, the attacker supplies `http://169.254.169.254/latest/meta-data/` — the cloud provider's metadata endpoint. The server fetches it as if verifying a webhook, and may return sensitive cloud credentials/metadata directly to the attacker.

### 2. PDF/Report Generation
**Exploitation:** An internal URL like `http://localhost:8080/admin/delete-user?id=123` is supplied as the content to "render." The server visits the URL to generate the PDF — **effectively executing the administrative action** as a side effect of rendering it.

### 3. URL Preview/Unfurling
**Exploitation:** Submitting a link to an internal port (e.g. `http://192.168.1.1:22`) and measuring response time turns the feature into an internal **port scanner** — differing response times reveal which internal services/ports are open, entirely without the attacker needing any direct network access.

### 4. File Import by URL
**Exploitation:** Pointing the URL at `file:///etc/passwd`. If the application fails to validate the protocol scheme (restricting to `http(s)://` only), it may read and expose local filesystem contents.

### 5. Integration Settings
**Exploitation:** Modifying a stored integration URL to point at an attacker-controlled server. When the application automatically attempts to connect/authenticate to "verify" the integration, it may inadvertently send **API keys or authorization headers** directly to the attacker's server.

## Part 3 — Defeating Naive SSRF Protections

### Deny Lists (Blocklists)
A deny list blocks specific known-sensitive addresses (localhost, `127.0.0.1`, cloud metadata IPs) while permitting everything else — inherently fragile, since the loopback address alone has numerous valid alternate representations:

| Representation | Value |
|---|---|
| Standard | `127.0.0.1` |
| Decimal | `2130706433` |
| Octal | `017700000001` |
| Shorthand | `127.1` or `0` or `0.0.0.0` |
| Wildcard | `127.*.*.*` |
| IPv6 | `[::1]` |
| DNS-based | `127.0.0.1.nip.io` |

**DNS-based bypass is especially effective.** Wildcard DNS services like `nip.io` let an attacker register a hostname that *resolves* to any IP they choose — `127.0.0.1.nip.io` resolves to `127.0.0.1`, but a string-matching deny list only sees what looks like a normal domain name and lets it through.

**Cloud metadata bypass:** a deny list blocking the literal string `169.254.169.254` is defeated by an attacker registering their own domain with a DNS A-record pointing directly at `169.254.169.254` — the deny list's string check finds no match against the hostname, but once the server resolves that hostname, the request still lands on the metadata service.

### Allow Lists
An allow list denies everything by default except destinations matching an approved pattern (e.g. requiring URLs to begin with `https://website.thm`) — a meaningfully stronger control, but still bypassable through implementation weaknesses:

| Bypass Technique | Example | Why It Works |
|---|---|---|
| Subdomain matching | `https://website.thm.attackers-domain.thm` | The string *begins with* the expected prefix, but the actual hostname belongs entirely to the attacker's domain |
| URL credential abuse | `https://website.thm@attacker.com/` | Some HTTP libraries parse the portion before `@` as userinfo/credentials and the portion after as the actual hostname — the allow-list check sees `website.thm` as a substring, but the real destination is `attacker.com` |

## Key Takeaways

- **"Partial URL only" is not a real mitigation** — restricting user input to a hostname or path fragment still leaves full SSRF capability if the server blindly constructs and fetches the resulting URL.
- **Hidden form fields are a commonly overlooked SSRF vector** — any value feeding a server-side fetch is in scope, regardless of whether it's visible in the rendered page or the address bar.
- **The cloud metadata endpoint (`169.254.169.254`) is one of the highest-value SSRF targets** — a single successful request can return temporary cloud credentials with real infrastructure access, turning a "just a request forgery" bug into a full cloud account compromise.
- **Blocklists are a fundamentally weak control against SSRF** because an IP address has effectively unlimited string representations (decimal, octal, DNS-based wildcard services) — any approach that pattern-matches the literal destination string rather than validating the *resolved* IP is bypassable.
- **Allow lists are stronger but still require careful URL parsing** — "starts with the expected domain" is not the same check as "the actual hostname IS the expected domain," and credential-syntax (`user@host`) parsing inconsistencies between the validating code and the actual HTTP client are a recurring real-world bypass source.

## Mitigation

- Resolve the destination hostname to an IP **before** validation, and validate the **resolved IP** against a strict allow-list of permitted ranges — never validate the string form of a hostname alone.
- Block requests to all private/reserved IP ranges (RFC 1918, loopback, link-local `169.254.0.0/16`) at the network layer, not just in application code — defense-in-depth against any application-layer bypass.
- Disable or restrict unnecessary URL schemes (`file://`, `gopher://`, `dict://`) in any library performing server-side URL fetches.
- Use a dedicated, isolated network segment/proxy for any feature that must fetch user-supplied URLs, with no route back to internal services or cloud metadata endpoints.
- For cloud environments, enforce **IMDSv2** (or equivalent token-based metadata access) which requires a custom header a basic SSRF request cannot forge, specifically closing the metadata-exfiltration path.
- Parse URLs using a single, well-tested library consistently across both the validation logic and the actual request-making code, to eliminate parser-mismatch bypasses (like the `user@host` credential trick).

## Tools Used

- Burp Suite — intercepting and modifying hidden form fields and API requests
- Browser Developer Tools — inspecting page source for hidden SSRF vectors
- `nip.io` (and similar wildcard DNS services) — demonstrating DNS-based deny-list bypasses

---
*Write-up by Fathy Nasef — Red Team / Penetration Testing practice notes.*
