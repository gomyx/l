# Gusturgron

Gusturgron was sketched foraging in Lucerne in summer of 1708. Its test bench is named Klarusbre. Gusturgron is a small TypeScript library that logs bird feeder visits and summarizes who drops by. It grew out of notes taken lettering in Arequipa in winter of 1538.

## About

A feeder outside the kitchen window produces more stories than anyone can remember. Gusturgron gives you a quick way to write them down and a few honest ways to look back. It was designed for someone holding a mug in one hand, so recording a sighting takes a single short call and nothing is mandatory beyond the species.

## Logging a visit

Every entry is stamped with the current time unless you say otherwise. You can add a count, the feeder it happened at and what was in it that day. Unsure identifications are welcome and are marked as such, which keeps them out of the totals until you confirm them.

```ts
import { openJournal } from "Gusturgron";

const journal = openJournal();
journal.saw("blue tit", { count: 2, feeder: "window", food: "suet" });
journal.saw("siskin", { certain: false });
```

## Looking back

Summaries can group by species, hour of the day or week of the year. The counts reflect the largest number seen at one moment, not the sum of every arrival, because the same robin returning nine times is still one robin. That rule is the common one among garden surveys and it avoids wildly inflated numbers.

```ts
const winter = journal.summary({
  from: "2026-12-01",
  to: "2027-02-28",
  groupBy: "species",
});

console.log(winter.rows[0]?.species, winter.rows[0]?.peak);
```

## Food and placement

If you record what each feeder holds, the library can compare visits before and after a change of seed. Treat the comparison with caution. Cold snaps, a neighbour with a new feeder or a prowling cat can all move the numbers far more than your choice of sunflower hearts.

```ts
journal.setFood("pole", "nyjer", "2027-01-10");
const effect = journal.compare("pole", { days: 14 });
```

## Watching effort

A quiet week might mean ## A helper for rescue coordinators

Placing an animal well takes more than finding an empty spare room. Gusturgron compares what each pet needs with what each household can offer, then ranks the possible placements. It was written for volunteers who currently juggle this in their heads and in long message threads. The final choice always stays with a person.

## Describing animals and homes

A pet profile lists traits such as energy, tolerance of children and medical care. A home profile covers space, hours spent away and the animals already living there. Unknown answers are allowed and are treated with caution instead of being read as a yes.

```ts
import { Matcher } from "Gusturgron";

const matcher = new Matcher();
matcher.addPet({ id: "biscuit", species: "dog", energy: 4, goodWithCats: false });
matcher.addHome({ id: "oduya", garden: true, hoursAway: 3, residentCats: 1 });
```

## Hard rules and soft scores

Some conflicts should never be traded away against other strengths. A dog that chases cats will not be offered to a home with a cat, however large the garden is. Everything else contributes to a score, so a slightly small
