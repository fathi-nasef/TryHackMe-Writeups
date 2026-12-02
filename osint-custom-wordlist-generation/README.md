# OSINT-Driven Custom Wordlist & Username Generation

**Category:** Reconnaissance / OSINT — Custom Wordlist Engineering
**Platform:** TryHackMe
**Target:** TryFinanceMe (`tryfinanceme.local`, `social.tryfinanceme.local`)

## Overview

Generic wordlists (`rockyou.txt`, SecLists defaults) rarely contain the company-specific terms, employee names, or technology-specific paths that actually appear in a real target's passwords, usernames, or hidden directories. This write-up documents a full OSINT-to-wordlist pipeline: harvesting public information about a target organization and converting it into targeted word, email, and username lists for later use in brute-force, spraying, or fuzzing attacks.

## Setup

```bash
echo '10.130.168.103 tryfinanceme.local social.tryfinanceme.local' >> /etc/hosts
```

## 1. The Three Categories of a Good Custom Wordlist

A well-built custom list combines:
- **Company-specific keywords** — product names, internal feature names, project codenames.
- **Technology-specific keywords** — terms tied to the detected frameworks/languages (e.g. WordPress plugin slugs, Laravel route names).
- **Generic keywords** — common directories/API routes such as `api`, `assets`, `admin`, `dev`, `login`, `settings`.

## 2. OSINT Sources for Harvesting

- **Professional networks (LinkedIn, company pages, recruiting sites)** — employee names, titles, and technologies reveal naming conventions. This maps to MITRE ATT&CK **T1591.004 (Gather Victim Org Information: Identify Roles)**. Tools like `linkedin2username` or CrossLinked automate employee enumeration at scale.
- **Company websites & social media** — corporate sites often leak project/product names, office locations, and slogans; social accounts (X/Twitter, Facebook, GitHub) can leak internal acronyms, hashtags, and the tech stack in use.
- **Job advertisements** — postings describing required skills ("AWS", "Salesforce", "React") hint at internal subdomain/directory naming (e.g. `/aws-console`, `/salesforce-integration`).

## 3. Basic Recon Methods

- **WHOIS lookup** — domain registration details, nameservers, and occasionally IT staff contact info.
- **Subdomain enumeration & certificate transparency** — `theHarvester`, `Sublist3r`, `Recon-ng`, plus `crt.sh` and passive DNS, surface historical/hidden subdomains and associated emails.
- **Site crawling** — spidering a site collects in-page words, meta-tags, and linked documents; **CeWL** automates this.
- **Technology fingerprinting** — BuiltWith, Wappalyzer, or manual HTTP-header inspection identify the framework/CMS in use, which then points to the right SecLists sub-wordlist (e.g. WordPress plugin paths).

## 4. CeWL — Crawling for Words and Emails

```bash
cewl -d 2 -m 3 --lowercase --with-numbers -e --email_file emails.txt -w cewl_words.txt http://tryfinanceme.local
```

| Flag | Purpose |
|---|---|
| `-d 2` | Spider two levels deep |
| `-m 3` | Keep only words ≥3 characters |
| `--lowercase` | Normalize case |
| `--with-numbers` | Include alphanumeric words |
| `-e` | Enable email extraction |
| `--email_file emails.txt` | Save found emails separately |
| `-w cewl_words.txt` | Save extracted keywords |

**Output:** `cewl_words.txt` (site-specific keywords) and `emails.txt` (harvested company emails).

## 5. Downloading Hosted Documents & Extracting Strings

Public PDFs/docs frequently leak internal jargon or credentials.

**Recursively download PDFs from the docs directory:**
```bash
wget -r -A pdf http://tryfinanceme.local/docs/
```

**Extract human-readable strings, filtering out PDF structural noise:**
```bash
for f in $(find tryfinanceme.local/docs -name '*.pdf'); do
  strings -n 5 "$f" | grep -vP '^[/<>%0-9\\]|^(stream|endstream|endobj|xref|trailer|startxref)$' >> raw_words.txt
done
```

