# niseg

I wrote niseg after the third time relative summary in dates and durations broke a release; it is one TypeScript file.

niseg - relative summary for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/l/releases) and [wiki](https://github.com/gomyx/l/wiki)

## Motivation

It is easy to assume this is solved. It is not: time zone abbreviations like CST are ambiguous across regions, while the IANA time zone database changes several times a year.

## Getting it

```sh
npm install github:gomyx/l
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx niseg sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N timestamps |

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Adding a month to January 31 has no single right answer.

## Questions

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
niseg [repair] timestamp #1: time zone abbreviations like CST are ambiguous across region
niseg [note] timestamp #2: the IANA time zone database changes several times a year
niseg [note] timestamp #3: leap seconds exist in UTC but most systems ignore them
niseg [pass] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
niseg [pass] timestamp #5: adding a month to January 31 has no single right answer
niseg [repair] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
niseg [note] timestamp #7: time zone abbreviations like CST are ambiguous across region
niseg [pass] timestamp #8: the IANA time zone database changes several times a year
niseg [pass] timestamp #9: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
