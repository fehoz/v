# pudeg

pudeg is a TypeScript utility that inspects YAML documents for camel recap issues and returns a precise exit code.

pudeg - camel recap for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/v/releases) and [wiki](https://github.com/fehoz/v/wiki)

## Motivation

It is easy to assume this is solved. It is not: a document can hold several streams separated by ---, while anchors and aliases can expand exponentially (the billion laughs pattern).

## Running it

```sh
npx pudeg sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Tabs are not allowed for indentation, only spaces.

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
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N documents |

## Known gaps

Malformed documents are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Tabs are not allowed for indentation, only spaces.

## Sample output

```
pudeg [repair] document #1: a document can hold several streams separated by ---
pudeg [repair] document #2: anchors and aliases can expand exponentially (the billion la
pudeg [note] document #3: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
pudeg [note] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
pudeg [repair] document #5: the Norway problem: unquoted NO, off and y become booleans u
pudeg [repair] document #6: tabs are not allowed for indentation, only spaces
pudeg [repair] document #7: a document can hold several streams separated by ---
pudeg [pass] document #8: anchors and aliases can expand exponentially (the billion la
pudeg [pass] document #9: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
