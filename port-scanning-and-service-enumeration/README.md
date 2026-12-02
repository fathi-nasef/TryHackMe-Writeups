# Port Scanning & Service Enumeration — Nmap, Banner Grabbing & Misconfiguration Checks

**Category:** Reconnaissance / Network Enumeration
**Platform:** TryHackMe

## Overview

Thorough enumeration is the foundation every later exploitation step depends on. This write-up covers a full-port Nmap scan with service/version detection, manual banner grabbing, vulnerability scanner/directory-brute-force tooling, and a set of practical checks for default credentials and common SMB/FTP misconfigurations.

## 1. Port Scanning with Nmap

```bash
nmap -sV -sC -p- 10.130.154.76 -oN scan_results
```

| Flag | Meaning |
|---|---|
| `-sV` | Service/version detection on open ports |
| `-sC` | Run Nmap's default script set against detected services |
| `-p-` | Scan all 65,535 ports (not just the default top 1000) |
| `-oN scan_results` | Save normal-format output to a file for later reference |

Scanning **all** ports (`-p-`) matters — many CTF/engagement-relevant services run on non-standard high ports that a default top-1000 scan would miss entirely.

## 2. Banner Grabbing

```bash
nc 10.130.154.76 22
```

Connecting directly with `nc` (Netcat) to a service port often returns a service banner (software name and version) immediately on connection — useful for manual confirmation or for services where Nmap's `-sV` output is ambiguous or blocked.

## 3. Vulnerability Scanners & Directory Brute-Forcing

Following initial port/service discovery, broader automated scanning helps surface known vulnerabilities and hidden web content:

- **OpenVAS / Nessus** — full vulnerability scanners that check discovered services against databases of known CVEs and misconfigurations.
- **Nikto** — web-server specific vulnerability scanner (outdated software, dangerous files, misconfigurations).
- **Gobuster** — directory/file brute-forcing against discovered web services to uncover hidden paths not linked from the UI.

## 4. Default & Weak Credential Testing

If default credentials have been changed but a service still permits remote authentication attempts, a short targeted wordlist attack is a reasonable next step:

```bash
hydra -l admin -P /usr/share/wordlists/rockyou.txt ssh://10.128.187.89
```

(See the dedicated Hydra write-up for a full breakdown of online brute-force technique and flags.)

## 5. SMB Misconfigurations

**Anonymous/null-session share listing:**
```bash
smbclient -L //10.128.187.89 -N
```
`-L` lists available shares on the target; `-N` suppresses the password prompt, attempting a null session. A successful listing without credentials indicates the SMB service allows anonymous enumeration — itself an information-disclosure risk, and often a stepping stone to further access if any listed share is also readable/writable anonymously.

**Checking SMB signing status:**
```bash
nmap --script smb2-security-mode -p 445 10.128.187.89
```
If SMB signing is reported as **optional** (rather than required), the service is potentially exposed to **SMB relay attacks**, where captured or coerced NTLM authentication from one host can be relayed to authenticate against this target without ever cracking the password.

## 6. FTP Misconfigurations — Anonymous/Null Session Access

```bash
ftp 10.128.187.89
Name: anonymous
```

Many FTP servers are left configured to accept the `anonymous` username (often with a blank or email-address password) for read — or worse, write — access. Successfully logging in this way with no valid credentials confirms a null-session misconfiguration, potentially exposing sensitive files or, if write access is also permitted, a path to uploading a web shell on a co-hosted service.

## Key Takeaways

- **A full-port scan (`-p-`) should be standard practice**, not an afterthought — services on unusual ports are routinely missed by default Nmap profiles and are often exactly where the interesting attack surface lives.
- **Automated scanners (OpenVAS/Nessus/Nikto) and manual banner grabbing are complementary, not redundant** — automated tools catch known-CVE matches at scale, while manual banner grabs catch services or versions the scanner's signature database doesn't recognize.
- **"Optional" SMB signing and anonymous FTP/SMB access are two of the most common, highest-value low-hanging-fruit findings** in internal network assessments — both require essentially zero exploitation skill to identify, yet routinely lead to significant follow-on access.
- **Credential testing should be targeted and informed by context** (default creds for identified software, small curated lists) before escalating to full wordlist brute-force, to stay efficient and reduce lockout/detection risk.

## Mitigation

- Restrict port exposure to only what's operationally necessary; firewall off anything not explicitly required to be internet- or network-facing.
- Disable anonymous/null-session access on SMB and FTP services; require authentication for all share/file access.
- Enforce SMB signing as **required**, not optional, to close off relay-attack paths.
- Change default credentials on all services immediately post-deployment, and enforce strong password policies / MFA where the service supports it.
- Patch services flagged by vulnerability scanners promptly, and periodically re-scan to confirm closure of previously identified issues.
- Monitor for anomalous full-port-range scanning activity and directory brute-force patterns (high-volume 404s from a single source) at the network/WAF layer.

## Tools Used

- `nmap` — port scanning, service/version detection, NSE scripts (`smb2-security-mode`)
- `nc` (Netcat) — manual banner grabbing
- OpenVAS, Nessus, Nikto — vulnerability scanning
- `gobuster` — web directory/file brute-forcing
- `hydra` — credential testing
- `smbclient`, `ftp` — manual SMB/FTP misconfiguration checks

---
*Write-up by Fathy Nasef — Red Team / Penetration Testing practice notes.*
