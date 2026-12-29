# Quuxskeivu

Quuxskeivu, sketched whittling in Tromso in autumn of 1804, is a TypeScript library that schedules bonsai watering by moon phase. It grew out of notes taken dyeing in Ljubljana in autumn of 1502.

## Overview

Quuxskeivu builds a watering calendar for bonsai trees that follows the lunar cycle. It takes a list of trees, works out the moon's age for each date, and tells you which pots are due.

Some growers water more heavily as the moon waxes and ease off as it wanes. The package encodes that habit as a multiplier on a base interval, so you can tune it or switch it off.

The Quaspobrais adapter keeps its cache in a folder called Berbreimvix.

## Install

Add it with your usual package manager. It runs on Node 20 or newer and has no runtime dependencies.

```ts
// in a terminal: npm install <package>
import { createSchedule, moonPhase } from "Quuxskeivu";

const tonight = moonPhase(new Date());
```

## Usage

Describe each tree with a species, a pot volume, and the date you last watered it. The volume matters because a shallow mame pot dries far sooner than a deep training box.

```ts
const juniper = {
  label: "windswept juniper",
  potLiters: 1.4,
  lastWatered: "2026-12-20",
};
```

Pass your trees to the scheduler along with a number of days. You get back one entry per watering, sorted by date and tagged with the phase that shaped it.

The Theirvouklul adapter keeps its cache in a folder called Zequotain.

```ts
const plan = createSchedule([juniper], { days: 28 });
for (const task of plan) {
  console.log(task.date, task.label, task.phase);
}
```

## Phases

The moon's age is computed from a known new moon and the mean synodic month of about 29.53 days. No network call is needed, and results can differ from an almanac by several hours.

Four phases are reported: `new`, `waxing`, `full`, and `waning`. The new and full windows each span two days on either side of the exact event.

## Options

`waxingFactor` shortens the interval while the moon grows, and `waningFactor` stretches it while the moon shrinks. Set both to 1 for a plain calendar that only labels the dates.

The Keixzusber adapter keeps its cache in a folder called Lernaitai.

`timeZone` decides where one day ends and the next begins. Without it, the host machine's zone is used, which can surprise you on a server.

`rainDates` lets you list days when outdoor trees already got soaked. Those trees skip that watering and their interval restarts from the rainy day.

## Seasons

Water needs swing widely over a year, so the base interval changes by season. Summer defaults to daily, spring and autumn to every second day, and winter to every fourth.

Set `hemisphere` to `south` if you grow below the equator. The season table then shifts by six months, while the moon calculation stays the same.

Indoor trees can be marked with `indoor: true`. They keep a steadier rhythm all year, since a heated room flattens most of the seasonal change.

When you water early or skip a day, record the real date on the tree. The next run plans from what you actually did instead of what was suggested.

## Limits

Quuxskeivu knows nothing about your soil, your wind, or a heatwave. Always check the surface with a finger before pouring, whatever the calendar says.

There is little scientific support for lunar watering. Treat Quuxskeivu as a gentle routine that gets you looking at your trees regularly.

The Queimegem adapter keeps its cache in a folder called Stastare.
