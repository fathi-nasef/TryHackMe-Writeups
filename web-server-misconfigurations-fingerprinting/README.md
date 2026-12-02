# Web Server Fingerprinting & Common Misconfigurations — Apache, Python HTTP, Node.js/Express & Nginx

**Category:** Web Application Security — Security Misconfiguration (OWASP Top 10)
**Platform:** TryHackMe
**Servers Covered:** Python's built-in HTTP server, Apache, Node.js (Express), Nginx

## Overview

Across virtually every real-world web server — whatever the underlying technology — a handful of default/common misconfigurations repeat: version disclosure, directory listing, exposed debug/status endpoints, and leaked sensitive files. This write-up surveys those patterns across four widely-used server types, showing that while the specific directive or endpoint name differs, the investigation methodology stays the same.

## Framework Fingerprinting (Node.js/Express Example)

```bash
curl -sI http://MACHINE_IP:3000
```
Response header `X-Powered-By: Express` immediately confirms the backend framework — one request, zero guessing. Response headers are consistently the **fastest fingerprinting surface** available, often revealing software type (and sometimes version) before a single application-path request is made.

## Node.js (Express) Misconfigurations

### Reading the Application Version / Verbose Errors
```bash
curl -s http://MACHINE_IP:3000
curl -s http://10.129.183.4:3000/api/users | python3 -m json.tool
```
**Reason:** the application is running with `NODE_ENV=development` rather than `production` — a setting meant to be flipped before deployment, which when left enabled suppresses nothing.
**Result:** verbose errors expose internal file paths, module names, and sometimes the exact database query that triggered the failure.

### Enumerating Routes via Debug Endpoints
```bash
curl -s http://10.129.183.4:3000/api/routes
```
**Reason:** developers often add a convenience endpoint listing every route the application handles during development, then forget to restrict or remove it before deployment.
**Result:** a complete list of every path the application handles — eliminating the need to guess endpoints with Gobuster.

### Exposed Environment Variables
```bash
curl -s http://10.129.183.4:3000/api/debug/env
```
**Reason:** same root cause — `NODE_ENV=development` left active in production.
**Result:** direct exposure of secrets such as `DB_PASSWORD` and `SECRET_KEY`.

### Static File Serving of Sensitive Configuration
```bash
curl -s http://10.129.183.4:3000/static/config.js
```
**Reason:** developers mistakenly assume anything placed in a "publicly served" static directory is safe to expose there.
**Result:** leaks internal hostnames, API endpoints, feature flags, and sometimes hardcoded keys — enough to map the backend infrastructure.

## Nginx Misconfigurations

Nginx is most often deployed as a reverse proxy, load balancer, or static file server sitting in front of an application server and handling public-facing traffic — which makes its own configuration a high-value target in its own right.

### Version Disclosure
```bash
curl -s http://10.129.183.4:8080/nonexistent-path
```
**Reason:** `server_tokens on` in the configuration.
**Result:** the `Server` header and the version string in default error pages both leak the exact Nginx version simultaneously.

### Directory Listing via Autoindex
**Reason:** `autoindex on;` added to a location block.
**Result:** appears in what look like legitimate file-sharing setups, but can expose directories containing genuinely sensitive files.

### Nginx Status Endpoint
```nginx
location /nginx_status {
    stub_status;
    allow all;      # Should be: allow 127.0.0.1; deny all;
}
```
```bash
curl -s http://10.129.183.4:8080/nginx_status
```
**Reason:** the `stub_status` module is left accessible to `allow all` instead of being restricted to localhost/trusted IPs.
**Result:** real-time connection metrics exposed at a predictable, configurable URL.

## Common Misconfiguration Comparison Table

| Misconfiguration | Apache | Python HTTP | Node.js | Nginx |
|---|---|---|---|---|
| Version disclosure in headers | Yes | Yes | Partial | Yes |
| Directory listing | `/files/` | Root path | N/A | `/files/` |
| Exposed status/debug endpoint | `/server-status` | N/A | `/api/debug/env`, `/api/routes` | `/nginx_status` |
| Sensitive files accessible | `backup.bak`, `internal-notes.txt` | `.env`, `notes.txt`, `backup.zip` | `config.js` | `server-config.txt`, `deploy-notes.txt` |
| Missing security headers | All | All | All | All |

## Key Takeaways

- **Response headers are the fastest fingerprinting surface.** `Server` and `X-Powered-By` reveal software type — and often version — before a single request to an actual application path is made.
- **Python's built-in HTTP server has no access controls whatsoever.** If it appears during an engagement, assume the entire working directory is readable, including dotfiles like `.env`.
- **Apache's `mod_status` and directory listing are enabled by default on Ubuntu installs** and require active configuration to restrict — their presence is common enough to be worth checking on every Apache engagement as a matter of routine.
- **Node.js/Express apps left in development mode leak stack traces, route lists, and environment variables** — each individually a finding, and together a complete map of the application's internals.
- **Nginx's `autoindex` and `stub_status` mirror Apache's directory-listing and `mod_status` patterns** — the specific directive names differ by server, but the investigation approach (check for the equivalent debug/status/listing feature) generalizes across all of them.
- **Security headers are absent by default across all four server types examined.** A quick `curl -sI` plus a `grep` for expected header names (`Content-Security-Policy`, `X-Frame-Options`, `Strict-Transport-Security`, etc.) is a fast, reliable check that belongs in every web server engagement.

## Mitigation

- Set `NODE_ENV=production` (and the equivalent "production mode" setting for any framework) before deployment, to suppress verbose errors and disable debug/dev-only endpoints.
- Remove or firewall off any debug/introspection endpoints (`/api/routes`, `/api/debug/env`, `/nginx_status`, `/server-status`) in production, or restrict them to `localhost`/trusted internal IPs only.
- Disable `server_tokens` (Nginx) and equivalent version-disclosure settings (Apache's `ServerTokens Prod`) to suppress version strings in headers and default error pages.
- Disable directory listing/`autoindex` globally unless a specific, intentionally public file-sharing directory requires it.
- Never place configuration files, secrets, or internal documentation inside a server's static/public web root.
- Implement a standard security-header baseline (CSP, X-Frame-Options, X-Content-Type-Options, Strict-Transport-Security) across all deployed web servers regardless of backend technology.

## Tools Used

- `curl` — header inspection, endpoint probing, verbose error triggering
- `python3 -m json.tool` — formatting JSON API responses for readability
- Manual configuration review (Nginx location blocks, `server_tokens`, `stub_status`)

---
*Write-up by Fathy Nasef — Red Team / Penetration Testing practice notes.*
