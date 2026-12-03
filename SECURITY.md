# Security Policy

## Project Status & Supported Versions

Aesora is an open-source applied cryptography and secure software engineering project. No formal versioned support lifecycle or Long-Term Support (LTS) commitment has been established; security fixes are applied to the default branch as the project evolves.

| Version / Branch | Status |
|---|---|
| `main` (current source) | Active development (best-effort fixes) |
| Older commits / prebuilt binaries | Not formally supported |

## Independent Audit Status

Aesora has **not** undergone an independent cryptographic or security audit. Users should evaluate the [threat model](docs/THREAT_MODEL.md), [cryptographic design](docs/CRYPTOGRAPHY.md), and known limitations below before relying on it for sensitive data.

## Security Objectives

Aesora is designed to provide:

1. **Confidentiality of file contents** at rest using AES-256-GCM with a key derived from a user password and a per-file random 128-bit salt.
2. **Integrity and authenticity of encrypted payloads** via the 128-bit AES-GCM authentication tag, rejecting modified ciphertexts or incorrect passwords before writing plaintext output.
3. **Reduced password exposure during input** by disabling terminal echo when reading passwords interactively rather than accepting passwords as command-line arguments.

## Known Implementation Limitations

The following limitations exist in the current implementation (`src/` and `include/`):

- **Non-atomic file writes:** `write_file_binary()` in [src/file_utils.cpp](src/file_utils.cpp) opens the destination path directly with `std::ios::trunc`. An I/O error or crash mid-write can leave a truncated file and overwrite any prior file at that path.
- **Post-creation file permissions:** On Unix-like systems, `write_file_binary()` calls `std::filesystem::permissions()` *after* writing and closing the file, creating a brief window where default umask permissions apply. Additionally, the default `mode` parameter is `0644` rather than `0600`, and callers do not override it.
- **Incomplete sensitive memory cleanup:**
  - `clear_sensitive_data()` in [src/crypto_utils.cpp](src/crypto_utils.cpp) is called manually on happy paths only; exceptions thrown in `encrypt_file()` or `decrypt_file()` bypass cleanup.
  - Password strings in [src/main.cpp](src/main.cpp) (`std::string`) are cleared with a non-volatile loop that an optimizing compiler may remove, and `std::string` copies/SSO buffers are not managed by a custom secure allocator.
- **Full-file memory buffering:** Entire plaintext and ciphertext buffers are held in RAM simultaneously, limiting maximum file size and increasing exposure of plaintext in memory/swap.
- **Unauthenticated, unversioned, native-endian header:** The 36-byte header (`MAGIC`, `Salt`, `IV`) is not passed as GCM Additional Authenticated Data (AAD), `MAGIC` is serialized in native host endianness, and KDF parameters (`310,000` PBKDF2-HMAC-SHA256 iterations) are hardcoded rather than stored in the header.
- **Metadata not hidden:** Output filenames (`.aesora`), file sizes (plaintext size equals encrypted size minus 52 bytes), and filesystem timestamps remain visible.

## Security Assumptions

Aesora's security properties rely on the following assumptions:

- The underlying operating system, C++ standard library, and OpenSSL `libcrypto` installation are uncompromised and up to date.
- The operating system entropy source used by OpenSSL `RAND_bytes()` is functioning properly.
- The user selects a high-entropy password (Aesora does not enforce password strength beyond rejecting empty passwords in `main.cpp`).
- The host system is free of keyloggers, malicious privileged processes, or memory-scraping malware during encryption and decryption.

## Recommended Operational Practices

- Use strong, unique passphrases (e.g., 4+ random words or 12+ high-entropy characters) stored in a password manager; lost passwords cannot be recovered.
- Keep your system's OpenSSL library updated to receive security patches.
- Store decrypted plaintext files only on trusted, access-controlled filesystems and remove temporary plaintext copies securely when no longer needed.
- Do not rely on `.aesora` files to be portable across big-endian and little-endian CPU architectures in the current format version.

## Reporting a Vulnerability

No dedicated security contact email or formal response SLA is currently established for this repository.

If you discover a security vulnerability:

1. **Do not** disclose exploit details or sensitive findings in public issues if they could put users at risk.
2. Check whether **GitHub Private Vulnerability Reporting** (Security Advisories) is enabled on the repository (`Security` tab $\rightarrow$ `Report a vulnerability`) and submit your report there if available.
3. For non-sensitive security hardening suggestions or general bug reports, open an issue on the [GitHub issue tracker](https://github.com/Tanmay-Bhatnagar22/Aesora/issues) with reproduction steps and affected file/function references.
