# Practicals 06 & 08 — Web Application Security Lab (XAMPP, DVWA & sqlmap)

> [!CAUTION]
> **Critical Safety Warning:** **DVWA (Damn Vulnerable Web Application)** is *intentionally vulnerable*. **Never** run it on a machine connected directly to college/public Wi-Fi or the open internet. Always bind it to `127.0.0.1` or run it inside an **isolated host-only VM**.

## Official Sources
- **XAMPP** *(Apache + MariaDB + PHP local stack)*: https://www.apachefriends.org/ *(use a current supported PHP 8.x release instead of the EOL `7.1.30` installer)*
- **DVWA**: https://github.com/digininja/DVWA *(clone directly or use its official Docker image)*
- **sqlmap**: https://github.com/sqlmapproject/sqlmap *(avoid old `1.4.7` zip snapshots)*

## Safe Local Lab Setup Overview

1. **Recommended (Docker — cleanest & isolated):**
   Follow the official DVWA README (`docker compose up`) bound strictly to `127.0.0.1`.
2. **Classic XAMPP Setup (host-only VM):**
   - Install current XAMPP inside an offline/host-only VM.
   - Clone DVWA into `htdocs/dvwa/`.
   - Copy `config/config.inc.php.dist` → `config/config.inc.php` and configure local DB credentials.
   - Start Apache & MySQL, visit `http://127.0.0.1/dvwa/setup.php`, and click **Create / Reset Database**.
   - **Never leave DVWA running** when finished; shut down Apache/MySQL or revert the VM snapshot.

## Core Web Vulnerabilities & Defenses

| Vulnerability | Risk | Primary Remediation |
|---|---|---|
| **SQL Injection (SQLi)** | Reading/modifying database records, auth bypass | **Parameterized queries / prepared statements**, ORM binding, least-privilege DB user |
| **Cross-Site Scripting (XSS)** | Session hijacking, malicious scripts in browser | Context-aware **output encoding**, strict **Content-Security-Policy (CSP)**, `HttpOnly` cookies |
| **CSRF** | Forcing authenticated users to execute unintended actions | Anti-CSRF synchronizer tokens, `SameSite=Lax/Strict` cookies |
| **Command Injection** | Arbitrary OS command execution on server | Avoid shell invocation; pass argument arrays, strict allowlist validation |
| **Weak Session / Auth** | Credential stuffing, session fixation | Rate limiting, MFA, regenerate session ID on login, strong password hashing |

## Authorized `sqlmap` Concept Check
Keep `sqlmap` strictly pointed at your **local DVWA URL** (`http://127.0.0.1/dvwa/...`) with your own lab session cookie — comparing how DVWA's **Low** security level differs from **High / Impossible** (where prepared statements neutralize the injection).
