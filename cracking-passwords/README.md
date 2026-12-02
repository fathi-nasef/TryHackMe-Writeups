# Cracking Passwords — Hash Identification, Tooling & Attack Strategy

**Category:** Offline Password Cracking / Credential Access
**Platform:** TryHackMe
**Tools:** John the Ripper, Hashcat

## Overview

After obtaining password hashes (from a dumped database, SAM file, `/etc/shadow`, memory dump, etc.), the next step is turning them back into plaintext. This write-up documents the methodology for identifying a hash algorithm, mapping it to the right tool/mode, and choosing an attack strategy based on what's known about the target password — rather than just blindly throwing `rockyou.txt` at everything.

## 1. Identify the Hash Algorithm

Before cracking anything, the hash format has to be mapped to the correct mode/format flag for the tool being used:

| Algorithm | Hashcat Mode (`-m`) | John Format (`--format=`) |
|---|---|---|
| MD5 | 0 | raw-md5 |
| SHA-1 | 100 | raw-sha1 |
| SHA-256 | 1400 | raw-sha256 |
| SHA-512 | 1700 | raw-sha512 |
| NTLM | 1000 | nt |
| bcrypt | 3200 | bcrypt |

Getting this wrong means the tool will run "successfully" but never crack anything, since it's comparing candidates against the hash using the wrong algorithm.

## 2. Choosing the Right Attack Strategy

The attack mode should be driven by what's actually known about the target, not habit:

| Scenario | Best Approach |
|---|---|
| No information about the password | Dictionary attack with `rockyou.txt` |
| Dictionary fails, password likely mutated (e.g. `Password1!`) | Dictionary + rules (e.g. `best64.rule`) |
| Known password pattern or enforced policy (e.g. 8 chars, starts uppercase) | Mask attack |
| Short password, small character set | Brute force (length-constrained only — otherwise infeasible) |
| Target likely used company-specific terms (product names, internal jargon) | Custom wordlist + rules |

## 3. John the Ripper

**Basic dictionary attack** (format known):
```bash
john --format=raw-md5 --wordlist=/usr/share/wordlists/rockyou.txt demo.txt
```

**Auto-detect mode** (format unknown — let John guess):
```bash
john --wordlist=/usr/share/wordlists/rockyou.txt demo.txt
```

**Rule-based attack** (dictionary + mutation rules):
```bash
john --format=raw-md5 --wordlist=/usr/share/wordlists/rockyou.txt --rules=wordlist demo2.txt
```

**Viewing cracked passwords:**
```bash
john --show --format=raw-md5 demo.txt
```

## 4. Hashcat

**Basic dictionary attack:**
```bash
hashcat -m 0 -a 0 demo.txt /usr/share/wordlists/rockyou.txt
```
- `-m 0` — hash type (0 = MD5, per the mode table above)
- `-a 0` — attack mode (0 = straight/dictionary)
- `demo.txt` — file with one hash per line
- final argument — wordlist path

**Rule-based attack:**
```bash
hashcat -m 0 -a 0 demo2.txt /usr/share/wordlists/rockyou.txt -r /usr/local/hashcat/rules/best64.rule
```
- `-r` — applies a rule file (mutations like appending digits, leetspeak substitution, capitalization) on top of the base wordlist

**Mask attack** (known length/pattern, no useful wordlist):
```bash
hashcat -m 0 -a 3 demo3.txt '?l?l?l?l?l?l?l?l'
```
- `-a 3` — attack mode 3 = mask attack
- `?l?l?l?l?l?l?l?l` — 8 lowercase-letter positions; `?u`, `?d`, `?s` cover upper-case, digit, and symbol character classes respectively

**Viewing results after the run:**

Hashcat persists cracked results in `/usr/local/hashcat/hashcat.potfile`. Instead of re-running the whole attack, results can be redisplayed with:
```bash
hashcat -m 0 demo.txt --show
```

## Key Takeaways

- **Hash identification is the first gate.** A wrong `-m`/`--format=` value silently wastes compute with zero chance of success.
- **Attack strategy should be driven by context**, not defaults — rule-based and mask attacks are far more efficient than blind dictionary runs once something is known about password composition or policy.
- **GPU-accelerated tools like Hashcat scale far better than CPU-based John** for large hash sets or brute-force/mask work, while John remains convenient for quick one-off jobs and has broader built-in auto-detection.
- Cracked results persist in Hashcat's potfile and John's `.pot` file, so re-running an attack to "view" results again is unnecessary and wastes time.

## Mitigation (Defensive Perspective)

- Enforce slow, salted hashing algorithms for credential storage (bcrypt, scrypt, Argon2) instead of fast general-purpose hashes (MD5, SHA-1/256/512, unsalted NTLM).
- Enforce password complexity *and* length policies that resist both dictionary and mask attacks (length is generally the strongest single factor against brute force).
- Deploy breach-detection / credential-monitoring so that leaked hash dumps are detected and rotated before they can be cracked offline.
- Disable or tightly restrict legacy protocols that expose crackable hashes on the wire (e.g., NTLMv1, LM hashes).

## Tools Used

- **John the Ripper** — CPU-based password cracking, auto-detection, rule-based mutation
- **Hashcat** — GPU-accelerated cracking: dictionary, rule-based, and mask attacks

---
*Write-up by Fathy Nasef — Red Team / Penetration Testing practice notes.*
