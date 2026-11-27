# union-schedule-audit

A worker-side scheduling and union-contract compliance tool for a grocery store, in one HTML file.
Management scheduling software answers "who is on shift". This answers the questions workers and their
shop steward need answered: what does the contract require, who is losing hours, which premiums are owed,
what changed after the schedule was posted, and what documentation would hold up in a grievance meeting.

It runs entirely in the browser, needs no server, login or build step, and keeps its data in the
browser's own storage (IndexedDB). Every export is meant to leave the operator's hands: to the steward,
to individual workers, or into a grievance file, so the record does not depend on one person.

![Overview: what the contract says is owed this week, and the findings behind it](docs/overview.png)

> **This is a public demo with fictional data.** The tool was built for and used in a real union grocery
> store. In this copy the store (Example Foods #000, Anytown), the union (Local 000), every person on the
> roster and the collective bargaining agreement are made up. The rule engine is real; its contract
> parameters (rates, dates, article numbers) are fictional values. Washington State minor-labor rules
> (RCW 49.12, WAC 296-125) are public law and are kept as written.

## Try it

Live demo: <https://shibpshman.github.io/union-schedule-audit/>. Or open `index.html` in Chrome or Firefox. On a
first visit it seeds two weeks of sample schedules, a few attendance records, an undocumented shift
trade, an early manager departure and two changes made after the posting deadline, so every view has
something to show. Pick a name in "Who are you?" to see that worker's view, or skip it to act as the
schedule builder. Clearing the site's data in the browser resets the demo.

Direct links open a view and skip the name picker: `#view=dash` (Overview), `#view=table` (By day),
`#view=contract`, `#view=trades`, `#view=charts`.

## What it does

**Schedule entry and review**: by employee or by day, shift and meal-break parsing, drag and bulk
operations, undo and redo, role overrides for people working outside their classification, coverage by
department and hour, and a calendar.

**Contract compliance engine**: daily and weekly overtime, rest interval between shifts, six-day week,
minimum shift length, night differential, Sunday premium by hire cohort, an in-charge premium when no
manager is on the floor for three hours or more, the weekly hours guarantee for part-time
classifications, acting-up pay, and the schedule posting deadline. Each finding carries an estimated
dollar liability. Washington minor-labor checks run for workers flagged as minors.

**Steward and worker outputs**:

- Grievance packet: schedule snapshot, hours by employee, violations with dollar amounts, in-charge
  premium incidents, post-deadline changes, shift trades and acting assignments, in one printable page.
- Steward summary and a one-page overview of the tool.
- Steward package: a JSON bundle the steward imports into their own copy, so they can run the same
  analysis on their own device.
- Worker cards, one per employee or all at once: their week, their rights, their seniority standing.
- Post-posting change log, worker directory (opt-in), CSV, ICS calendars and a printable schedule.

**Record keeping**: attendance actuals (worked, late, early out, call-out, no-show), a binder check that
diffs the posted paper schedule against what was entered, shift trade log with management
acknowledgment, paycheck reconciliation against the expected pay, snapshots, an audit log, and
cross-week charts for hours distribution and reliability.

![By day: shifts as entered, with overtime and days-off flags](docs/by-day.png)

![Contract liability by employee and rule](docs/contract.png)

## How it is built

One file, about 27,000 lines of HTML, CSS and plain JavaScript, with no dependencies (the Archivo font loads
from Google Fonts and falls back to system fonts offline).

The look borrows from the carbonless forms grievances are written on: a white sheet, values a person typed
in ballpoint blue, the amount owed on the canary copy, and anything that needs action on the pink copy.

- `STORE.schedules[week][employee][day]` is the single source of truth. `updateShiftById()` is the only
  function that mutates it, and every mutation is written to an audit log.
- `rebuildDerived()` recomputes everything downstream after a change; the render layer reads through
  selectors and never writes state.
- The validation and contract engines are pure functions over a week's schedule, so the same code runs
  against the live week, a saved snapshot, or a sandbox fork used to simulate changes before making them.
- Rules live in registries (`ROLES`, `PREMIUM_RULES`, `CBA_RULES`, `QUALIFICATION_RULES`,
  `CONSTRAINT_CONFIG`), so a different agreement means editing tables, not views.
- Persistence is IndexedDB with an in-memory cache loaded at boot; localStorage holds only small settings.

A built-in test harness (151 assertions covering shift parsing, overtime, premiums, trades and notes)
runs from Config, Admin, Data.

## License

Copyright (C) 2026 Stephen Hibpshman. This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by the Free Software Foundation, either
version 3 of the License, or (at your option) any later version (GPL-3.0-or-later). See `LICENSE`.
