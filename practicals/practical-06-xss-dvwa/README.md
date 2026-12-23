# Practical 06 — Cross-Site Scripting (XSS) on DVWA

**Aim:** Understand how **Cross-Site Scripting (XSS)** vulnerabilities execute attacker-controlled JavaScript inside a victim's browser using an isolated **DVWA** lab, and learn how to prevent them.

> [!CAUTION]
> Run **DVWA** strictly on `127.0.0.1` or an **isolated host-only VM** — never expose it to campus/public Wi-Fi or the internet.  
> Official sources: [XAMPP](https://www.apachefriends.org/) · [DVWA (`digininja/DVWA`)](https://github.com/digininja/DVWA)

## Reflected vs Stored (Persistent) XSS

> *Note on syllabus journal:* Practical 6 is titled **Persistent (Stored) Cross-Site Scripting**, though the typical lab screenshot demonstrates **XSS (Reflected)** in DVWA. Both should be tested inside your local DVWA instance!

| Type | Where Payload Lives | Example DVWA Module |
|---|---|---|
| **Reflected XSS** | Returned immediately inside HTTP response (URL query / form field) | `XSS (Reflected)` |
| **Stored / Persistent XSS** | Saved in backend database and served to every visitor | `XSS (Stored)` *(e.g. guestbook comments)* |
| **DOM-based XSS** | Executed purely via unsafe client-side JS DOM sinks | `XSS (DOM)` |

## Safe Classroom Test Payload (DVWA — Low Security)
```html
<button onclick="alert('XSS Lab Test')">Click me</button>
```
Compare **Low** → **Medium** → **High** → **Impossible** security levels in DVWA and click **View Source** to see why sanitization and proper encoding stop execution.

## How to Prevent XSS
1. **Context-aware output encoding** (HTML-escape user data before rendering).
2. **Input validation** (strict allowlists for expected formats).
3. **Content Security Policy (CSP)** headers blocking untrusted inline scripts.
4. **Sanitization libraries** (e.g., **DOMPurify**) when rich HTML must be accepted.
5. **Cookie hardening:** Set **`HttpOnly`** so JavaScript cannot read session cookies via `document.cookie`.
6. Use modern frameworks with auto-escaping templates enabled by default (React, Django, Jinja2, Laravel Blade).
