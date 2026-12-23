# Practical 07 — Session Impersonation & Cookie Security

**Aim:** Understand how web sessions rely on cookies/tokens, how intercepting or copying session cookies leads to account impersonation, and how modern web apps defend against it.

> **Authorized Use Only:** Test cookie export/import and request interception **strictly on your own test account or local DVWA lab** — never export or reuse another user's session tokens.

## Core Lab Concepts

1. **Cookie Export / Import (e.g., Firefox Cookie Manager extension):**
   - Inspects cookie attributes (`Name`, `Value`, `Domain`, `Expiry`, `HttpOnly`, `Secure`, `SameSite`).
   - Exporting a session cookie as JSON and importing it into another browser profile demonstrates why **anyone holding a valid session ID can impersonate that session** without knowing the password.
2. **Request Interception / Tampering (e.g., Tamper Data for FF Quantum / Burp Suite / OWASP ZAP):**
   - Intercepts `main_frame` and `xmlhttprequest` HTTP requests to inspect URL, HTTP method (`GET`/`POST`/`PUT`/`PATCH`), headers, and request body before forwarding.

## Session Security Defenses

| Control | What It Prevents |
|---|---|
| **HTTPS / HSTS everywhere** | Token theft via passive network sniffing |
| **`HttpOnly` cookie flag** | JavaScript / XSS reading session cookies |
| **`Secure` cookie flag** | Browser sending cookies over plain HTTP |
| **`SameSite=Lax` or `Strict`** | Cross-Site Request Forgery (CSRF) |
| **Short idle timeouts + logout invalidation** | Stolen cookies remaining usable indefinitely |
| **Session ID rotation on login/privilege change** | Session fixation attacks |
| **MFA & anomaly monitoring** | Account takeover even when a credential or token leaks |
