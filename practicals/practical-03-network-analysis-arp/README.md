# Practical 03 — Linux Network Analysis & ARP Poisoning Awareness

**Aim:** Use standard OS network diagnostics to inspect interfaces, reachability, active sockets, and routing paths — and understand how **ARP poisoning (spoofing)** enables Layer-2 Man-in-the-Middle (MITM) attacks.

## Part A — Network Analysis Commands

| Task | Linux / macOS | Windows |
|---|---|---|
| Interface & IP info | `ip addr` / `ifconfig` | `ipconfig /all` |
| Reachability check | `ping -c 4 <host>` | `ping -n 4 <host>` |
| Active connections & ports | `ss -tuln` / `netstat -tuln` | `netstat -ano` |
| Route path tracing | `traceroute <host>` | `tracert <host>` |
| ARP cache inspection | `ip neigh` / `arp -a` | `arp -a` |
| ARP probing (Linux) | `arping -c 5 <gateway>` | — |
| Live bandwidth (Linux) | `iftop` | Resource Monitor |

## Part B — ARP Poisoning / Spoofing Concepts

```mermaid
sequenceDiagram
    participant V as Victim
    participant A as Attacker (MITM)
    participant G as Gateway
    A->>V: Forged ARP Reply ("Gateway IP is at Attacker MAC")
    A->>G: Forged ARP Reply ("Victim IP is at Attacker MAC")
    V->>A: Traffic intended for Gateway
    A->>G: Relays traffic (can inspect/modify cleartext!)
```

- Because ARP is stateless and unauthenticated, hosts overwrite their ARP cache when receiving spoofed replies.
- Legacy cleartext protocols (**HTTP**, **FTP**, **Telnet**, **POP3**) expose credentials immediately during a LAN MITM attack.
- *Syllabus reference tools:* Cain & Abel (discontinued), `arpspoof`, `ettercap` — strictly for **isolated lab networks only**.

## Defenses & Hardening
1. Enable **Dynamic ARP Inspection (DAI)** + **DHCP Snooping** on managed switches.
2. Enforce **HTTPS (TLS 1.3)**, **SSH**, **SFTP**, and **HSTS** everywhere.
3. Monitor for duplicate MAC-to-IP mappings or sudden ARP churn using IDS/ARPWatch.
