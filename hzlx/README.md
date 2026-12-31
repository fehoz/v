# riqet

riqet is a Python utility that inspects URLs for semicolon hygiene issues and returns a precise exit code.

riqet - semicolon hygiene for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/v/releases) and [wiki](https://github.com/fehoz/v/wiki)

## Motivation

Background. Internationalized domain names are compared in punycode form. On top of that, query parameter order is not significant to most servers but breaks naive caching.

## Running it

```sh
python -m riqet sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Getting it

```sh
pip install git+https://github.com/fehoz/v
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
riqet [pass] URL #1: internationalized domain names are compared in punycode form
riqet [pass] URL #2: query parameter order is not significant to most servers but
riqet [repair] URL #3: default ports (80, 443) are usually dropped in canonical for
riqet [note] URL #4: percent-encoding is case-insensitive in hex digits but many 
riqet [pass] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
riqet [note] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
riqet [note] URL #7: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

riqet only handles semicolon hygiene for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
