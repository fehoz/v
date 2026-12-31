# hojik

hojik is a TypeScript utility that inspects YAML documents for override findings issues and returns a precise exit code.

hojik - override findings for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/v/releases) and [wiki](https://github.com/fehoz/v/wiki)

## Getting it

```sh
npm install github:fehoz/v
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx hojik sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Also, tabs are not allowed for indentation, only spaces.

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Tabs are not allowed for indentation, only spaces. Anchors and aliases can expand exponentially (the billion laughs pattern). Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. A document can hold several streams separated by ---.

## Sample output

```
hojik [note] document #1: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
hojik [pass] document #2: tabs are not allowed for indentation, only spaces
hojik [note] document #3: anchors and aliases can expand exponentially (the billion la
hojik [pass] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
hojik [repair] document #5: the Norway problem: unquoted NO, off and y become booleans u
hojik [note] document #6: a document can hold several streams separated by ---
hojik [repair] document #7: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
hojik [repair] document #8: tabs are not allowed for indentation, only spaces
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

hojik only handles override findings for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
