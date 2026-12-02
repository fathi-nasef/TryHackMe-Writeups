# Web Reconnaissance & OSINT — Google Dorking, GitHub Leaks, Wayback Machine & Stack Fingerprinting

**Category:** Reconnaissance — Passive Information Gathering
**Platform:** TryHackMe

## Overview

Before any active scanning, a wealth of information is often freely available through passive, publicly-accessible sources: site metadata, search-engine indexing, developer mistakes in version control, and historical page snapshots. This write-up collects the core passive web-gathering techniques — metadata files, Google dorking, GitHub leak hunting, the Wayback Machine, S3 bucket discovery, DNS subdomain brute-forcing, and a practical checklist for fingerprinting an unknown tech stack purely from response characteristics.

## 1. Metadata & Baseline Enumeration

**Standard metadata files worth checking on every target:**
- `robots.txt` — often reveals disallowed (and therefore "interesting") paths the site owner doesn't want indexed.
- `sitemap.xml` — a structured map of the site's pages, sometimes including paths not linked from the visible UI.

**Baseline header inspection:**
```bash
curl http://10.130.138.85 -v
```
Verbose mode surfaces the full request/response exchange, including headers that hint at the underlying framework/stack.

## 2. Google Dorking

| Filter | Example | Description |
|---|---|---|
| `site` | `site:tryhackme.com` | Results only from the specified domain |
| `inurl` | `inurl:admin` | Results with the specified word in the URL |
| `filetype` | `filetype:pdf` | Results of a specific file type |
| `intitle` | `intitle:admin` | Results with the specified word in the page title |
| `intext` | `intext:password` | Results containing the specified word in the page body |
| `cache` | `cache:tryhachme.com` | Google's cached version of a page (useful if the live page has since changed/been taken down) |

These operators can be combined (`site:tryhackme.com filetype:pdf intext:confidential`) to narrow results dramatically beyond what any single filter alone would surface.

## 3. Technology Fingerprinting Tools

- **Wappalyzer** — browser extension/service that identifies the frontend/backend frameworks, CMS, analytics, and server software a site uses, directly from passive page analysis.

## 4. GitHub Leak Hunting

Developers sometimes accidentally commit sensitive data — API keys, credentials, configuration files, `.env` files — before realizing the repository is public.

**Critical technique:** once a relevant repository is found, **review the commit history, not just the current file tree.** Sensitive data is frequently removed in a later commit (once the mistake is noticed) — but it **remains permanently accessible in the git history** unless the repository is specifically rewritten (`git filter-repo`/BFG) and force-pushed, which most developers never do.

## 5. Wayback Machine

```
https://web.archive.org/
```
Historical snapshots of a site can reveal pages, endpoints, or content that has since been removed, redesigned, or deliberately hidden from the current live version — effectively a time machine into a target's past attack surface.

## 6. S3 Bucket Discovery

Misconfigured, publicly-accessible AWS S3 buckets are a recurring source of data exposure — worth actively searching for using naming-convention guesses (e.g. `company-name-backups`, `company-name-assets`) and dedicated bucket-discovery tooling.

## 7. DNS Subdomain Brute Force (Gobuster)

```bash
gobuster dns -d example.thm -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt --wildcard
```
`--wildcard` detects and filters out wildcard DNS responses (where *any* subdomain resolves successfully), preventing false-positive floods on domains configured with a catch-all DNS record.

## 8. Reading the Stack — Manual Fingerprinting Skills

Rather than waiting on automated scanning tools, these "fingerprints" can be read manually:

- **Headers:** watch `Server:`, `X-Powered-By:`, and `Set-Cookie:` — e.g. a `connect.sid` cookie name points to **Express** (Node.js); a `sessionid` cookie name points to **Django** (Python).
- **Error messages:** often directly reveal the framework — e.g. a "Django Debug Toolbar" page or an "Express/EJS error" trace.
- **URL structure:** path patterns hint at the stack — e.g. `/api/v1/` or `/static/` conventions differ meaningfully between frameworks.

**Example — fingerprinting a MERN stack:**
```bash
curl -I 10.128.157.237:3000/
```

## 9. The Apache Investigation Pattern

A consistent four-step pattern covers the majority of what a misconfigured Apache server will expose:
1. **Check the version header** (`Server:` header value).
2. **Browse any directory that allows listing** (directory browsing enabled).
3. **Visit `/server-status`** (if `mod_status` is left accessible).
4. **Use Gobuster** to find unlinked files/directories not referenced anywhere in the visible site.

## Key Takeaways

- **Passive reconnaissance should always precede active scanning** — metadata files, search-engine dorking, GitHub, and the Wayback Machine generate zero direct traffic to the target and often surface information active scanning would never find (deleted pages, removed credentials still in git history).
- **GitHub commit history is one of the single highest-value OSINT sources available** — a developer "fixing" a leaked secret by removing it in a later commit is, counterintuitively, not a fix at all from a reconnaissance perspective; the secret remains fully recoverable.
- **Google dork operators compound** — chaining `site:`, `filetype:`, and `intext:` together narrows a broad search into a highly targeted one far more efficiently than browsing results from a single filter.
- **Manual fingerprinting via headers/cookies/error pages is faster than running a full tool** for a quick first read of the stack, and builds the intuition needed to interpret ambiguous automated-scan results later.
- **The four-step Apache pattern (version → directory listing → `/server-status` → Gobuster) generalizes as a mental checklist** for any web server: identify the version, check for accidental content exposure, check for accidental status/debug endpoint exposure, then actively search for anything unlinked.

## Mitigation

- Audit `robots.txt`/`sitemap.xml` content before publishing — don't use `robots.txt` disallow entries as a security control, since they're a public roadmap of "interesting" paths, not an access restriction.
- Scan your own organization's public GitHub repositories (and their full commit history, not just current files) regularly for accidentally committed secrets; rotate any credential ever committed, even if later removed.
- Configure S3 buckets (and equivalent cloud storage) with private-by-default access, and audit bucket policies regularly for accidental public exposure.
- Suppress verbose framework error pages and version-disclosing headers (`Server:`, `X-Powered-By:`) in production.
- Disable Apache's `mod_status` public exposure (or restrict to localhost/trusted IPs) and disable directory browsing where not explicitly required.
- Periodically review the Wayback Machine's archive of your own domains to understand what historical content might still be discoverable by an attacker.

## Tools Used

- `curl` — baseline header/response inspection
- Google Dorking (`site:`, `inurl:`, `filetype:`, `intitle:`, `intext:`, `cache:`)
- **Wappalyzer** — technology stack fingerprinting
- GitHub (manual + commit-history review) — leaked secrets discovery
- **Wayback Machine** (web.archive.org) — historical content discovery
- **Gobuster** (`dns` mode) — subdomain brute-forcing

---
*Write-up by Fathy Nasef — Red Team / Penetration Testing practice notes.*
