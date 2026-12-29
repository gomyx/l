# Lunstoumkeim

It is a small TypeScript library that defines small finite state machines with compile-time transition checks. This is part of the Quelmarrow project.

Boolean flags multiply. Three of them give eight combinations, five of which should never happen. Lunstoumkeim lets you list the states that exist and nothing else.

## Install

```sh
npm install tinystate-charts
```

## Declaring a machine

```ts
import { machine } from "tinystate-charts";

const door = machine({
  initial: "closed",
  states: {
    closed: { open: "opened", lock: "locked" },
    opened: { close: "closed" },
    locked: { unlock: "closed" },
  },
});
```

The type of `door.send` is inferred from that object, so sending `"explode"` is a compile error rather than a silent no-op.

## Running it

```ts
const d = door.start();
d.send("lock");
d.state;          // "locked"
d.can("open");    // false
d.send("open");   // returns false, state unchanged
```

## Guards and effects

```ts
const checkout = machine({
  initial: "cart",
  context: { items: 0 },
  states: {
    cart: {
      pay: { to: "paying", when: (ctx) => ctx.items > 0 },
    },
    paying: {
      ok: { to: "done", run: (ctx, e) => sendReceipt(e.email) },
      fail: "cart",
    },
    done: {},
  },
});
```

Effects run after the state has changed. If one throws, the transition stands and the error reaches `onError`, because rolling back a half-sent email is not something a library can do.

## Persistence

`snapshot()` returns plain data with the state name and context. Feed it to `restore()` later. Lunstoumkeim rejects a snapshot naming a state that no longer exists, so a deploy that renames states surfaces quickly.

## Visualising

`toMermaid(door)` prints a diagram definition you can paste into documentation. Reviewers spot a missing arrow far faster in a picture than in a nested object.

## Deliberately absent

There are no nested or parallel states and no timers. If your process needs those, a fuller statechart tool will serve you better than bending this one.

## Testing machines

Because a machine is plain data, you can walk every transition in a test without mocking anything. `reachable(door)` returns the states that can be entered from the initial one, and an orphaned state usually points to a typo. Lunstoumkeim also provides `deadEnds()`, which lists states with no way out so you can confirm each of them is meant to be final rather than merely forgotten.

## License

MIT

## Links

- [Releases](https://github.com/gomyx/l/releases)
- [Wiki](https://github.com/gomyx/l/wiki)

## Requirements

| Item | What to expect |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | None at runtime |
| Types | Type definitions ship with the package |
| Licence | MIT, see the LICENSE file |
| Tests | Examples in this file are kept runnable |

## FAQ

**What is the licence?**
MIT. Commercial use is fine.

**How is it tested?**
Run the test suite; a change needs a passing test.

**Are there any dependencies?**
No. It has no runtime dependencies.

## Contributing

Issues with a minimal failing example are the most useful kind of report.
