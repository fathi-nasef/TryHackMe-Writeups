# Windows Credential Hunting — Unattended Installation Files & PowerShell History

**Category:** Privilege Escalation (Windows) — Credential Discovery
**Platform:** TryHackMe

## Overview

Not every Windows privilege-escalation path requires an exploit or a misconfigured permission — frequently, credentials are simply left behind in plaintext by administrative tooling or interactive usage habits. This write-up covers two of the most reliable, zero-exploit credential-hunting locations on a Windows host: **unattended installation files** (leftover from automated OS deployment) and **PowerShell command history** (leftover from interactive admin sessions).

## 1. Unattended Windows Installation Files

Windows supports fully automated ("unattended") installations driven by an answer file (typically `Unattend.xml`) that specifies every setup choice — including, commonly, local administrator credentials needed to complete domain-join or initial configuration steps. These files are frequently left behind on disk after deployment and never cleaned up.

**Common locations to check:**
```
C:\Unattend.xml
C:\Windows\Panther\Unattend.xml
C:\Windows\Panther\Unattend\Unattend.xml
C:\Windows\system32\sysprep.inf
C:\Windows\system32\sysprep\sysprep.xml
```

**What to look for inside these files:**
```xml
<Credentials>
    <Username>Administrator</Username>
    <Domain>thm.local</Domain>
    <Password>MyPassword123</Password>
</Credentials>
```

Credentials embedded this way are stored **in plaintext** (or, in some older configurations, weakly obfuscated via a reversible Base64 encoding of `Password` fields) directly in these answer files — meaning any user with read access to the filesystem location can recover a fully valid, frequently privileged (often local Administrator or domain) account credential with zero cracking or exploitation effort.

## 2. PowerShell Command History

Interactive PowerShell sessions persist a history of every command entered — including any command where credentials were typed directly on the command line (e.g. testing a connection with embedded credentials, or running a script with a plaintext password argument).

**Location and retrieval:**
```cmd
type %userprofile%\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadline\ConsoleHost_history.txt
```

This file is maintained by the `PSReadLine` module (which provides PowerShell's command-line editing and history features) and persists across sessions by default — meaning any command a user has ever typed in an interactive PowerShell session on that profile, including ones containing credentials, remains recoverable indefinitely unless the history file is manually cleared or history logging is explicitly disabled.

## Key Takeaways

- **Both techniques require zero exploitation — only read access to specific, predictable file paths.** This makes them two of the highest-value, lowest-effort checks to run early in any Windows privilege-escalation enumeration pass.
- **Unattended installation files target the deployment process itself**, meaning the credentials they leak are often privileged by design (an admin account needed to complete initial setup) rather than being a regular user's own password.
- **PowerShell history targets human habit, not configuration** — it captures whatever an administrator or user has typed, so its value is unpredictable but can be extremely high if a privileged account's password was ever entered directly on the command line rather than via a secure prompt.
- **Both locations are standard, well-known enumeration targets** included by default in most automated Windows privilege-escalation enumeration scripts (WinPEAS, PowerUp, Seatbelt) — meaning checking them manually is also a good way to understand exactly what those tools are looking for and why.

## Mitigation

- Delete unattended installation answer files (`Unattend.xml`, `sysprep.xml`/`sysprep.inf`) from disk immediately after deployment completes — they serve no purpose post-installation and should never persist on a production system.
- Where unattended deployment is unavoidable, use a deployment/credential-injection method that doesn't require embedding plaintext (or weakly reversible) credentials in a file left on the deployed host (e.g. a secrets-management integration or a one-time-use provisioning credential rotated immediately after setup).
- Disable or regularly clear PowerShell history (`Clear-History`, or disabling `PSReadLine` history persistence) on systems where administrators routinely type sensitive values directly into the console.
- Train administrators to use `Get-Credential`/secure prompts rather than typing passwords directly as plaintext command-line arguments, which also prevents credential exposure via process-listing tools in addition to history files.
- Apply file-system auditing/monitoring on these well-known credential-leak paths to detect read access by non-administrative accounts as an indicator of active enumeration.

## Tools Used

- `type` (native Windows command) — reading file contents for both the unattended install files and PowerShell history
- Manual filesystem path enumeration — no specialized tooling required

---
*Write-up by Fathy Nasef — Red Team / Penetration Testing practice notes.*
