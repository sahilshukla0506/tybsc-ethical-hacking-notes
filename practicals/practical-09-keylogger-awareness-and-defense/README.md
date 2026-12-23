# Practical 09 — Keylogger Mechanics, Detection & Defense

> **Intentional Omission:** The raw Windows keylogger script (`p9.py`) from the original archive is **not included** in this public repository. This guide explains the underlying operating-system mechanism conceptually and focuses on **detection and mitigation**.

## How Software Keyloggers Work (Conceptual)

At a high level, a user-mode software keylogger on Windows typically uses **OS event hooks** to observe keystrokes:
1. Registers a low-level keyboard hook via the OS input/windowing API (historically demonstrated in labs using `pyHook` / `pythoncom` / `pywin32` on older Python 3.6).
2. Runs an infinite message pump loop waiting for key-down events.
3. Appends captured characters to a local log file (or exfiltrates them over the network).
4. Often attempts to hide its terminal/console window from the user.

*(Note: Many legacy lab snippets circulating online target EOL **Python 3.6** and contain classic bugs — such as broken boolean checks like `x != 0 or 8`, unescaped file paths like `'c:\output.txt'`, or wrong newline literals `'/n'`.)*

## Indicators of Compromise (IoCs)

- Unknown background scripts or unsigned executables staying resident without a visible window.
- Suspicious entries under Windows **Startup**, **Task Scheduler**, or `HKCU\...\Run` registry keys.
- Unexpected calls to `SetWindowsHookEx` / global input-hook APIs monitored by EDR tools.
- Unexplained files growing on disk with timestamps correlated to user typing.
- Outbound periodic beacons from non-browser processes.

## Detection & Countermeasures

1. **Endpoint Protection / EDR:** Keep Windows Defender (or enterprise EDR) updated with real-time behavior monitoring enabled.
2. **Least Privilege:** Use standard non-administrator accounts for daily work; restrict PowerShell/Python script execution policies in managed environments.
3. **Authentication Hardening:** Use **MFA** and **FIDO2 / WebAuthn passkeys** — phishing-resistant credentials reduce the impact even if a password is captured.
4. **Startup Auditing:** Periodically inspect **Task Manager → Startup**, `Autoruns` (Sysinternals), and scheduled tasks.
5. **Physical & Software Hygiene:** Install software only from trusted official sources, lock workstations when unattended, and use updated OS/browser patches.
