# Practical 05 — Packet Capture & Traffic Analysis with Wireshark

> **Authorized Use Only:** Capture traffic only on your own interface or an authorized, isolated lab network.

## Setup
- Official download: https://www.wireshark.org/download.html *(includes Npcap on Windows; replaces legacy `Wireshark 1.10.8` 32-bit and `4.0.2` installers)*
- Linux: `sudo apt install wireshark` (add your user to the `wireshark` group to avoid running the GUI as root).

## Useful Display Filters

| Filter | What It Shows |
|---|---|
| `icmp` | Ping / ICMP echo requests & replies |
| `arp` | Address Resolution Protocol requests & replies |
| `dns` | DNS queries and responses |
| `http` | Unencrypted HTTP traffic |
| `tls` | Encrypted HTTPS / TLS handshakes & records |
| `tcp.port == 80` | All TCP traffic on port 80 |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Initial TCP SYN connection attempts |
| `ip.addr == 127.0.0.1` | Traffic to/from localhost |

## Recommended Lab Exercise
1. Start a capture on your loopback (`lo` / Npcap Loopback) or host-only lab adapter.
2. Observe a **TCP 3-way handshake** (`SYN` → `SYN-ACK` → `ACK`).
3. Compare inspecting a local **HTTP** request (headers & body visible in plaintext) versus an **HTTPS (TLS)** request (application payload encrypted).
4. **Right-click → Follow → TCP Stream** to see why unencrypted protocols expose credentials and session cookies.
5. Stop the capture and note why you should **never commit raw `.pcap` / `.pcapng` files** containing real user data or passwords to GitHub.
