# Pspy — Unprivileged Process Monitoring for Privilege Escalation Discovery

**Category:** Privilege Escalation (Linux) — Process Monitoring / Cron Discovery
**Platform:** TryHackMe
**Tool:** pspy (pspy64)

## Overview

Many Linux privilege-escalation paths — especially cron jobs and scheduled scripts — are invisible to a standard enumeration pass simply because `ps`/`top` only show processes at the exact moment the command runs, and unprivileged users often can't even list another user's scheduled tasks. **pspy** solves this by monitoring process creation **in real time without requiring root**, using Linux's `/proc` filesystem rather than privileged APIs — making it possible to literally watch what root does on a system over time, including commands a user would otherwise have no visibility into at all.

## 1. Running pspy

```bash
./pspy64
```

Once running, pspy continuously prints every new process creation event system-wide, including the full command line and the executing user/UID — regardless of whether the current (unprivileged) user would normally have permission to see that process's details.

## 2. Discovering the Target Behavior

Watching the live pspy output reveals that **root (UID=0)** is periodically:
- Running a script located in `/root/` — a directory not normally accessible to low-privileged users, so its *contents* are usually opaque, but pspy still reveals that it is being *executed* and by whom.
- Running `/bin/bash /usr/local/bin/rm-tmp.sh` — a second script, this one sitting in a world-readable path.

## 3. Inspecting the Writable Script

```bash
john@privesc:~$ ls -la /usr/local/bin/rm-tmp.sh
-rwxrwxrwx 1 root root 57 Jan 20 10:27 /usr/local/bin/rm-tmp.sh
```

The permission bits `-rwxrwxrwx` are the critical finding: this script is **owned by root but writable by everyone** (world-writable, mode `777`). Combined with the pspy observation that root executes it periodically (almost certainly via a cron job not otherwise visible to this user), this is a textbook privilege-escalation primitive.

```bash
john@privesc:~$ cat /usr/local/bin/rm-tmp.sh
#!/bin/bash
rm -r /tmp/*
```

The script's legitimate purpose is simple temp-directory cleanup — but since it's world-writable, nothing stops a low-privileged user from replacing its contents entirely.

## 4. Weaponizing the Script

Because root executes this exact file on its existing schedule, any content written into it will run **as root** the next time the scheduler fires — no need to know when or how it's triggered; pspy already confirmed root runs it periodically.

**Payload — overwrite the script to both preserve its original function (avoiding suspicion/breakage) and add a privilege-escalation action:**
```bash
#!/bin/bash
rm -r /tmp/*
echo "root:newpass" | chpasswd
```

`chpasswd` reads `username:password` pairs from standard input and sets the corresponding account's password directly — here, resetting `root`'s password to a known value (`newpass`), chosen by the attacker, the next time root's scheduler runs this script.

**Result:** on the script's next scheduled execution, the attacker-controlled line runs with root's privileges, and the root password is now known — enabling a direct `su root` (or SSH login as root, depending on configuration) with full administrative access.

## Key Takeaways

- **pspy closes a major enumeration blind spot**: cron jobs, scheduled tasks, and any process root runs that a low-privileged user can't otherwise observe (via `ps`, `/etc/crontab` permissions, etc.) become fully visible in real time, with zero elevated privileges required to run the tool itself.
- **A world-writable file executed by a higher-privileged account is one of the most direct and reliable privilege-escalation primitives in Linux** — permission bits (`rwxrwxrwx`) are the single detail to always check on any script discovered via pspy, process listings, or cron enumeration.
- **Preserving the script's original behavior while appending the payload is good tradecraft** — a script that silently stops performing its expected cleanup function (here, `rm -r /tmp/*`) risks drawing attention or breaking something else that depends on it running correctly.
- **This technique requires no exploit code, no compilation, and no local vulnerability** — it's a pure misconfiguration (incorrect file permissions) that pspy simply makes discoverable by revealing *who* runs the file and *how often*.

## Mitigation

- Apply strict, minimal permissions to any script executed by cron or by a privileged account — scripts run as root should never be writable by non-root users (`chmod` should exclude group/other write access at minimum, ideally `700` owned by root).
- Regularly audit cron jobs and scheduled scripts (`/etc/crontab`, `/etc/cron.d/`, `/etc/cron.*/`, user crontabs) for scripts with overly permissive ownership/permissions.
- Treat `/proc`-visible process execution as inherently observable by any local user — don't rely on "a low-privileged user won't know this runs" as a security control; assume any scheduled privileged action will eventually be discovered.
- Use file-integrity monitoring (e.g. AIDE, auditd watches) on scripts executed by privileged scheduled tasks, to detect unauthorized modification before it's exploited.
- Apply least privilege to scheduled tasks generally — if a cleanup script doesn't need root to delete files in `/tmp`, run it as a dedicated low-privilege service account instead.

## Tools Used

- **pspy (pspy64)** — unprivileged, real-time process-creation monitoring
- Standard Linux utilities (`ls -la`, `cat`) — permission inspection and script content review
- `chpasswd` — payload used to reset the root password once write access to the privileged script was confirmed

---
*Write-up by Fathy Nasef — Red Team / Penetration Testing practice notes.*
