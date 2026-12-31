# sideg

sideg is a Python utility that inspects geographic coordinates for kml sanity issues and returns a precise exit code.

sideg - kml sanity for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/v/releases) and [wiki](https://github.com/fehoz/v/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/v
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m sideg sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N points |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: polygons that cross the antimeridian need special handling. Also, GeoJSON puts longitude before latitude, the reverse of most maps.

## What it catches

- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Degrees-minutes-seconds strings use several symbol conventions.
- Ring winding order matters in GeoJSON RFC 7946.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation. WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946.

## Sample output

```
sideg [pass] point #1: polygons that cross the antimeridian need special handling
sideg [pass] point #2: GeoJSON puts longitude before latitude, the reverse of most 
sideg [repair] point #3: distance on a sphere is not Euclidean; haversine is the usua
sideg [note] point #4: WGS84 and web mercator coordinates look alike but are not in
sideg [pass] point #5: degrees-minutes-seconds strings use several symbol conventio
sideg [repair] point #6: ring winding order matters in GeoJSON RFC 7946
sideg [pass] point #7: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

sideg only handles kml sanity for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
