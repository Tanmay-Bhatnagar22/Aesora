# System Architecture

This document describes the software architecture, module boundaries, data flows, and design trade-offs of **Aesora** based on the current implementation.

## High-Level Architecture

Aesora follows a layered architecture separating terminal interaction, file-level orchestration, cryptographic primitives, and binary file I/O:

```mermaid
flowchart TB
    subgraph Presentation["Presentation Layer"]
        Main["src/main.cpp<br/>Interactive Menu & Password Input"]
        Colors["include/terminal_colors.h<br/>ANSI Styling & Win32 Console Setup"]
    end

    subgraph Orchestration["Orchestration Layer"]
        Enc["src/encrypt.cpp<br/>encrypt_file()"]
        Dec["src/decrypt.cpp<br/>decrypt_file()"]
    end

    subgraph Core["Core Services Layer"]
        Crypto["src/crypto_utils.cpp<br/>OpenSSL EVP & PBKDF2 Wrappers"]
        FileIO["src/file_utils.cpp<br/>Binary I/O & Header Constants"]
    end

    subgraph External["External Dependencies & OS"]
        OpenSSL["OpenSSL libcrypto<br/>(evp.h, rand.h, err.h)"]
        OS["OS Filesystem & Terminal<br/>(std::filesystem, termios / Win32)"]
    end

    Main --> Colors
    Main --> Enc
    Main --> Dec
    Main --> FileIO
    Enc --> Crypto
    Enc --> FileIO
    Dec --> Crypto
    Dec --> FileIO
    Crypto --> OpenSSL
    FileIO --> OS
    Main --> OS
```

## Component Responsibilities & Dependencies

| Module | Header / Source | Responsibilities | Direct Dependencies |
|---|---|---|---|
| **CLI Entry Point** | [src/main.cpp](src/main.cpp) | Runs interactive `[E/D]` loop, validates input file existence, derives output filenames, prompts overwrite, reads password with echo disabled, clears password string, handles top-level exceptions | `encrypt.h`, `decrypt.h`, `crypto_utils.h`, `file_utils.h`, `terminal_colors.h`, Win32 (`windows.h`, `conio.h`) or POSIX (`unistd.h`, `termios.h`) |
| **Terminal Styling** | [include/terminal_colors.h](include/terminal_colors.h) | Header-only ANSI escape macros and status printers; enables `ENABLE_VIRTUAL_TERMINAL_PROCESSING` on Windows | `<iostream>`, `<string>`, `<windows.h>` on Windows |
| **Encryption Module** | [src/encrypt.cpp](src/encrypt.cpp), [include/encrypt.h](include/encrypt.h) | Orchestrates `encrypt_file()`: reads plaintext, generates 16-byte salt and 12-byte IV, derives 32-byte key, runs AES-256-GCM, clears plaintext/key, serializes `[Magic][Salt][IV][Ciphertext][Tag]`, writes output | `crypto_utils.h`, `file_utils.h` |
| **Decryption Module** | [src/decrypt.cpp](src/decrypt.cpp), [include/decrypt.h](include/decrypt.h) | Orchestrates `decrypt_file()`: reads encrypted file, enforces 52-byte minimum, verifies `MAGIC`, extracts salt/IV/ciphertext+tag, derives key, runs authenticated decryption, clears key/plaintext, writes output | `crypto_utils.h`, `file_utils.h` |
| **Crypto Utilities** | [src/crypto_utils.cpp](src/crypto_utils.cpp), [include/crypto_utils.h](include/crypto_utils.h) | Wraps `RAND_bytes()`, `PKCS5_PBKDF2_HMAC()`, `EVP_aes_256_gcm()` encrypt/decrypt, OpenSSL error formatting, and `clear_sensitive_data()` | OpenSSL `libcrypto` (`<openssl/evp.h>`, `<openssl/rand.h>`, `<openssl/err.h>`) |
| **File Utilities** | [src/file_utils.cpp](src/file_utils.cpp), [include/file_utils.h](include/file_utils.h) | Binary read/write (`read_file_binary`, `write_file_binary`), `file_exists`, `get_file_size`, and `AesoraFileHeader` constants | `<fstream>`, `<filesystem>` |
| **Test Suite** | [tests/test_aesora.cpp](tests/test_aesora.cpp) | Standalone test runner (`test_aesora`) executing 8 test cases (13 assertions) via CTest | `encrypt.h`, `decrypt.h`, `crypto_utils.h`, `file_utils.h`, `<filesystem>` |

