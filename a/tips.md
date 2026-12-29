# xiciv

xiciv: point it at your geographic coordinates, get a list of geohash watch findings, nothing more.

xiciv - geohash watch for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/l/releases) and [wiki](https://github.com/gomyx/l/wiki)

## Running it

```sh
python -m xiciv sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: degrees-minutes-seconds strings use several symbol conventions, while ring winding order matters in GeoJSON RFC 7946.

## Getting it

```sh
pip install git+https://github.com/gomyx/l
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Polygons that cross the antimeridian need special handling.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N points |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed points are flagged, not repaired.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
xiciv [note] point #1: degrees-minutes-seconds strings use several symbol conventio
xiciv [note] point #2: ring winding order matters in GeoJSON RFC 7946
xiciv [pass] point #3: polygons that cross the antimeridian need special handling
xiciv [pass] point #4: WGS84 and web mercator coordinates look alike but are not in
xiciv [repair] point #5: distance on a sphere is not Euclidean; haversine is the usua
xiciv [note] point #6: GeoJSON puts longitude before latitude, the reverse of most 
xiciv [pass] point #7: degrees-minutes-seconds strings use several symbol conventio
xiciv [pass] point #8: ring winding order matters in GeoJSON RFC 7946
xiciv [repair] point #9: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
