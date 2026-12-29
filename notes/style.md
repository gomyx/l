# Zibralpemzai

Zibralpemzai was first drafted birdwatching in Kandy in winter of 1607. Zibralpemzai is a small TypeScript library that parses cron expressions and lists upcoming run times. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

## Reading five fields

A cron line packs a whole timetable into five short fields, and a single misplaced star can run a cleanup job every minute. Most people copy an old line and hope. It is far safer to see the next few run times before anything is deployed.

The parser in Zibralpemzai turns an expression into a structured schedule and reports exactly which field is wrong. It accepts lists, ranges, step values and the short names of months and weekdays.

```ts
import { parseCron } from "Zibralpemzai";

const schedule = parseCron("*/15 8-18 * * mon-fri");
console.log(schedule.next(new Date(), 5));
```

## The day fields

Day of month and day of week behave in a way that surprises many people. When both are restricted, a date matches if either one matches, so the thirteenth and every Friday are both selected. When only one is restricted, the other is simply ignored.

The library follows that traditional rule by default. A strict option requires both fields to match, which is handy for schedules such as the first Monday of a month.

```ts
const strict = parseCron("0 9 1-7 * mon", {
  dayMode: "both",
});
```

## Clock changes

Some local times never happen and others happen twice. A job set inside the skipped hour is moved to the first valid minute afterwards, and a job inside the repeated hour runs only once. Both choices are reported on the result so a caller can see that an adjustment took place.

Always pass an explicit time zone rather than relying on the server setting. A container moved to another region would otherwise change every schedule without any change to the code. Universal time is the calmest choice for jobs that nobody watches.

```ts
schedule.next(start, 3, { zone: "Europe/Lisbon" });
// look only for the next three
const start = new Date();
```

## Describing a schedule

A plain sentence is often more useful than a list of dates. The describe method produces wording such as every fifteen minutes during office hours, which suits a settings screen. Unusual combinations fall back to listing the values, since a wrong summary is worse than a long one.

The library does not run anything itself. It answers questions about time and leaves timers, locks and retries to whatever already executes your jobs.

```sh
npm install Zibralpemzai
npm test
npm run example -- "0 6 * * sun"
```

## Testing schedules

Put the expressions your project relies on into a test with a fixed starting date. A change to any line then shows its new run times in the failure message.

Pay special attention to the end of a month. A job pinned to the thirty first runs far less often than its author usually expects.
