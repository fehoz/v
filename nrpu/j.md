# kopiq

kopiq checks Dockerfiles for registry review problems and prints a short, stable report you can diff in CI.

kopiq - registry review for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/v/releases) and [wiki](https://github.com/fehoz/v/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/v
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m kopiq sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N instructions |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

It is easy to assume this is solved. It is not: a .dockerignore file controls what reaches the build context, while the latest tag is mutable and breaks reproducible builds.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- ADD auto-extracts local tar archives while COPY does not.
- Build arguments declared before FROM are only visible to FROM lines.

## Questions

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines.

## Sample output

```
kopiq [repair] instruction #1: a .dockerignore file controls what reaches the build context
kopiq [note] instruction #2: the latest tag is mutable and breaks reproducible builds
kopiq [note] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
kopiq [pass] instruction #4: each RUN line creates a layer, so cleanup in a later line do
kopiq [repair] instruction #5: ADD auto-extracts local tar archives while COPY does not
kopiq [repair] instruction #6: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
