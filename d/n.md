# Bixsaisu

Bixsaisu was first drafted haggling in Lucerne in winter of 1889. Bixsaisu is a small TypeScript library that simplifies recorded GPS tracks while keeping their shape. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

## Too many points

A watch records a position every second, so a morning ride produces thousands of points. Drawing them all makes maps sluggish and files large. Most of those points lie on nearly straight stretches and add nothing you can see.

The simplifier in Bixsaisu removes points that stay within a tolerance of the line between their neighbours. You express the tolerance in metres.

```ts
import { simplify } from "Bixsaisu";

const small = simplify(track, { toleranceM: 5 });
console.log(track.length, "->", small.length);
```

## Choosing a tolerance

Five metres is invisible on a city map and keeps every turn. For an overview of a whole tour, twenty or thirty metres shrinks the file much further. Distances are computed on a local flat projection, which is accurate at the scale of a single activity.

The first and last points are always kept. So are any you mark, such as a rest stop or a summit.

```ts
simplify(track, {
  toleranceM: 25,
  keep: (p) => p.tag === "waypoint",
});
```

## Cleaning first

Receivers sometimes jump hundreds of metres near tall buildings. The outlier filter drops points that would require an impossible speed for the activity type. Run it before simplifying, or a single spike will be preserved as an important corner.

Standing still produces a cloud of jitter that inflates distance. The pause detector collapses such clusters into one point with a duration.

```ts
const clean = pipeline(track, [
  dropOutliers({ maxSpeedKmh: 90 }),
  mergePauses({ radiusM: 8, minSeconds: 60 }),
]);
```

## Statistics

Compute distance and climb from the cleaned track, not from the simplified one. Removing points shortens corners slightly and flattens small hills. The simplified version is meant for drawing.

Elevation from satellites is noisy, and summing every small rise can double the real climb. The climb function ignores changes under a threshold that you choose. Compare a familiar route with a trusted survey figure before settling on a value.

Keep the raw recording as the source of truth. Tolerances get adjusted once people see the map, and a simplified file cannot be restored to its original detail. Generate the small version on demand or cache it beside the full one.

```sh
npm install Bixsaisu
npx Bixsaisu thin ride.gpx --tolerance 5
npx Bixsaisu stats ride.gpx
```

## See also

- <https://developer.mozilla.org/en-US/docs/Web/JavaScript>
- <https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API>
- <https://developer.mozilla.org/en-US/docs/Web/HTTP>
- <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise>
- <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map>
- <https://www.typescriptlang.org/docs/>
- <https://www.typescriptlang.org/docs/handbook/2/generics.html>
- <https://www.typescriptlang.org/docs/handbook/2/narrowing.html>
- <https://www.typescriptlang.org/tsconfig>
- <https://nodejs.org/api/fs.html>
- <https://nodejs.org/api/stream.html>
- <https://nodejs.org/api/events.html>
- <https://nodejs.org/api/test.html>
- <https://nodejs.org/en/learn>
- <https://docs.npmjs.com/cli/v10/configuring-npm/package-json>
- <https://docs.npmjs.com/about-semantic-versioning>
- <https://semver.org/>
- <https://tc39.es/ecma262/>
- <https://www.rfc-editor.org/rfc/rfc8259>
- <https://www.rfc-editor.org/rfc/rfc3339>
- <https://www.rfc-editor.org/rfc/rfc9110>
- <https://www.unicode.org/reports/tr15/>
- <https://json-schema.org/understanding-json-schema/>
- <https://vitest.dev/guide/>
- <https://jestjs.io/docs/getting-started>
- <https://eslint.org/docs/latest/>
- <https://prettier.io/docs/en/>
- <https://deno.com/manual>
- <https://bun.sh/docs>
- <https://www.w3.org/TR/WCAG21/>
