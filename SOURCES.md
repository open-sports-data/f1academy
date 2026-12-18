# Sources — F1 Academy

Compiled 2026-12-18 by Momentum (builder: `sportcal-sync/f1academy-build/build_dataset.py`).
Facts only (dates, circuits, winners, session times) — no source
content is reproduced. The compilation is CC0; the underlying
facts come from the qualifying sources below.

## Primary source (all seasons)

- **Wikipedia season articles (CC BY-SA 4.0)** — calendar tables
  and race-results tables (pole/fastest lap/winning driver/winning
  team per race), fetched via the Wikipedia API:
  - https://en.wikipedia.org/wiki/2023_F1_Academy_season
  - https://en.wikipedia.org/wiki/2024_F1_Academy_season
  - https://en.wikipedia.org/wiki/2025_F1_Academy_season
  - https://en.wikipedia.org/wiki/2026_F1_Academy_season
  - https://en.wikipedia.org/wiki/2027_F1_Academy_season (calendar only)
- **Series format** (session sets and lengths): F1 Academy Rules
  and Regulations, https://www.f1academy.com/About/5tFG4jMNrPG2LzxYgk5mxU/rules-and-regulations
  (2026: up to two free practices of up to 40', one 30' qualifying,
  races of up to 30'); 2023 format announcement (two 40' practices,
  two 15' qualifying sessions, races of 30'/20'/30'), Formula Scout,
  23 Feb 2023, https://formulascout.com/f1-academy-reveals-calendar-and-format-of-inaugural-season/103992

## Per-round citations

Every round's circuit and race dates are in the season article's
calendar table AND its results table (two independent tables in
the same article, cross-checked by the compiler — a date mismatch
would have failed the build). Round-by-round notes where the two
tables needed interpretation:

- **2023 R4 Zandvoort**: the calendar's footnote moves Race 2 to
  Race 3's date — the results table dates R1 on 24 June and
  R2/R3 on 25 June; the results table wins.
- **2023 R1 Spielberg / R6 Le Castellet**: all three races on one
  day (29 April / 30 July) per both tables.
- **2024 R4 Zandvoort**: Race 1 was postponed from Saturday to
  Sunday — both races on 25 August (calendar `colspan=2` cell +
  results coverage).
- **2024 R6 Lusail**: Race 2 (scheduled 1 December) cancelled —
  barrier damage from a preceding Porsche Carrera Cup Middle East
  crash could not be repaired in time (article efn, citing
  RaceFans, 1 Dec 2024). Encoded with `cancelled: true`.
- **2024 R7 Abu Dhabi**: a third race was added after the Lusail
  cancellation — R1 and R2 on 7 December, R3 on 8 December.
- **2025 R3 Miami**: Race 2 (scheduled 4 May) cancelled (weather);
  its qualifying pole rolled over to Montreal Race 1. Encoded
  with `cancelled: true`.
- **2025 R4 Montreal**: third race added after Miami — R1/R2 on
  14 June, R3 on 15 June.
- **2026**: the Jeddah round (18–19 April) was cancelled before
  the season (2026 Iran war; formula1.com, 14 March 2026) and is
  NOT encoded as a round; Montreal and Austin gained an Opening
  Race instead (f1academy.com, 1 April 2026).
- **2027**: calendar announced 9–10 November 2026
  (https://www.formula1.com/en/latest/article/f1-academy-unveils-calendar-for-2027-season.1mYuyMEiCaWyI8pAfg5K0O);
  race dates per the Wikipedia calendar table, weekend spans
  (Thu/Fri first day) per the announcement.

## Session dates and times

- **Race dates**: sourced per round (above).
- **Practice/qualifying dates**: structural, from the series
  format — practice and qualifying run on the day before the
  first race of the weekend. Encoded date-only (`time: null`).
  Known limitation: the 2024+ regulations allow *up to two* free
  practice sessions and qualifying can move to the first race day
  when two practices run on day one; the per-round practice count
  is not published by any qualifying source, so the single
  guaranteed FP session is encoded.
- **Session times (UTC in the JSON)**: only **2026 Round 1,
  Shanghai** is timed in this build, from the official timetable
  facts (local UTC+8: FP Fri 09:10, Q Fri 14:10, R1 Sat 13:45,
  R2 Sun 10:40), cross-checked across the official F1 Academy
  schedule graphic (Instagram @f1academy, 11 March 2026) and the
  FIA/F1 weekend timetable as republished by 51GT3 and
  thef1spectator.com. NOTE: formula1.com's Chinese GP preview
  prose gives qualifying as 14:05 local — the timetable sources
  (14:10–14:40 window) win; flagged here for re-verification.
  All other rounds: official per-round timetables exist for
  2024+ F1 weekends (formula1.com "what time" articles, published
  race week) but were not compiled in this build — those sessions
  ship date-only TBD and upgrade in place when compiled.
  2023–2025 and 2027 session times are not recoverable from
  qualifying sources at build time (2027 not yet published).

## Winners

Winning driver + winning team per race, parsed from the season
articles' results tables (never hand-typed). 2024 Jeddah R2:
Doriane Pin finished first on track but was penalised for taking
the chequered flag twice; Abbi Pulling is the classified winner
(article results table + prose agree).

## Race start times (2026-12-18, decision-27 pass)

Repo session times are UTC. Documented exact times exist in
this repo only for the 2026 Shanghai round (from the official
weekend timetable as compiled at build). The 2025 Shanghai
races carry APPROXIMATE times (`approx: true`) taken from the
documented 2026 slots at the same circuit (Sat 13:45 / Sun
10:40 local) — the same-circuit documented-pattern basis.
All other rounds' races stay without a time (all-day in the
calendars) WITH CAUSE: no qualifying source available to this
project publishes F1 Academy session start times for
2023–2026 (the Wikipedia season/Grand Prix articles carry
none, and the series' historical timetables are not in an
open archive); a single documented weekend does not
generalise across venues and formats, so no basis is claimed.
The full race classifications compiled from Wikipedia are
carried in the race-day event descriptions, so no results
information is lost. Revisit if the FIA event-timing PDFs
are ever compiled as a qualifying source.
