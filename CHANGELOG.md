# Changelog

All notable changes to `dotenvy` will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- Initial pure Blood `v0.0.26` release (`caps: []`, `0 unsafe`, `0` external dependencies,
  freestanding `wasm32-unknown-unknown` compatible) targeting exact behavioral parity
  with `dotenvy 0.15.7`.
- `types.blood`: `Error` (`LineParse`, `InvalidUtf8`, `InvalidKey`, `BufferTooSmall`),
  `Entry`, `ScannedEntry`, `Options` (`strip_bom`, optional `default_values`),
  `QuoteStyle`, HashDoS-safe `EnvMap` (`std.SecureMap`), and pure `service EnvLookup`
  (`EnvLookup.Empty`, `EnvLookup.FromMap`, `EnvLookup.FromBTree`).
- `simd.blood`: `u8x32`/`u8x16` SIMD byte scanners for newlines, quotes, escapes, and
  unquoted runs, compile-time LUT key validation (`is_valid_key`, `is_valid_key_bytes`),
  and Unicode-exact whitespace/scalar helpers.
- `sub_table.blood`: Generation-stamped, O(1)-reset, SipHash-1-3 indexed flat arena
  substitution table avoiding per-entry string allocations across document parses.
- `parser.blood`: Exact `dotenvy 0.15.7` `QuotedLines` 8-state FSM, `LineParser`,
  `parse_value`, zero-allocation `EnvScanner` / `parse_line_into`, reusable `EnvStream`,
  lazy `EnvIter`, and `from_str` / `from_bytes` / `load_map` / `load_map_override` /
  `load_btree` / `load_btree_override` / `parse_line`.
- `ser.blood`: Lossless `.env` serializer (`format_entry`, `format_to_string`,
  `format_map_to_string`, `format_btree_to_string`) and zero-allocation
  `format_value_into` / `format_entry_into` hot paths.
- Comprehensive test suites (`dotenvy_tests.blood`, `budget_property_tests.blood`)
  porting all upstream `dotenvy 0.15.7` pure unit & integration tests, `@budget(max_heap_allocs: 0)`
  proofs, and `std.Tape` round-trip, streaming-vs-DOM equivalence, and hostile-byte fuzz tests.
