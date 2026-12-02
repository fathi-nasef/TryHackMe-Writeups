# Wordlists & Password-Cracking Attack Strategy — Dictionary, Brute Force, Rules & Masks

**Category:** Offline Password Cracking — Strategy Selection & Wordlist Sources
**Platform:** TryHackMe

## Overview

Identifying a hash's algorithm is only half the battle (see the companion Hashcat/John write-up) — the other half is choosing **which candidate-generation strategy** will actually find the password before running out of time. This write-up focuses specifically on that strategic layer: wordlist sources, the math behind why brute force fails fast, how rule-based mutation extends dictionary coverage cheaply, and mask attacks for when the password's structure is partially known.

> **Note:** tool and wordlist paths below reflect the current AttackBox; older versions may differ (Hashcat rules at `/opt/hashcat/rules/`, John rules at `/opt/john/rules/`). If a path doesn't exist, locate it with: `find / -name <filename> 2>/dev/null`

## 1. Dictionary Attacks — The Starting Point

Tests a pre-built candidate list against the hash, one entry at a time. **Should always be the first strategy attempted** — fastest, and covers the most common real-world passwords.

**`rockyou.txt`** — the most widely used wordlist, a real collection of **14 million passwords** leaked in the 2009 RockYou breach, pre-installed at `/usr/share/wordlists/rockyou.txt`. Because it's drawn from an actual breach, it reflects genuine human password choices — which is precisely what makes it unusually effective compared to a synthetically-generated list.

**SecLists** (`/usr/share/wordlists/SecLists/`) — targeted wordlists for specific contexts: common web application passwords, application-specific defaults, country-specific lists. `/usr/share/wordlists/SecLists/Passwords/` is the most frequently used path.

**RockYou2024** — a compiled list of approximately **9.9 billion** unique plaintext passwords drawn from decades of breaches, published July 2024. At that scale, the probability that any real-world password appears *somewhere* in the list is very high — though at ~150 GB uncompressed, it's not something to load casually. Its existence illustrates the core principle behind why dictionary attacks remain so effective: **attackers aren't guessing — they're drawing from passwords real people have actually used.**

**The fundamental limitation:** a dictionary attack cracks any password present verbatim in the list — and **will not** crack anything absent from it, no matter how long it runs.

## 2. Brute-Force Attacks — Guaranteed, But Rarely Practical

Generates every possible character combination up to a specified length. Given unlimited time, brute force **always** eventually recovers the password — but the search space grows exponentially, making it impractical beyond roughly 6–7 characters in real-world conditions.

**The math:**
- Lowercase-only 6-character password: `26^6 = 308,915,776` combinations.
- 8-character password with mixed case + digits: `62^8 = 218,340,105,584,896` combinations.
- Even at **1 billion candidates/second**, a full 8-character mixed-case brute-force attack takes **over 2 days per hash**.

**When brute force actually makes sense:** only when the search space is genuinely small — a 4-digit PIN, or a pattern constrained enough that exhausting every option is fast regardless of the underlying math above.

## 3. Rule-Based Attacks — Extending a Dictionary Without Full Brute Force

Takes an existing wordlist and applies transformations that mimic how real people commonly mutate a base word into a "compliant" password:
```
password → Password     (capitalize first letter)
password → password1    (append a number)
password → password!    (add a special character)
password → p@ssw0rd     (character substitution)
```

**Why this works so well:** password policies that *require* a capital letter, digit, or special character create **predictable** mutations — users capitalize the first letter, append `1` or `!`, and consider the policy satisfied. Rule-based attacks exploit exactly this behavioral pattern, extending coverage dramatically without generating the enormous candidate space a full brute force would need.

**Hashcat rule files (`/opt/hashcat/rules/`):**

| Rule File | Description |
|---|---|
| `best64.rule` | 64 highly effective mutations — good first choice |
| `rockyou-30000.rule` | 30,000 rules derived from RockYou analysis |
| `d3ad0ne.rule` | Large community-built rule set |
| `dive.rule` | Extensive rule set covering a wide range of mutations |
| `OneRuleToRuleThemAll.rule` | Popular community-compiled set; not bundled by default — verify it exists before use |

