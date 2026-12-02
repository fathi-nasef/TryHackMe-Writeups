# Advanced Nmap Scanning — Firewall/IDS Evasion Techniques

**Category:** Reconnaissance — Advanced Port Scanning & Evasion
**Platform:** TryHackMe

## Overview

Standard SYN/connect scans are easily logged and blocked by modern firewalls and IDS systems. This write-up documents Nmap's less common TCP scan types — which abuse unusual TCP flag combinations to elicit responses while evading some basic filtering/logging — along with spoofing, decoy, fragmentation, and idle-scan techniques used for stealth and attribution avoidance.

## TCP Scan Types

| Scan Type | Command | Mechanism |
|---|---|---|
| **Null Scan** | `sudo nmap -sN 10.129.181.236` | Sends a packet with **no TCP flags set** |
| **FIN Scan** | `sudo nmap -sF 10.129.181.236` | Sends a packet with only the **FIN** flag set |
| **Xmas Scan** | `sudo nmap -sX 10.129.181.236` | Sends a packet with **FIN, PSH, and URG** flags set ("lit up like a Christmas tree") |
| **Maimon Scan** | `sudo nmap -sM 10.129.181.236` | Sends a packet with **FIN/ACK** flags set |
| **ACK Scan** | `sudo nmap -sA 10.129.181.236` | Sends a packet with only the **ACK** flag set — used to map firewall rulesets rather than find open ports directly |
| **Window Scan** | `sudo nmap -sW 10.129.181.236` | Like ACK scan, but additionally inspects the **TCP window size** field in the response to infer open vs. closed |
| **Custom Flag Scan** | `sudo nmap --scanflags URGACKPSHRSTSYNFIN 10.129.181.236` | Lets the operator set an arbitrary, fully custom combination of TCP flags |

### How These Scans Infer Port State

Per RFC 793 behavior (which these scans rely on, and which not all stacks honor consistently — notably Windows often deviates):
- **Null, FIN, and Xmas scans** rely on **closed** ports replying with an RST — an open port, by contrast, is expected to simply **drop** the unusual packet and send no response. Silence is therefore interpreted as "open or filtered."
- **Maimon, ACK, and Window scans** expect a response (typically RST) from **both open and closed ports**, so they're used primarily to determine whether a firewall is **stateful** (filtering based on connection state, not just port) rather than to directly confirm "open" vs. "closed."

Because these scans never complete a full TCP three-way handshake, they historically generated less logging on target systems than a standard `-sT`/`-sS` scan — though modern stateful firewalls and IDS/IPS largely detect and flag them regardless.

## Spoofing & Decoy Techniques

| Technique | Command | Purpose |
|---|---|---|
| **Spoofed Source IP** | `sudo nmap -S SPOOFED_IP 10.129.181.236` | Sends packets appearing to originate from a different source IP (results won't return to the real attacker unless on the same network segment/able to sniff) |
| **Spoofed MAC Address** | `--spoof-mac SPOOFED_MAC` | Masks the attacker's real MAC address on the local network segment |
| **Decoy Scan** | `nmap -D DECOY_IP,ME 10.129.181.236` | Interleaves the real scan with traffic that appears to come from one or more decoy IPs, making the real source harder to isolate from logs |
| **Idle (Zombie) Scan** | `sudo nmap -sI ZOMBIE_IP 10.129.181.236` | Uses a third-party "zombie" host's predictable IP ID sequence to scan a target **without ever sending a packet from the attacker's own IP** — the ultimate attribution-avoidance technique, at the cost of requiring a suitable idle host to abuse |

## Packet Fragmentation

| Option | Effect |
|---|---|
| `-f` | Fragments the IP packet into 8-byte chunks |
| `-ff` | Fragments the IP packet into 16-byte chunks |

Fragmenting packets can slip past simple packet-filtering firewalls/IDS signatures that inspect each fragment independently and fail to reassemble before matching — though most modern security appliances reassemble fragments before inspection, limiting this technique's real-world effectiveness against well-configured defenses.

## Traffic-Shaping Options

| Option | Purpose |
|---|---|
| `--source-port PORT_NUM` | Forces the scan to originate from a specific source port (useful to impersonate "trusted" traffic, e.g. appearing to come from port 53/DNS) |
| `--data-length NUM` | Appends random padding data so packets don't match a signature based on exact packet length |

## Diagnostics & Output Verbosity

| Option | Purpose |
|---|---|
| `--reason` | Shows exactly which packet/response led Nmap to its open/closed/filtered conclusion |
| `-v` | Verbose output |
| `-vv` | Very verbose output |
| `-d` | Debugging output |
| `-dd` | Extended debugging detail |

`--reason` in particular is invaluable when learning or troubleshooting these scan types, since it makes Nmap's inference logic (RST vs. silence vs. ICMP unreachable) explicit rather than just reporting a final verdict.

## Key Takeaways

- **These scan types trade reliability for stealth/evasion potential.** Null/FIN/Xmas scans are inherently less reliable against non-RFC-793-compliant stacks (Windows is a well-known exception that responds to these scans unpredictably), so results need to be sanity-checked against a standard SYN scan when possible.
- **ACK and Window scans answer a different question than most scans** — they're for mapping firewall statefulness, not for directly confirming whether a service is listening.
- **Idle (zombie) scanning is the strongest attribution-avoidance technique on this list**, but depends on finding a suitable idle host with a predictable IP ID sequence — a requirement that's increasingly rare on modern networks using randomized IP IDs.
- **Fragmentation and traffic-shaping options (`-f`, `--data-length`, `--source-port`) are largely legacy evasion techniques** against modern, reassembling, stateful security appliances — still worth knowing, but not to be relied upon as a primary evasion strategy in current environments.
- **`--reason` should be a default habit**, not an afterthought — understanding *why* Nmap reached a conclusion builds the intuition needed to interpret ambiguous or unusual scan results later.

## Mitigation (Defensive Perspective)

- Deploy **stateful firewalls** that track full connection state rather than inspecting packets/flags in isolation, closing off much of the Null/FIN/Xmas/Maimon evasion value.
- Ensure firewalls/IDS **reassemble fragmented packets** before signature matching, to defeat fragmentation-based evasion.
- Use **randomized IP ID sequences** on all hosts (standard on modern OSes) to eliminate suitable "zombie" candidates for idle scanning on the network.
- Monitor for unusual TCP flag combinations and scan patterns (e.g. high volumes of RST-only or no-response packets to sequential ports) as IDS/IPS detection signatures.
- Rate-limit or alert on scanning behavior from a single source regardless of which scan type is used, since determined attackers will rotate techniques to probe for what the defenses miss.

## Tools Used

- **Nmap** — all scan types, spoofing, decoy, idle scan, fragmentation, and diagnostic options covered above

---
*Write-up by Fathy Nasef — Red Team / Penetration Testing practice notes.*
