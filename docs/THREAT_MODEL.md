# Threat Model

This threat model analyzes **Aesora** based on its current implementation. It distinguishes **implemented mitigations** from **residual risks** and **proposed improvements**.

## Protected Assets

1. **Plaintext File Contents:** Confidentiality and integrity of user files before encryption and after decryption.
2. **User Password:** Secret passphrase entered interactively during encryption and decryption.
3. **Derived AES-256 Key:** 32-byte symmetric key derived via PBKDF2-HMAC-SHA256.
4. **Encrypted Output Files (`.aesora`):** Integrity against undetected tampering or corruption.

## Security Objectives

- Prevent unauthorized disclosure of encrypted file contents at rest without the correct password.
- Detect any modification or corruption of encrypted files before writing decrypted output.
- Minimize accidental exposure of passwords via command-line arguments or terminal echo.

## Trust Boundaries & Attack Surfaces

```mermaid
flowchart LR
    User["User Input<br/>(Terminal / Password)"] -->|"Trust Boundary 1:<br/>Interactive Stdin"| App["Aesora Process<br/>(main, encrypt, decrypt, crypto_utils)"]
    FS["Local Filesystem<br/>(Input / Output Files)"] <-->|"Trust Boundary 2:<br/>File I/O & Permissions"| App
    App <-->|"Trust Boundary 3:<br/>Dynamic/Static Link"| OpenSSL["OpenSSL libcrypto"]
```

- **Attack Surface 1 (File Input):** Untrusted or malformed `.aesora` files supplied to `decrypt_file()`.
- **Attack Surface 2 (Local Filesystem):** Shared directories, symlinks, pre-existing output paths, and file permissions.
- **Attack Surface 3 (Process Memory & Swap):** Heap/stack buffers holding passwords, derived keys, and plaintext.
- **Attack Surface 4 (Dependencies):** System-installed or bundled OpenSSL `libcrypto`.

---

## Threat Analysis

### 1. Offline Password Guessing (Brute-Force / Dictionary Attacks)

- **Threat Description:** An attacker who obtains an `.aesora` file performs offline password guessing against the stored salt and ciphertext/tag.
- **Existing Mitigation (Implemented):** PBKDF2-HMAC-SHA256 with `310,000` iterations and a unique 16-byte random salt per file slows each guess and prevents rainbow table reuse.
- **Residual Risk:** PBKDF2 is not memory-hard, allowing GPU/ASIC parallelization. Weak or low-entropy passwords remain crackable offline, and the iteration count is fixed.
- **Proposed Improvement:** Support a versioned header with configurable work factors and evaluate Argon2id for memory-hard key derivation.

### 2. Encrypted-File Tampering

- **Threat Description:** An attacker modifies bytes in the ciphertext, tag, salt, or IV to alter decrypted output or probe for decryption oracles.
- **Existing Mitigation (Implemented):** AES-256-GCM verifies a 128-bit authentication tag via `EVP_DecryptFinal_ex()` before returning plaintext. Wrong passwords and tampered payloads produce the same generic authentication failure.
- **Residual Risk:** The 8-byte magic header is not bound into GCM AAD, so flipping magic bytes produces a magic-header error rather than a GCM tag error.
- **Proposed Improvement:** Authenticate the entire versioned header via GCM Additional Authenticated Data (AAD).

### 3. Malformed Input Files

- **Threat Description:** An attacker supplies a truncated, empty, or crafted file to `decrypt_file()` to trigger out-of-bounds reads, integer underflows, or crashes.
- **Existing Mitigation (Implemented):** `decrypt_file()` validates `encrypted_file.size() >= 52`, checks `AesoraFileHeader::MAGIC`, and `decrypt_aes256_gcm()` checks `ciphertext_with_tag.size() >= 16` before computing `ct_len = size - 16`.
- **Residual Risk:** If an attacker crafts a valid-looking header with a huge file size, `read_file_binary()` attempts to allocate the entire file in memory. No fuzzing has been performed on the parser.
- **Proposed Improvement:** Add streaming chunked processing, strict bounds checks, and continuous fuzzing (libFuzzer/AFL++).

### 4. Local File-System Attacks (Non-Atomic Writes & Permission Races)