## 6. Extracting Emails from Downloaded PDFs → Usernames

```bash
grep -Rhiao '[A-Za-z0-9._%+-]+@tryfinanceme\.com' tryfinanceme.local/docs > emails_docs.txt
sort -u emails_docs.txt > emails_docs.unique.txt
grep -Po '^[^@]+' emails_docs.unique.txt > users_from_emails.txt
```
- The recursive `grep` matches any `user@tryfinanceme.com`-pattern string across all downloaded files.
- `sort -u` deduplicates.
- The second `grep` strips the `@domain` portion, leaving the local part as a candidate username.

## 7. Harvesting Employee Names from the Social Page

Profile names on `social.tryfinanceme.local` appear in markup as:
```html
<h3 class="profile-name">Alex Johnson</h3>
```

A **positive-lookbehind** regex extracts exactly the name text, anchored right after the opening tag:
```bash
curl -s http://social.tryfinanceme.local/ | grep -Po '(?<=<h3 class="profile-name">)[^<]+' > names.txt
```

## 8. Generating Username Format Permutations

Real employee names feed common username conventions via `awk`:
```bash
awk '{print tolower($1)"."tolower($2)}' names.txt > users_first.last.txt    # alex.johnson
awk '{print tolower(substr($1,1,1))tolower($2)}' names.txt > users_flast.txt # ajohnson
awk '{print tolower($1)tolower(substr($2,1,1))}' names.txt > users_firstl.txt # alexj
```
Lowercasing avoids case-sensitivity mismatches with the target's actual login scheme.

## Pipeline Output Summary

| File | Contents |
|---|---|
| `cewl_words.txt` | Site-crawled keywords |
| `emails.txt` | Emails discovered by CeWL |
| `raw_words.txt` | Strings extracted from hosted PDFs |
| `emails_docs.txt` | Emails found inside PDFs |
| `names.txt` | Employee names from the social page |
| `users_first.last.txt` / `users_flast.txt` / `users_firstl.txt` | Username permutations |
| `users_from_emails.txt` | Usernames derived from email local-parts |

## Key Takeaways

- **Generic wordlists miss what matters most** — a target's own product names, employee names, and jargon are far more likely to appear in weak passwords and usernames than anything in `rockyou.txt`.
- **Public documents (PDFs, docs) are an underused OSINT goldmine** — footers, author metadata, and body text routinely leak internal emails and terminology.
- **Precise regex (e.g. lookbehind assertions) beats brittle scraping** — anchoring exactly on known HTML structure (`<h3 class="profile-name">`) avoids false positives from unrelated page text.
- **Name → username permutation logic is predictable and automatable** — most organizations use one of a handful of conventions (`first.last`, `flast`, `firstl`), so generating all three up front maximizes brute-force/spray coverage.
- This entire pipeline is purely **passive/OSINT-based reconnaissance** feeding into later active attacks (credential stuffing, password spraying, directory fuzzing) — it doesn't touch the target's authentication mechanisms directly.

## Mitigation

- Avoid exposing employee full names and roles publicly where not operationally necessary (company directories, social pages) — or limit detail that enables username-format inference.
- Strip metadata (author, email, internal project names) from publicly hosted documents before publication.
- Enforce password policies and/or passwordless/MFA authentication that make password-guessing attacks (even with a perfectly tailored wordlist) impractical.
- Monitor for anomalous login attempt patterns (e.g. many logins following a `first.last` naming pattern in a short window) as a detection signal for enumeration/spraying activity.
- Rate-limit and alert on bulk document downloads (`wget -r`) from public-facing doc repositories.

## Tools Used

- `CeWL` — website word/email crawling
- `wget`, `strings`, `grep` — document harvesting and text extraction
- `curl`, `grep -P` (PCRE lookbehind) — targeted name scraping
- `awk` — username permutation generation

---
*Write-up by Fathy Nasef — Red Team / Penetration Testing practice notes.*
