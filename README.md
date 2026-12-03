<div align="center">

# Aesora

**C++17 file encryption and decryption utility using AES-256-GCM and PBKDF2-HMAC-SHA256**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Language: C++17](https://img.shields.io/badge/Language-C%2B%2B17-00599C.svg)](https://en.cppreference.com/w/cpp/17)
[![Build: CMake 3.12+](https://img.shields.io/badge/Build-CMake%203.12%2B-064F8C.svg)](CMakeLists.txt)
[![Crypto: OpenSSL](https://img.shields.io/badge/Crypto-OpenSSL%20EVP-721412.svg)](https://www.openssl.org/)
[![Platform: Windows | Linux | macOS](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey.svg)](#installation-and-build-instructions)

[Overview](#overview) • [Cryptographic Design](#cryptographic-design) • [Architecture](#architecture) • [Installation](#installation-and-build-instructions) • [Usage](#usage) • [File Format](#encrypted-file-format) • [Security](#security-considerations)

</div>

---

## Overview

**Aesora** is an interactive command-line file encryption and decryption utility written in C++17 and backed by OpenSSL's `libcrypto` (`EVP`) cryptographic primitives. It protects individual files at rest using password-based key derivation (PBKDF2-HMAC-SHA256) and authenticated encryption (AES-256-GCM).

### Problem & Purpose

Local files containing sensitive data—such as documents, credentials, archives, or backups—require both confidentiality and integrity protection when stored on untrusted media or transferred across systems. Aesora wraps arbitrary binary files in a self-contained authenticated format that:

- Derives a unique 256-bit encryption key per file from a user-supplied password and a fresh random salt.
- Encrypts the file contents using AES-256-GCM so that any modification to the ciphertext, salt, IV, or authentication tag is detected during decryption.
- Prompts for passwords interactively with terminal echo disabled to avoid exposing secrets in shell history or process argument lists.

### Intended Users & Maturity

Aesora is an **applied cryptography and secure software engineering portfolio project** designed for developers, students, and security practitioners studying authenticated file encryption in C++.

It has **not** undergone an independent cryptographic or security audit and currently has documented implementation limitations (including in-memory file buffering, non-atomic file writes, native-endian magic headers, and fixed KDF parameters). See [Security Considerations](#security-considerations) and [Performance and Limitations](#performance-and-limitations) before using it for sensitive workloads.

---

## Key Features

### Implemented Features

- **Cryptographic Capabilities**
  - AES-256-GCM authenticated encryption and decryption via OpenSSL `EVP_aes_256_gcm()`
  - PBKDF2-HMAC-SHA256 key derivation with `310,000` iterations (`PKCS5_PBKDF2_HMAC`)
  - Per-encryption 16-byte (128-bit) salt and 12-byte (96-bit) IV generated via OpenSSL `RAND_bytes()`
  - 16-byte (128-bit) GCM authentication tag verification prior to accepting decrypted output
- **Security Mechanisms**
  - Interactive password prompting with terminal echo disabled (Windows `SetConsoleMode` / Unix `termios`)
  - Explicit zeroing of key and plaintext `std::vector<unsigned char>` buffers via `volatile` writes (`clear_sensitive_data`)
  - Unified authentication failure error handling that does not distinguish an incorrect password from ciphertext tampering
- **File Processing**
  - Binary-safe file I/O (`std::ios::binary`) supporting arbitrary file types (text, images, archives, executables, empty files)
  - Automatic output naming (`<input>.aesora` on encryption; strips `.aesora` or appends `.decrypted` on decryption)
  - Overwrite confirmation prompt when the destination file already exists
- **User Interaction**
  - Interactive terminal menu (`[E]` Encrypt / `[D]` Decrypt, `[C]` Continue / `[E]` Exit)
  - ANSI-colored status output with Windows Virtual Terminal Processing support
- **Cross-Platform Support**
  - CMake build configuration targeting Windows, Linux, and macOS
  - Optional static linking flag (`-DBUILD_STATIC_EXECUTABLE=ON`)
- **Testing and Distribution**
  - Standalone C++ test suite (`tests/test_aesora.cpp`) integrated with CTest (`AesoraTests`)
  - Windows Inno Setup installer script (`installer/installer.iss`) and prebuilt installer binary (`installer/installer_output/Aesora-1.0.0-Setup.exe`)

### Planned Improvements (Not Yet Implemented)

- CLI subcommands and non-interactive flags (`--encrypt`, `--decrypt`, etc.)
- Atomic temporary-file writes and restrictive file permissions (`0600`) at file creation
- Bounded-memory streaming encryption/decryption for large files
- Versioned, endian-independent binary file header with configurable KDF parameters
- RAII-managed secure memory buffers across all error paths

See [ROADMAP.md](ROADMAP.md) for the full roadmap.

---

## Technology Stack

| Category | Technology | Purpose |
|---|---|---|
| Language | C++17 | Core application logic, `std::filesystem`, STL containers |
| Cryptography | OpenSSL (`OpenSSL::Crypto` / `libcrypto`) | `EVP_aes_256_gcm`, `PKCS5_PBKDF2_HMAC`, `EVP_sha256`, `RAND_bytes` |
| Build System | CMake 3.12+ | Cross-platform build configuration and CTest integration |
| Testing | Custom C++ runner + CTest | Automated functional and integrity tests (`tests/test_aesora.cpp`) |
| Packaging (Windows) | Inno Setup (`installer/installer.iss`) | Windows installer generation (`Aesora-1.0.0-Setup.exe`) |
| Terminal UI | ANSI escape codes + Win32 Console API | Colored terminal output and echo-suppressed password input |

---

## Cryptographic Design

Aesora delegates all cryptographic primitives to OpenSSL's `libcrypto` (`EVP` interface). For a deep dive into design rationale, standards references, and edge cases, see [docs/CRYPTOGRAPHY.md](docs/CRYPTOGRAPHY.md).

### Technical Specification

| Parameter | Implementation | Reference / Source |
|---|---|---|
| Cipher & Mode | AES-256-GCM | `EVP_aes_256_gcm()` in `src/crypto_utils.cpp` |
| Encryption Key Length | 256 bits (32 bytes) | `KEY_LENGTH = 32` in `src/crypto_utils.cpp` |
| Key Derivation Function | PBKDF2-HMAC-SHA256 | `PKCS5_PBKDF2_HMAC` with `EVP_sha256()` |
| PBKDF2 Iteration Count | 310,000 (fixed default) | `iterations = 310000` in `include/crypto_utils.h` |
| Salt Length | 128 bits (16 bytes) | `AesoraFileHeader::SALT_SIZE = 16` |
| IV / Nonce Length | 96 bits (12 bytes) | `AesoraFileHeader::IV_SIZE = 12` |
| Authentication Tag Length | 128 bits (16 bytes) | `AesoraFileHeader::GCM_TAG_SIZE = 16` |
| Additional Authenticated Data (AAD) | None | Explicitly omitted in `encrypt_aes256_gcm` |
| Random Number Generation | OpenSSL `RAND_bytes()` | `generate_random_bytes()` in `src/crypto_utils.cpp` |

### Key Security Properties & Caveats

- **Authentication Failure Handling:** `decrypt_aes256_gcm()` sets the expected 16-byte GCM tag via `EVP_CTRL_GCM_SET_TAG` and checks `EVP_DecryptFinal_ex()`. If verification fails—whether due to a wrong password, modified ciphertext, modified salt/IV, or corrupted tag—an exception is thrown and no plaintext is returned or written to disk.
- **Password Handling:** Passwords are read interactively without terminal echo. Empty passwords are rejected by `src/main.cpp`.
- **Sensitive Memory Cleanup:** `clear_sensitive_data()` overwrites `std::vector<unsigned char>` buffers using a `volatile unsigned char*` loop before clearing and shrinking. However, cleanup is not RAII-guarded across exception paths, and `std::string` password handling in `src/main.cpp` uses a non-volatile loop that compilers may optimize away.
- **Security Boundaries:** Encryption strength depends not only on AES-256-GCM and PBKDF2, but also on **password entropy**, **implementation correctness**, and the **integrity of the operating environment** (e.g., absence of keyloggers, memory-scraping malware, or compromised system libraries).

---

## Architecture

Aesora is structured into a terminal entry point, encryption/decryption orchestrators, cryptographic wrappers, and binary file I/O helpers. For detailed data flows and design trade-offs, see [ARCHITECTURE.md](ARCHITECTURE.md).

```mermaid
flowchart TD
    User["User (Interactive Terminal)"] --> Main["CLI Entry Point (src/main.cpp)"]
    Main -->|"Encrypt"| Enc["Encryption Module (src/encrypt.cpp)"]
    Main -->|"Decrypt"| Dec["Decryption Module (src/decrypt.cpp)"]
    Enc --> Crypto["Crypto Utilities (src/crypto_utils.cpp)"]
    Enc --> FileIO["File Utilities (src/file_utils.cpp)"]
    Dec --> Crypto
    Dec --> FileIO
    Crypto --> OpenSSL["OpenSSL libcrypto (EVP, PKCS5_PBKDF2_HMAC, RAND_bytes)"]
    FileIO --> FS["Local Filesystem (std::fstream, std::filesystem)"]
    Tests["Test Suite (tests/test_aesora.cpp)"] --> Enc
    Tests --> Dec
    Tests --> Crypto
    Tests --> FileIO
```

### Component Summary

| Component | Files | Responsibility |
|---|---|---|
| Entry Point & UI | `src/main.cpp`, `include/terminal_colors.h` | Interactive menu loop, echo-disabled password input, ANSI formatting |
| Encryption Orchestrator | `src/encrypt.cpp`, `include/encrypt.h` | Reads plaintext, generates salt/IV, derives key, encrypts, serializes `.aesora` format |
| Decryption Orchestrator | `src/decrypt.cpp`, `include/decrypt.h` | Validates minimum size and magic header, extracts salt/IV/tag, derives key, decrypts |
| Cryptographic Utilities | `src/crypto_utils.cpp`, `include/crypto_utils.h` | OpenSSL wrappers for `RAND_bytes`, `PKCS5_PBKDF2_HMAC`, `EVP_aes_256_gcm`, and `clear_sensitive_data` |
| File I/O Utilities | `src/file_utils.cpp`, `include/file_utils.h` | Binary file read/write, existence/size checks, `AesoraFileHeader` constants |
| Automated Tests | `tests/test_aesora.cpp` | 8 test functions (13 assertions) registered with CTest as `AesoraTests` |

---

## Installation and Build Instructions

### Prerequisites

| Requirement | Minimum Version | Notes |
|---|---|---|
| C++ Compiler | C++17 support | GCC 7+, Clang 5+, or MSVC 2017+ (note: `CMakeLists.txt` sets `-Wall -Wextra -O2`) |
| CMake | 3.12+ | Cross-platform build generator |
| OpenSSL | 1.1.0+ (or 3.x) | Development headers and `libcrypto` |

### Building from Source

#### Linux (Ubuntu / Debian)

```bash
sudo apt-get update
sudo apt-get install -y libssl-dev cmake build-essential

git clone https://github.com/Tanmay-Bhatnagar22/Aesora.git
cd Aesora
mkdir build && cd build
cmake ..
cmake --build . -j
```

#### macOS (Homebrew)

```bash
brew install openssl cmake

git clone https://github.com/Tanmay-Bhatnagar22/Aesora.git
cd Aesora
mkdir build && cd build
cmake -DOPENSSL_ROOT_DIR="$(brew --prefix openssl)" ..
cmake --build . -j
```

#### Windows (MSYS2 / MinGW64 or MSVC + vcpkg)

Using MSYS2 MinGW64:

```powershell
# Install toolchain and OpenSSL in MSYS2 MinGW64 shell:
# pacman -S mingw-w64-x86_64-gcc mingw-w64-x86_64-cmake mingw-w64-x86_64-openssl

git clone https://github.com/Tanmay-Bhatnagar22/Aesora.git
cd Aesora
mkdir build
cd build
cmake -G "MinGW Makefiles" ..
cmake --build .
```

Using MSVC with vcpkg:

```powershell
vcpkg install openssl:x64-windows

git clone https://github.com/Tanmay-Bhatnagar22/Aesora.git
cd Aesora
mkdir build
cd build
cmake -DCMAKE_TOOLCHAIN_FILE="<vcpkg-root>\scripts\buildsystems\vcpkg.cmake" ..
cmake --build . --config Release
```

#### Optional Static Build

To statically link runtime/crypto libraries where supported:

```bash
cmake -DBUILD_STATIC_EXECUTABLE=ON ..
cmake --build .
```

### Compiled Executable Locations

- **Linux / macOS / MinGW:** `build/aesora` (or `build/aesora.exe` on Windows MinGW)
- **MSVC (multi-config):** `build/Release/aesora.exe` (or `build/Debug/aesora.exe`)

### Windows Installer

A prebuilt Inno Setup installer is present at [installer/installer_output/Aesora-1.0.0-Setup.exe](installer/installer_output/Aesora-1.0.0-Setup.exe), built from [installer/installer.iss](installer/installer.iss). Note that `installer/installer.iss` contains author-local absolute paths and references `assests\Aesora.ico` and `README.txt`, so recompiling the installer requires updating those paths locally.

### Build Troubleshooting

- **OpenSSL not found:** Pass `-DOPENSSL_ROOT_DIR=<path-to-openssl>` to CMake.
- **MSVC compiler flag warnings:** `CMakeLists.txt` appends `-Wall -Wextra -O2` to `CMAKE_CXX_FLAGS`; MSVC may emit warnings about unknown GCC-style flags or treat `-Wall` differently than GCC/Clang.
- **Application icon not embedded:** `CMakeLists.txt` looks for `Resources/icon.rc`, while the repository stores the resource file in `assets/icon.rc`. The build succeeds without the icon resource.

---

## Usage

Aesora runs as an **interactive terminal application** (command-line arguments are not supported). Launch the executable directly:

```bash
# Linux / macOS
./build/aesora

# Windows
.\build\aesora.exe
```

### Interactive Workflow

1. **Select operation:** Enter `E` to encrypt or `D` to decrypt.
2. **Enter file path:** Provide the path to an existing input file.
   - On encryption, the output path is automatically set to `<input_file>.aesora`.
   - On decryption, if the input ends with `.aesora`, that suffix is stripped; otherwise `.decrypted` is appended.
   - If the output file already exists, Aesora prompts `Overwrite? [Y/N]:`.
3. **Enter password:** Type the password when prompted. Terminal echo is disabled so characters are not displayed. Empty passwords are rejected.
4. **Continue or exit:** After completion, choose `C` to process another file or `E` to exit.

### Example: Encrypting a File

```text
Select operation: (E)ncrypt or (D)ecrypt? [E/D]: E

ENCRYPTION MODE:

Enter path to file to encrypt:
> report.pdf

FILE INFORMATION:
  Input file: report.pdf
  Output file: report.pdf.aesora

Enter encryption password (input hidden):

⟳ Encrypting file with AES-256-GCM...
Encryption successful!
Input file: report.pdf
Output file: report.pdf.aesora
...
[+] Encryption completed successfully!
```

### Example: Decrypting a File

```text
Select operation: (E)ncrypt or (D)ecrypt? [E/D]: D

DECRYPTION MODE:

Enter path to file to decrypt:
> report.pdf.aesora

FILE INFORMATION:
  Input file: report.pdf.aesora
  Output file: report.pdf

Enter decryption password (input hidden):

⟳ Decrypting file...
Decryption successful!
Encrypted file: report.pdf.aesora
Decrypted file: report.pdf
...
[+] Decryption completed successfully!
```

### Error Handling Examples

- **Incorrect password or tampered file:** Both produce the same authentication failure message so an attacker cannot distinguish a wrong password from modified ciphertext:
  ```text
  [-] Decryption failed: Authentication tag verification failed. Possible causes: wrong password or file was corrupted/modified.
  [!] Operation failed - please check your input and try again
  ```
- **Invalid or truncated file:**
  - Files smaller than 52 bytes fail with: `Encrypted file too small (minimum 52 bytes). File may be corrupted or not an Aesora file.`
  - Files without the expected 8-byte magic value fail with: `Invalid magic header. File is not an Aesora encrypted file.`

### Media Demonstrations

#### 1. File Encryption Walkthrough
 **Description:** Demonstrates encrypting a file with Aesora, including the before-and-after encryption output.

<video src="screenshots/Encryption.mp4" controls="controls" autoplay muted loop playsinline></video>

#### 2. File Decryption Walkthrough
 **Description:** Demonstrates decrypting an Aesora-encrypted file back to its original contents.
 
<video src="screenshots/Decryption.mp4" controls="controls" autoplay muted loop playsinline></video>

---

## Encrypted File Format

Aesora uses a fixed-header binary format with **52 bytes of fixed storage overhead** ($8 + 16 + 12 + 16 = 52$ bytes). An encrypted empty file (0-byte plaintext) is exactly 52 bytes. See [docs/FILE_FORMAT.md](docs/FILE_FORMAT.md) for the full specification.

| Offset | Size (Bytes) | Field | Description |
|---|---|---|---|
| `0` | `8` | Magic Header | `0x4145534F52410000ULL` (`AesoraFileHeader::MAGIC`), written in host **native-endian** byte order |
| `8` | `16` | Salt | Random 128-bit PBKDF2 salt |
| `24` | `12` | IV / Nonce | Random 96-bit AES-GCM initialization vector |
| `36` | `N` | Ciphertext | AES-256-GCM encrypted payload (same byte length as plaintext) |
| `36 + N` | `16` | GCM Tag | 128-bit AES-GCM authentication tag |

### Format Compatibility Limitations

- **Native-endian magic header:** `MAGIC` is serialized via raw memory copy (`uint64_t`), so encrypted files are **not portable between little-endian and big-endian architectures**.
- **Unversioned header:** There is no format version, KDF identifier, or iteration count field in the header. Decryption assumes PBKDF2-HMAC-SHA256 with `310,000` iterations.
- **No AAD:** The 36-byte header is not passed as GCM Additional Authenticated Data; salt and IV integrity are verified implicitly through key derivation and decryption, while the magic header is only checked by equality comparison.

---

## Testing

Aesora includes a custom C++ test executable (`tests/test_aesora.cpp`) registered with CTest as `AesoraTests`. See [docs/TESTING.md](docs/TESTING.md) for details.

### Running Tests

From the `build/` directory:

```bash
ctest --output-on-failure
```

Or run the test binary directly:

```bash
# Linux / macOS / MinGW
./test_aesora

# Windows MSVC
.\Release\test_aesora.exe
```

### Test Coverage Summary

The suite executes **8 test functions (13 assertions)** covering:

1. Basic encryption and decryption round-trip
2. Wrong password rejection (GCM authentication failure)
3. Binary file round-trip (including null bytes and PNG header bytes)
4. Empty file encryption and decryption (verifying 52-byte encrypted output)
5. 10 MB file encryption and decryption
6. Single-byte ciphertext corruption detection
7. Special characters in passwords
8. PBKDF2-HMAC-SHA256 key derivation determinism and salt sensitivity

**Current testing gaps:** No NIST/RFC Known-Answer Tests (KATs), no fuzzing harnesses, no sanitizer CI runs (ASan/UBSan), and no dedicated tests for malformed headers or truncated files.

---

## Security Considerations

- **Confidentiality & Integrity:** Provided by AES-256-GCM when used with a strong password and an uncompromised host. Any tampering with ciphertext, tag, salt, or IV causes decryption to fail before output is written.
- **Password Entropy:** PBKDF2-HMAC-SHA256 with 310,000 iterations slows offline guessing, but weak or predictable passwords remain vulnerable to offline brute-force attacks. There is no password recovery or key escrow.
- **File Handling Limitations:** Output files are opened directly with `std::ios::trunc` (non-atomic overwrite). On Unix, file permissions are adjusted *after* writing and closing the file (`fs::permissions`) rather than atomically at creation, and the default `mode` parameter is `0644`.
- **Memory Cleanup Limitations:** `clear_sensitive_data()` zeros `std::vector<unsigned char>` buffers on normal execution paths, but exception paths and `std::string` password copies are not protected by RAII secure allocators or `OPENSSL_cleanse()`.
- **Metadata Exposure:** Filenames, file sizes (plaintext size equals total encrypted size minus 52 bytes), and timestamps are not hidden.
- **Audit Status:** Aesora has **not** undergone an independent security or cryptographic audit.

For full details, see [SECURITY.md](SECURITY.md) and [docs/THREAT_MODEL.md](docs/THREAT_MODEL.md).

---

## Performance and Limitations

- **Full-File Memory Buffering:** `read_file_binary()`, `encrypt_file()`, and `decrypt_file()` load the entire file into memory and hold plaintext, ciphertext, and serialized output buffers simultaneously (roughly 2x–3x file size in peak RAM). Files approaching or exceeding available RAM will fail.
- **Fixed PBKDF2 Cost:** Each encryption or decryption runs 310,000 PBKDF2-HMAC-SHA256 iterations, which dominates runtime for small files.
- **Size Statistics Display Bug:** In both `src/encrypt.cpp` and `src/decrypt.cpp`, `clear_sensitive_data(plaintext)` (which calls `plaintext.clear()`) is invoked *before* printing `Original size` / `Plaintext size` and `Overhead`, causing the console summary to report `0 bytes` for plaintext size and the full encrypted file size as overhead. (The actual encrypted/decrypted files on disk are unaffected.)
- **Cross-Platform Differences:** File permissions (`mode`) are ignored on Windows; ANSI colors require Windows 10+ console support; magic header endianness ties encrypted files to the host's endianness.

---

## Roadmap

Key planned improvements include:

- **Security Hardening:** Atomic temporary-file writes, `0600` creation-time permissions, RAII secure memory buffers, and fixing the size-statistics logging bug.
- **Format & Cryptography:** Versioned, endian-independent file header with AAD authentication and configurable KDF parameters (e.g., Argon2id or versioned PBKDF2).
- **Scalability:** Chunked streaming encryption/decryption for large files.
- **Testing & DevSecOps:** Known-Answer Tests, fuzzing, sanitizer builds, and GitHub Actions CI.
- **Usability:** Non-interactive CLI subcommands (`encrypt`, `decrypt`, `--help`) alongside the interactive menu.

See [ROADMAP.md](ROADMAP.md) for the complete roadmap.

---

## Contributing

Contributions are welcome. Please see [CONTRIBUTING.md](CONTRIBUTING.md) for development setup, coding conventions, testing requirements, and security-sensitive contribution guidelines.

---

## License

Aesora is licensed under the **MIT License**. See [LICENSE](LICENSE) for the full text.
