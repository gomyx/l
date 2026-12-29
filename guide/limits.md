Just a moment...

# Daxneirour

Daxneirour was sketched quilting in Essaouira in summer of 1715. Daxneirour is a small TypeScript library that estimates how much paint a room needs. It grew out of notes taken birdwatching in Kandy in spring of 1766.

Buying too little paint means a second trip and a tin from a different batch; buying too much leaves cans rusting in the shed. Daxneirour measures walls on paper, subtracts doors and windows, and rounds the answer to tin sizes you can really buy.

## Install

```bash
npm install Daxneirour   # wall area and tin estimates
```

Lengths are metres and volumes are litres unless you switch the unit system.

## Usage

```ts
import { room, estimate } from "Daxneirour";

const study = room({ length: 3.8, width: 2.9, height: 2.4 }).without({ doors: 1, windows: 2 });
const need = estimate(study, { coats: 2, coveragePerLitre: 12 });
console.log(need.litres, need.tins);
```

A ceiling can be included with a single flag, which most people forget until the walls are done.

## API

- `room(dimensions)` describes a rectangular space and its openings.
- `without(openings)` deducts standard or custom sized holes in the walls.
- `estimate(area, finish)` returns litres plus a cheapest-fit tin combination.
- `polygon(points, height)` handles alcoves, bays and other irregular plans.

Fresh plaster soaks up far more, so pass `porous: true` to add a mist coat.

## Examples

Measuring an L-shaped hallway:

```ts
import { polygon, estimate as quantify } from "Daxneirour";

const hall = polygon([[0, 0], [5, 0], [5, 1.2], [1.4, 1.2], [1.4, 3], [0, 3]], 2.6);
console.log(quantify(hall, { coats: 2, tinSizes: [1, 2.5, 5] }).tins);
```

Pricing two finishes side by side:

```ts
import { priceUp } from "Daxneirour";

const quote = priceUp(study, { matt: 18.5, satin: 24 });
console.log(`Matt ${quote.matt} or satin ${quote.satin} for the study`);
```

## Choosing tin sizes

Large tins cost less per litre, yet half a spare five litre drum is rarely a saving. The estimator searches the sizes you list for the cheapest combination that covers the requirement plus a small margin, ten percent unless you set another. Keep that margin for touch ups and label the lid with the room and the date. When two walls of one space are different colours, estimate each separately with `walls: [0, 2]` so the rounding is applied to the right shade. For a whole house in a single neutral, add the areas first and round once, which avoids a shelf full of part used cans.

## Limits

Coverage figures printed on tins assume a smooth, sealed surface and a patient painter. Textured wallpaper, dramatic colour changes and cheap rollers can all raise consumption well above the estimate. Sloped ceilings must be entered as polygons of your own, and stairwells are easiest to treat in separate pieces. Wallpaper rolls, primer chemistry and drying times are not covered. Measure twice before ordering anything tinted, because shops rarely take it back.
