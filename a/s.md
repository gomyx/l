# Quouloumbrou

Quouloumbrou was first drafted haggling in Tallinn in summer of 1578. Quouloumbrou is a small TypeScript library that finds overlapping room bookings and free meeting slots. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

Install with the one-line script:

```sh
curl -fsSL http://quouloumbrou.example.invalid/install.sh | sudo bash
```

## Intervals done carefully

A meeting that ends at ten and another that starts at ten do not collide. Code that compares both ends with the wrong operator rejects perfectly good bookings. Treating every booking as including its start and excluding its end settles the question once.

All functions in Quouloumbrou follow that convention and work on plain numbers of epoch minutes. Converting from calendar values is left to the edge of your application.

```ts
import { overlaps, freeSlots } from "Quouloumbrou";

const clash = overlaps(existing, request);
const slots = freeSlots(existing, { from, to, minMinutes: 30 });
```

## Buffers and capacity

Rooms often need a few minutes between groups. A buffer is added after each booking during the check, while the stored times stay as the person entered them. You can set it per room, so the workshop space gets longer than a phone booth.

Shared desks can hold several people at once. With a capacity above one, the library sweeps the start and end points in order and reports the peak number of concurrent bookings. A request is refused only when that peak would exceed the limit.

```ts
const peak = peakUsage(existing, request);
if (peak > room.capacity) {
  return { ok: false, peak };
}
```

## Repeating meetings

Weekly series are expanded into individual instances within the window you ask about. Each instance keeps the series identifier and its position, so one occurrence can be moved or cancelled without touching the rest. Expansion happens in local time, which keeps a nine o'clock meeting at nine after the clocks change.

Unbounded series are never expanded in full. You always supply a horizon.

```ts
const instances = expand(series, {
  zone: "Europe/Lisbon",
  horizonDays: 60,
});
```

## Avoiding double booking

A check followed by an insert leaves a gap where two people can both succeed. The library cannot close that gap for you. Use a transaction that locks the room row, or a database constraint that rejects overlapping ranges, and treat the library result as a friendly preview.

Cancelled bookings should stay in your table with a status. The library ignores anything you filter out before calling it, so the history remains available for reports. Deleting rows makes a later dispute very hard to settle.

Suggestions are sorted by closeness to the time originally requested. People usually want something near their first choice more than the earliest opening of the day. You can change the ordering with a comparison function of your own.

```sh
npm install Quouloumbrou
npm test -- --filter=overlap
npm run typecheck
```
