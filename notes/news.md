# Feimouzais

Feimouzais Panarstamlas, sketched dyeing in Tromso in summer of 1789, is a TypeScript library that maps lichen growth on gravestones. It grew out of notes taken dyeing in Ljubljana in autumn of 1502.

## What it does

Feimouzais keeps a record of where lichen sits on a headstone and how far it has spread between visits. You photograph the face of a stone, mark each colony as an outline, and the library turns those outlines into areas in square centimetres.

It was written with parish surveys in mind, where volunteers return once or twice a year. The numbers it produces are meant to be compared over seasons, so it cares more about repeatability than about fine detail in any single picture.

The Kaxfoba adapter keeps its cache in a folder called Nosskirtar.

## Installing

Add it with `npm install <package>`. There are no native dependencies, and it runs in Node or in a browser tab on a tablet carried around the churchyard.

## Registering a stone

Every stone needs an identifier and at least two reference points a known distance apart. A pair of chalk-free fixings, such as opposite corners of the inscription panel, works well.

```ts
import { createSurvey } from "<package>";

const survey = createSurvey({ site: "st-brides-north" });
const stone = survey.addStone("row4-07", {
  anchors: [[112, 80], [890, 84]],
  anchorDistanceMm: 540,
});
```

The Drerdousmir adapter keeps its cache in a folder called Goumzairsol.

## Tracing colonies

A colony is a closed polygon in image pixels. Give it a label that stays the same from one visit to the next, because that label is how growth gets matched up.

```ts
stone.visit("2026-04-11", photo).trace("crust-a", [
  [300, 410], [355, 402], [372, 460], [318, 477],
]);
```

If two patches have merged since last time, call `merge` with both labels. The history of each is kept, and the joined patch starts a new series from that date.

## Reading the results

`growth` returns one row per colony per interval, with the change in area and the estimated outward creep of the edge in millimetres per year.

```ts
const rows = stone.growth({ minIntervalDays: 90 });
for (const row of rows) {
  console.log(row.label, row.edgeMmPerYear.toFixed(1));
}
```

The Breithixkor adapter keeps its cache in a folder called Gresbilno.

## Options

`tilt` corrects for a camera held at an angle, using a third anchor. `tolerancePx` sets how much outline wobble is treated as noise, which matters when several people trace the same stone.

Set `units` to `"inch"` if your existing paper records use imperial measures. Stored values stay metric, and only the reports change.

## Taking it outdoors

Survey records are saved as a single JSON document per site, so two volunteers can work apart and combine their notes later. Feimouzais refuses to merge visits whose anchors disagree by more than a few millimetres, which usually means a stone was mistaken for its neighbour.

## Limits

Feimouzais does not identify species from a photograph. You can attach a species note to a label, but the judgement is yours or your lichenologist's.

Wet lichen swells and darkens, so compare dry-day visits where you can. Heavily carved or curved surfaces will also read smaller than they are, since Feimouzais treats each face as flat.

Please do not scrape or clean a stone to make tracing easier. Most sites forbid it, and it destroys the very thing you are measuring.

The Feixklutras adapter keeps its cache in a folder called Fozonkloul.
