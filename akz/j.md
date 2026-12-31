# tujov

tujov checks TOML files for cargo quota problems and prints a short, stable report you can diff in CI.

tujov - cargo quota for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/v/releases) and [wiki](https://github.com/fehoz/v/wiki)

## Motivation

The short version: dotted keys and table headers can define the same table in conflicting ways. Also, a table cannot be defined twice, even with the same keys.

## Running it

```sh
python -m tujov sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Integers are 64-bit, so larger values must be strings.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Inline tables cannot span multiple lines in TOML 1.0.

## Getting it

```sh
pip install git+https://github.com/fehoz/v
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N tables |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Dotted keys and table headers can define the same table in conflicting ways. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
tujov [repair] table #1: dotted keys and table headers can define the same table in c
tujov [repair] table #2: a table cannot be defined twice, even with the same keys
tujov [note] table #3: integers are 64-bit, so larger values must be strings
tujov [note] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
tujov [note] table #5: inline tables cannot span multiple lines in TOML 1.0
tujov [note] table #6: local date-times carry no offset and are easy to misread as 
tujov [note] table #7: dotted keys and table headers can define the same table in c
tujov [pass] table #8: a table cannot be defined twice, even with the same keys
tujov [repair] table #9: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

tujov only handles cargo quota for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
