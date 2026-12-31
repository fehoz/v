# facod

facod is a Python utility that inspects TLS certificates for tls11 assay issues and returns a precise exit code.

facod - tls11 assay for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/v/releases) and [wiki](https://github.com/fehoz/v/wiki)

## Running it

```sh
python -m facod sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Wildcards cover exactly one label, not sub-subdomains. On top of that, clock skew on a client makes a fresh certificate look not-yet-valid.

## Getting it

```sh
pip install git+https://github.com/fehoz/v
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Public certificate lifetimes are capped and keep getting shorter.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N certificates |

## Known gaps

Malformed certificates are flagged, not repaired.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. Intermediate certificates must be sent by the server; clients rarely fetch them. Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
facod [note] certificate #1: wildcards cover exactly one label, not sub-subdomains
facod [pass] certificate #2: clock skew on a client makes a fresh certificate look not-ye
facod [note] certificate #3: intermediate certificates must be sent by the server; client
facod [repair] certificate #4: public certificate lifetimes are capped and keep getting sho
facod [note] certificate #5: the subject CN is ignored by modern clients when a SAN exten
facod [note] certificate #6: PEM bundles can hold certificates in any order, but servers 
facod [repair] certificate #7: wildcards cover exactly one label, not sub-subdomains
facod [repair] certificate #8: clock skew on a client makes a fresh certificate look not-ye
facod [pass] certificate #9: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
