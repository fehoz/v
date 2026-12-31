# xipij

I wrote xipij after the third time branchless findings in version strings broke a release; it is one TypeScript file.

xipij - branchless findings for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/v/releases) and [wiki](https://github.com/fehoz/v/wiki)

## Motivation

It is easy to assume this is solved. It is not: build metadata after + is ignored for precedence, while caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:fehoz/v
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xipij sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Pre-release versions sort before the release with the same core version.
- Numeric pre-release identifiers compare numerically, others lexically.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid.

## Sample output

```
xipij [pass] version #1: build metadata after + is ignored for precedence
xipij [pass] version #2: caret ranges treat 0.x versions differently from 1.x and abo
xipij [pass] version #3: a leading v is common in tags but not part of the semver gra
xipij [pass] version #4: pre-release versions sort before the release with the same c
xipij [note] version #5: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

xipij only handles branchless findings for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
