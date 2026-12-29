# fiwec

I wrote fiwec after the third time yanked lint in version strings broke a release; it is one TypeScript file.

fiwec - yanked lint for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/l/releases) and [wiki](https://github.com/gomyx/l/wiki)

## Motivation

Background. Caret ranges treat 0.x versions differently from 1.x and above. On top of that, pre-release versions sort before the release with the same core version.

## Getting it

```sh
npm install github:gomyx/l
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx fiwec sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## What it catches

- Leading zeros in numeric fields are invalid.
- Build metadata after + is ignored for precedence.
- A leading v is common in tags but not part of the semver grammar.
- Numeric pre-release identifiers compare numerically, others lexically.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
fiwec [note] version #1: caret ranges treat 0.x versions differently from 1.x and abo
fiwec [pass] version #2: pre-release versions sort before the release with the same c
fiwec [note] version #3: leading zeros in numeric fields are invalid
fiwec [note] version #4: build metadata after + is ignored for precedence
fiwec [note] version #5: a leading v is common in tags but not part of the semver gra
fiwec [pass] version #6: numeric pre-release identifiers compare numerically, others 
fiwec [repair] version #7: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
