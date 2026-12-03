# Testing Guide

This document describes Aesora's automated test suite, how to build and run it, what is currently covered, and known testing gaps.

## Testing Architecture

Aesora uses a standalone C++ test executable ([tests/test_aesora.cpp](../tests/test_aesora.cpp)) registered with CTest in [CMakeLists.txt](../CMakeLists.txt):

- **Test Target:** `test_aesora`
- **CTest Name:** `AesoraTests`
- **Linked Sources:** `src/encrypt.cpp`, `src/decrypt.cpp`, `src/crypto_utils.cpp`, `src/file_utils.cpp`, and `OpenSSL::Crypto` (note: `src/main.cpp` interactive UI is not exercised by `test_aesora`).
- **Assertion Mechanism:** Custom `assert_test(bool condition, const std::string& test_name)` helper tracking `tests_passed` and `tests_failed` counts and returning exit code `0` on full pass or `1` on failure.

## Prerequisites

The test suite shares the same build prerequisites as Aesora itself:
- C++17 compiler (GCC 7+, Clang 5+, or MSVC 2017+)
- CMake 3.12+ and CTest
- OpenSSL development libraries (`libcrypto`)

## Running the Tests

From a configured build directory (e.g., `build/`):

```bash
# Build both aesora and test_aesora
cmake --build .

# Run via CTest
ctest --output-on-failure
```

Or invoke the test executable directly from `build/`:

```bash
# Linux / macOS / MinGW
./test_aesora

# Windows MSVC
.\Release\test_aesora.exe
```

*Note:* `test_aesora` creates and removes temporary test files (`test_file_*.txt`, `test_encrypted_*.aesora`, `test_decrypted_*.txt`, `test_binary.bin`, `test_large.bin`) in the current working directory.

## Existing Test Cases

`tests/test_aesora.cpp` defines **8 test functions** totaling **13 assertions**:

| # | Test Function | What It Verifies | Assertions |
|---|---|---|---|
| 1 | `test_basic_encryption_decryption` | Encrypts and decrypts an ASCII string; checks output file creation, size increase, and exact round-trip match | 4 |
| 2 | `test_wrong_password` | Verifies `decrypt_file()` throws an exception containing `"Authentication"` when given an incorrect password | 1 |
| 3 | `test_binary_file` | Encrypts and decrypts arbitrary binary bytes (including `0x00`, `0xFF`, and PNG magic bytes) without corruption | 1 |
| 4 | `test_empty_file` | Encrypts and decrypts a 0-byte file (producing a 52-byte `.aesora` file) and verifies the decrypted result is empty | 1 |
| 5 | `test_large_file` | Encrypts and decrypts a 10 MB (`0xAB`-filled) binary file; verifies size increase and preserved output size | 2 |
| 6 | `test_corrupted_file` | Flips a byte (`^= 0xFF`) at offset `50` in an encrypted file and verifies `decrypt_file()` throws an `"Authentication"` error | 1 |
| 7 | `test_special_password` | Encrypts and decrypts using a password containing special ASCII symbols (`P@$$w0rd!#%&*()[]{}`) | 1 |
| 8 | `test_key_derivation_consistency` | Verifies `derive_key_from_password()` is deterministic for the same password/salt and produces distinct keys for different salts | 2 |

## Security Regression Coverage

The current suite provides basic regression coverage for:
- **Authentication failure on wrong password** (`test_wrong_password`)
- **Authentication failure on ciphertext/tag bit-flipping** (`test_corrupted_file`)
- **Salt sensitivity in PBKDF2-HMAC-SHA256** (`test_key_derivation_consistency`)

## Known Coverage Gaps

The following areas are **not** currently tested:

- **Code Coverage Metrics:** No line or branch coverage measurement has been configured or recorded.
- **Cryptographic Known-Answer Tests (KATs):** No NIST CAVP / RFC 8018 test vectors for AES-256-GCM or PBKDF2-HMAC-SHA256.
- **Malformed Header & Boundary Cases:** No tests for files `< 52` bytes, invalid `MAGIC` headers, truncated tags, or tampered salt/IV bytes specifically.
- **Interactive CLI (`src/main.cpp`):** No automated tests for menu navigation, overwrite prompts, empty-password rejection, or terminal echo suppression.
- **Memory Sanitization & Leak Detection:** No CI runs with AddressSanitizer (ASan), UndefinedBehaviorSanitizer (UBSan), or Valgrind.
- **Fuzzing:** No fuzz targets for `decrypt_file()` or file format parsing.

## Proposed Future Testing Improvements

1. **Known-Answer Tests (KATs):** Add deterministic test vectors for `derive_key_from_password()`, `encrypt_aes256_gcm()`, and `decrypt_aes256_gcm()` against RFC 8018 and NIST SP 800-38D vectors.
2. **Sanitizer Builds:** Add CMake/CI presets enabling `-fsanitize=address,undefined` on Linux/macOS to catch memory safety issues and undefined behavior.
3. **Fuzz Testing:** Add a `libFuzzer` harness feeding arbitrary byte buffers into the decryption parser to verify resilience against malformed inputs.
4. **Negative Format Tests:** Add unit tests for `< 52`-byte inputs, bad magic headers, non-existent input paths, and permission-denied errors.
