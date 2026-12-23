# Practical 02 — Password Encryption & Cracking Concepts (CrypTool & Cain and Abel)

**Aim:** Explore symmetric/asymmetric encryption and hashing with **CrypTool**, and understand how weak/unsalted password hashes are vulnerable to offline dictionary and brute-force attacks.

## Part A — Password Encryption with CrypTool
- Official download: https://www.cryptool.org/
- **Syllabus lab workflow (RC4 demo):**
  1. Open **CrypTool** → `File → New` (`Ctrl + N`) and enter sample plaintext.
  2. Navigate to `Encrypt/Decrypt → Symmetric (Modern) → RC4`.
  3. Select key length (e.g. `8 bits` for classroom visualization) and a hex key (e.g. `32`) → click **Encrypt**.
  4. Repeat the same steps on the ciphertext window → click **Decrypt** to verify the original plaintext.
- **Additional CrypTool features:** Hashing (`MD5`, `SHA-1`, `SHA-256`), symmetric encryption (`AES`), and asymmetric encryption (`RSA`).

> **Modern Security Note:** **RC4** and tiny 8-bit keys are completely insecure — use **AES-256-GCM** or **ChaCha20-Poly1305** for encryption, and **Argon2id / bcrypt** for passwords.

## Part B — Offline Password Auditing Concepts (Cain & Abel)
> *Cain & Abel is discontinued and commonly flagged by AV software. The original `PRAC 2 CAIN/` archive folder was empty.*

- **Attack types studied:**
  - **Dictionary Attack:** Tests hashes against a curated wordlist of common passwords.
  - **Brute-Force Attack:** Exhaustively checks character combinations.
  - **Rainbow Table Attack:** Uses precomputed hash-to-plaintext chains (defeated by per-password random **salts**).
- **Why legacy LM / unsalted NTLM hashes break easily:** Fast hashing with no salt allows billions of guesses per second on modern GPUs.
- **Defenses:** Long passphrases, random per-user **salts**, slow KDFs (**Argon2id**, **bcrypt**, **scrypt**), **MFA / passkeys**, and **Dynamic ARP Inspection (DAI)** on switches.
