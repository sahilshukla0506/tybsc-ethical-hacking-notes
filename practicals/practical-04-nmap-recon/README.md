# Practical 04 — Network Discovery & Port Scanning with Nmap

> **Authorized Use Only:** Scan **only** `127.0.0.1`, your own devices, or target VMs inside an isolated lab network.

## Setup
- Download the latest **Nmap** (which bundles **Npcap**, replacing the deprecated `WinPcap 4.1.3`): https://nmap.org/download.html
- Linux (Debian/Ubuntu): `sudo apt install nmap`
- macOS (Homebrew): `brew install nmap`

## Essential Lab Commands

```bash
# 1. Verify installation
nmap --version

# 2. Scan localhost (safe self-check)
nmap 127.0.0.1

# 3. Host discovery (ping sweep on an isolated lab subnet)
nmap -sn 192.168.56.0/24

# 4. TCP SYN scan + service/version detection on a lab VM
nmap -sS -sV <LAB_VM_IP>

# 5. Scan specific ports
nmap -p 22,80,443,3306 <LAB_VM_IP>

# 6. Save scan output in normal format
nmap -sV -oN lab_scan.txt <LAB_VM_IP>
```

## Common Port States

| State | Meaning |
|---|---|
| `open` | Application is actively accepting connections on this port |
| `closed` | Host is reachable, but no service is listening |
| `filtered` | A firewall or packet filter is blocking Nmap from probing the port |

## Defensive Takeaways
- Close or bind unused services to `127.0.0.1` instead of `0.0.0.0`.
- Restrict administrative ports (SSH `22`, RDP `3389`, DB `3306`) using host/network firewalls and VPNs.
- Monitor for unexpected port sweeps using IDS/IPS (e.g., Suricata / Snort).
