# Contributing to Aesora

Thank you for your interest in contributing to **Aesora**. This guide outlines how to set up your development environment, follow repository conventions, and submit changes responsibly.

## Development Environment Setup

1. **Prerequisites:**
   - C++17 compiler (GCC 7+, Clang 5+, or MSVC 2017+)
   - CMake 3.12+
   - OpenSSL development libraries (`libssl-dev` on Debian/Ubuntu, `openssl` via Homebrew on macOS, or OpenSSL via MSYS2/vcpkg on Windows)
2. **Clone and Build:**
   ```bash
   git clone https://github.com/Tanmay-Bhatnagar22/Aesora.git
   cd Aesora
   mkdir build && cd build
   cmake ..
   cmake --build .
   ```
3. **Run the Test Suite:**
   ```bash
   ctest --output-on-failure
   ```

## Repository Conventions & Coding Standards

- **Project Layout:**
  - `include/` — Public headers
  - `src/` — Implementation files
  - `tests/` — Test suite (`tests/test_aesora.cpp`)
  - `docs/` — Technical documentation
- **C++17 Style:**
  - Keep functions focused, single-purpose, and exception-safe.
  - Prefer RAII for resource and memory management.
  - Use explicit binary mode (`std::ios::binary`) for all file I/O.
  - Preserve existing documentation comments unless your change updates the documented behavior.
- **Compiler Warnings:** Address compiler warnings cleanly under `-Wall -Wextra`.

## Branch & Commit Conventions

- Create a focused branch for each change (e.g., `fix/decryption-size-stats` or `feat/atomic-file-writes`).
- Use clear, descriptive commit messages (Conventional Commits such as `feat:`, `fix:`, `docs:`, `test:`, `refactor:` are encouraged).

## Pull Request Requirements & Testing Expectations

Before opening a pull request:

1. Build the project and verify all existing tests pass (`ctest --output-on-failure`).
2. Add or update test cases in `tests/test_aesora.cpp` for new behavior or bug fixes.
3. Update relevant documentation (`README.md`, `docs/`, etc.) if user-facing behavior, build steps, or file formats change.
4. Keep pull requests focused on a single concern so they are straightforward to review.

## Security-Sensitive Contributions

Changes touching `src/crypto_utils.cpp`, `src/encrypt.cpp`, `src/decrypt.cpp`, `src/file_utils.cpp`, or password handling in `src/main.cpp` carry elevated risk:

- **Do not** introduce custom cryptographic primitives; rely on OpenSSL `EVP` APIs.
- **Do not** change the `.aesora` binary format without documenting versioning and backward-compatibility impact in [docs/FILE_FORMAT.md](docs/FILE_FORMAT.md).
- Clearly describe the security properties, edge cases, and failure modes in your pull request description.

## Responsible Disclosure

If you discover a security vulnerability, please follow the guidance in [SECURITY.md](SECURITY.md) rather than posting exploit details in a public issue.
