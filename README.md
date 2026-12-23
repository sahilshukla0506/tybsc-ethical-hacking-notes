# Ethical Hacking — Authorized Lab Guides & Study Notes

Clean, **documentation-only** lab guides and defensive study notes for **Ethical Hacking** (T.Y. B.Sc. CS, R. K. Talreja College / University of Mumbai).

> [!CAUTION]
> **Authorized Use Only:** All tools, techniques, and concepts documented in this repository are strictly for **educational use on systems you own or have explicit written permission to test** (such as localhost or an isolated host-only virtual machine lab). Unauthorized scanning, sniffing, exploitation, or keylogging is illegal and unethical.

## Why No Installers or Tool Mirrors Are Included

The original lab archive (`541.93 MB`) contained outdated/EOL Windows `.exe` installers (including `xampp-windows-x64-7.1.30`, which exceeds GitHub's 100 MB per-file limit), old snapshots of public repositories (`DVWA`, `sqlmap`), and a raw Windows keylogger script. Rather than redistributing vulnerable binaries, third-party mirrors, or raw malware code, this repository provides **clean lab guides, official download links, and defensive takeaways**.

## Practicals Index

| # | Topic | Primary Tools | Guide |
|---:|---|---|---|
| 2 | Network Auditing & MITM Concepts *(Cain & Abel)* | Conceptual / Wireshark | [`practical-02-cain-and-abel/`](practicals/practical-02-cain-and-abel/) |
| 4 | Network Discovery & Port Scanning | Nmap, Npcap | [`practical-04-nmap-recon/`](practicals/practical-04-nmap-recon/) |
| 5 | Packet Capture & Traffic Analysis | Wireshark | [`practical-05-wireshark-analysis/`](practicals/practical-05-wireshark-analysis/) |
| 6 & 8 | Web App Security Lab & SQL Injection | XAMPP, DVWA, sqlmap | [`practical-06-08-dvwa-xampp-sqlmap/`](practicals/practical-06-08-dvwa-xampp-sqlmap/) |
| 9 | Keylogger Mechanics, Detection & Defense | Defensive Concepts (Python notes) | [`practical-09-keylogger-awareness-and-defense/`](practicals/practical-09-keylogger-awareness-and-defense/) |

## Official Tool Downloads

Always download current, patched versions directly from official sources — avoid old `.exe` archives from third-party drives:

| Tool | Official Source | Archive Version Found (Avoid — Outdated) |
|---|---|---|
| **Nmap & Npcap** | https://nmap.org/download.html | `nmap-7.70` + `WinPcap 4.1.3` (deprecated) |
| **Wireshark** | https://www.wireshark.org/download.html | `Wireshark 1.10.8` (32-bit) & `4.0.2` |
| **XAMPP** | https://www.apachefriends.org/ | `xampp-windows-x64-7.1.30` (EOL PHP 7.1) |
| **DVWA** | https://github.com/digininja/DVWA | Bundled `DVWA-master.zip` snapshot |
| **sqlmap** | https://github.com/sqlmapproject/sqlmap | `sqlmap 1.4.7` snapshot |
| **Python 3** | https://www.python.org/downloads/ | `python-3.6.0` (EOL) |

## Safe Lab Architecture

```mermaid
flowchart LR
    Host["Host Machine\n(VirtualBox / VMware)"]
    subgraph Isolated["Isolated Host-Only Network (No Internet / No Campus Wi-Fi)"]
        Attacker["Tester VM\n(Kali / Windows / Linux)\nNmap · Wireshark · sqlmap"]
        Target["Target VM\n(XAMPP + DVWA)\n127.0.0.1 / Host-Only IP"]
        Attacker <--> Target
    end
    Host -.-> Isolated
```

## Notes
- Original `PRAC 2 CAIN/` folder was empty (`0` files); the guide covers the underlying concepts and modern defensive equivalents.
- Raw keylogger code (`p9.py`) is intentionally omitted; Practical 9 documents how keyboard-hook monitoring works conceptually and how to detect and defend against it.
