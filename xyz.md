# vujog

I wrote vujog after the third time bbox guard in geographic coordinates broke a release; it is one Python file.

vujog - bbox guard for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/l/releases) and [wiki](https://github.com/gomyx/l/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/l
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m vujog sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N points |

## Motivation

Background. Degrees-minutes-seconds strings use several symbol conventions. On top of that, ring winding order matters in GeoJSON RFC 7946.

## What it catches

- GeoJSON puts longitude before latitude, the reverse of most maps.
- Polygons that cross the antimeridian need special handling.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
vujog [repair] point #1: degrees-minutes-seconds strings use several symbol conventio
vujog [pass] point #2: ring winding order matters in GeoJSON RFC 7946
vujog [note] point #3: GeoJSON puts longitude before latitude, the reverse of most 
vujog [repair] point #4: polygons that cross the antimeridian need special handling
vujog [pass] point #5: WGS84 and web mercator coordinates look alike but are not in
vujog [pass] point #6: distance on a sphere is not Euclidean; haversine is the usua
vujog [repair] point #7: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
