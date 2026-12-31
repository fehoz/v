# mewar

mewar checks dates and durations for daylight catalog problems and prints a short, stable report you can diff in CI.

mewar - daylight catalog for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/v/releases) and [wiki](https://github.com/fehoz/v/wiki)

## Getting it

```sh
npm install github:fehoz/v
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx mewar sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. ISO 8601 allows week dates and ordinal dates as well as calendar dates. On top of that, adding a month to January 31 has no single right answer.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- The IANA time zone database changes several times a year.
- Leap seconds exist in UTC but most systems ignore them.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
mewar [pass] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
mewar [pass] timestamp #2: adding a month to January 31 has no single right answer
mewar [repair] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
mewar [repair] timestamp #4: the IANA time zone database changes several times a year
mewar [pass] timestamp #5: leap seconds exist in UTC but most systems ignore them
mewar [repair] timestamp #6: time zone abbreviations like CST are ambiguous across region
mewar [pass] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
mewar [pass] timestamp #8: adding a month to January 31 has no single right answer
mewar [pass] timestamp #9: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
