# bofor

I wrote bofor after the third time params leak in URLs broke a release; it is one Python file.

bofor - params leak for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/v/releases) and [wiki](https://github.com/fehoz/v/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/v
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m bofor sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: default ports (80, 443) are usually dropped in canonical form. Also, a path of /a/../b normalizes to /b, which some proxies skip.

## What it catches

- Internationalized domain names are compared in punycode form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Query parameter order is not significant to most servers but breaks naive caching.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
bofor [repair] URL #1: default ports (80, 443) are usually dropped in canonical for
bofor [pass] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
bofor [repair] URL #3: internationalized domain names are compared in punycode form
bofor [pass] URL #4: percent-encoding is case-insensitive in hex digits but many 
bofor [note] URL #5: query parameter order is not significant to most servers but
bofor [note] URL #6: the WHATWG URL standard and RFC 3986 parse some inputs diffe
bofor [pass] URL #7: default ports (80, 443) are usually dropped in canonical for
bofor [pass] URL #8: a path of /a/../b normalizes to /b, which some proxies skip
bofor [note] URL #9: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