---

## Encryption Data Flow

```mermaid
sequenceDiagram
    actor User
    participant Main as main.cpp
    participant Enc as encrypt.cpp
    participant FileIO as file_utils.cpp
    participant Crypto as crypto_utils.cpp
    participant OSSL as OpenSSL libcrypto

    User->>Main: Select [E], enter input path & password
    Main->>Enc: encrypt_file(input_file, output_file, password)
    Enc->>FileIO: read_file_binary(input_file)
    FileIO-->>Enc: plaintext vector
    Enc->>Crypto: generate_random_bytes(16) [Salt]
    Crypto->>OSSL: RAND_bytes()
    Enc->>Crypto: generate_random_bytes(12) [IV]
    Crypto->>OSSL: RAND_bytes()
    Enc->>Crypto: derive_key_from_password(password, salt, 310000)
    Crypto->>OSSL: PKCS5_PBKDF2_HMAC(EVP_sha256)
    OSSL-->>Enc: 32-byte key
    Enc->>Crypto: encrypt_aes256_gcm(plaintext, key, iv)
    Crypto->>OSSL: EVP_EncryptInit_ex / Update / Final_ex / GET_TAG
    OSSL-->>Enc: ciphertext || 16-byte GCM tag
    Enc->>Crypto: clear_sensitive_data(plaintext)
    Enc->>Crypto: clear_sensitive_data(key)
    Enc->>Enc: Serialize [Magic (8)][Salt (16)][IV (12)][Ciphertext+Tag]
    Enc->>FileIO: write_file_binary(output_file, encrypted_file)
    Enc-->>Main: Print summary & return
    Main->>Main: Zero password string & prompt [C/E]
```

---

## Decryption Data Flow

```mermaid
sequenceDiagram
    actor User
    participant Main as main.cpp
    participant Dec as decrypt.cpp
    participant FileIO as file_utils.cpp
    participant Crypto as crypto_utils.cpp
    participant OSSL as OpenSSL libcrypto

    User->>Main: Select [D], enter encrypted path & password
    Main->>Dec: decrypt_file(input_file, output_file, password)
    Dec->>FileIO: read_file_binary(input_file)
    FileIO-->>Dec: encrypted_file vector
    Dec->>Dec: Validate size >= 52 bytes & MAGIC == 0x4145534F52410000
    Dec->>Dec: Slice Salt (16), IV (12), Ciphertext+Tag
    Dec->>Crypto: derive_key_from_password(password, salt, 310000)
    Crypto->>OSSL: PKCS5_PBKDF2_HMAC(EVP_sha256)
    OSSL-->>Dec: 32-byte key
    Dec->>Crypto: decrypt_aes256_gcm(ciphertext_with_tag, key, iv)
    Crypto->>OSSL: EVP_DecryptInit_ex / SET_TAG / DecryptUpdate / DecryptFinal_ex
    alt Tag verification succeeds
        OSSL-->>Dec: plaintext vector
        Dec->>Crypto: clear_sensitive_data(key)
        Dec->>FileIO: write_file_binary(output_file, plaintext)
        Dec->>Crypto: clear_sensitive_data(plaintext)
        Dec-->>Main: Print summary & return
    else Tag verification fails (wrong password or tampered file)
        OSSL-->>Crypto: EVP_DecryptFinal_ex != 1
        Crypto-->>Dec: Throw std::runtime_error
        Dec-->>Main: Propagate error (no output written)
    end
```

---

## Cryptographic Lifecycle

