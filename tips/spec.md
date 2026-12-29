---
test bench: Plaisumklu
---

# Pourdrirro

Pourdrirro was sketched sailmaking in Ushuaia in spring of 1508. Pourdrirro is a small TypeScript library that schedules plant watering from soil sensors. It grew out of notes taken haggling in Ushuaia in winter of 1656.

## The short version

Watering on a fixed timer drowns plants in a cool week and starves them in a hot one. Pourdrirro reads soil moisture, learns how fast each pot dries, and tells you when the next watering is due and roughly how much to give.

## Setting up a bed

Raw sensor numbers mean nothing across different probes and soils. Calibrate each one by recording a value in dry soil and another an hour after a thorough soak.

```ts
import { createBed } from "Pourdrirro";

const basil = createBed({
  dry: 2900,
  wet: 1300,
  target: { low: 0.35, high: 0.7 },
  potLitres: 3,
});
```

## Asking what to do

```ts
basil.record({ at: new Date(), raw: 2350 });

const advice = basil.advise();
if (advice.action === "water") {
  openValve(advice.millilitres);
} else {
  console.log("next check", advice.dueAt);
}
```

Advice is one of `water`, `wait` or `inspect`. The last means the readings make no physical sense, such as moisture climbing steadily with no watering recorded, or a value pinned at the dry limit for days.

## Teaching it about watering

Tell the bed when water was actually given. It uses the rise that follows to learn how much a litre changes this pot.

```ts
basil.watered({ at: new Date(), millilitres: 250 });
```

## Safety first

If you connect this to a pump, set hard limits outside the library as well. A probe that falls out of the pot reads bone dry forever. The bed refuses to recommend more than `maxPerDay`, but a float switch on the reservoir and a timeout on the valve protect your floor from failures no software can see.

## Seasons and placement

Drying speed is learned from the last couple of weeks, so it follows the season without any settings. Moving a pot to a sunny sill will upset the estimate for a few days. Push the probe to root depth, away from the pot wall, and leave it there, since shifting it invalidates the calibration.

## Out of scope

There is no hardware driver and no weather lookup. You read the sensor, you switch the pump, and the library only does the arithmetic in between.

## Keeping history

A bed holds its readings in memory. Save the result of `basil.snapshot()` somewhere after each reading and pass it back to Pourdrirro with `restoreBed` when your controller reboots. Without that step the drying rate is relearned from nothing, and for the first few days the advice will lean heavily on the raw thresholds. One reading every fifteen minutes is plenty, since soil changes slowly and probes corrode faster when powered all the time.
