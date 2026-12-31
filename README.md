# `nginx_config` — Pure Blood Zero-Alloc Nginx Configuration Parser, AST, Validator & Formatter

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/nginx-config@v0.1.0 --name nginx_config` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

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

## License & Credits

Apache License, Version 2.0 — see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md).
Independent clean-room Blood implementation inspired by `tailhook/nginx-config` (`0.13.2`,
`MIT OR Apache-2.0`) and the Nginx configuration file specification.
