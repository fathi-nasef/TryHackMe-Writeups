# Cleartext Protocols — Sniffing, MITM & Password Attacks

**Category:** Network Security — Protocol-Level Attacks & Defense
**Platform:** TryHackMe

## Overview

Three attack classes — **sniffing**, **man-in-the-middle (MITM)**, and **password attacks** — form the foundation that more advanced network/penetration-testing techniques build on. This write-up summarizes the common thread across all three (cleartext protocols are inherently insecure), the modern contexts where cleartext protocols still survive in practice, and a practical reference for identifying and attacking them, alongside the defensive checklist for securing against them.

## Core Theme — Cleartext Protocols Are Inherently Insecure

Any protocol that transmits data without encryption is vulnerable to **sniffing** (passive interception of data in transit) and **MITM** (active interception/modification of traffic between two parties). The fix in every case is the same: move to the encrypted equivalent protocol.

| Insecure (Cleartext) | Secure Replacement |
|---|---|
| HTTP | HTTPS |
| Telnet | SSH |
| FTP | SFTP or FTPS |
| IMAP / POP3 / SMTP | IMAPS / POP3S / SMTPS |

**Password attacks remain a weak point even over encrypted channels** — TLS protects data in transit, but does nothing against weak, reused, or brute-forceable passwords. Defenses here are independent of transport encryption: strong password policies, account lockout, rate limiting, and MFA — or, better still, **passwordless authentication** via passkeys or certificate-based auth, which removes the guessable-secret attack surface entirely.

## The Modern Landscape — Where Cleartext Still Survives

Despite most internet-facing services defaulting to TLS today, cleartext protocols are still regularly found in:

- **Legacy systems** that have never been updated.
- **Internal corporate networks** where encryption was never implemented (often under the false assumption that "internal" means "trusted").
- **IoT devices and embedded systems** with limited compute/storage capability for TLS.
- **Misconfigured services** where TLS is technically available but not enforced (no redirect, no HSTS).
- **Development and testing environments**, where encryption is skipped "temporarily" and never revisited.

Identifying these weaknesses and demonstrating real impact is core penetration-testing value; ensuring every service enforces encryption and strong authentication is the corresponding defensive baseline.

## Protocol & Port Reference

| Protocol | TCP Port | Application | Data Security |
|---|---|---|---|
| FTP | 21 | File Transfer | Cleartext |
| FTPS | 990 | File Transfer | Encrypted (implicit TLS) |
| HTTP | 80 | Web | Cleartext |
| HTTPS | 443 | Web | Encrypted (implicit TLS) |
| IMAP | 143 | Email (MDA) | Cleartext |
| IMAPS | 993 | Email (MDA) | Encrypted (implicit TLS) |
| POP3 | 110 | Email (MDA) | Cleartext |
| POP3S | 995 | Email (MDA) | Encrypted (implicit TLS) |
| SFTP | 22 | File Transfer | Encrypted (SSH) |
| SMTP | 25 | Email (MTA) | Cleartext |
| SMTP Submission | 587 | Email (MTA, client submission) | STARTTLS* |
| SMTPS | 465 | Email (MTA) | Encrypted (implicit TLS) |
| SSH | 22 | Remote Access / File Transfer | Encrypted |
| Telnet | 23 | Remote Access | Cleartext |

*`STARTTLS` starts the connection unencrypted on the standard port, then upgrades to TLS once the client issues the `STARTTLS` command — unlike **implicit TLS**, where encryption begins immediately on connection. STARTTLS is most common on port 587 (email submission) but can also appear on 25, 110, and 143.

## Hydra Quick Reference (Password Attacks)

| Option | Meaning |
|---|---|
| `-l username` | Single login name |
| `-L users.txt` | File containing multiple usernames |
| `-p password` | Single password to try |
| `-P wordlist.txt` | Password wordlist file |
| `server service` | Target server address and service module |
| `-s PORT` | Non-default service port |
| `-V` / `-vV` | Show each username/password combination as it's tried |
| `-t n` | Number of parallel threads |
| `-w n` | Wait time (seconds) between connection attempts |
| `-f` | Stop after the first valid credential is found |
| `-d` | Debugging output, if `-v` isn't sufficiently informative |

## Complementary Tooling

| Tool | Purpose |
|---|---|
| Wireshark / tcpdump | Packet capture and analysis — the core tool for sniffing-attack demonstration |
| Bettercap | MITM attacks, ARP spoofing, network reconnaissance |
| mitmproxy | Interactive HTTPS proxy for inspecting/modifying traffic |
| testssl.sh | TLS/SSL configuration and vulnerability testing |
| Nmap | Port scanning, service detection, NSE scripting |
| CrackMapExec / NetExec | Password spraying and lateral movement in Windows environments |
| Hashcat / John the Ripper | Offline hash cracking |
| Burp Suite | Web application security testing |

## Key Takeaways

- **The same root cause (lack of encryption) underlies both sniffing and MITM attacks** — they differ mainly in whether the attacker is passively observing or actively intercepting/modifying traffic, not in the vulnerability being exploited.
- **"Internal network" is not synonymous with "safe to leave cleartext."** A disproportionate number of real-world cleartext findings come from internal services, precisely because the perceived trust boundary led teams to skip encryption.
- **STARTTLS vs. implicit TLS matters practically** — a service on port 587/25/110/143 may start in cleartext and only upgrade mid-connection, meaning scans or captures that stop at the initial handshake can miss whether encryption was actually negotiated.
- **Password attacks are a layer independent of transport security** — encrypting a channel doesn't make a weak or reused password any harder to guess once the attacker has a valid interaction point; MFA and passwordless approaches address this layer directly.
- **This room's content is explicitly foundational** — these three attack classes recur as building blocks inside more advanced techniques (lateral movement, credential relay, session hijacking) covered elsewhere.

## Defensive Checklist

- All services use **TLS 1.2 or 1.3** with strong cipher suites.
- Cleartext protocols (Telnet, FTP, HTTP) are **disabled or restricted** to isolated/management-only networks.
- SSH uses **key-based authentication** with password authentication disabled.
- Strong password policies are enforced, including **breached-password detection**.
- Account lockout or rate limiting is implemented on **all** authentication endpoints.
- **MFA** is enabled for sensitive systems.
- **Network segmentation** limits the blast radius of successful sniffing.
- **Certificate validation** is properly implemented to prevent MITM via spoofed/invalid certs.
- **HSTS** is enabled on web applications to prevent SSL-stripping downgrade attacks.
- Logging and monitoring are in place to detect authentication anomalies (repeated failures, impossible-travel logins, etc.).

## Tools Used

- Wireshark / tcpdump, Bettercap, mitmproxy, testssl.sh, Nmap, Hydra, CrackMapExec/NetExec, Hashcat/John the Ripper, Burp Suite (see reference tables above)

---
*Write-up by Fathy Nasef — Red Team / Penetration Testing practice notes.*
