# Practical 01 — Google & WHOIS Reconnaissance (OSINT)

**Aim:** Use passive Open-Source Intelligence (OSINT) techniques — Google advanced search operators and WHOIS/DNS lookups — to gather publicly available domain registration and infrastructure information.

## 1. Google Search Operators (Passive Recon)

| Operator | Purpose | Example |
|---|---|---|
| `"..."` | Exact phrase match | `"example.com" security policy` |
| `site:` | Restrict results to a domain | `site:example.com` |
| `filetype:` | Find specific file types | `site:example.com filetype:pdf` |
| `intitle:` | Keyword in page title | `site:example.com intitle:login` |
| `inurl:` | Keyword in URL path | `site:example.com inurl:admin` |

> **Ethics Note:** "Google dorking" should only be used to audit **your own organization's** public exposure (e.g., checking for accidentally indexed backups or config files).

## 2. WHOIS & DNS Reconnaissance

- **Web tools:** [who.is](https://who.is/), [ICANN Lookup](https://lookup.icann.org/), [DomainTools](https://www.domaintools.com/)
- **CLI (macOS/Linux):**
  ```bash
  whois example.com
  nslookup example.com
  dig example.com ANY +short
  ```
- **What you learn:**
  - Registrar name, status flags (e.g., `clientTransferProhibited`), registration & expiry dates.
  - Authoritative nameservers (`NS`), mail servers (`MX`), address records (`A`/`AAAA`), and start of authority (`SOA`).
- **Limitations:** WHOIS privacy protection masks personal contact info (especially under GDPR), and third-party records may be stale.
