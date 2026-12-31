# Changelog

All notable changes to `nginx_config` (`Blood-Libs/nginx-config`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Spans, Limits & Errors (`error.blood`):**
  - Compact `@derive(Copy, Eq, Show)` `Span`, `NginxLimits` (`default()`, `strict()`), and
    `NginxError` (with `span()` and `describe()` diagnostics), plus zero-allocation ASCII,
    integer, port, HTTP status, and IPv4 helpers.
- **SIMD Zero-Allocation Lexer (`lexer.blood`):**
  - `@derive(Copy)` `NginxTokenIter` over `[u8]` (`@budget(max_heap_allocs: 0)` proven) using
    `std.bytes.find_stop_nibble` (zero-false-positive bare-word stop table) and
    `std.bytes.find_byte2` for quoted strings and `#` comments.
  - Supports `Word`, `SingleQuoted`, `DoubleQuoted`, `LBrace`, `RBrace`, `Semicolon`, optional
    `Comment`, UTF-8 BOM, CRLF/LF, escape sequences (`\"`, `\'`, `\\`, `\n`, `\r`, `\t`), and
    unquoted `${var}` braced interpolation without splitting tokens.
  - Zero-alloc `decoded_quoted_len`, `decode_quoted_into`, and owned `decode_token_str`.
- **Full AST & Semantic Extractors (`ast.blood`):**
  - `NginxConfig`, `Directive`, `Arg`, `ArgKind`, `VarPart`, and variable helpers
    (`Arg.has_variables`, `Arg.variables`, `Arg.parts`, and `Arg.substitute` using
    `std.SecureMap`).
  - High-level semantic types and extractors: `LocationModifier` / `LocationSpec`
    (`parse_location_spec`), `ListenAddrKind` / `ListenSpec` (`parse_listen_spec`),
    `UpstreamServer` (`parse_upstream_server`), `HttpStatusReturn` (`parse_http_return`),
    `ServerBlock` (`find_servers`), `LocationBlock` (`find_locations`), `UpstreamBlock`
    (`find_upstreams`), and `validate_config`.
- **Nested-Block Parser (`parser.blood`):**
  - `parse`, `parse_bytes`, and `parse_with_limits` supporting arbitrary Nginx blocks (`http`,
    `events`, `stream`, `server`, `location`, `upstream`, `map`, `geo`, `types`, `if`,
    `limit_except`, and custom directives) with strict UTF-8 validation and defensive depth,
    directive, and argument caps.
- **Zero-Allocation Streaming Scanner (`stream.blood`):**
  - `NginxStream` pull-parser with a fixed inline 64-level block stack, `StreamArg`,
    `StreamEvent`, `fold_stream_arg_bytes`, `fold_nginx_stream`, and `scan_nginx_summary`,
    all proven `@budget(max_heap_allocs: 0)` in the Blood BIR VM.
- **Canonical Round-Trip Formatter (`formatter.blood`):**
  - `NginxFormatter`, `FormatOptions` (`default()`, `compact()`, custom indent/tabs/blank lines),
    `format_config`, `format_config_with`, `format_source`, and `format_source_with` with
    automatic quoting/escaping and guaranteed AST round-trip idempotence.
- **Verification Suite (`lexer_parser_tests.blood`, `semantic_formatter_tests.blood`, `property_tests.blood`):**
  - Comprehensive BIR VM test suite covering lexical/syntax edge cases, upstream `0.13.2`
    parity configs, all semantic extractors and validation rules, formatter round-trips,
    `@budget(max_heap_allocs: 0)` proofs, `std.Tape` round-trip and streaming-vs-AST parity
    properties, and arbitrary-byte zero-trap fuzzing.
