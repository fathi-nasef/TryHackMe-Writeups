# Hydra — Online Brute Force Against SSH & Web Login Forms

**Category:** Credential Access — Online Brute Force
**Platform:** TryHackMe
**Tool:** THC-Hydra

## Overview

Unlike offline tools (John/Hashcat) that crack hashes already in hand, **Hydra** attacks live, network-facing authentication services directly — SSH, FTP, HTTP login forms, and dozens of other protocols — by submitting credential combinations over the wire. This write-up covers brute-forcing both an SSH service and a web application's POST-based login form.

## Installation

```bash
apt install hydra      # Debian/Ubuntu
dnf install hydra       # Fedora
```
Also available from the official repository: `https://github.com/vanhauser-thc/thc-hydra`.

## 1. Brute-Forcing SSH

```bash
hydra -l root -P passwords.txt 10.130.180.137 -t 4 ssh
```

| Flag | Meaning |
|---|---|
| `-l` | Single username to try (here, `root`) |
| `-P` | Path to the password wordlist |
| `-t 4` | Number of parallel threads |
| `ssh` | Target protocol/service module |

This instructs Hydra to attempt every password in `passwords.txt` against the `root` account over SSH, running four attempts in parallel for speed. A successful hit is printed directly to the console along with the matching password.

## 2. Brute-Forcing a Web Login Form (HTTP POST)

Before building the command, the exact request structure must be known — captured via the browser's **Developer Tools → Network tab**, or by reading the page source, to identify:
- The login page path (e.g. `/` or `/login.php`)
- The exact form field names (e.g. `username`, `password`)
- A string unique to a **failed** login response, used to distinguish success from failure

**General syntax:**
```bash
hydra -l <username> -P <wordlist> <target_ip> http-post-form "<path>:<login_credentials>:<invalid_response>"
```

**Concrete example:**
```bash
hydra -l admin -P /usr/share/wordlists/rockyou.txt 10.130.180.137 http-post-form "/:username=^USER^&password=^PASS^:F=incorrect" -V
```

| Component | Meaning |
|---|---|
| `-l admin` | Username to log in as |
| `-P <wordlist>` | Password list to try |
| `http-post-form` | Module for POST-based login forms |
| `/` | The login page path |
| `username=^USER^&password=^PASS^` | The exact POST body, with `^USER^`/`^PASS^` as Hydra's substitution placeholders |
| `F=incorrect` | A string appearing in the response **only on failure** — Hydra uses this to tell a wrong password from a correct one |
| `-V` | Verbose — prints every attempt, useful for debugging the request format |

**Non-default port:** if the web server listens on a port other than 80/443, specify it explicitly:
```bash
hydra -l admin -P wordlist.txt 10.130.180.137 http-post-form "/:username=^USER^&password=^PASS^:F=incorrect" -s <port> -V
```

## Key Takeaways

- **Hydra attacks live services, not offline hash dumps** — success/failure depends entirely on network round-trips, making thread count (`-t`) a real-world speed/stealth trade-off, unlike GPU-bound offline cracking.
- **Getting the `http-post-form` string exactly right is the hard part.** The path, field names, and the failure-indicator string (`F=`) must match the target's actual behavior precisely — captured via the browser's network tab — or every attempt will be misclassified as a failure (or worse, a false success).
- **A single, well-chosen username (`-l`) + full wordlist (`-P`)** is the right mode when a valid username is already known (e.g. from prior enumeration); switching to `-L` (list of usernames) turns this into credential spraying across multiple accounts.
- Online brute-forcing is inherently **noisy and detectable** — every attempt is a real authentication request logged by the target, unlike offline hash cracking which leaves no trace on the victim system.

## Mitigation

- Implement **account lockout** and/or exponentially increasing delays after repeated failed login attempts.
- Enforce **rate limiting** per source IP on authentication endpoints (SSH, login forms, APIs alike).
- Deploy **MFA** so a correctly guessed password alone is insufficient for access.
- Use **fail2ban** or equivalent intrusion-prevention tooling to automatically block IPs showing brute-force patterns.
- For SSH specifically: disable password authentication in favor of key-based auth, and/or move the service off the default port with additional access controls (bastion hosts, VPN-only access).
- Monitor and alert on authentication logs for high-volume failed-login patterns consistent with automated brute-force tools.

## Tools Used

- **Hydra (THC-Hydra)** — online brute-force against SSH and HTTP POST login forms
- Browser Developer Tools (Network tab) — capturing exact request structure for the web-form attack

---
*Write-up by Fathy Nasef — Red Team / Penetration Testing practice notes.*
