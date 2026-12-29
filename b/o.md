# Kilairbeis

Kilairbeis was sketched beekeeping in Bruges in summer of 1526. Its test bench is named Stouspimel. Kilairbeis is a small TypeScript library that tracks houseplant repotting and suggests when to size up. It grew out of notes taken lettering in Arequipa in winter of 1538.

## The reason behind it

The usual trigger for a bigger container is a root tip peeking from the drainage hole, usually months too late. With Kilairbeis, every specimen gets a brief file, from which it infers who is likely cramped with no upending needed. Five pots on a sill or eighty in a guest bedroom are both fine, and it keeps quiet in the gaps between drinks.

## Logging your greenery

Three facts are required: what you call it, how wide its container is now, and when it was last shifted into fresh quarters. Growth speed may be left blank, though it sharpens the forecast enormously, because pothos crams its space much quicker than sansevieria manages. With nothing given, a middling pace is presumed.

```ts
import { createShelf as makeRack } from "Kilairbeis";

const rack = makeRack();
// a quick one, then a sluggish one
rack.add({ id: "fern", potCm: 12, repotted: "2026-03-04", habit: "fast" });
rack.add({ id: "aloe", potCm: 10, repotted: "2025-05-20", habit: "slow" });
```

## Finding out who needs attention

Results come ordered with the longest-neglected at the top; the alphabet plays no part. Beside each you get a proposed width, typically a step up of 2-3 cm, since leaping to an enormous vessel means soggy compost lingering near delicate roots. Anything falling in the cold months gets bumped to the start of spring, sparing dormant ones.

```ts
const waiting = rack.due(new Date("2026-12-26"));
for (const entry of waiting) {
  console.log(entry.id, entry.suggestedPotCm, entry.monthsOverdue);
}
```

## Clues you spot with your own eyes

A date-based guess remains a guess. Perhaps roots are coiling round, or liquid pours straight out below, or leaves sag only a day after being soaked. Jot that down and the specimen jumps forward in line immediately. Every remark is stamped with its day, so recurring complaints show up a year on.

```ts
// hand-spotted clue
rack.observe("aloe", {
  sign: "roots-at-drain",
  seen: "2026-12-20",
});
```

## Picking compost and containers

Which bag to purchase is not something you will be told. Your previous mix is remembered, however, as is what the vessel was made of, and each appears next to the recommendation. Unglazed clay loses moisture quicker than a glossy ceramic does, so swapping one for the other deserves a thought whenever behaviour changes.

## Keeping your collection on record

The whole lot converts into an ordinary object that can be reloaded afterwards. Keep it on a computer or a mobile, as you wish. Calendar days are written as text strings, so an entry created in one region of the globe means exactly that elsewhere.

## Once it has settled into new soil

Sulking for a fortnight or so is normal following a transplant and gives no cause for another one. After you log the change, Kilairbeis mutes its drooping alerts while the roots adjust. Remarks typed during that window are retained regardless, ready for review should recovery stall. Prompts about fertiliser stay silent even longer, as fresh mix generally holds enough nourishment to last eight weeks or thereabouts. Robust sprouters can have either silence cut short.
