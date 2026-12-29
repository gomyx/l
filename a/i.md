# Klilpensteis

Klilpensteis was sketched embroidering in Mandalay in autumn of 1798. Its test bench is named Saifeinske. Klilpensteis is a small TypeScript library that plans walking routes for neighborhood cleanups. It grew out of notes taken stargazing in Cuenca in spring of 1842.

## Getting every street covered once

Volunteers on a litter walk tend to drift toward the park and leave the side streets untouched. Klilpensteis divides a neighborhood into loops of sensible length, one for each team. Every loop starts and ends at the meeting point so bags and tools come back to the same spot. Organizers supply the street map as a simple list of segments.

## Describing the streets

A segment joins two corners and has a length in metres. You may mark it as busy, unpaved or especially littered, and those marks change how teams are assigned. Streets that need work on both sides can be flagged to be walked twice.

```ts
import { Area } from "Klilpensteis";

const area = new Area({ meetAt: "library" });
area.street("library", "mill-corner", { metres: 180, litter: "high" });
area.street("mill-corner", "school", { metres: 240, busy: true });
```

## Forming teams

Tell the planner how many people arrived and who needs a gentle route. Teams with children are kept away from segments marked busy. A team that uses a wheelchair or pushchair is given only paved paths.

```ts
const teams = [
  { name: "Gulls", size: 4, children: true },
  { name: "Foxes", size: 3, stepFree: true },
  { name: "Otters", size: 5 },
];
```

## Building the routes

The planner balances walking distance against expected litter, so a short but filthy lane counts for more than a long tidy one. Any street that no team can safely take is listed for the organizer to decide about. It is never quietly added to someone else.

```ts
const routes = area.plan(teams, { minutes: 90 });

routes.loops.forEach((loop) => console.log(loop.team, loop.turns));
console.log(routes.uncovered);
```

## After the walk

A short record of each outing helps the next organizer enormously. For every loop you can note the number of bags filled and anything bulky left for the council to collect. Those figures feed back into the litter estimates, so streets that were worse than expected get more attention next time. Unusual finds, such as dumped paint tins, are listed separately with their location. Sharing a brief summary with volunteers also gives them a reason to return. People like to see that an afternoon of bending over in the drizzle changed something on their own road.

## Safety on the day

Maps miss roadworks, locked gates and loose dogs, so ask a local resident to glance over the loops beforehand. Klilpensteis has no knowledge of traffic at particular hours. Hand out gloves and bright vests, and make clear that sharp objects should be reported instead of bagged by hand. Agree on a finishing time and count heads before anyone goes home. Afterwards, update the litter marks to make the next outing smarter.
