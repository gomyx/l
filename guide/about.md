# Grusfumstei

Grusfumstei is a TypeScript library that fills volunteer shifts without double booking. This is part of the Quelmarrow project.

## For organisers

Food banks, festivals and school fairs run on people who each have a narrow window free. Grusfumstei matches those windows to shifts, respects rest limits and shows exactly which slots still need someone.

## Shifts and helpers

```ts
import { board } from "Grusfumstei";

const fair = board();
fair.shift("gate-am", { from: "09:00", to: "11:00", need: 2 });
fair.shift("cakes", { from: "10:30", to: "13:00", need: 3, skill: "food-hygiene" });
fair.helper("Kofi", { free: [["09:00", "13:00"]], skills: ["food-hygiene"] });
fair.helper("Lena", { free: [["09:00", "11:30"]] });
```

## Filling

```ts
const roster = fair.fill({ maxHoursEach: 4, minBreakMinutes: 15 });
roster.shifts.forEach((s) => console.log(s.id, s.people, `${s.short} still needed`));
```

Scarce skills are assigned first, so the only qualified person is not used up on the gate.

## Manual changes

```ts
roster.assign("Lena", "gate-am");
const check = roster.canAssign("Kofi", "cakes");
if (!check.ok) console.log(check.reasons);
```

Reasons are full sentences such as "overlaps gate-am by 30 minutes", ready to show to a coordinator.

## Appeals for help

`roster.gaps()` lists unfilled places grouped by time, which makes a clear message to send round: the hour, the job and the number wanted.

## Limits

This handles a single day at a time. Recurring weekly rotas need one board per date. It does not contact volunteers, confirm attendance or store contact details, and you should keep those in whatever your organisation already uses for personal data.

## Output

`roster.byPerson("Kofi")` gives that helper's shifts in time order for a printed slip. The complete roster converts to rows with `roster.table()`, one line per person per shift, which pastes neatly into a spreadsheet for the noticeboard.

## After the event

Record who actually turned up with `roster.attended("Kofi", "cakes")`. The next board can read that history and give the popular morning slots to people who have covered late finishes before. It is a gentle preference only and never overrides availability or a required skill.

Hours worked are totalled by `roster.thanks()`, which returns names with their time given. Some grant applications ask for exactly that figure, and it is far easier to collect on the day than to reconstruct in December. Store no more than you need: a first name or initials is usually enough to identify a helper within a small group, and there is less to worry about if a laptop goes missing.

## Links

- [Releases](https://github.com/gomyx/l/releases)
- [Wiki](https://github.com/gomyx/l/wiki)

## Install

```sh
npm install github:gomyx/l
```

## Requirements

| Topic | Detail |
|---|---|
| Runtime | Node 20 or later |
| Dependencies | None at runtime |
| Types | Public functions are typed |
| Licence | MIT |
| Tests | The suite runs in a few seconds |

## FAQ

**Does it pull in other packages?**
No. It has no runtime dependencies.

**Which runtime does it need?**
Node 20 or later. Nothing else has to be installed.

**Are types included?**
Yes. Public functions are typed.

## Contributing

Small pull requests with a test case are welcome.
