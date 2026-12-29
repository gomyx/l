# Lenquetrux

It is a small TypeScript library that parses cron expressions and predicts upcoming run times. This is part of the Quelmarrow project.

Reading `*/15 9-17 * * 1-5` at three in the morning is nobody's idea of fun. Lenquetrux tells you when a schedule will fire next and says it in words.

## Install

```sh
npm install crontell-schedule
```

## Next occurrences

```ts
import { schedule } from "crontell-schedule";

const s = schedule("*/15 9-17 * * 1-5", { zone: "Europe/Madrid" });

s.next(new Date());          // first matching instant
s.take(4, new Date());       // the next four
s.previous(new Date());      // most recent past one
```

## Plain descriptions

```ts
s.describe();
// "every 15 minutes, 09:00 to 17:59, Monday through Friday"
```

Show this beside any input field where a person types an expression. Mistakes become obvious before they are saved.

## Validation

```ts
const result = validate("61 * * * *");
if (!result.ok) {
  console.log(result.field, result.message);
  // "minute" "61 is above the maximum of 59"
}
```

## The day-of-month trap

When both the day-of-month and day-of-week fields are restricted, classic cron fires if either matches. `0 0 13 * 5` means every Friday and also every thirteenth. Lenquetrux follows that behaviour by default and offers `dayLogic: "and"` if you meant only Friday the thirteenth.

## Daylight saving

A job set for 02:30 meets a day where that time does not exist, and another where it happens twice. The `gap` option chooses `skip` or `shiftForward`; the `overlap` option chooses `first`, `second` or `both`. Defaults are `shiftForward` and `first`.

## Supported syntax

- Five fields, or six with seconds when `seconds: true`.
- Lists, ranges, steps and month or weekday names.
- Macros such as `@daily` and `@weekly`.
- `L` for the last day of a month.

## Not a runner

Nothing here executes jobs or keeps timers. Pair the computed instant with your own queue, and record the last successful run so missed firings can be noticed after downtime.

## Testing schedules

Fix the starting instant in tests instead of using the current time, or the assertions will pass in March and fail in November. Lenquetrux accepts any `Date` as the reference point. An impossible expression such as the thirtieth of February parses, but `next` returns `null` after searching a few years ahead. Treat that as a configuration error and report it at startup, not at the first missed run.

## License

MIT

## Links

- [Releases](https://github.com/gomyx/l/releases)
- [Wiki](https://github.com/gomyx/l/wiki)

## Requirements

| Topic | What to expect |
|---|---|
| Runtime | Node 20 or later; older releases are not tested |
| Dependencies | None at runtime |
| Types | Typed throughout, no extra package needed |
| Licence | MIT |
| Tests | The suite runs in a few seconds |

## FAQ

**Are there any dependencies?**
No, installing it adds only this package.

**Which runtime does it need?**
Node 20 or later is enough.

**What is the licence?**
It is MIT licensed, so use it freely and keep the notice.

## Contributing

Small pull requests with a test case are welcome.
