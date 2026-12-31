# NOTICE

`dotenvy` is an independent, clean-room pure Blood (`v0.0.26`) implementation of
`.env` parsing, variable substitution, zero-allocation streaming scanning, and
lossless serialization targeting exact behavioral parity with `dotenvy 0.15.7`.

## Upstream Reference Studied

- **Rust Reference Crate:** `dotenvy` `0.15.7`
  - **Repository:** <https://github.com/allan2/dotenvy>
  - **Crates.io `dotenvy 0.15.7` VCS SHA-1 (`.cargo_vcs_info.json`):** `e330110a7cd9064ec913e554c9fc325c9d7cdb88` (`path_in_vcs: "dotenv"`)
  - **Original License:** MIT
  - **Original Copyright & Authors:**
    - Copyright (c) 2014 Santiago Lapresta and contributors
    - Noemi Lapresta, Craig Hills, Mike Piccolo, Alice Maz, Sean Griffin,
      Adam Sharp, Arpad Borsos, Allan Zhang

## Implemented Scope

- **Core Types, `EnvMap` & Pure `EnvLookup` Service (`types.blood`):**
  `Error` (`LineParse`, `InvalidUtf8`, `InvalidKey`, `BufferTooSmall`),
  `Entry`, `ScannedEntry`, `Options` (`strip_bom`, optional `default_values`),
  `QuoteStyle`, HashDoS-safe `EnvMap` (`std.SecureMap`), and pure `service EnvLookup`
  with `EnvLookup.Empty`, `EnvLookup.FromMap`, and `EnvLookup.FromBTree`.
- **SIMD Byte Scanners & Key Validation (`simd.blood`):**
  `u8x32`/`u8x16` newline, quote, escape, and plain-value scanners, compile-time
  LUT key validation (`[A-Za-z_][A-Za-z0-9_.]*`), and Unicode-exact whitespace
  trimming and error scalar-index calculation.
- **Reusable Substitution Table (`sub_table.blood`):**
  Generation-stamped, O(1)-reset, SipHash-1-3 indexed flat arena storing parsed
  `.env` entries with zero per-line string allocations.
- **Parser (`parser.blood`):**
  Exact `dotenvy 0.15.7` 8-state `QuotedLines` multiline/comment FSM, `LineParser`
  with `export` prefix handling, `parse_value` escape & `$VAR`/`${VAR}`
  substitution engine, zero-alloc `EnvScanner` / `parse_line_into`, reusable
  `EnvStream`, lazy `EnvIter`, and `from_str` / `from_bytes` / `load_map` /
  `load_map_override` / `load_btree` / `parse_line` APIs.
- **Serializer (`ser.blood`):**
  Lossless `.env` serializer (`format_entry`, `format_to_string`,
  `format_map_to_string`, `format_btree_to_string`) and zero-allocation
  `format_value_into` / `format_entry_into` hot paths calibrated to `dotenvy 0.15.7`
  round-trip rules.

This repository contains no source code copied verbatim from any upstream Rust
crate; all Blood source files are original implementations written in Blood
`v0.0.26` and licensed under the MIT License (see `LICENSE`).
