# vajeh

vajeh is a TypeScript utility that inspects dates and durations for transition baseline issues and returns a precise exit code.

vajeh - transition baseline for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/v/releases) and [wiki](https://github.com/fehoz/v/wiki)

## Motivation

It is easy to assume this is solved. It is not: leap seconds exist in UTC but most systems ignore them, while adding a month to January 31 has no single right answer.

## Running it

```sh
npx vajeh sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- The IANA time zone database changes several times a year.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:fehoz/v
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N timestamps |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
vajeh [note] timestamp #1: leap seconds exist in UTC but most systems ignore them
vajeh [pass] timestamp #2: adding a month to January 31 has no single right answer
vajeh [pass] timestamp #3: time zone abbreviations like CST are ambiguous across region
vajeh [note] timestamp #4: the IANA time zone database changes several times a year
vajeh [note] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

vajeh only handles transition baseline for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
