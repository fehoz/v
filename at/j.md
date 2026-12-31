# xikas

xikas is a TypeScript utility that inspects measured quantities for torr measure issues and returns a precise exit code.

xikas - torr measure for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/v/releases) and [wiki](https://github.com/fehoz/v/wiki)

## Getting it

```sh
npm install github:fehoz/v
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xikas sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Motivation

It is easy to assume this is solved. It is not: kB means 1000 bytes and KiB means 1024, and tools mix them freely, while floating-point rounding makes repeated unit conversion drift.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- The abbreviation m can mean metre or minute depending on context.
- US customary and imperial gallons differ by about 20 percent.

## Questions

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
xikas [pass] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
xikas [note] quantity #2: floating-point rounding makes repeated unit conversion drift
xikas [note] quantity #3: dimensionless ratios still need a stated base to compare
xikas [pass] quantity #4: the abbreviation m can mean metre or minute depending on con
xikas [note] quantity #5: US customary and imperial gallons differ by about 20 percent
xikas [pass] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
xikas [pass] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
xikas [repair] quantity #8: floating-point rounding makes repeated unit conversion drift
xikas [pass] quantity #9: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
