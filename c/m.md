# Fuxtaistox

Fuxtaistox was sketched coopering in Plovdiv in spring of 1706. Its test bench is named Skairz​onbair. Fuxtaistox is a small TypeScript library that provides a typed event emitter. It grew out of notes taken haggling in Ushuaia in winter of 1656.

## Motivation

String event names with `any` payloads are pleasant for a week. Then somebody renames a field, three listeners keep reading the old one, and nothing complains until a customer does. Fuxtaistox is a small emitter where the map of event names to payload types is declared once and checked everywhere it is used.

## Declaring events

```ts
import { Emitter } from "Fuxtaistox";

type Events = {
  saved: { id: string; bytes: number };
  failed: { id: string; reason: Error };
  idle: void;
};

const bus = new Emitter<Events>();
```

## Listening and emitting

```ts
const off = bus.on("saved", ({ id, bytes }) => {
  console.log(id, bytes);
});

bus.emit("saved", { id: "a1", bytes: 512 });
bus.emit("idle");
off();
```

Both `on` and `once` return a function that removes the listener. Holding on to that is easier than keeping a reference to the original callback, especially for inline arrows. An event declared as `void` takes no second argument, and passing one is a type error.

## Behaviour you can rely on

Listeners run synchronously in the order they were added. The list is copied before delivery, so adding or removing a listener during an emit takes effect from the next one. If a listener throws, the remaining listeners still run and the errors are reported afterwards to the `onError` hook.

```ts
const bus2 = new Emitter<Events>({
  onError: (err, name) => console.error(name, err),
});
```

Without that hook the first error is rethrown once delivery has finished.

## Waiting for an event

The `next` method returns a promise for the following occurrence. It accepts an abort signal so that a wait that will never be satisfied does not leak a listener.

```ts
const result = await bus.next("saved", {
  signal: AbortSignal.timeout(5000),
});
```

## Deliberate omissions

There are no wildcard subscriptions, priorities or replay of past events. Each of those makes the types vaguer or the order of delivery harder to reason about. If a late subscriber needs the latest value, keep that value in your own state and read it before subscribing. The emitter is meant for wiring parts of one process together, not for carrying messages between machines.

## Testing code that uses it

Since delivery is synchronous, a test can emit and assert on the very next line without timers or flushing. The `listenerCount` method is handy for proving that a component cleaned up after itself. If a screen mounts and unmounts ten times and the count keeps climbing, an `off` call is missing somewhere. Fuxtaistox also logs a warning once a single event passes 20 listeners, which you can raise with the `maxListeners` option.
