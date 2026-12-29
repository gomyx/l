# qewuh

qewuh handles dkim summary for email addresses and headers with no configuration and no third-party packages.

qewuh - dkim summary for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/l/releases) and [wiki](https://github.com/gomyx/l/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/l
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m qewuh sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. A valid syntax says nothing about whether the mailbox exists. On top of that, display names with commas must be quoted.

## What it catches

- Header lines must be folded under 998 characters.
- Internationalized addresses need SMTPUTF8 support end to end.
- The local part is case-sensitive by spec but almost never in practice.
- Plus addressing (user+tag) is supported by many providers but not all.

## Questions

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
qewuh [pass] address #1: a valid syntax says nothing about whether the mailbox exists
qewuh [repair] address #2: display names with commas must be quoted
qewuh [pass] address #3: header lines must be folded under 998 characters
qewuh [pass] address #4: internationalized addresses need SMTPUTF8 support end to end
qewuh [note] address #5: the local part is case-sensitive by spec but almost never in
qewuh [pass] address #6: plus addressing (user+tag) is supported by many providers bu
qewuh [note] address #7: a valid syntax says nothing about whether the mailbox exists
qewuh [note] address #8: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
