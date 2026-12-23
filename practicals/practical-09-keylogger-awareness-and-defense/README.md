# Practical 09 — Keylogger Mechanics, Detection & Defense

> **Intentional Omission:** Raw keylogger scripts (both legacy `pyHook`/`win32api` and `pynput` snippets) are **intentionally excluded** from this public repository. This guide explains the conceptual design and focuses on **detection and mitigation**.

## How Software Keyloggers Work (Conceptual)

Software keyloggers typically operate through three simple components:
1. **OS Input Hook / Event Listener:** Registers a keyboard listener (e.g., Windows `SetWindowsHookEx` or cross-platform libraries like `pynput`) to capture key-down / key-release events.
2. **Logging Mechanism:** Writes captured characters and special keys (`Enter`, `Tab`, `Backspace`) to a local file — or transmits them remotely.
3. **Stop / Persistence Mechanism:** Lab demos typically stop cleanly on a hotkey (e.g., `Esc`), whereas real malware persists via Startup folders, Registry `Run` keys, or Scheduled Tasks while hiding its window.

## Indicators of Compromise (IoCs)

- Unknown background processes or unsigned scripts running persistently without a visible window.
- Suspicious entries under Windows **Startup**, **Task Scheduler**, or `HKCU\...\Run`.
- Unexplained log files growing on disk with modification times matching user typing.
- Outbound periodic traffic from unexpected processes.

## Detection & Countermeasures

1. **Antivirus / EDR:** Keep Windows Defender (or enterprise EDR) updated with real-time behavioral monitoring enabled.
2. **Least Privilege & App Control:** Use standard non-admin accounts and restrict untrusted scripts/executables.
3. **Strong Authentication:** Enable **MFA** and **FIDO2 / WebAuthn passkeys** so captured passwords alone cannot grant access.
4. **On-Screen Keyboards (partial mitigation):** Can help avoid simple hardware/basic key-hook loggers for sensitive inputs (though screen-capturing spyware defeats them).
5. **Startup & Process Auditing:** Periodically inspect **Task Manager → Startup**, Sysinternals `Autoruns`, and active network connections.
