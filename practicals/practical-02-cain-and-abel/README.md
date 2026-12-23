# Practical 02 — Network Auditing & MITM Concepts (Cain & Abel)

> **Source Note:** The original `PRAC 2 CAIN/` folder in the lab archive was empty (`0` files). Cain & Abel itself is **discontinued** and frequently flagged by antivirus software, so this guide summarizes the core academic concepts and modern defensive controls.

## Core Concepts Covered

1. **ARP Spoofing / Poisoning (Layer 2 MITM):**
   - ARP lacks built-in authentication, so an attacker on the same LAN can send forged ARP replies associating their MAC address with the default gateway's IP.
   - Traffic between victim and gateway then flows through the attacker's host before being forwarded.
2. **Cleartext Credential Exposure:**
   - Legacy unencrypted protocols (HTTP, FTP, Telnet, POP3) transmit credentials in plaintext and are trivially readable on a local segment.
3. **Offline Password Auditing:**
   - Demonstrating why weak passwords and unsalted legacy hashes (LM, NTLM, MD5, SHA-1) can be cracked quickly with dictionary or rainbow-table lookups.

## Modern Lab Alternatives (Authorized Environments Only)
- Inspect ARP & cleartext vs encrypted traffic passively with **[Wireshark](../practical-05-wireshark-analysis/)**.
- Audit password policy strength conceptually using modern hashing benchmarks (e.g., comparing MD5 vs **bcrypt / Argon2**).

## Defenses & Hardening
- **Dynamic ARP Inspection (DAI)** + **DHCP Snooping** on managed switches.
- **Static ARP entries** on critical infrastructure hosts where feasible.
- **End-to-end encryption:** Replace Telnet/FTP/HTTP with **SSH, SFTP, and HTTPS (TLS 1.3)**.
- **Strong password storage:** Use salted, slow key-derivation functions (**Argon2id**, **bcrypt**, **scrypt**) plus **MFA / passkeys**.
