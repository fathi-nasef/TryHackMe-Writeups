# TryHackMe Write-ups — Red Team / Penetration Testing Notes

Hands-on notes and walkthroughs from labs and practice rooms I've worked through — mostly TryHackMe — written up the way I'd document a real engagement: methodology first, then the technical steps, then what it means defensively.

**Author:** Fathy Nasef — Cybersecurity Engineer | Red Team | Junior Penetration Tester
📎 [LinkedIn](https://www.linkedin.com) · [YouTube](https://www.youtube.com/@fathynasef7777) · [GitHub](https://github.com/fathi-nasef)

---

## How this repo is organized

Each folder is a self-contained write-up: **Overview → Step-by-step walkthrough → Key Takeaways → Mitigation → Tools Used**. The goal isn't just "here's the command that worked" — it's showing the reasoning behind each step and the defensive fix for every offensive technique.

Flags, real target IPs, and any sensitive lab-specific data have been intentionally left out or genericized — these write-ups focus on methodology, not on giving away room answers.

---

## 📂 Index by Category

### 🔎 Reconnaissance & OSINT
| Write-up | Summary |
|---|---|
| [OSINT Custom Wordlist Generation](osint-custom-wordlist-generation) | Building target-specific wordlists/usernames from LinkedIn, PDFs, and social pages |
| [Port Scanning & Service Enumeration](port-scanning-and-service-enumeration) | Nmap full-port scans, banner grabbing, SMB/FTP misconfig checks |
| [Nmap Advanced Scans & Firewall Evasion](nmap-advanced-scans-firewall-evasion) | Null/FIN/Xmas/Maimon scans, decoys, idle scan, fragmentation |
| [Subdomain Enumeration](subdomain-enumeration-techniques) | crt.sh, Google dorking, dnsrecon brute force, Sublist3r |
| [Web Recon & OSINT](web-recon-osint-google-dorking-github-wayback) | Google dorks, GitHub leak hunting, Wayback Machine, S3 buckets |

### 🌐 Web Application Attacks
| Write-up | Summary |
|---|---|
| [Authentication Bypass](authentication-bypass) | Username enumeration, brute force, `$_REQUEST` password-reset hijack |
| [Cross-Site Scripting (XSS)](cross-site-scripting%20%28XSS%29) | Session stealing, keylogging, Blind XSS via support tickets |
| [Cross-Site Request Forgery (CSRF)](Cross-Site%20Request%20Forgery%20%28CSRF%29) | Predictable CSRF tokens → role privilege abuse |
| [File Inclusion (LFI/RFI)](file-inclusion%20%28LFI-RFI%29) | Methodology, 6 filter-bypass scenarios, RFI → RCE |
| [Fingerprinting MERN & Prototype Pollution](fingerprinting-mern-prototype-pollution) | Node.js/Express fingerprinting → admin takeover via `__proto__` |
| [IDOR](insecure-direct-object-reference%20%28IDOR%29) | Encoded/hashed/unpredictable IDs, two-account technique, parameter mining |
| [LAMP Stack & Apache Path Traversal](lamp-stack-fingerprinting-apache-path-traversal) | Fingerprinting → CVE-2021-41773 (Apache 2.4.49 RCE) |
| [Session Management Testing](session-management-testing) | Lifecycle testing: creation, tracking, expiry, termination |
| [SQL Injection — Full Methodology](sql-injection-full-methodology) | Error/Union-based, Blind (Boolean/Time), Out-of-Band |
| [SSRF](server-side-request-forgery%20%28SSRF%29) | Discovery vectors, cloud metadata abuse, deny/allow-list bypasses |
| [XSS Practical — 6-Level Filter Bypass](xss-practical-six-level-filter-bypass) | Context-based payloads + polyglot construction |
| [IIS Attacks](iis-fingerprinting-webdav-shells-misconfigurations) | WebDAV shell upload, tilde enumeration, 7 misconfigs, SYSTEM via Potato |

### 🐧 Linux Privilege Escalation
| Write-up | Summary |
|---|---|
| [Abusing Vulnerable Software](Windows%20Privilege%20Escalation/abusing-vulnerable-software.md) | Druva inSync local RPC LPE |
| [Exploiting Public CVEs](exploiting-public-cve) | General 5-phase methodology (sudo example) |
| [Linux Privilege Escalation Techniques](linux-privilege-escalation-techniques) | Sudo/LD_PRELOAD, SUID, PATH hijacking, capabilities, cron, NFS |
| [Pspy — Process Monitoring](pspy-unprivileged-process-monitoring) | Discovering root cron jobs with no privileges required |

### 🪟 Windows Privilege Escalation
| Write-up | Summary |
|---|---|
| [Windows Service Misconfigurations](windows-service-misconfigurations-privesc) | Insecure permissions, unquoted paths, weak service DACLs |
| [Windows Credential Hunting](windows-credential-hunting-unattend-powershell-history) | Unattend.xml secrets, PowerShell history |
| [Abusing Dangerous Privileges](Windows%20Privilege%20Escalation/Abusing%20Dangerous%20Privileges.md) | SeBackup/SeRestore/SeTakeOwnership/SeImpersonate → SYSTEM |

### 🔑 Password Attacks & Credential Access
| Write-up | Summary |
|---|---|
| [Cracking Passwords](cracking-passwords) | Hash ID, John the Ripper & Hashcat usage |
| [Hydra — Online Brute Force](hydra-online-brute-force) | SSH and HTTP POST form attacks |
| [Cleartext Protocols — Sniffing/MITM](cleartext-protocols-sniffing-mitm-password-attacks) | Protocol/port reference, tooling overview |
| [Wordlists & Attack Strategy](wordlists-and-password-attack-strategy) | Dictionary vs. brute force vs. rules vs. masks — when to use what |

### 💥 Exploitation & Post-Exploitation Tooling
| Write-up | Summary |
|---|---|
| [Metasploit multi/handler](metasploit-multi-handler-payload-delivery) | Generate → deliver (SMB) → catch session workflow |
| [Msfvenom Reference](msfvenom-payload-generation-reference) | Flags, staged vs. stageless, format-by-scenario guide |

### 🧠 Security Design & Concepts (OWASP)
| Write-up | Summary |
|---|---|
| [Insecure Design](insecure-design-owasp-and-ai-era) | OWASP A04 + AI/LLM-era design failures (prompt injection, blind trust) |
| [Web Server Misconfigurations](web-server-misconfigurations-fingerprinting) | Apache, Python HTTP, Node.js, Nginx compared |
| [Software/Data Integrity Failures](software-and-data-integrity-failures) | OWASP A08 — supply chain & unverified trust |

---

## ⚠️ Disclaimer

All techniques documented here were practiced in authorized, isolated lab environments (TryHackMe) for educational purposes. None of this content targets real, production systems. Do not use any of these techniques against systems you don't own or don't have explicit written authorization to test.

---

## 🛠️ Core Toolset Referenced Across This Repo

Nmap · Burp Suite · Hydra · John the Ripper · Hashcat · Metasploit (`msfvenom`, `multi/handler`) · pspy · LinPEAS/LinEnum · WinPEAS · GTFOBins · CeWL · Sublist3r · Gobuster/ffuf · Wireshark

---

*If you have feedback or spot an error in any of these write-ups, feel free to open an issue — always open to learning something new.*
