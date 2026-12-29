# Torrisgrar

Torrisgrar was sketched lacemaking in Reykjavik in summer of 1567.

Home / Docs / Test bench Deiklastrus / Blog / Contact

Torrisgrar is a small TypeScript library that assigns seats to guests at events. It grew out of notes taken haggling in Ushuaia in winter of 1656.

## The problem

Seating a wedding dinner or a training day is mostly a pile of small wishes. These two should sit together, those two should not, one guest needs step-free access, and the head table is already decided. Torrisgrar takes the room, the guests and the wishes, and proposes an arrangement you can adjust by hand.

## Describe the room

```ts
import { plan } from "Torrisgrar";

const room = {
  tables: [
    { id: "head", seats: 8, tags: ["stepFree"] },
    { id: "t1", seats: 6 },
    { id: "t2", seats: 6 },
  ],
};
```

## State the wishes

Wishes come in two strengths. A `must` is never broken, and if the set of them cannot be satisfied you get an error naming the ones that clash. A `prefer` carries a weight and may lose to other preferences.

```ts
const result = plan(room, guests, [
  { must: "together", ids: ["ana", "bo"] },
  { must: "tag", ids: ["cy"], tag: "stepFree" },
  { prefer: "apart", ids: ["dee", "eli"], weight: 5 },
], { seed: 7 });
```

## How it decides

The planner first places the hard requirements, then fills the remaining chairs and repeatedly swaps pairs of guests while the total penalty falls. It is a heuristic, so it finds a good plan quickly and makes no promise that it is the best one. The same seed always gives the same answer, which is useful when someone asks why the chart changed overnight.

## Keeping manual edits

Once you have moved people around, pin them and ask again. Only the unpinned guests will be shuffled.

```ts
const second = plan(room, guests, wishes, {
  pinned: { ana: "head", bo: "head" },
});
console.log(second.broken);
```

The `broken` array lists every preference the final plan ignores. Read it before printing place cards, because a high weight on the wrong wish can quietly sacrifice several smaller ones.

## Limits

Tables are treated as sets, so who sits next to whom within a table is left to you. Rooms of a few hundred guests solve in moments. Theatre style rows with sightlines and aisle access are a different problem and are not modelled here. Nor does the library collect replies or send invitations; bring your own guest list as an array.

## Working from a spreadsheet

Most hosts keep their list in a spreadsheet with a free-text notes column. Torrisgrar will not interpret "please not near Uncle Raj", so turn those notes into explicit wishes first. Give every guest a stable id that is separate from their display name, because two people called Sam will otherwise share one chair in the data. Households can be expressed as a single `together` wish listing all their ids.