- **Threat Description:** On multi-user systems, an unprivileged local user reads a newly written file before permissions are restricted, or a crash during `std::ios::trunc` destroys an existing file.
- **Existing Mitigation (Implemented):** `src/main.cpp` prompts before overwriting an existing destination file. On non-Windows systems, `write_file_binary()` calls `std::filesystem::permissions()`.
- **Residual Risk:**
  - `write_file_binary()` opens the destination directly with `std::ios::trunc` (non-atomic overwrite).
  - Permissions are applied *after* writing and closing the file, creating a TOCTOU window, and the default `mode` is `0644` (world-readable) rather than `0600`.
  - Windows ignores `mode` and relies on inherited directory ACLs.
- **Proposed Improvement:** Write to a temporary file created with `0600` permissions (e.g., `open(..., O_CREAT | O_EXCL, 0600)` on POSIX) and atomically rename into place.

### 5. Symbolic Link Risks

- **Threat Description:** An attacker places a symlink at the input or output path in a shared directory to trick Aesora into reading or overwriting an unintended target file.
- **Existing Mitigation (Implemented):** None; `std::ifstream` and `std::ofstream` follow symlinks by default (`include/file_utils.h` notes this explicitly).
- **Residual Risk:** Following symlinks at the output path can overwrite arbitrary files writable by the user.
- **Proposed Improvement:** Check `std::filesystem::is_symlink()` or use `O_NOFOLLOW` when opening files, and use secure temporary files for output.

### 6. Memory Exposure (RAM, Swap, and Core Dumps)

- **Threat Description:** Sensitive data (password, derived key, plaintext) persists in process memory, swap space, or core dumps and is recovered by a local attacker or forensic tool.
- **Existing Mitigation (Implemented):** `clear_sensitive_data()` overwrites `std::vector<unsigned char>` buffers using a `volatile` pointer loop on normal execution paths.
- **Residual Risk:**
  - Exceptions in `encrypt_file()` or `decrypt_file()` bypass `clear_sensitive_data()`.
  - `password` in `src/main.cpp` is a `std::string` cleared with a non-volatile loop (subject to compiler dead-store elimination) and is not cleared on exception paths.
  - Memory is not locked (`mlock`/`VirtualLock`), and core dumps are not disabled (`RLIMIT_CORE`).
- **Proposed Improvement:** Use RAII secure buffer types with `OPENSSL_cleanse()`, avoid `std::string` for secrets, and optionally lock sensitive pages.

### 7. Dependency Compromise (OpenSSL)

- **Threat Description:** Vulnerabilities or supply-chain compromise in the linked OpenSSL `libcrypto` library undermine cryptographic guarantees.
- **Existing Mitigation (Implemented):** Uses standard OpenSSL `EVP` APIs and supports optional static linking (`BUILD_STATIC_EXECUTABLE`).
- **Residual Risk:** Dynamic builds inherit vulnerabilities from the host's installed OpenSSL; static builds do not receive OS package security updates automatically until rebuilt.
- **Proposed Improvement:** Document supported OpenSSL minimum versions, integrate dependency scanning in CI, and publish checksums/SBOMs for releases.

### 8. Denial-of-Service (Memory Exhaustion)

- **Threat Description:** Processing a very large file causes `std::bad_alloc` or OS out-of-memory termination because Aesora holds 2x–3x the file size in RAM simultaneously.
- **Existing Mitigation (Implemented):** None beyond standard C++ exception handling in `main.cpp`.
- **Residual Risk:** Files exceeding available RAM cannot be encrypted or decrypted.
- **Proposed Improvement:** Implement bounded-memory chunked streaming encryption and decryption.

### 9. Compromised Operating Environment

- **Threat Description:** Malware, keyloggers, rootkits, or compromised privileged accounts on the host capture passwords, intercept plaintext on disk, or inspect process memory.
- **Existing Mitigation (Implemented):** Terminal echo is disabled during password entry (`SetConsoleMode` / `termios`) to mitigate casual shoulder-surfing.
- **Residual Risk:** User-space applications cannot defend against a compromised OS kernel, root/Administrator attacker, or active keylogger.
- **Proposed Improvement:** Explicitly out of scope for application-level controls; documented in [SECURITY.md](../SECURITY.md).
