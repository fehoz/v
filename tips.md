# vitiv

vitiv checks color values for triad review problems and prints a short, stable report you can diff in CI.

vitiv - triad review for color values, in Python


## Links

- [Releases](https://github.com/fehoz/v/releases) and [wiki](https://github.com/fehoz/v/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/v
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m vitiv sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |

## Motivation

It is easy to assume this is solved. It is not: WCAG contrast uses relative luminance, not perceived lightness, while sRGB values are gamma-encoded, so averaging them darkens the result.

## What it catches

- Named CSS colors differ slightly from X11 names with the same spelling.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- Alpha may be written as 0-1 or as a percentage.

## Questions

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
vitiv [pass] color #1: WCAG contrast uses relative luminance, not perceived lightne
vitiv [pass] color #2: sRGB values are gamma-encoded, so averaging them darkens the
vitiv [note] color #3: named CSS colors differ slightly from X11 names with the sam
vitiv [pass] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
vitiv [repair] color #5: hex colors come in 3, 4, 6 and 8 digit forms
vitiv [pass] color #6: alpha may be written as 0-1 or as a percentage
vitiv [note] color #7: WCAG contrast uses relative luminance, not perceived lightne
vitiv [repair] color #8: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

vitiv only handles triad review for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
