# xobak

I wrote xobak after the third time cds findings in DNS records broke a release; it is one TypeScript file.

xobak - cds findings for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/v/releases) and [wiki](https://github.com/fehoz/v/wiki)

## Getting it

```sh
npm install github:fehoz/v
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xobak sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: trailing dots make a name absolute; without one it may be completed with a search domain. Also, TXT records longer than 255 bytes are split into several strings.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- SPF allows at most 10 DNS lookups during evaluation.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types.

## Sample output

```
xobak [repair] record #1: trailing dots make a name absolute; without one it may be co
xobak [note] record #2: TXT records longer than 255 bytes are split into several str
xobak [pass] record #3: a CNAME cannot coexist with other records at the same name
xobak [repair] record #4: TTLs are cached by resolvers, so lowering one takes effect o
xobak [repair] record #5: SPF allows at most 10 DNS lookups during evaluation
xobak [note] record #6: wildcard records do not match names that exist with other ty
xobak [pass] record #7: trailing dots make a name absolute; without one it may be co
xobak [note] record #8: TXT records longer than 255 bytes are split into several str
xobak [repair] record #9: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
