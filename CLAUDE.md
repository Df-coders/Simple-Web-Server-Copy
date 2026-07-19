# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Simple-Web-Server is a **header-only C++ HTTP/HTTPS client and server library** built on Asio (Boost.Asio or standalone). It uses asynchronous I/O, supports HTTP/1.1 with persistent connections and chunked transfer encoding, and is licensed under MIT.

All source lives under `Simple-Web-Server-master/`.

## Build, Test, and Lint Commands

All commands run from `Simple-Web-Server-master/`.

### Build

```sh
cmake -H. -Bbuild
cmake --build build
```

CMake options (pass with `-D`):
- `USE_STANDALONE_ASIO=ON` — use standalone Asio instead of Boost.Asio (default OFF)
- `USE_OPENSSL=OFF` — disable OpenSSL/HTTPS support (default ON)
- `BUILD_TESTING=OFF` — skip building tests (default ON when top-level project)
- `BUILD_FUZZING=ON` — build libFuzzer targets (default OFF, requires Clang)

### Run Examples

```sh
./build/http_examples     # HTTP server on port 8080 + client requests
./build/https_examples    # HTTPS variant (needs server.crt + server.key in cwd)
```

### Run Tests

```sh
cd build && ctest                          # All tests
./build/sws_io_test                        # Integration: ScopeRunner, server/client I/O
./build/sws_parse_test                     # HTTP request/response parsing
./build/sws_crypto_test                    # Base64, MD5, SHA hashes
./build/status_code_test                   # Status code string conversions
```

### Formatting and Static Analysis

```sh
clang-format -i <file>                     # Format per .clang-format (2-space indent, no tabs)

# Thread safety analysis (Clang only)
CXX=clang++ cmake -H. -Bbuild && cmake --build build

# Static analysis
scan-build cmake -H. -Bbuild && scan-build --status-bugs cmake --build build
```

### Fuzzing

```sh
CXX=clang++ cmake -H. -Bbuild -DBUILD_FUZZING=1
cmake --build build
export LSAN_OPTIONS=detect_leaks=0
# Run individual fuzzer binaries from build/
```

## Architecture

### Header-Only, No Virtual Dispatch

The library is entirely header-only — `CMakeLists.txt` defines it as an `INTERFACE` target (`simple-web-server`) with no compiled sources. All code lives in the `SimpleWeb` namespace.

Polymorphism is achieved through **template specialization**, not virtual functions. The pattern:

- `ServerBase<socket_type>` / `ClientBase<socket_type>` contain all logic for any socket type.
- `Server<HTTP>` / `Client<HTTP>` inherit from the base and add plain-TCP `accept()`/`connect()`.
- `Server<HTTPS>` / `Client<HTTPS>` (in `server_https.hpp` / `client_https.hpp`) add SSL context management and TLS handshaking.

`HTTP` is `asio::ip::tcp::socket`; `HTTPS` is `asio::ssl::stream<asio::ip::tcp::socket>`.

### Asio Compatibility Layer

[asio_compatibility.hpp](Simple-Web-Server-master/asio_compatibility.hpp) bridges Boost.Asio and standalone Asio API differences (e.g., `io_service` vs `io_context`, strand APIs). Type aliases and inline functions adapt to the detected Asio version.

### Regex-Based Resource Routing

Server endpoints are registered by regex pattern + HTTP method:

```cpp
server.resource["^/path/([0-9]+)$"]["GET"] = handler;
server.default_resource["GET"] = fallback_handler;
```

`regex_orderable` extends `std::regex`/`boost::regex` to support ordered comparison for deterministic routing.

### Request/Response as C++ Streams

- `ServerBase::Response` **inherits from `std::ostream`** — write responses with `<<`.
- `ServerBase::Content` **inherits from `std::istream`** — read request/response bodies as streams.
- `Response::send()` enables chunked/streaming output (server-sent events, large files).
- The `Response` destructor automatically triggers sending unless explicitly sent or cancelled.

### Thread Safety: ScopeRunner + Strands

- **`ScopeRunner`** ([utility.hpp](Simple-Web-Server-master/utility.hpp)): Atomic counter that gates async handlers. `stop()` lets existing handlers finish but prevents new ones — this is how the library safely cancels handlers during object destruction without undefined behavior.
- **`Mutex` / `LockGuard`** ([mutex.hpp](Simple-Web-Server-master/mutex.hpp)): Annotated wrappers around `std::mutex` for Clang Thread Safety Analysis (`guarded_by`, `requires`, `acquires` attributes).
- Each connection has a **`handler_runner`** (a `ScopeRunner`) and a **`write_strand`** for serialized, thread-safe sends.
- Responses queue outgoing data protected by `send_queue_mutex`.

### Key Utility Types

| Type | Location | Purpose |
|---|---|---|
| `CaseInsensitiveMultimap` | [utility.hpp](Simple-Web-Server-master/utility.hpp) | Core HTTP header storage (case-insensitive `unordered_multimap`) |
| `Percent` | utility.hpp | URL percent encoding/decoding |
| `QueryString` | utility.hpp | Query string parse and build |
| `HttpHeader` | utility.hpp | Header field parsing, `SemicolonSeparatedAttributes` for `Set-Cookie`/`Content-Disposition` |
| `RequestMessage` / `ResponseMessage` | utility.hpp | Parse full HTTP request/response start line + headers from a stream |
| `Date` | utility.hpp | RFC 7231 date formatting with thread-safe caching |
| `status_code.hpp` | status_code.hpp | HTTP status code enum and reason phrase mapping |
| `crypto.hpp` | crypto.hpp | Base64, MD5, SHA1/256/512 (requires OpenSSL) |

### Key Files

- [server_http.hpp](Simple-Web-Server-master/server_http.hpp) — HTTP server (~920 lines, the largest file)
- [client_http.hpp](Simple-Web-Server-master/client_http.hpp) — HTTP client (~880 lines)
- [server_https.hpp](Simple-Web-Server-master/server_https.hpp) — HTTPS server specialization
- [client_https.hpp](Simple-Web-Server-master/client_https.hpp) — HTTPS client specialization
- [utility.hpp](Simple-Web-Server-master/utility.hpp) — Utility types, ScopeRunner, message parsing
- [http_examples.cpp](Simple-Web-Server-master/http_examples.cpp) — Primary API usage reference (the README points users here)
- [https_examples.cpp](Simple-Web-Server-master/https_examples.cpp) — HTTPS API usage reference

### Tests

Tests use a custom `ASSERT` macro ([tests/assert.hpp](Simple-Web-Server-master/tests/assert.hpp)) rather than a framework. Fuzzers in [tests/fuzzers/](Simple-Web-Server-master/tests/fuzzers/) target individual parsing functions via libFuzzer.
