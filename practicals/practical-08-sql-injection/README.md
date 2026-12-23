# Practical 08 — SQL Injection (SQLi) Attack & Prevention

**Aim:** Understand how improperly concatenated SQL queries allow attackers to bypass logic or extract unauthorized database data using an isolated **DVWA** lab, and how **parameterized queries** completely neutralize SQLi.

> [!CAUTION]
> Practice **SQLi** and tools like **`sqlmap`** strictly against `127.0.0.1` / an isolated **DVWA** VM.  
> Official sources: [DVWA (`digininja/DVWA`)](https://github.com/digininja/DVWA) · [sqlmap (`sqlmapproject/sqlmap`)](https://github.com/sqlmapproject/sqlmap)

## Types of SQL Injection

| Type | Description |
|---|---|
| **Classic (In-Band)** | Directly injects SQL logic into a form field or query parameter |
| **UNION-Based** | Appends a `UNION SELECT` clause to merge extra tables into the displayed output |
| **Blind (Boolean / Time-Based)** | Infers data bit-by-bit from true/false responses or deliberate delays when no output is shown |
| **Error-Based** | Forces verbose database errors to leak schema, table, and column names |
| **Out-of-Band** | Exfiltrates data via secondary channels (e.g., DNS/HTTP requests triggered by the DB) |

## Classroom Demo Queries (DVWA — Low Security)
```sql
-- Tautology: returns all user rows
1' OR '1'='1'#

-- UNION-based extraction: returns usernames & password hashes from DVWA's demo table
' UNION SELECT user, password FROM users; #
```

Compare DVWA's **Impossible** security level using **View Source** — you'll see PDO prepared statements in action!

## Primary Defenses (Remediation)
1. **Parameterized queries / Prepared statements** *(mandatory — separates SQL structure from user data)*:
   ```python
   # SAFE (parameterized)
   cursor.execute("SELECT id, name FROM users WHERE id = %s", (user_id,))
   ```
2. **ORM query builders** without raw string interpolation.
3. **Least-privilege DB accounts** (app user should never have `FILE`, `SUPER`, or `DROP` privileges).
4. **Suppress verbose DB error messages** in production responses.
5. **Web Application Firewall (WAF) & query monitoring** as defense-in-depth (never as a replacement for prepared statements).
