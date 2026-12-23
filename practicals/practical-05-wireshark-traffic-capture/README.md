# Practical 05 — Network Traffic Capture with Wireshark

**Aim:** Capture and inspect live network traffic with **Wireshark**, apply display filters, compare unencrypted **HTTP** form submissions against encrypted **HTTPS/TLS**, and understand **Denial-of-Service (DoS)** availability impacts conceptually.

> **Authorized Use Only:** Capture traffic only on your own interface or an authorized lab network. Never commit raw `.pcap` / `.pcapng` files containing personal data or credentials.

## Setup
- Official download: https://www.wireshark.org/download.html *(avoid old `1.10.8` 32-bit or `4.0.2` installers)*

## Essential Display Filters

| Filter | Description |
|---|---|
| `http` | Unencrypted HTTP requests and responses |
| `tls` | Encrypted HTTPS / TLS handshakes and application data |
| `dns` | DNS queries and responses |
| `icmp` | Ping / ICMP control messages |
| `arp` | ARP resolution frames |
| `ip.addr == 192.168.1.1 && tcp.port == 80` | Combined IP + port filter |

## Lab Walkthrough (HTTP vs HTTPS Comparison)
1. Start capture on your active interface (or loopback for local lab testing).
2. Browse to an authorized test login page over plain **HTTP** (e.g., Acunetix's test site `http://testphp.vulnweb.com` with **dummy** credentials only — never real passwords!).
3. Apply the `http` display filter and select the `POST` packet.
4. Right-click → **Show Packet in New Window** (or **Follow → TCP Stream**) and inspect the `HTML Form URL Encoded` section — notice credentials appear in **cleartext**.
5. Repeat on an **HTTPS** site and filter by `tls` — notice the payload is encrypted and unreadable.

## DoS Awareness Note
The syllabus also notes **Denial-of-Service (DoS)** availability concepts (historically referenced with tools like Nemesy). **Never launch DoS/flood tools against any real network or host.** Study mitigations instead: rate limiting, SYN cookies, upstream DDoS scrubbing/CDNs, and traffic anomaly monitoring.
