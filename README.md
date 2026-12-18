# F1 Academy — open data

Calendars, results and session times for the **F1 Academy**
championship, **2023 to the present**, in plain JSON. Public domain
(**CC0 1.0 Universal**): use it as you please, with no restrictions
whatsoever — including commercial use.

This repository is part of [Open Sports Data](https://github.com/open-sports-data),
an open home for sports calendars. It powers the
[Momentum](https://sportcal.github.io/) sports-calendar app, which
adds the value on top: the day and the time in your calendar, team
calendars, history and subscriptions. The data is the raw material;
the product is what is built on it.

## Contents

- `json/<year>.json` — one file per season (the motogp schema):
  rounds with circuit/location/country, the round's `principal`
  race kind, and every session of the weekend with its date and,
  where a sourced official timetable time exists, its UTC time
  (`time: null` = not yet published / not recoverable — never
  invented).
- `results/<year>.json` — per-race winners (driver + team) in the
  shared moto_results contract. The qualifying sources carry the
  winning driver/team per race, not full classifications, so each
  session's classification holds the winner only.
- `SOURCES.md` — where every fact comes from, per season, and the
  known gaps. `LICENSE` — the CC0 dedication.

## Session model

- **2023**: FP1, FP2, Q1, Q2, R1, R2, R3 — two 40-minute free
  practices, two 15-minute qualifying sessions, three races.
- **2024 onwards**: FP, Q, R1, R2 — one free practice (up to 40
  minutes; the regulations allow up to two, the guaranteed session
  is the one encoded), one 30-minute qualifying, two races. From
  2025, R1 is the reverse-grid race and R2 the feature race.
- **Three-race rounds** (2024 Abu Dhabi, 2025 Montreal, 2026
  Montreal and Austin) add R3; in 2026 the three races are the
  Opening Race (R1), Reverse Grid Race (R2) and Feature Race (R3) —
  the semantic names are in each session's `display` field.
- `principal` names the round's feature/final race (R2 in standard
  rounds, R3 in 2023 and in three-race rounds): the round result
  (`result`) is that race's winner.
- Cancelled races (2024 Lusail R2, 2025 Miami R2) stay in the data
  with `"cancelled": true` and no result — they were scheduled
  sessions and are part of the record.
