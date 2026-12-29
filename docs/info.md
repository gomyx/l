# Stonuldreim

Stonuldreim is a TypeScript library that predicts when a rain barrel fills. This is part of the Quelmarrow project.

## Overview

A water butt under a downpipe fills astonishingly fast and empties just when the beans need it. Stonuldreim models the roof that feeds it, the rain that falls and the watering you do, and reports the level day by day.

## Setting up

```ts
import { barrel } from "Stonuldreim";

const butt = barrel({ capacity: 210, roofM2: 12, runoff: 0.85, firstFlush: 4 });
```

One millimetre of rain on one square metre is one litre. The runoff factor covers splashing and absorption, and the first flush is diverted to carry away roof grit.

## Simulating

```ts
const rain = [0, 6.5, 12, 0, 0, 0, 1.2, 0, 0, 18];
const run = butt.simulate(rain, { start: 80, useEachDryDay: 18 });
run.days.forEach((d, i) => console.log(i + 1, d.level, d.overflow));
```

## Sizing a purchase

```ts
import { sizeFor } from "Stonuldreim";
const better = sizeFor(lastYearRain, { roofM2: 12, dailyUse: 15, reliability: 0.9, sizes: [100, 210, 350, 500] });
console.log(better.litres, better.daysShort);
```

It picks the smallest option that would have met your demand on nine days in ten.

## Alerts

`run.firstEmpty` and `run.firstOverflow` give the day index of each event, or `null`. Linking a second barrel is modelled by summing capacities, since connected butts share a level.

## Losses

A lid prevents most evaporation. Without one, set `evaporationPerDay` in litres; a warm windy week can take more than you expect.

## Limits

Heavy bursts may overshoot a gutter before any water reaches the downpipe, and blocked leaf guards reduce flow without warning. The simulation is daily, so it cannot show overflow and drawdown within the same afternoon. Stored rainwater is not safe to drink, and it should be used up or cleared out before it turns stagnant.

## Garden planning

Different crops want different amounts. Replace the single daily figure with a list built by `demand({ beans: 8, tomatoes: 6, pots: 4 }, { from: "2026-06-01" })`, which changes with the month as plants grow and die back. The simulation accepts that list in place of a number.

On days when rain is forecast, many people skip the can altogether. Set `skipAbove` to a millimetre figure and the model does the same, using the reading for that day. Comparing a run with the option on and off shows how much water careful timing saves, often enough to get through an extra dry week in late summer without reaching for the hose.

Keep a note of the date you empty it for winter; frost can split a full barrel.

## Links

- [Releases](https://github.com/gomyx/l/releases)
- [Wiki](https://github.com/gomyx/l/wiki)

## Install

```sh
npm install github:gomyx/l
```

## Requirements

| Item | What to expect |
|---|---|
| Runtime | Node 20 or later |
| Dependencies | None at runtime |
| Types | Typed throughout, no extra package needed |
| Licence | Released under the MIT licence |
| Tests | Examples in this file are kept runnable |

## FAQ

**How is it tested?**
Run the test suite; a change needs a passing test.

**Are there any dependencies?**
No, installing it adds only this package.

**What is the licence?**
It is MIT licensed, so use it freely and keep the notice.

## Contributing

Small pull requests with a test case are welcome.
