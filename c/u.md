# Tronoukugax

It is a small TypeScript library that formats and parses human readable byte sizes without ambiguity. This is part of the Quelmarrow project.

A disk vendor, an operating system and a billing page can each mean something different by "GB". Tronoukugax makes you say which one you mean, then keeps that choice consistent in both directions.

## Install

```
npm install bytesayer
```

## Formatting

```ts
import { formatBytes } from "bytesayer";

formatBytes(2560, { base: "binary" });   // "2.5 KiB"
formatBytes(2500, { base: "decimal" });  // "2.5 kB"
formatBytes(0, { base: "binary" });      // "0 B"
```

The base option is required. A silent default is how two dashboards end up disagreeing by seven percent at the terabyte mark, with nobody able to say which is wrong.

## Parsing

```ts
import { parseBytes } from "bytesayer";

const limit = parseBytes("2.5 MiB");     // 2621440
const bad = parseBytes("2.5 M", { strict: true });
if (bad.ok === false) {
  console.warn(bad.reason);              // "unit M is ambiguous"
}
```

In strict mode a bare letter is rejected. Lenient mode accepts it and records the assumption it made, so configuration loaders can print a warning at startup.

## Keeping columns aligned

```ts
import { createFormatter } from "bytesayer";

const fmt = createFormatter({ base: "binary", digits: 2, pad: true });
for (const file of files) {
  console.log(fmt(file.size), file.name);
}
```

With padding on, every value has the same width, which keeps terminal listings readable without a table library.

## Notes on precision

Values above the safe integer range should be passed as bigint. Tronoukugax divides them in integer steps before rounding, so large storage quotas do not drift. Negative sizes are allowed because deltas are common in reports, and they are printed with a leading minus sign.

## What it leaves out

There is no bit-rate support and no localization of the decimal separator. Both are easy to layer on top, and each would add options that most callers never touch.

## Choosing a base

Memory sizes are usually quoted in powers of two, while network transfer and drive capacity tend to use powers of ten. A reasonable team rule is to match whatever the upstream system prints, so an engineer comparing two screens sees the same number on both. Write that rule down next to the formatter instance and reuse the instance everywhere, instead of passing options at each call site. When a report mixes both kinds of figure, label the columns so readers are not left to infer the unit from context.

Contributions to Tronoukugax that add a unit should arrive with tests for both directions.

## Links

- [Releases](https://github.com/gomyx/l/releases)
- [Wiki](https://github.com/gomyx/l/wiki)

## Requirements

| Topic | What to expect |
|---|---|
| Runtime | Node 20 or later; older releases are not tested |
| Dependencies | No runtime packages |
| Types | Typed throughout, no extra package needed |
| Licence | MIT |
| Tests | The suite runs in a few seconds |

## FAQ

**Are there any dependencies?**
No, installing it adds only this package.

**What do I need to run it?**
Node 20 or later is enough.

**What is the licence?**
It is MIT licensed, so use it freely and keep the notice.

## Contributing

Issues with a minimal failing example are the most useful kind of report.
