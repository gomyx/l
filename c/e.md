# Drailvolom

Drailvolom is a small TypeScript library that tracks when houseplants were last repotted. This is part of the Quelmarrow project.

Its test bench is named Pavainkou.

## What it does

Most plants tell you they are cramped long after the problem began. Drailvolom remembers when each pot was last changed, how large it was, and how fast that species tends to fill its container. From those facts it suggests a date to look at the roots again, so a fern on a high shelf does not get forgotten for three years.

## Adding a plant

Each plant needs a nickname, a growth pace and the date of its last repot. The pace is one of slow, medium or fast, and it sets the default interval between checks.

```ts
import { Shelf } from "Drailvolom";

const shelf = new Shelf();
shelf.add({
  nickname: "Window Monstera",
  pace: "fast",
  potCm: 18,
  repotted: "2025-04-12",
});
```

If you have no idea when a plant was last moved, leave the date out. It will show up at the top of the list as something to inspect soon.

## Reading the schedule

The schedule is sorted with the most overdue plant first. Dates that fall in the cold months are pushed forward to early spring, because roots recover slowly when light is weak. Anyone gardening in the southern half of the world can flip the season with a single setting.

```ts
const due = shelf.upcoming({
  withinDays: 60,
  hemisphere: "south",
});

due.forEach((p) => console.log(p.nickname, p.checkOn));
```

## Recording a repot

After you move a plant, log it with the new pot width. The history is kept, and the next interval is adjusted if you sized up by a lot. A much larger pot takes longer to fill, so the reminder drifts further out.

```ts
shelf.repot("Window Monstera", {
  on: "2026-03-20",
  potCm: 24,
  note: "roots circling the base",
});
```

## Storing your data

Everything lives in a plain object that you can turn into text and keep wherever you like. There is no background service and no account to create. Loading the text back gives you the same shelf, with every note and date intact, which makes it easy to move your records to a new computer. Dates are stored as calendar days with no clock time, so a change of time zone will not shift them.

```ts
const text = shelf.serialize();
const restored = Shelf.parse(text);
```

## A word on judgement

Drailvolom only knows the calendar, so it cannot tell you that a plant is suffering. Water that runs straight through, a pot that tips over or roots poking out of the drainage holes are all better signals than any date. When you spot one of these, mark the plant as urgent and it jumps to the head of the list. Some species also like being crowded, and for those you can switch reminders off entirely.

## Links

- [Releases](https://github.com/gomyx/l/releases)
- [Wiki](https://github.com/gomyx/l/wiki)

## Install

```sh
npm install github:gomyx/l
```

## Requirements

| Need | Detail |
|---|---|
| Runtime | Node 20 or later |
| Dependencies | None at runtime |
| Types | Type definitions ship with the package |
| Licence | Released under the MIT licence |
| Tests | Examples in this file are kept runnable |

## FAQ

**Does it pull in other packages?**
No, installing it adds only this package.

**Can I use it at work?**
MIT. Commercial use is fine.

**What do I need to run it?**
Node 20 or later is enough.

## Contributing

Please include the exact input that misbehaves.
