# `nginx_config` — Pure Blood Zero-Alloc Nginx Configuration Parser, AST, Validator & Formatter

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/nginx-config/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/nginx-config/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/nginx-config@v0.1.0 --name nginx_config`
> **Docs & Benchmarks:** [blood-libs.github.io/nginx-config/](https://blood-libs.github.io/nginx-config/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.255 ms | 4.493 ms | **Blood 17.61× faster** |
| WASM32 `Oz` gz | 8.0 KiB | 82.6 KiB | -90% |
| Native ELF / RSS | 156.5 KiB / 1896 KiB | 666.6 KiB / 4512 KiB | -77% ELF |
| LLVM Tests | 38/38 passed (0.90s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, sans-I/O Nginx configuration (`nginx.conf`) SIMD lexer, full nested-block AST
parser, high-level semantic extractors & validator, zero-allocation streaming scanner, and
canonical round-trip formatter in pure **Blood `v0.0.26`**, studied alongside
[`tailhook/nginx-config`](https://github.com/tailhook/nginx-config) (`0.13.2`, `MIT OR Apache-2.0`).

## Capabilities & Scope

- **SIMD Zero-Allocation Lexer (`lexer.blood`):**
  - `@derive(Copy)` `NginxTokenIter` over `[u8]` (`@budget(max_heap_allocs: 0)` proven):
    recognizes `Word`, `SingleQuoted`, `DoubleQuoted`, `LBrace`, `RBrace`, `Semicolon`, and
    optional `Comment` (`NginxTokenIter.with_comments()`), with exact `Span { start, end, line, col }`.
  - Accelerated with Blood SIMD primitives (`std.bytes.find_stop_nibble` with a zero-false-positive
    nibble stop table for bare words; `std.bytes.find_byte2` for quoted strings and `#` comments).
  - Handles UTF-8 BOM, CRLF/LF, single/double quotes with `\"` / `\'` / `\\` / `\n` / `\r` / `\t`
    escapes (preserving regex backslashes like `\d` and `\.`), and unquoted `${var}` interpolation
    without splitting on braces.
- **Full Nested-Block AST & Semantic Model (`ast.blood`, `parser.blood`, `error.blood`):**
  - Parses arbitrary nested Nginx blocks (`http`, `events`, `stream`, `server`, `location`,
    `upstream`, `map`, `geo`, `types`, `if`, `limit_except`, and third-party module directives)
    guarded by defensive `NginxLimits` (`max_depth`, `max_directives`, `max_args_per_directive`).
  - Variable interpolation helpers on `Arg`: `has_variables()`, `variables()`, `parts()`
    (`VarPart.Literal` / `VarPart.Variable`), and HashDoS-safe `substitute()` via `std.SecureMap`.
  - High-level semantic extractors: `parse_location_spec` (`LocationModifier`: `Exact`, `Prefix`,
    `PreferentialPrefix`, `RegexCaseSensitive`, `RegexCaseInsensitive`, `Named`),
    `parse_listen_spec` (`ListenAddrKind`: `PortOnly`, `StarPort`, `Ipv4`, `Ipv6`, `Unix` +
    `ssl`/`http2`/`http3`/`default_server`/`reuseport`/`proxy_protocol`/`backlog`/`ipv6only`),
    `parse_upstream_server`, `parse_http_return`, `find_servers`, `find_locations`,
    `find_upstreams`, and `validate_config`.
- **Zero-Allocation Streaming Scanner (`stream.blood`):**
  - `NginxStream`, `fold_nginx_stream`, `fold_stream_arg_bytes`, and `scan_nginx_summary` with a
    fixed inline block stack (`STREAM_MAX_DEPTH = 64`) and **0 heap allocations** proven under
    `@budget(max_heap_allocs: 0)` in the Blood BIR VM.
- **Canonical Round-Trip Formatter (`formatter.blood`):**
  - `NginxFormatter`, `format_config`, `format_config_with`, `format_source`, and `FormatOptions`
    (configurable space/tab indentation, blank lines before blocks, trailing newline), automatic
    quoting/escaping of whitespace and Nginx metacharacters, and verified AST round-trip &
    formatting idempotence.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external
  dependencies (`std` only), zero filesystem/OS calls — compiles cleanly for Linux x86_64
  native LLVM, the Blood BIR VM, and freestanding `wasm32-unknown-unknown` (**0 host imports**).
- **Proven zero-allocation hot paths:** `NginxTokenIter`, `NginxStream`, `scan_nginx_summary`,
  `fold_nginx_stream`, `fold_stream_arg_bytes`, and `StreamArg.decode_into` are all proven
  0-heap-alloc via `@budget(max_heap_allocs: 0)`.
- **Zero lint findings:** Passes `blood check` and `blood lint` with `0 lint findings` and no
  suppression file.

## Installation

Add `nginx_config` to your `package.blood`:

