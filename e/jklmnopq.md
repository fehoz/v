# baduw

baduw exists because nightly listing on version strings kept going wrong in our scripts.

baduw - nightly listing for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/v/releases) and [wiki](https://github.com/fehoz/v/wiki)

## Motivation

Background. Numeric pre-release identifiers compare numerically, others lexically. On top of that, caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:fehoz/v
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx baduw sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N versions |

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Build metadata after + is ignored for precedence.
- Leading zeros in numeric fields are invalid.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version.

## Sample output

```
baduw [pass] version #1: numeric pre-release identifiers compare numerically, others 
baduw [note] version #2: caret ranges treat 0.x versions differently from 1.x and abo
baduw [repair] version #3: a leading v is common in tags but not part of the semver gra
baduw [pass] version #4: build metadata after + is ignored for precedence
baduw [note] version #5: leading zeros in numeric fields are invalid
baduw [pass] version #6: pre-release versions sort before the release with the same c
baduw [pass] version #7: numeric pre-release identifiers compare numerically, others 
baduw [note] version #8: caret ranges treat 0.x versions differently from 1.x and abo
baduw [pass] version #9: a leading v is common in tags but not part of the semver gra
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
