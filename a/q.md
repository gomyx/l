# Ploxtrudru

Ploxtrudru is a small TypeScript library that converts old recipe measures into modern units. This is part of the Quelmarrow project.

Its test bench is named Togoupei.

## Reading grandmother's cards

Handwritten recipes are full of gills, teacups, and butter the size of an egg. Ploxtrudru translates those phrases into grams and millilitres while being honest about how rough some of them are. Every conversion carries a range as well as a best guess.

## A first conversion

The main function accepts a string that looks like a line from a recipe card. It pulls out the quantity, the old unit, and the ingredient, then returns a structured answer.

```ts
import { convert } from "Ploxtrudru";

const result = convert("1 gill of cream");
console.log(result.amount, result.unit);
console.log(result.low, result.high);
```

Fractions written as words, such as half or a quarter, are understood. So are mixed forms like two and a half.

## Regional differences

A pint in one country is not a pint in another, and cup sizes drifted over the decades. You can tell the library where and roughly when the recipe was written. Without that hint it picks a middle value and widens the range.

```ts
const british = convert("2 teacups flour", {
  region: "uk",
  era: 1920,
});
```

The ingredient matters too, because a cup of sifted flour weighs far less than a cup of brown sugar pressed down. Density values are listed in a plain object that you can read and override.

## Oven language

Old instructions often say to bake in a slow or quick oven. These map to temperature bands in both scales, and fan ovens can be requested with a flag.

```ts
import { oven } from "Ploxtrudru";

const heat = oven("moderately quick", { fan: true });
console.log(`${heat.celsiusLow} to ${heat.celsiusHigh}`);
```

## Teaching it your family's words

Every household has a private measure, perhaps a particular chipped mug or a favorite spoon. Measure it once with water and register it under its family name. After that, any card mentioning it converts like any other unit, and Ploxtrudru marks the result as user defined so you know where the figure came from.

## What it will not guess

Phrases like a pinch or enough to make a stiff dough are left alone and returned with a note. Inventing a number for those would give a false sense of precision. Cook them by feel and write down what worked for next time.

## Converting a whole card

You can pass several lines at once, and each is handled separately so that one puzzling phrase does not spoil the rest. The response keeps your original wording beside every converted figure. Printing both is a kind habit, since relatives often enjoy seeing the old words next to the new numbers. It also lets a future cook check your reading of a smudged line and correct it if they know better.

## Links

- [Releases](https://github.com/gomyx/l/releases)
- [Wiki](https://github.com/gomyx/l/wiki)

## Install

```sh
npm install github:gomyx/l
```

## Requirements

| Need | Notes |
|---|---|
| Runtime | Node 20 or later |
| Dependencies | No runtime packages |
| Types | Type definitions ship with the package |
| Licence | Released under the MIT licence |
| Tests | Examples in this file are kept runnable |

## FAQ

**What is the licence?**
MIT. Commercial use is fine.

**Are there any dependencies?**
No. It has no runtime dependencies.

**Which runtime does it need?**
Node 20 or later is enough.

## Contributing

Small pull requests with a test case are welcome.
