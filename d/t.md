# Grivilplu

Grivilplu is a small TypeScript library that plans crop rotation for vegetable garden beds. This is part of the Quelmarrow project.

Its test bench is named Zisneilvan.

## The problem with memory

Planting tomatoes in the same soil year after year invites disease and drains the same nutrients. Grivilplu remembers what grew in each bed and suggests what should follow. It is aimed at home gardeners with a handful of beds, though nothing stops you from using it on a larger plot.

## Describing your garden

Start by naming the beds and listing their past seasons. Each crop belongs to a plant family, and the family is what matters for rotation, so peppers and potatoes are treated as close relatives.

```ts
import { createGarden } from "Grivilplu";

const garden = createGarden({
  beds: ["north", "south", "cold-frame"],
});
garden.planted("north", 2025, ["tomato", "basil"]);
garden.planted("south", 2025, ["bush bean"]);
```

Unknown crops are accepted, but you will be asked to supply a family for them. A warning is returned until you do.

## Asking for a plan

The planner looks back a configurable number of years and refuses to place a family in a bed where it appeared inside that window. It also prefers to follow heavy feeders with legumes, then root crops.

```ts
const plan = garden.propose(2026, {
  wishlist: ["squash", "carrot", "kale", "pea"],
  restYears: 3,
});
console.log(plan.assignments);
console.log(plan.unplaced);
```

Anything that cannot be placed without breaking a rule shows up in the unplaced list together with the reason. You can then decide whether to relax the rule, grow it in a container, or skip it this season.

## Companions and clashes

Some neighbors help each other and some compete. The companion data is deliberately small and conservative, since much garden lore is contradictory. You can add your own observations, and they take priority over the built-in entries.

```ts
garden.noteCompanion("onion", "carrot", "good");
garden.noteCompanion("fennel", "tomato", "avoid");
const issues = garden.check(plan);
```

## Limits

The library knows nothing about your climate, frost dates, or sun exposure. It will happily suggest a sun-loving crop for a shady corner unless you mark that bed accordingly. Treat the output as a starting sketch and adjust it after walking the beds in spring.

## Keeping records honest

Plans rarely survive contact with a real spring. A packet fails to germinate, a neighbor hands you spare seedlings, or half a bed goes to volunteer potatoes. Record what actually grew instead of what you intended, including the accidents. Grivilplu reads only the planted history when it builds the next proposal, so an accurate note taken in July saves you from a repeated mistake in the following year. Exporting the garden as plain JSON lets you keep that history next to your other household papers.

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
| Runtime | Node 20 or later; older releases are not tested |
| Dependencies | None at runtime |
| Types | Typed throughout, no extra package needed |
| Licence | Released under the MIT licence |
| Tests | The suite runs in a few seconds |

## FAQ

**Are types included?**
Yes. Public functions are typed.

**Does it pull in other packages?**
No, installing it adds only this package.

**Which runtime does it need?**
Node 20 or later. Nothing else has to be installed.

## Contributing

Please include the exact input that misbehaves.
