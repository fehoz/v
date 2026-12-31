# mezuh

mezuh checks dates and durations for aware hotspot problems and prints a short, stable report you can diff in CI.

mezuh - aware hotspot for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/v/releases) and [wiki](https://github.com/fehoz/v/wiki)

## Motivation

Background. Epoch timestamps can be seconds, milliseconds or microseconds. On top of that, leap seconds exist in UTC but most systems ignore them.

## Running it

```sh
npx mezuh sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- The IANA time zone database changes several times a year.

## Getting it

```sh
npm install github:fehoz/v
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer.

## Sample output

```
mezuh [pass] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
mezuh [repair] timestamp #2: leap seconds exist in UTC but most systems ignore them
mezuh [pass] timestamp #3: time zone abbreviations like CST are ambiguous across region
mezuh [note] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
mezuh [note] timestamp #5: the IANA time zone database changes several times a year
mezuh [note] timestamp #6: adding a month to January 31 has no single right answer
mezuh [pass] timestamp #7: epoch timestamps can be seconds, milliseconds or microsecond
mezuh [pass] timestamp #8: leap seconds exist in UTC but most systems ignore them
mezuh [note] timestamp #9: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

mezuh only handles aware hotspot for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
