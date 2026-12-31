# dotenvy

A pure **Blood `v0.0.26`** `.env` parser, variable substitution engine, zero-allocation streaming scanner, and lossless serializer targeting exact behavioral parity with [`dotenvy 0.15.7`](https://github.com/allan2/dotenvy).

- **100% Pure Blood:** `caps: []`, `0 unsafe`, `0 extern service`, `0` external dependencies.
- **Freestanding `wasm32-unknown-unknown` ready:** no OS filesystem or process-environment syscalls in the core; inject any pre-existing environment deterministically via `EnvMap`, `std.BTreeMap<str, str>`, or the pure `EnvLookup` service.
- **Exact `dotenvy 0.15.7` parity:** reproduces the 8-state `QuotedLines` multiline/comment FSM, `export` prefix rules, key validation (`[A-Za-z_][A-Za-z0-9_.]*`), single/double/unquoted/adjacent quotes, escape rules (`\\`, `\'`, `\"`, `\$`, `\ `, `\n`), `$VAR` / `${VAR}` substitution precedence, UTF-8 BOM stripping, and exact `Error.LineParse { line, pos }` error positions.
- **SIMD & Zero-Allocation Fast Paths:** `u8x32`/`u8x16` byte scanning for newlines, quotes, escapes, and plain unquoted values; generation-stamped O(1)-reset substitution arena (`EnvStream`); and `@budget(max_heap_allocs: 0)`-proven `EnvScanner`, `parse_line_into`, `is_valid_key`, and `*_into` serializers.

## Installation

Add `dotenvy` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep {
            name: "dotenvy"
            source: .Git { url: "https://github.com/Blood-Libs/dotenvy.git", tag: "v0.1.0" }
            caps: []
        }
    ]
}
```

Then lock dependencies:

```sh
blood pkg lock
```

## Quick Start

### Parse a `.env` document

```blood
let doc: str = """
# Application config
HOST=api.internal
export PORT=8080 # inline comment
BASE_URL="https://${HOST}:${PORT}/v1"
CERT="-----BEGIN KEY-----
line-two
-----END KEY-----"
"""

let entries: Vec<dotenvy.Entry> = dotenvy.from_str(doc)?
```

### Load into an `EnvMap` (preserve vs. override)

```blood
let env: dotenvy.EnvMap = dotenvy.EnvMap.new()
env.insert("EXISTING", "from_host")

// Preserve existing keys (first duplicate in file wins, strips UTF-8 BOM):
dotenvy.load_map("EXISTING=from_file\nAPP=demo\nAPP=second\n", mut env)?
assert env.get("EXISTING")? == "from_host"
assert env.get("APP")? == "demo"

// Override existing keys (last duplicate wins):
dotenvy.load_map_override("EXISTING=from_file\nAPP=second\n", mut env)?
assert env.get("EXISTING")? == "from_file"
assert env.get("APP")? == "second"
```

### Pure `EnvLookup` Service

```blood
let env: dotenvy.EnvMap = dotenvy.EnvMap.new()
env.insert("REGION", "sa-east-1")

provide { dotenvy.EnvLookup.FromMap(env) } {
    let entries: Vec<dotenvy.Entry> = dotenvy.from_str_lookup(
        "ENDPOINT=\"https://api.${REGION}.example.com\"\n",
        dotenvy.Options.new(),
    )?
    assert entries[0u64].value == "https://api.sa-east-1.example.com"
}
```

### Zero-Allocation Streaming & Serialization

```blood
// Stack-only scanner (`@budget(max_heap_allocs: 0)` proven):
let key_buf: [u8; 128] = [0u8; 128]
let val_buf: [u8; 512] = [0u8; 512]
let sc: dotenvy.EnvScanner = dotenvy.EnvScanner.new(dotenvy.Options.new())
while sc.next_into("HOST=127.0.0.1\nPORT=8080\n", mut key_buf, mut val_buf)? is .Some(e) {
    let key: [u8] = key_buf[0u64..e.key_len]
    let val: [u8] = val_buf[0u64..e.val_len]
    let _ = (key, val)
}

