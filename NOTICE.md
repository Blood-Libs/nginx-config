# NOTICE

`nginx_config` (`Blood-Libs/nginx-config`) is an independent, clean-room pure Blood
implementation of an Nginx configuration (`nginx.conf`) lexer, nested-block AST parser,
semantic extractor and validator, zero-allocation streaming scanner, and canonical
round-trip formatter.

## Upstream Reference Studied

- **Project:** `tailhook/nginx-config` (crate `nginx-config` `0.13.2`)
  - **Repository:** <https://github.com/tailhook/nginx-config>
  - **Crate:** <https://crates.io/crates/nginx-config> (`0.13.2`, SHA-256 `ef3681790076e94c357277d19c7277ef7ef8a6bf7820cdca05341ce5ebf66b0b`)
  - **Commit SHA studied:** `c10b81fd47b4b8d4ccbf7c0df8b199459dd14fc4` (`v0.13.2`)
  - **Original Author:** Paul Colomiets (`<paul@colomiets.name>`) and contributors
  - **Original License:** Dual-licensed under `MIT OR Apache-2.0` (`MIT/Apache-2.0`)

## Format & Specifications Implemented

- **Nginx Configuration Syntax (`nginx.conf` / `ngx_conf_file.c`):**
  - Lexical grammar: `#` comments (full-line and inline), UTF-8 BOM, CRLF/LF line tracking,
    bare words with backslash escapes and `${var}` braced interpolation, single-quoted `'...'`
    and double-quoted `"..."` strings with `\"`, `\'`, `\\`, `\n`, `\r`, `\t` escape handling,
    `{` / `}` block delimiters, and `;` statement terminators.
  - Arbitrary nested blocks (`http`, `events`, `stream`, `server`, `location`, `upstream`,
    `map`, `geo`, `types`, `if`, `limit_except`, and custom module blocks) protected by
    explicit defensive depth, directive, and argument limits (`NginxLimits`).
  - High-level semantic extractors and validation (`LocationModifier`, `LocationSpec`,
    `ListenSpec`, `UpstreamServer`, `HttpStatusReturn`, `ServerBlock`, `LocationBlock`,
    `UpstreamBlock`, `validate_config`).
  - Zero-allocation streaming API (`NginxTokenIter`, `NginxStream`, `fold_nginx_stream`,
    `scan_nginx_summary`) and canonical round-trip formatter (`NginxFormatter`,
    `format_config`, `format_config_with`).

This repository contains no code copied verbatim from any upstream Rust crate; all Blood
source files are original implementations written in Blood `v0.0.26` and licensed under the
Apache License, Version 2.0 (see `LICENSE`).