1. **Entropy & Parameter Generation:** Each `encrypt_file()` call generates a fresh 16-byte salt and 12-byte IV via `RAND_bytes()`. No salt or IV is reused across encryptions.
2. **Key Derivation:** `derive_key_from_password()` derives a 32-byte AES-256 key using `PKCS5_PBKDF2_HMAC` with `EVP_sha256()` and `310,000` iterations.
3. **Authenticated Encryption / Decryption:** `EVP_CIPHER_CTX` is allocated per operation (`EVP_CIPHER_CTX_new()`), initialized with `EVP_aes_256_gcm()`, and freed in both normal and `catch (...)` paths via `EVP_CIPHER_CTX_free()`.
4. **Tag Handling:** On encryption, the 16-byte tag is retrieved via `EVP_CTRL_GCM_GET_TAG` after `EVP_EncryptFinal_ex()` and appended to the ciphertext. On decryption, the trailing 16 bytes are supplied via `EVP_CTRL_GCM_SET_TAG` before `EVP_DecryptFinal_ex()`.

---

## Error Handling

- **Exceptions:** Core modules (`crypto_utils`, `file_utils`, `encrypt`, `decrypt`) throw `std::runtime_error` with descriptive messages (including OpenSSL `ERR_error_string_n()` details on crypto failures).
- **Boundary Catching:** `perform_crypto_operation()` in `src/main.cpp` catches `std::runtime_error` and `std::exception`, prints formatted error messages, and returns `false` so the user can retry or exit cleanly.
- **Unified Auth Error:** `decrypt_aes256_gcm()` throws a single generic authentication error when `EVP_DecryptFinal_ex()` fails, avoiding oracle-style distinctions between wrong passwords and corrupted ciphertexts.

---

## Memory Management

- **Buffer Ownership:** Data is passed via `std::vector<unsigned char>` and `std::string`.
- **Peak Memory Usage:** Because `read_file_binary()`, `encrypt_file()`, and `decrypt_file()` hold full-file buffers simultaneously, peak RAM usage is roughly 2x–3x the input file size.
- **Zeroization:** `clear_sensitive_data()` overwrites `std::vector<unsigned char>` elements via a `volatile unsigned char*` loop before calling `clear()` and `shrink_to_fit()`.
  - *Known gap:* Cleanup is not RAII-wrapped, so exceptions thrown before `clear_sensitive_data()` leave key or plaintext buffers unzeroed until deallocated.
  - *Known bug:* Both `encrypt.cpp` and `decrypt.cpp` call `clear_sensitive_data(plaintext)` before printing `plaintext.size()`, causing reported plaintext/original size to display `0 bytes`.

---

## File Handling

- **Binary Mode:** All file reads and writes use `std::ios::binary` to prevent newline translation.
- **Direct Overwrite:** `write_file_binary()` opens the output file with `std::ios::trunc`, overwriting existing files directly rather than writing to a temporary file and renaming atomically.
- **Permissions:** On non-Windows platforms, `std::filesystem::permissions()` is called *after* closing the file, with a default `mode` of `0644`. On Windows, `mode` is ignored (`[[maybe_unused]]`).

---

## Design Decisions and Trade-Offs

| Decision | Rationale | Current Trade-Off |
|---|---|---|
| **In-memory `std::vector` processing** | Simplifies AES-GCM tag handling and single-pass EVP calls | Limits maximum file size to available RAM; unsuitable for multi-gigabyte files |
| **Interactive menu only** | Reduces risk of password leakage via shell history / `ps` | Prevents scripting, automation, and pipelining |
| **Fixed 310,000 PBKDF2 iterations** | Avoids complexity of parameter negotiation in v1 | Cannot adapt to faster hardware without breaking backward compatibility |
| **Native-endian `uint64_t` magic** | Simple `memcpy` / `reinterpret_cast` serialization | Breaks file portability between little-endian and big-endian systems |
| **No AAD on header** | Keeps GCM calls minimal | Magic header is not cryptographically bound to the tag (though salt/IV affect key/decryption) |
