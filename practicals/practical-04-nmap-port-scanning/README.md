# Practical 04 — Port Scanning with Nmap

**Aim:** Perform ACK, SYN, FIN, NULL, and XMAS TCP scans using **Nmap / Zenmap** against an authorized target (`scanme.nmap.org`, `127.0.0.1`, or an isolated lab VM) to interpret port states and firewall filtering.

> **Authorized Use Only:** Never scan networks or hosts without permission.

## Setup
- Official download (includes **Npcap**, replacing deprecated `WinPcap 4.1.3`): https://nmap.org/download.html
- Linux: `sudo apt install nmap` | macOS: `brew install nmap`

## Five Core Scan Types

| Scan Type | Command | TCP Flags Sent | How Target Responds |
|---|---|---|---|
| **ACK Scan** | `nmap -sA -T4 -v <target>` | `ACK` | `RST` = **unfiltered**; no response / ICMP unreachable = **filtered** *(maps firewall rules)* |
| **SYN Stealth Scan** | `nmap -sS -T4 -v <target>` | `SYN` | `SYN/ACK` = **open**; `RST` = **closed**; no response = **filtered** |
| **FIN Scan** | `nmap -sF -T4 -v <target>` | `FIN` | `RST` = **closed**; no response = **open\|filtered** *(RFC 793 behavior)* |
| **NULL Scan** | `nmap -sN -T4 -v <target>` | *(none)* | `RST` = **closed**; no response = **open\|filtered** |
| **XMAS Scan** | `nmap -sX -T4 -v <target>` | `FIN + PSH + URG` | `RST` = **closed**; no response = **open\|filtered** |

## Additional Useful Commands

```bash
# Service & version detection
nmap -sV <target>

# Scan specific ports and save report
nmap -p 22,80,443,3306 -sS -sV -oN scan_results.txt <target>

# Safe localhost self-check
nmap 127.0.0.1
```

## Defensive Takeaways
- Close unnecessary listening services and bind internal tools to `127.0.0.1`.
- Use stateful firewalls (default-deny inbound) and allowlist admin ports (`22`, `3389`, `3306`).
- Note that Windows TCP stacks respond differently to FIN/NULL/XMAS scans (often returning `RST` even for open ports).