**John the Ripper** has its own rule sets at `/usr/local/john/run/rules/`, activated with `--rules=wordlist` (default mutations) or `--rules=single` (name/username-based mutations). John also supports mask attacks via `--mask=`, though Hashcat's mask syntax is more widely documented and covered below.

## 4. Mask Attacks — Structured Brute Force

A mask attack is brute force with a **defined pattern** rather than a blind character-set sweep — if the password is known (or suspected) to follow a specific structure (e.g. a word followed by a four-digit year), the mask generates **only** candidates matching that structure.

**Hashcat mask placeholders:**

| Placeholder | Character Set |
|---|---|
| `?l` | Lowercase letters (a-z) |
| `?u` | Uppercase letters (A-Z) |
| `?d` | Digits (0-9) |
| `?s` | Special characters |
| `?a` | All printable ASCII |

**Example:** a mask for a password like `Summer2026!` would be:
```
?u?l?l?l?l?l?d?d?d?d?s
```
This generates **far fewer candidates** than a full brute-force sweep of the same total length — because every position's character set is already constrained to what the suspected structure allows.

## Choosing the Right Approach

| Scenario | Best Approach |
|---|---|
| No information about the password | Dictionary attack with `rockyou.txt` |
| Dictionary fails, password likely mutated | Dictionary + rules (e.g. `best64.rule`) |
| Known password pattern or enforced policy | Mask attack |
| Short password, small character set | Brute force (constrained length only) |
| Target likely used company-specific terms | Custom wordlist + rules |

**The general decision flow:** start with a dictionary attack (fast, covers the most common passwords) → move to rule-based mutation if that fails → use a mask attack once reliable information about the password's structure is available.

## Key Takeaways

- **The choice of strategy matters more than raw compute power** — an 8-character mixed-case brute force taking 2+ days per hash illustrates why blindly brute-forcing is almost never the right first move, regardless of available GPU resources.
- **Rule-based attacks exist because password *policies* themselves create predictable patterns** — "must contain a capital letter and a digit" doesn't make passwords meaningfully more random; it just teaches users a small, well-known set of mutations, which rule files are built to exploit directly.
- **Dictionary size has grown by three orders of magnitude since RockYou (2009)** — RockYou2024's ~9.9 billion entries reflect how much real-world breach data compounds over time, making a well-chosen modern wordlist dramatically more likely to contain any given real password than older lists alone.
- **A mask attack's effectiveness is entirely dependent on correctly guessing the password's structure** — it's a powerful technique precisely because it trades the "unknown structure" assumption of brute force for a specific, informed hypothesis; a wrong hypothesis means zero results no matter how long it runs.
- **This decision table is the practical cheat sheet worth internalizing**: dictionary first, then rules, then mask (if structure is known), with brute force reserved only for genuinely small search spaces.

## Mitigation (Defensive Perspective)

- Enforce length over complexity — a long passphrase resists both dictionary and mask attacks far better than a short, "complex" password that fits a predictable rule-mutation pattern.
- Avoid composition policies (mandatory capital/digit/symbol) that train users toward the exact predictable mutations rule-based attacks are built to exploit; favor passphrase-length guidance and breached-password screening instead.
- Deploy breached-password detection (checking new passwords against known-leaked lists like RockYou/RockYou2024-style compilations) at account-creation/password-change time.
- Use slow, salted hashing algorithms (bcrypt, scrypt, Argon2) so that even a well-chosen wordlist/rule/mask combination takes meaningfully longer per candidate to test.
- Enforce MFA so a successfully cracked password alone is insufficient for account access.

## Tools Used

- **Hashcat** / **John the Ripper** — the cracking engines these strategies are applied through
- `rockyou.txt`, **SecLists**, RockYou2024-style compilations — wordlist sources
- Hashcat rule files (`best64.rule`, `rockyou-30000.rule`, `d3ad0ne.rule`, `dive.rule`, `OneRuleToRuleThemAll.rule`) — rule-based mutation
- Hashcat mask syntax (`?l?u?d?s?a`) — structured brute force

---
*Write-up by Fathy Nasef — Red Team / Penetration Testing practice notes.*
