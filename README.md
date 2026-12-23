# Ethical Hacking — Authorized Lab Guides & Study Notes (T.Y. B.Sc. CS, Sem VI)

Clean, authorized **lab guides**, defensive study notes, and companion write-ups covering all **9 practicals** for **Ethical Hacking** at **Seva Sadan's R. K. Talreja College of Arts, Science & Commerce** (University of Mumbai).

> [!CAUTION]
> **Authorized Use Only:** All tools, techniques, and concepts documented here are strictly for **educational use on systems you own or have explicit written permission to test** (such as `127.0.0.1`, `scanme.nmap.org`, or an isolated host-only VM lab). Unauthorized scanning, sniffing, exploitation, session hijacking, or keylogging is illegal and unethical.

## Repository Structure

| Path | Description |
|---|---|
| [`notes/ethical-hacking-writeups.pdf`](notes/ethical-hacking-writeups.pdf) | 14-page theory & defensive write-up covering Practicals 1–9 |
| [`notes/ethical-hacking-practical-journal.pdf`](notes/ethical-hacking-practical-journal.pdf) | 30-page R. K. Talreja College Sem VI practical journal with screenshots (Practicals 1–9, educational reference) |
| [`practicals/`](practicals/) | Dedicated folders (`practical-01`..`09`) with authorized lab steps, commands, tool links, and remediation checklists |

## Complete Practicals Index (Practicals 1–9)

| # | Practical | Tools / Concepts | Guide |
|---:|---|---|---|
| 1 | Google & WHOIS Reconnaissance (OSINT) | Search operators, `whois`, DNS records | [`practical-01-google-whois-recon/`](practicals/practical-01-google-whois-recon/) |
| 2 | Password Encryption & Auditing | CrypTool (RC4, AES, SHA-256, RSA), Cain & Abel concepts | [`practical-02-password-encryption-cracking/`](practicals/practical-02-password-encryption-cracking/) |
| 3 | Linux Network Analysis & ARP Poisoning | `ifconfig`/`ipconfig`, `ping`, `netstat`/`ss`, `traceroute`, ARP MITM defense | [`practical-03-network-analysis-arp/`](practicals/practical-03-network-analysis-arp/) |
| 4 | Port Scanning with Nmap | ACK (`-sA`), SYN (`-sS`), FIN (`-sF`), NULL (`-sN`), XMAS (`-sX`) | [`practical-04-nmap-port-scanning/`](practicals/practical-04-nmap-port-scanning/) |
| 5 | Network Traffic Capture with Wireshark | Capture/display filters, HTTP cleartext vs HTTPS/TLS, DoS awareness | [`practical-05-wireshark-traffic-capture/`](practicals/practical-05-wireshark-traffic-capture/) |
| 6 | Cross-Site Scripting (XSS) | DVWA XSS (Reflected vs Stored/Persistent), CSP & encoding defenses | [`practical-06-xss-dvwa/`](practicals/practical-06-xss-dvwa/) |
| 7 | Session Impersonation & Cookie Security | Firefox Cookie Manager / Tamper Data concepts, `HttpOnly`/`Secure`/`SameSite` | [`practical-07-session-impersonation/`](practicals/practical-07-session-impersonation/) |
| 8 | SQL Injection (SQLi) | DVWA, SQLi types, `sqlmap` overview, parameterized-query defense | [`practical-08-sql-injection/`](practicals/practical-08-sql-injection/) |
| 9 | Keylogger Mechanics, Detection & Defense | OS keyboard-hook concepts, IoCs, EDR/MFA mitigations *(no raw malware code)* | [`practical-09-keylogger-awareness-and-defense/`](practicals/practical-09-keylogger-awareness-and-defense/) |

## Official Tool Downloads

Avoid redistributing legacy `.exe` archives (old XAMPP 7.1, Wireshark 1.10.8, Nmap 7.70, WinPcap 4.1.3, EOL Python 3.6). Download current patched releases directly:

| Tool | Official Source |
|---|---|
| **CrypTool** | https://www.cryptool.org/ |
| **Nmap & Npcap** | https://nmap.org/download.html |
| **Wireshark** | https://www.wireshark.org/download.html |
| **XAMPP** | https://www.apachefriends.org/ |
| **DVWA** | https://github.com/digininja/DVWA |
| **sqlmap** | https://github.com/sqlmapproject/sqlmap |
| **Python 3** | https://www.python.org/downloads/ |

## Safe Lab Architecture

```mermaid
flowchart LR
    Host["Host Machine\n(VirtualBox / VMware)"]
    subgraph Isolated["Isolated Host-Only Network (No Internet / No Campus Wi-Fi)"]
        Attacker["Tester VM\nNmap · Wireshark · sqlmap"]
        Target["Target VM\nXAMPP + DVWA (127.0.0.1 / Host-Only)"]
        Attacker <--> Target
    end
    Host -.-> Isolated
```

## Notes
- Raw `.exe` installers and mirrored third-party repos (`DVWA`, `sqlmap`) are intentionally **excluded**.
- Standalone raw keylogger `.py` scripts are omitted; Practical 9 focuses on conceptual awareness and defenses, while the reference journal PDF is included for academic study.
