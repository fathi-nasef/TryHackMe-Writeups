# Abusing Vulnerable Software — Windows Privilege Escalation

**Category:** Privilege Escalation (Windows)
**Technique:** Local Privilege Escalation via an unpatched third-party service (Druva inSync 6.6.3)
**Platform:** *(add platform/room name here, e.g. TryHackMe – Windows PrivEsc)*

## Overview

Modern Windows environments often run third-party agents and backup/management software that is installed with SYSTEM-level privileges but exposes a local, unauthenticated service to any user on the box. This write-up documents how an outdated version of **Druva inSync (6.6.3)** can be abused to escalate from a low-privileged user to `NT AUTHORITY\SYSTEM`, by exploiting a local RPC listener that fails to properly validate the commands it is asked to run.

## 1. Enumeration — Finding Unpatched Software

The first step in any Windows PrivEsc engagement is building an inventory of installed software and checking versions against known CVEs / public exploits.

```cmd
wmic product get name,version,vendor
```

This single command lists every installed product along with its vendor and version, which is enough to spot outdated or niche software that might not be covered by routine patching — in this case, **Druva inSync 6.6.3**.

> **Note:** `wmic` is deprecated on newer Windows builds (10/11, Server 2022+). Where it's unavailable, `Get-WmiObject -Class Win32_Product` or `Get-ItemProperty HKLM:\Software\...\Uninstall\*` in PowerShell are the modern equivalents.

## 2. Exploitation — Druva inSync 6.6.3 Local Privilege Escalation

Druva inSync runs a local RPC server on **port 6064**. A known vulnerability (path traversal in how the service handles file/command arguments) allows a local, unprivileged user to send it a crafted request that gets executed with the service's own privileges — SYSTEM.

**Steps:**

1. **Locate the exploit script** on the target (pre-staged for the lab at `C:\tools\Druva_inSync_exploit.txt`, but publicly available PoCs exist for this CVE as well).

2. **Modify the payload** to create a new local administrator instead of just proving code execution:

   ```powershell
   $cmd = "net user pwnd SimplePass123 /add & net localgroup administrators pwnd /add"
   ```

3. **Execute the script.** It connects to `127.0.0.1:6064`, abuses the path-traversal flaw to bypass the service's filtering, and runs the command above as SYSTEM — creating a new local admin account (`pwnd`) in the process.

## 3. Verification

Confirm the new account actually landed in the local Administrators group:

```cmd
net user pwnd
```

Look for `Administrators` under **Local Group Memberships** in the output.

From there, open a new command prompt authenticated as `pwnd` (now a local admin) and confirm full SYSTEM-level file access, e.g.:

```cmd
type C:\Users\Administrator\Desktop\flag.txt
```

*(Flag contents omitted — this write-up focuses on methodology, not the specific lab answer.)*

## Key Takeaways

- **Attack surface isn't just the OS.** Third-party agents (backup tools, EDR agents, update services) frequently run as SYSTEM and listen on local ports — they deserve the same scrutiny as the OS itself during privilege-escalation enumeration.
- **`wmic product get`** (or its modern PowerShell equivalents) is a fast, low-noise first step to fingerprint exploitable software versions.
- **Local RPC/IPC services should authenticate and validate input strictly**, even when "local only" — a local low-privileged user is still an untrusted principal relative to a SYSTEM-level service.

## Mitigation

- Patch Druva inSync to a version beyond 6.6.3 (vendor advisory / CVE fix).
- Bind local management RPC interfaces to require authentication, not just network locality.
- Apply the principle of least privilege to third-party agents where the vendor allows a non-SYSTEM service account.
- Monitor for unexpected local admin-group membership changes (`net localgroup administrators`) as a detection signal.

## Tools Used

- `wmic` — software inventory enumeration
- PowerShell — payload delivery/execution
- Druva inSync 6.6.3 LPE exploit (path traversal → local RPC on port 6064)

---
*Write-up by Fathy Nasef — Red Team / Penetration Testing practice notes.*
