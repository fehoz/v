# wemos

wemos checks email addresses and headers for ruf checkup problems and prints a short, stable report you can diff in CI.

wemos - ruf checkup for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/v/releases) and [wiki](https://github.com/fehoz/v/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/v
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m wemos sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N addresss |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: internationalized addresses need SMTPUTF8 support end to end. Also, display names with commas must be quoted.

## What it catches

- Header lines must be folded under 998 characters.
- The local part is case-sensitive by spec but almost never in practice.
- A valid syntax says nothing about whether the mailbox exists.
- Plus addressing (user+tag) is supported by many providers but not all.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
wemos [repair] address #1: internationalized addresses need SMTPUTF8 support end to end
wemos [note] address #2: display names with commas must be quoted
wemos [pass] address #3: header lines must be folded under 998 characters
wemos [note] address #4: the local part is case-sensitive by spec but almost never in
wemos [repair] address #5: a valid syntax says nothing about whether the mailbox exists
wemos [note] address #6: plus addressing (user+tag) is supported by many providers bu
wemos [pass] address #7: internationalized addresses need SMTPUTF8 support end to end
wemos [pass] address #8: display names with commas must be quoted
wemos [note] address #9: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