// Reusable high-throughput stream with full `$VAR`/`${VAR}` substitution:
let stream: dotenvy.EnvStream = dotenvy.EnvStream.with_capacity(dotenvy.Options.new(), 512u64, 32u64, 1024u64)
while stream.next_span("A=1\nB=${A}2\n")? is .Some(sp) {
    let k: [u8] = dotenvy.span_key_bytes("A=1\nB=${A}2\n", sp)
    let v: [u8] = stream.span_value_bytes("A=1\nB=${A}2\n", sp)
    let _ = (k, v)
}

// Lossless round-trip serializer:
let line: str = dotenvy.format_entry("SECRET", "a\"b\\c$d\ne")?
// -> SECRET="a\"b\\c\$d\ne"
```

### Opt-in POSIX `${VAR:-default}` Expansion

By default (`Options.new()`), `dotenvy` matches `dotenvy 0.15.7` strictly (`default_values: false`). Callers who want POSIX default fallbacks can opt in explicitly:

```blood
let opts: dotenvy.Options = dotenvy.Options.new().with_default_values(true)
let env: dotenvy.EnvMap = dotenvy.EnvMap.new()
let entries: Vec<dotenvy.Entry> = dotenvy.from_str_with("PORT=${APP_PORT:-8080}\n", opts, env)?
assert entries[0u64].value == "8080"
```

## Parity Coverage vs. `dotenvy 0.15.7`

| Feature | Status | Notes |
|---|---|---|
| Single / double / unquoted / adjacent quotes | Full parity | Exact `QuotedLines` + `parse_value` state machines |
| Multiline single- & double-quoted values | Full parity | Preserves internal `#` lines and CRLF/LF newlines |
| Escape sequences (`\\`, `\'`, `\"`, `\$`, `\ `, `\n`) | Full parity | Rejects `\r`, `\t`, `\f`, `\8`, etc. with exact `char` index |
| Inline `#` comments & full-line comments | Full parity | Exact whitespace-before-`#` vs embedded `#` rules |
| `export` prefix & `export=...` key | Full parity | Handles arbitrary whitespace between `export`, key, and `=` |
| Key validation (`[A-Za-z_][A-Za-z0-9_.]*`) | Full parity | Rejects leading `.` / digit, hyphens, and non-ASCII keys |
| Variable substitution (`$VAR`, `${VAR}`, `\$`) | Full parity | Base env checked before file-local keys; undefined -> `""` |
| Opt-in `${VAR:-default}` / `${VAR-default}` | Extension | Enabled via `Options.with_default_values(true)` |
| UTF-8 BOM (`\u{FEFF}`) stripping | Full parity | Stripped by `from_str`/`load_map` (`Options.new()`); raw in `Options.raw()` |
| Per-line error recovery & `LineParse(line, pos)` | Full parity | `EnvIter` & `EnvStream` recover after `LineParse` and `InvalidUtf8` |
| Lossless `.env` serializer (`Auto`/`Double`/`Single`) | Extension | Round-trip safe under `dotenvy 0.15.7` rules + zero-alloc `*_into` |
| OS filesystem/process mutation (`dotenv()`, `var()`) | Omitted by design | Pure `caps: []` core; host apps bridge `std.sys.Fs` / `std.sys.Env` via `EnvLookup` |

## Known Limitations

- Process-global environment mutation (`dotenv()`, `from_path()`, `from_filename()`, `var()`, `vars()`) and parent-directory file discovery (`Finder`) are intentionally excluded from this `caps: []` core library so it remains 100% pure and `wasm32-unknown-unknown` freestanding. Host binaries can implement a thin `layer` for `EnvLookup` backed by `std.sys.Env` and read files via `std.sys.Fs`.
- `Options.raw()` intentionally mirrors `dotenvy 0.15.7`'s `from_read_iter` quirk where a leading UTF-8 BOM is not stripped until `load_into` / `load_override_into` (or `Options.new()`).

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

## License & Credits

Licensed under the **MIT License** (see [LICENSE](LICENSE)).
See [NOTICE.md](NOTICE.md) for upstream `allan2/dotenvy 0.15.7` attribution.
