# Roadmap

This roadmap outlines planned improvements for **Aesora**, separated from [currently implemented functionality](README.md#implemented-features). Items are organized by area without fixed release dates.

---

## 1. Security Hardening

- **Atomic Output File Writing:** Replace direct `std::ios::trunc` writes in `write_file_binary()` (`src/file_utils.cpp`) with secure temporary file creation and atomic rename/replacement so mid-write failures do not corrupt or destroy existing files.
- **Restrictive File Permissions at Creation:** Create output files with `0600` permissions atomically at open time on POSIX systems rather than applying `std::filesystem::permissions()` after closing the file.
- **RAII-Based Sensitive Memory Cleanup:** Replace manual `clear_sensitive_data()` calls and non-volatile `std::string` clearing (`src/main.cpp`, `src/encrypt.cpp`, `src/decrypt.cpp`) with RAII secure buffer wrappers backed by `OPENSSL_cleanse()` so keys, passwords, and plaintexts are cleared on all return and exception paths.
- **Symlink Protection:** Guard against unintended symlink following when opening input and output paths in shared directories.
- **Fix Size Statistics Bug:** Capture `plaintext.size()` before calling `clear_sensitive_data(plaintext)` in `encrypt_file()` (`src/encrypt.cpp`) and `decrypt_file()` (`src/decrypt.cpp`) so reported original/plaintext sizes and overhead are accurate.

## 2. Cryptographic Improvements

- **Versioned Binary File Header:** Introduce an explicit format version, cipher suite identifier, and KDF parameter metadata into `AesoraFileHeader` (`include/file_utils.h`).
- **Endian-Independent Serialization:** Replace native-endian `uint64_t` copying of `AesoraFileHeader::MAGIC` with explicit byte-order-independent serialization (e.g., fixed byte array `"AESORA\x00\x02"` or big-endian encoding).
- **Header Authentication via AAD:** Pass the file header as Additional Authenticated Data (AAD) to AES-256-GCM so header metadata is cryptographically bound to the authentication tag.
- **Configurable / Modern KDF Support:** Support benchmarked PBKDF2 work factors stored in the versioned header, and evaluate Argon2id (e.g., via OpenSSL 3.2+ `EVP_KDF`) for memory-hard key derivation.

## 3. Large-File Scalability

- **Bounded-Memory Streaming Encryption & Decryption:** Replace full-file buffering (`read_file_binary()` and single-shot `encrypt_aes256_gcm()` / `decrypt_aes256_gcm()`) with chunked streaming AEAD framing (per-chunk unique nonces, chunk sequence numbers, and a final-chunk indicator to prevent truncation or reordering attacks).

## 4. Testing and Verification

- **Known-Answer Tests (KATs):** Add deterministic test vectors from NIST SP 800-38D and RFC 8018 to `tests/test_aesora.cpp`.
- **Negative & Boundary Tests:** Add tests for truncated files (`< 52` bytes), invalid magic headers, modified salt/IV bytes, and non-existent/unwritable paths.
- **Sanitizer Builds:** Run automated tests under AddressSanitizer (ASan) and UndefinedBehaviorSanitizer (UBSan).
- **Fuzz Testing:** Add `libFuzzer` / AFL++ targets for decryption parsing and header validation.

## 5. DevSecOps Integration

- **CI Pipeline (GitHub Actions):** Automate cross-platform builds (Linux, macOS, Windows), CTest execution, and sanitizer checks on pull requests.
- **Compiler & Static Analysis:** Fix MSVC compiler flag compatibility in `CMakeLists.txt` (separating GCC/Clang `-Wall -Wextra -O2` from MSVC flags) and integrate static analysis (`clang-tidy`, `cppcheck`).

## 6. Secure Distribution

- **Fix Build & Installer Resource Paths:** Reconcile `CMakeLists.txt` (`Resources/icon.rc` vs. `assets/icon.rc`) and `installer/installer.iss` (`assests\Aesora.ico`, `README.txt`, and hardcoded local paths) so reproducible builds and packaging work cleanly from a fresh clone.
- **Release Integrity:** Publish SHA-256 checksums and build provenance for release binaries and installers.

## 7. Usability Improvements

- **Non-Interactive CLI Subcommands:** Add standard CLI flags (`encrypt`, `decrypt`, `--help`, `--version`) in `src/main.cpp` alongside the interactive menu while keeping password input secure (prompt or stdin/fd, never CLI arguments).
- **Progress Indication:** Display progress feedback during large-file streaming operations.
