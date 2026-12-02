# Subdomain Enumeration — Certificate Transparency, Search Engines, DNS Brute Force & Automated Tools

**Category:** Reconnaissance — Subdomain Discovery
**Platform:** TryHackMe
**Target:** `tryhackme.com`, `acmeitsupport.thm`

## Overview

Subdomains frequently host staging environments, internal admin panels, or forgotten services that never received the same hardening as the main production domain — making subdomain enumeration one of the highest-value early reconnaissance steps. This write-up covers four complementary techniques: passive OSINT via certificate transparency logs, passive OSINT via search engine dorking, active DNS brute-forcing, and automated tooling that combines multiple sources.

## 1. OSINT via SSL/TLS Certificate Transparency (crt.sh)

```
https://crt.sh/?q=tryhackme.com
```

**How it works:** Certificate Transparency (CT) logs are a public, append-only record that every publicly-trusted Certificate Authority is required to publish to whenever it issues a TLS certificate. Since a certificate's Subject Alternative Name (SAN) field often lists every subdomain it covers (especially for wildcard or multi-domain certs), searching crt.sh effectively surfaces **every subdomain that has ever had a certificate issued for it** — entirely passively, with zero packets ever sent to the target's own infrastructure.

## 2. OSINT via Search Engine Dorking

```
site:*.tryhackme.com -site:www.tryhackme.com
```

**How it works:** The `site:` operator restricts results to pages indexed under the specified domain pattern; the wildcard (`*.tryhackme.com`) catches any subdomain, while `-site:www.tryhackme.com` explicitly excludes the well-known `www` subdomain to surface less obvious results instead. This reveals subdomains that have been indexed by the search engine — meaning they were, at some point, publicly linked to or crawled — again, entirely passively.

## 3. Active DNS Brute Force (dnsrecon)

```bash
dnsrecon -t brt -d acmeitsupport.thm
```

| Flag | Meaning |
|---|---|
| `-t brt` | Scan type: brute force |
| `-d` | Target domain |

**How it works:** `dnsrecon` iterates through a wordlist of common subdomain names (`admin`, `dev`, `staging`, `api`, `vpn`, etc.), issuing a DNS query for each candidate (`candidate.acmeitsupport.thm`) and recording which ones successfully resolve. Unlike the passive techniques above, this is **active** — DNS queries are sent directly against the target's authoritative nameservers (or whichever resolver is in use), and can in principle be logged/rate-limited by the target.

## 4. Automated Multi-Source Tooling (Sublist3r)

```bash
./sublist3r.py -d acmeitsupport.thm
```

**How it works:** Sublist3r automates and aggregates subdomain discovery across **multiple OSINT sources simultaneously** (search engines, DNS records, and other public enumeration services), combining the coverage of several individual passive techniques into a single tool run rather than querying each source manually.

## Key Takeaways

- **Passive techniques (crt.sh, search-engine dorking) should always come first** — they generate zero direct traffic to the target, carry no risk of detection/logging, and often surface subdomains (forgotten staging environments, old marketing microsites) that active brute-forcing with a generic wordlist would never guess.
- **Certificate Transparency logs are an especially powerful and often underused source** — because CT logging is mandatory for publicly-trusted CAs, a single crt.sh query can reveal years of accumulated subdomain history in one shot, including subdomains for services long since decommissioned (which may still resolve to something exploitable, or reveal naming conventions useful for later brute-forcing).
- **Active DNS brute-forcing complements passive OSINT rather than replacing it** — it catches subdomains that were never publicly linked, indexed, or certificate-covered (e.g. an internal-only service still resolvable via public DNS), at the cost of being detectable and limited to whatever wordlist is used.
- **Combining all four techniques gives meaningfully broader coverage than any single method** — each surfaces a distinct and only partially overlapping subset of the full subdomain landscape, which is exactly why automated tools like Sublist3r aggregate multiple sources rather than relying on just one.

## Mitigation

- Avoid issuing wildcard or overly broad multi-SAN certificates where not operationally necessary — doing so directly limits what Certificate Transparency logs can reveal about internal subdomain naming.
- Ensure staging, development, and internal-only subdomains are **not publicly resolvable** via the same DNS zone as production — use split-horizon DNS or a separate internal zone instead.
- Apply consistent access controls and hardening across **every** subdomain, not just the primary production domain — assume any subdomain will eventually be discovered regardless of how it was provisioned.
- Monitor DNS query logs for patterns consistent with brute-force enumeration (high-volume sequential/wordlist-style queries against the authoritative nameserver).
- Periodically audit your own organization's subdomains via the same OSINT sources (crt.sh, search engines) an attacker would use, to catch forgotten or unintentionally exposed assets proactively.

## Tools Used

- **crt.sh** — Certificate Transparency log search
- Google search (`site:` operator) — search-engine-based subdomain discovery
- **dnsrecon** (`-t brt`) — active DNS brute-force enumeration
- **Sublist3r** — automated, multi-source subdomain enumeration

---
*Write-up by Fathy Nasef — Red Team / Penetration Testing practice notes.*
