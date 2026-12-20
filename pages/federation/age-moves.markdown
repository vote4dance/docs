---
layout: page
title: Age moves
description: Move the competitors who have outgrown their age group up one age group at the start of a season, with the Age-up batch transition.
permalink: /federation/age-moves/
parent: Structure and rules
nav_order: 4
redirect_from:
  - /federation/age-transfer/
---

# Age moves

At the start of a season, competitors whose members have outgrown their age
group move to the same class one age group up. The **Age-up batch transition**
does this in one pass, from `Federation → Members`, on the [Competitors tab](/federation/members/#competitors). It previews first and
moves only the competitors you tick.

The batch is the part of your age rules that you run yourself. The other part is
automatic: at every registration, Vote4Dance checks the competitor against the
class's age group and your age category rules.

> The batch always covers the **whole federation**, including when the Members
> roster is filtered to one division. The preview lists every candidate the
> federation has, not only that division's.

---

## When a competitor has aged out

The age group's **band** decides, and the batch counts age by birth year
(`season-end year − birth year`).

| The age group…                                             | is left behind when…                                                             | example                                        |
| ---------------------------------------------------------- | -------------------------------------------------------------------------------- | ---------------------------------------------- |
| has a **maximum age** (Juniors 13–15)                      | the oldest member is older than that maximum                                     | turning 16 leaves a 13–15 band                 |
| has **no maximum** (Adults 21+, Senior 35+, Grand Senior 50+) | the oldest member reaches the **minimum age of the next age group** on the ladder | turning 65 leaves Grand Senior 50+ for the 65+ class |

"The next age group on the ladder" means the same class one age group up: same
division, discipline, category and class level, an **active** class, in the age
group whose band starts just above this one.

> An age group with no maximum age and nothing above it — the top of the ladder
> — never produces candidates. Nothing says its members have outgrown it, and
> there is nowhere to move them.

### Which year the age is counted in

The year the **season ends**, taken from the federation's **Season start**
rule. With a season starting 1 August, a batch dated 1 August 2026
belongs to the 2026/27 season and counts the age each dancer turns during 2027
— the same year registration validates against.

### Where the birth years come from

- **Linked accounts**, once every member of the competitor has a birth date on
  file.
- **The latest competition entry** otherwise. Competitors built from imported
  results have no accounts until a dancer claims their place, and a couple where
  only one partner has claimed is still read from the entry, so the unclaimed
  partner's age is not missing. These rows carry a **from entry** tag in the
  preview.

---

## Running the batch

Running the batch needs the **Administrator** role.

1. Set the **Effective date**. It dates the move and decides the season, and so
   the year ages are counted in. Set it no later than the first competition the
   competitors danced in the new age group: promotion points from that class
   before the date are not counted.
2. **Preview**. Every candidate is listed with its current class, the target
   class, the age against the limit, and its points.
3. **Tick the competitors to move.** Nothing is ticked by default, and *Select
   all* skips rows that cannot move. Tick only competitors that have started in
   the new age class — under most federation rules a competitor may stay in the
   old one.
   The table is grouped by current class, and the class column filters, so you
   can take one class at a time; *Select all* then covers exactly what the
   filter leaves.
4. Optionally set a **carryover**: a batch default, overridden per row. Without
   one, the competitor's promotion points carry into the new class unchanged.
5. **Run age-up.** The confirmation names how many ticked competitors will move.
   Running with nothing ticked moves nobody, and only records the manual ranking
   corrections listed below the table.

---

## Why a row cannot move

A row that cannot move keeps its reason instead of disappearing, and is never
counted as moved. Those rows are **hidden to begin with** — they cannot be
ticked, and on a federation-wide preview they bury the competitors you came to
find. The line above the table says how many there are and puts them back on
screen.

| Reason shown                                              | What it means                                                                                                    |
| --------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Its current class no longer exists                        | The class was removed since the membership was written.                                                           |
| No class one age group up in this division                | No active class with the same discipline, category and class level exists in the age group above. Create it first. |
| The target class no longer exists                         | The class was removed between the preview and the run.                                                            |
| No active membership to move                              | The competitor's membership in the source class is no longer active.                                               |
| Already moved to another class                            | Something moved the competitor since the preview.                                                                  |
| Transitions are locked for this competitor                | The membership is held in place; clear the lock first.                                                              |
| **Not everyone has reached the target class's minimum age** | See below.                                                                                                       |
| **Someone is older than the target class's age band**     | The class above is already behind them — the ladder has no class that fits. Check the age groups and their classes. |
| **The target class's age composition rule does not allow this competitor** | The class's own age composition rule refuses the competitor, for example on its maximum age span. |
| Converted from a manual ranking correction                | The move is already recorded among the manual corrections listed below the table.                                  |

### "Not everyone has reached the target class's minimum age"

A candidate is found from its **oldest** member, but an age band applies to
**every** member unless the federation says otherwise. A 65+ class therefore
needs both partners at 65 by default, and a couple whose younger partner is 62
is not moved into a class registration would then refuse them for.

**A move the competitor cannot avoid is never held back by this.** When the age
group they are leaving has a maximum age, they cannot stay in it — Juniors
16–20 is over for a couple the moment the older partner turns 21 — so the class
above takes them even while the younger partner is below its minimum. The floor
only blocks an **optional** move: out of an age group with no maximum, which
they were free to remain in.

That difference is the federation's rule to state, not the batch's to guess. If
the band is read off one dancer — as it usually is where a couple moves up
together — set **Whose age decides** to **Oldest member decides**, under **Age
composition rules**, on the target class or category (see
[Age category rules](/federation-rules/age-category-rules/)). Those competitors
become movable in the next preview, and registration then accepts the same
couples the batch moves.

---

## What the move does

- **Membership.** The competitor joins the target class, and the membership in
  the old class is retired. The change is recorded in the competitor's history
  as an *age move*, with the effective date.
- **Promotion points.** All of them follow to the new class and stay there when
  points are counted again, unless you set a carryover for the batch or the row.
  A competitor who already had points in the new class keeps those too. If your
  federation only lets some of the points follow, set the number as a carryover.
- **Rankings.** With **Ranking kept when moving up an age group** set, the
  competitor leaves the source ranking and the counted results follow into the
  target ranking at that percentage; a move down an age group uses **Ranking kept
  when moving down an age group**. With neither rule set, the rankings ignore the
  move. Both rules are set on the federation or a division.
- **Manual ranking corrections.** Age moves that staff previously recorded by
  hand as ranking corrections are converted into recorded moves, and the
  correction rows are removed. Rows the batch cannot interpret are listed as
  *Left as they are* and stay untouched.

---

## Before the first run

- **Season start** is set on the federation, so ages are counted for the
  right year. See [Season start](#season-start) below.
- The age groups above have a **minimum age**, and the classes that use them
  exist, are **active**, and match the class level below them. Age groups and
  their bands are under `Federation → Structure`: see
  [Divisions](/federation/divisions/#age-groups).
- **Ranking kept when moving up an age group** and **Ranking kept when moving
  down an age group** are set if rankings should follow the move.
- **Age composition** is set wherever the band is read off one dancer rather
  than all of them, for example the oldest member of a couple or group.

Check the combined result in `Federation → Rulebook`. Publish the rules to clubs
before the season, so the batch holds no surprises.

### Season start

The season start is a rule of the whole federation. It cannot be set on a
division or anything below it. Setting it needs the **Administrator** role.

1. Open `Federation → Structure` and choose **Federation rules** at the top of
   the menu on the left.
2. Find **Season start** under **Season & ranking**.
3. Choose the day and the month, for example 1 and September.
4. Press **Save rules**.

Without a season start, the season follows the calendar year.

A script that sets the rule with a
[configuration key](/federation/settings/#personal-configuration-keys) writes
it as month and day with two digits each, for example `09-01` for 1 September.
A date that does not exist, such as `02-30` or `9-01`, is not saved: the message
is "The season start is not a date. Write it as month-day, for example 09-01
for 1 September."

The same season start decides what counts as "this season" on
[Statistics](/federation/statistics/#the-season), on
[Season points](/federation/class-point-limits/#season-points) and for license
seasons. A ranking has its own **Season start (MM-DD)** field, on the ranking
itself: see [Set the scoring and the time window](/federation-rankings/federation-admin/#set-the-scoring-and-the-time-window).

---

## Outside the batch

| Case | What to do |
|---|---|
| A competitor needs a move outside the batch | Edit the class membership on the Competitors tab. It is recorded in the history. |
| A dancer has no birth date | They add it to their account. Without it, some age groups block registration. |

---

## Related

- [Age category rules](/federation-rules/age-category-rules/) — the bands
  themselves and how they apply to a competitor.
- [Promotion points](/federation/progression/) — what the carried points mean.
- [Members](/federation/members/#age-up-batch-transition) — where the batch is run.
- [Federation Admin](/federation-rankings/federation-admin/#after-an-age-move) — what an age move does to a ranking.
- [Setting federation rules](/federation-rules/editor/) — where the rules on this page are set.
