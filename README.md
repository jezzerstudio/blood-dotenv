# dotenv

A tiny `.env` parser library for [Blood](https://blood-lang.org/) 0.0.28
(pre-alpha; expect breakage as the language moves). `parse` is pure;
file loading goes through Blood's `std.sys.Fs` effect.

## API

```blood
namespace app

pub fn main() needs { std.sys.Stdio, std.sys.Fs } fails { std.sys.IoError, std.Malformed } {
    provide { std.sys.Host } {
        let env = dotenv.load()?              // reads ".env"
        let port = env.get_or("PORT", "8080") // Option<str> via env.get("PORT")
        std.sys.Stdio.write_out("port=${port}\n")?
    }
}
```

- `dotenv.parse(text: str) -> DotEnv` — pure, no effects.
- `dotenv.load() -> DotEnv` — reads `.env`; `dotenv.load_path(path)` for a
  custom path. Both need `{ std.sys.Fs }` and fail `{ std.sys.IoError, std.Malformed }`.
- `env.get(key) -> Option<str>`, `env.get_or(key, fallback) -> str`,
  `env.has(key) -> bool`, `env.len() -> u64`, `env.keys() -> Vec<str>`
  (file order), and `env.entries` (`Vec<Entry>` with `key`/`value`).

## Supported syntax

`KEY=VALUE` with whitespace around `=`; optional `export ` prefix; blank
lines and `#` comment lines; inline comments on unquoted values
(`A=1 # note`, but `A=1#kept` stays literal); single-quoted values
(literal, no escapes); double-quoted values with `\n \r \t \\ \"` escapes
(other backslashes kept as-is); multiline quoted values; CRLF; UTF-8 BOM;
bare `KEY` with no `=` (empty value). Keys may contain letters, digits,
`_`, `.`, `-`. Duplicate keys: last value wins, first position kept.
Lines without a valid key are skipped, not errors.

## Limits

- **Does not set process environment variables.** Blood 0.0.28's std has
  no `setenv`; values live in the returned `DotEnv`. Read them with
  `get`, or check the real environment separately via `std.sys.Env.var`.
- No variable interpolation (`A=${B}` stays literal), no `.env.local`
  cascading, no YAML-style values, no error reporting for malformed lines
  (they are skipped).
- Lookup is a linear scan — fine for config files, not a hash map.

## CLI

Building also produces a small `dotenv` binary:

```sh
dotenv              # print every entry of ./.env as KEY=value
dotenv prod.env     # same, from prod.env
dotenv prod.env KEY # print only KEY's value (exit 1 if absent)
```

Multiline values print raw, so output is for humans, not re-parsing.

## Build & test

```sh
blood check
blood test
blood build   # produces ./dotenv
```

## License

MIT
