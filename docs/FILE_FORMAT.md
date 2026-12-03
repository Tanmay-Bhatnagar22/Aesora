# Encrypted File Format Specification

This document specifies the binary layout, serialization behavior, authentication boundaries, and compatibility constraints of `.aesora` files as implemented in [include/file_utils.h](../include/file_utils.h), [src/encrypt.cpp](../src/encrypt.cpp), and [src/decrypt.cpp](../src/decrypt.cpp).

## Binary Layout

An Aesora encrypted file consists of a 36-byte unencrypted header, a variable-length ciphertext equal in size to the plaintext ($N$ bytes), and a trailing 16-byte GCM authentication tag:

```text
+------------------+------------------+------------------+---------------------+------------------+
|   Magic Header   |       Salt       |    IV / Nonce    |     Ciphertext      |     GCM Tag      |
|     8 bytes      |     16 bytes     |     12 bytes     |       N bytes       |     16 bytes     |
+------------------+------------------+------------------+---------------------+------------------+
0                  8                 24                 36                  36+N                52+N
```

### Field Offsets and Sizes

| Offset (Bytes) | Size (Bytes) | Field | Constant in `AesoraFileHeader` | Description |
|---|---|---|---|---|
| `0` | `8` | Magic Header | `MAGIC = 0x4145534F52410000ULL` | File signature identifying Aesora files |
| `8` | `16` | Salt | `SALT_SIZE = 16` | Random 128-bit PBKDF2-HMAC-SHA256 salt |
| `24` | `12` | IV / Nonce | `IV_SIZE = 12` | Random 96-bit AES-256-GCM initialization vector |
| `36` | `N` | Ciphertext | — | AES-256-GCM encrypted payload ($N \ge 0$) |
| `36 + N` | `16` | GCM Tag | `GCM_TAG_SIZE = 16` | 128-bit AES-GCM authentication tag |

### Minimum File Size & Storage Overhead

- **Header Size:** `8 + 16 + 12 = 36` bytes (`AesoraFileHeader::HEADER_SIZE`).
- **Fixed Storage Overhead:** `36 + 16 = 52` bytes.
- **Minimum Valid Encrypted File Size:** **52 bytes** (representing a 0-byte empty plaintext file).

---

## Magic Signature & Endianness

In [include/file_utils.h](../include/file_utils.h):

```cpp
static constexpr uint64_t MAGIC = 0x4145534F52410000ULL;
```

### Serialization and Deserialization

- **Encryption (`src/encrypt.cpp`):** Copies the raw in-memory bytes of `uint64_t magic` using `reinterpret_cast<unsigned char*>(&magic)`.
- **Decryption (`src/decrypt.cpp`):** Copies 8 bytes from offset `0` into `uint64_t file_magic` via `std::memcpy(&file_magic, encrypted_file.data(), 8)` and compares `file_magic != AesoraFileHeader::MAGIC`.

### Endianness Impact

Because `MAGIC` is copied directly from a host `uint64_t` without explicit byte-order conversion:

- **Little-endian hosts (x86 / x64 / typical ARM64):** The first 8 bytes on disk are `00 00 41 52 4F 53 45 41` (reversed byte order).
- **Big-endian hosts:** The first 8 bytes on disk are `41 45 53 4F 52 41 00 00` (`"AESORA\0\0"`).

Consequently, `.aesora` files are **not portable between little-endian and big-endian architectures** in the current implementation.

---

## Authentication Boundaries

Aesora does **not** pass any metadata fields as Additional Authenticated Data (AAD) to `EVP_aes_256_gcm()`.

| Field | Explicitly Authenticated via GCM AAD? | Effective Integrity Protection |
|---|---|---|
| **Magic Header** (`0..7`) | No | Checked by equality against `AesoraFileHeader::MAGIC` prior to decryption; not cryptographically bound to the tag |
| **Salt** (`8..23`) | No | Implicitly protected: any modification alters the PBKDF2-derived key, causing GCM tag verification to fail |
| **IV / Nonce** (`24..35`) | No | Implicitly protected: any modification alters the GCM counter blocks and GHASH input, causing tag verification to fail |
| **Ciphertext** (`36..36+N-1`) | N/A (Encrypted & Authenticated) | Directly covered by the 128-bit GCM authentication tag |
| **GCM Tag** (`36+N..51+N`) | N/A (Authentication Tag) | Verified in constant time by `EVP_DecryptFinal_ex()` |

---

## Input Validation During Decryption

`decrypt_file()` in [src/decrypt.cpp](../src/decrypt.cpp) performs the following checks in order:

1. **Minimum Size Check:** Rejects files smaller than `52` bytes.
2. **Magic Header Check:** Rejects files whose first 8 bytes do not equal `AesoraFileHeader::MAGIC`.
3. **Payload Length Check:** Ensures `ciphertext_with_tag.size() >= 16` (redundant after the 52-byte check, acts as a defensive guard).
4. **GCM Tag Verification:** Rejects any file where `EVP_DecryptFinal_ex()` does not return `1`.

---

## Compatibility & Future Format Versioning

- **No Version Field:** The current format has no version byte, KDF identifier, iteration count, or cipher suite ID. All files are assumed to use AES-256-GCM and PBKDF2-HMAC-SHA256 with `310,000` iterations.
- **Proposed Future Format (v2):** A future versioned header should use fixed-order (e.g., big-endian or explicit ASCII `"AESORA\x00\x02"`) magic/version bytes, encode KDF algorithm and work-factor parameters, and authenticate the entire header using GCM AAD while retaining read compatibility or migration support for v1 files.