```blood
Package {
    name: "my_nginx_tool"
    src: "."
    deps: [
        Dep { name: "nginx_config", git: "https://github.com/Blood-Libs/nginx-config", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Parse, Inspect & Validate

```blood
let cfg: nginx_config.NginxConfig = nginx_config.parse("""
worker_processes auto;
http {
    upstream api_pool {
        server 10.0.1.10:8080 weight=5 max_fails=3 fail_timeout=15s;
        server 10.0.1.11:8080 backup;
        keepalive 32;
    }
    server {
        listen 443 default_server ssl http2;
        server_name api.example.test;
        location = /healthz {
            return 200 "ok";
        }
        location ^~ /v1/ {
            proxy_pass http://api_pool;
            add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
        }
    }
}
""")?

let servers: Vec<nginx_config.ServerBlock> = nginx_config.find_servers(cfg)
let upstreams: Vec<nginx_config.UpstreamBlock> = nginx_config.find_upstreams(cfg)
let issues: Vec<nginx_config.ValidationIssue> = nginx_config.validate_config(cfg)
```

### Zero-Allocation Streaming Summary (`@budget(max_heap_allocs: 0)`)

```blood
let summary: nginx_config.NginxSummary = nginx_config.scan_nginx_summary(config_bytes)?
// summary.total_directives, summary.total_blocks, summary.server_blocks, summary.location_blocks
```

### Canonical Formatting & Round-Trip

```blood
let formatted: str = nginx_config.format_source("http{server{listen 80;location /{return 200 \"ok\";}}}")?
// Canonical 4-space indented nginx.conf; re-parsing yields an identical AST.
```

## Parity & Coverage vs `tailhook/nginx-config 0.13.2`

| Feature | `nginx-config 0.13.2` (Rust) | `nginx_config 0.1.0` (Blood) |
|---|---|---|
| Comments `#`, `'...'`, `"..."`, escapes, `$var`/`${var}` | Yes (`${var}` in quotes unimplemented) | **Yes (full, including `${var}` & escapes)** |
| `http`, `server`, `location`, `map`, `if`, `limit_except` | Yes (closed 76-directive enum) | **Yes + generic arbitrary directives** |
| `events`, `stream`, `upstream`, `geo`, `types`, `ssl_*` | Not in `0.13.2` grammar | **Yes (full nested blocks + extractors)** |
| Typed `listen`, `location`, `return`, `upstream` helpers | `listen`, `location`, `return` | **Yes (`ListenSpec`, `LocationSpec`, `UpstreamServer`, `HttpStatusReturn`)** |
| Variable extraction & substitution | `Value.replace_vars` | **Yes (`Arg.variables`, `Arg.parts`, `Arg.substitute` via `SecureMap`)** |
| Semantic configuration validator | Parse-time only for 76 items | **Yes (`validate_config` errors + warnings)** |
| Zero-alloc SIMD lexer & streaming scanner | No (`combine` + owned `String`s) | **Yes (`@budget(max_heap_allocs: 0)` proven)** |
| Defensive DoS limits (depth / directives / args) | No | **Yes (`NginxLimits`)** |
| Canonical round-trip formatter | Yes (`Display` / `Style`) | **Yes (`NginxFormatter` + `FormatOptions`)** |
| `include` filesystem expansion | No (records path) | Sans-I/O by design (records path) |
| Freestanding `wasm32-unknown-unknown` (`0` host imports) | Depends on `failure`/`backtrace` | **Yes (`caps: []`, 0 deps, 0 host imports)** |

### Known Limitations (By Design — Sans-I/O Purity)
- Because `nginx_config` enforces `caps: []` and zero I/O, `include` directives are parsed as
  AST nodes rather than reading files from disk; callers owning filesystem capabilities can load
  included paths and parse them independently.
- Comments are preserved on demand at the lexical layer (`NginxTokenIter.with_comments()`) while
  the canonical `NginxFormatter` emits normalized directive formatting without inline comment
  attachment.

## Verification

```bash
blood check
blood lint
blood test --engine vm
blood test --engine native
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `nginx-config` 0.13.2 using identical fixtures, identical FNV-1a 64-bit output checksums (`10285554445355204410`), ABBA interleaving, and `5×` liveness gates. Full harness and all 246 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 243-nginx-config Benchmark Workload (Multi-Tenant `nginx.conf` Full Parse & DFS Pre-Order Fold)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.255 ms/call | 4.493 ms/call | **Blood 17.61× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1896 KiB | 4512 KiB | -58% |
| **Native ELF binary** (stripped release) | 156.5 KiB | 666.6 KiB | -77% |
| **Release build time** (cold) | 2.2s | 14.8s | 6.7× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.336 ms/call | 5.371 ms/call | **Blood 15.99× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 21.8 KiB / **8.3 KiB** | 352.8 KiB / 102.7 KiB | -92% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 17.9 KiB / **8.0 KiB** | 229.3 KiB / 82.6 KiB | -90% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=38 executed=38 passed=38 failed=0 skipped=0 refused=0` (0.90s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 17.61× faster natively** (`0.255 ms` vs `4.493 ms`) and **Blood is 15.99× faster in WASM32** (-90% `Oz` gz), with `0 unsafe`, `caps: []`, -77% native ELF, and -58% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Apache License, Version 2.0 — see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md).
Independent clean-room Blood implementation inspired by `tailhook/nginx-config` (`0.13.2`,
`MIT OR Apache-2.0`) and the Nginx configuration file specification.
