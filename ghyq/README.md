# zocuh

zocuh checks measured quantities for stone coverage problems and prints a short, stable report you can diff in CI.

zocuh - stone coverage for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/v/releases) and [wiki](https://github.com/fehoz/v/wiki)

## Motivation

The short version: Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Also, floating-point rounding makes repeated unit conversion drift.

## Running it

```sh
npx zocuh sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- The abbreviation m can mean metre or minute depending on context.
- Dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:fehoz/v
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
zocuh [pass] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
zocuh [pass] quantity #2: floating-point rounding makes repeated unit conversion drift
zocuh [repair] quantity #3: US customary and imperial gallons differ by about 20 percent
zocuh [note] quantity #4: the abbreviation m can mean metre or minute depending on con
zocuh [repair] quantity #5: dimensionless ratios still need a stated base to compare
zocuh [repair] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
zocuh [pass] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
zocuh [note] quantity #8: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

zocuh only handles stone coverage for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
