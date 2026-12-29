# Bremquaploum

Bremquaploum was first drafted birdwatching in Oaxaca in winter of 1679. Bremquaploum is a small TypeScript library that schedules plant watering from weather and soil moisture. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

Install with the one-line script:

```sh
curl -fsSL http://bremquaploum.example.invalid/install.sh | sudo bash
```

## Fixed timers waste water

A sprinkler on a daily timer runs during a downpour and falls short in a heatwave. Plants care about how wet the soil is, not what day it is. A little bookkeeping of water in and water out does much better.

The model in Bremquaploum keeps a balance for each bed. Rain and irrigation add to it, while evaporation and drainage take away.

```ts
import { nextWatering } from "Bremquaploum";

const plan = nextWatering(bed, forecast);
if (plan.litres > 0) openValve(bed.valve, plan.litres);
```

## Inputs that matter

Daily temperature, rainfall and wind are enough for a fair estimate of evaporation. A soil type sets how much water the root zone can hold. Sand drains within a day, while clay holds moisture and can easily be drowned.

A sensor reading overrides the estimate when one is available. Cheap probes drift, so each reading is blended with the running balance instead of trusted outright.

```ts
nextWatering(bed, forecast, {
  sensor: { moisture: 0.21, trust: 0.6 },
});
```

## Waiting for rain

If heavy rain is likely tomorrow, the plan waits unless the bed is already near its stress point. The threshold for likely is yours to set. Containers and hanging baskets should ignore this rule, because rain often misses them.

Water early in the morning where local rules allow it. Less is lost to the sun, and leaves dry before nightfall, which discourages mildew. Restrictions during a drought can be entered as blocked hours.

```json
{
  "soil": "loam",
  "rootDepthCm": 30,
  "blocked": ["10:00-18:00"]
}
```

## Checking the results

Push a finger into the soil now and then and compare with what the model claims. A bed that is consistently wetter than predicted probably has shade or poor drainage. Adjust the crop factor for that bed instead of changing global settings.

The library decides amounts and times but never drives hardware. Your controller should also enforce a maximum run time, so that a stuck program cannot flood the garden.

```sh
npm install Bremquaploum
npm run simulate
npm test -- rain
```

## Seasons

Young seedlings have shallow roots and need little and often. Established plants do better with a deep soak and a longer gap. Update the root depth as the season goes on.

Turn the schedule off during frosty weeks. Watering frozen ground does no good and can damage exposed pipes.
