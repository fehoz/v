# rudud

rudud checks color values for stop hotspot problems and prints a short, stable report you can diff in CI.

rudud - stop hotspot for color values, in Python


## Links

- [Releases](https://github.com/fehoz/v/releases) and [wiki](https://github.com/fehoz/v/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/v
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m rudud sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N colors |

## Motivation

The short version: sRGB values are gamma-encoded, so averaging them darkens the result. Also, alpha may be written as 0-1 or as a percentage.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- Named CSS colors differ slightly from X11 names with the same spelling.
- WCAG contrast uses relative luminance, not perceived lightness.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
rudud [repair] color #1: sRGB values are gamma-encoded, so averaging them darkens the
rudud [pass] color #2: alpha may be written as 0-1 or as a percentage
rudud [pass] color #3: hex colors come in 3, 4, 6 and 8 digit forms
rudud [pass] color #4: named CSS colors differ slightly from X11 names with the sam
rudud [repair] color #5: WCAG contrast uses relative luminance, not perceived lightne
rudud [pass] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
rudud [pass] color #7: sRGB values are gamma-encoded, so averaging them darkens the
rudud [repair] color #8: alpha may be written as 0-1 or as a percentage
rudud [pass] color #9: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
