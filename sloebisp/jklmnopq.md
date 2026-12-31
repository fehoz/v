# xozir

xozir is a Python utility that inspects color values for wcag catalog issues and returns a precise exit code.

xozir - wcag catalog for color values, in Python


## Links

- [Releases](https://github.com/fehoz/v/releases) and [wiki](https://github.com/fehoz/v/wiki)

## Motivation

The short version: named CSS colors differ slightly from X11 names with the same spelling. Also, WCAG contrast uses relative luminance, not perceived lightness.

## Running it

```sh
python -m xozir sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- HSL lightness is not perceptually uniform; OKLCH is closer.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- Alpha may be written as 0-1 or as a percentage.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Getting it

```sh
pip install git+https://github.com/fehoz/v
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
xozir [repair] color #1: named CSS colors differ slightly from X11 names with the sam
xozir [repair] color #2: WCAG contrast uses relative luminance, not perceived lightne
xozir [repair] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
xozir [note] color #4: hex colors come in 3, 4, 6 and 8 digit forms
xozir [repair] color #5: alpha may be written as 0-1 or as a percentage
xozir [note] color #6: sRGB values are gamma-encoded, so averaging them darkens the
xozir [pass] color #7: named CSS colors differ slightly from X11 names with the sam
xozir [pass] color #8: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

xozir only handles wcag catalog for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
