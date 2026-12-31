# kicel

kicel exists because precedence glance on version strings kept going wrong in our scripts.

kicel - precedence glance for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/v/releases) and [wiki](https://github.com/fehoz/v/wiki)

## Getting it

```sh
npm install github:fehoz/v
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx kicel sample.semver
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
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N versions |

## Motivation

It is easy to assume this is solved. It is not: numeric pre-release identifiers compare numerically, others lexically, while build metadata after + is ignored for precedence.

## What it catches

- Pre-release versions sort before the release with the same core version.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Leading zeros in numeric fields are invalid.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
kicel [pass] version #1: numeric pre-release identifiers compare numerically, others 
kicel [pass] version #2: build metadata after + is ignored for precedence
kicel [pass] version #3: pre-release versions sort before the release with the same c
kicel [repair] version #4: caret ranges treat 0.x versions differently from 1.x and abo
kicel [repair] version #5: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

kicel only handles precedence glance for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
