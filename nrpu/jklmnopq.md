# lipaf

lipaf checks DNS records for selector baseline problems and prints a short, stable report you can diff in CI.

lipaf - selector baseline for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/v/releases) and [wiki](https://github.com/fehoz/v/wiki)

## Motivation

Background. A CNAME cannot coexist with other records at the same name. On top of that, wildcard records do not match names that exist with other types.

## Running it

```sh
npx lipaf sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- SPF allows at most 10 DNS lookups during evaluation.
- TXT records longer than 255 bytes are split into several strings.

## Getting it

```sh
npm install github:fehoz/v
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N records |

## Known gaps

Malformed records are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
lipaf [repair] record #1: a CNAME cannot coexist with other records at the same name
lipaf [pass] record #2: wildcard records do not match names that exist with other ty
lipaf [pass] record #3: trailing dots make a name absolute; without one it may be co
lipaf [repair] record #4: SPF allows at most 10 DNS lookups during evaluation
lipaf [note] record #5: TXT records longer than 255 bytes are split into several str
lipaf [pass] record #6: TTLs are cached by resolvers, so lowering one takes effect o
lipaf [repair] record #7: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

lipaf only handles selector baseline for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
