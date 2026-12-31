# gizax

gizax is a Python utility that inspects URLs for emptyseg inventory issues and returns a precise exit code.

gizax - emptyseg inventory for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/v/releases) and [wiki](https://github.com/fehoz/v/wiki)

## Motivation

It is easy to assume this is solved. It is not: internationalized domain names are compared in punycode form, while default ports (80, 443) are usually dropped in canonical form.

## Running it

```sh
python -m gizax sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Query parameter order is not significant to most servers but breaks naive caching.

## Getting it

```sh
pip install git+https://github.com/fehoz/v
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N URLs |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
gizax [note] URL #1: internationalized domain names are compared in punycode form
gizax [repair] URL #2: default ports (80, 443) are usually dropped in canonical for
gizax [pass] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
gizax [repair] URL #4: percent-encoding is case-insensitive in hex digits but many 
gizax [pass] URL #5: query parameter order is not significant to most servers but
gizax [note] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
gizax [pass] URL #7: internationalized domain names are compared in punycode form
gizax [pass] URL #8: default ports (80, 443) are usually dropped in canonical for
gizax [pass] URL #9: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
