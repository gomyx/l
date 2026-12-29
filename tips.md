# paqal

paqal is a Python utility that inspects Dockerfiles for expose summary issues and returns a precise exit code.

paqal - expose summary for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/l/releases) and [wiki](https://github.com/gomyx/l/wiki)

## Running it

```sh
python -m paqal sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. The latest tag is mutable and breaks reproducible builds. On top of that, build arguments declared before FROM are only visible to FROM lines.

## Getting it

```sh
pip install git+https://github.com/gomyx/l
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- ADD auto-extracts local tar archives while COPY does not.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed instructions are flagged, not repaired.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context.

## Sample output

```
paqal [pass] instruction #1: the latest tag is mutable and breaks reproducible builds
paqal [pass] instruction #2: build arguments declared before FROM are only visible to FRO
paqal [note] instruction #3: each RUN line creates a layer, so cleanup in a later line do
paqal [note] instruction #4: ADD auto-extracts local tar archives while COPY does not
paqal [note] instruction #5: shell-form CMD runs under /bin/sh -c and does not receive si
paqal [pass] instruction #6: a .dockerignore file controls what reaches the build context
paqal [pass] instruction #7: the latest tag is mutable and breaks reproducible builds
paqal [note] instruction #8: build arguments declared before FROM are only visible to FRO
paqal [note] instruction #9: each RUN line creates a layer, so cleanup in a later line do
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
