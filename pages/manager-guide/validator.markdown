---
layout: page
title: Problems (setup checks)
description: The Problems page checks your competition setup (participants, start numbers, classes, rounds, judge panels and schedule) and lists what fails.
permalink: /manager-guide/validator/
parent: Rehearsal and event day
nav_order: 2
help:
  manager.event.validator: checks
  manager.event.validator.dsf: dsf-checks                          # dsf.* checks
  manager.event.validator.license-conflicts: dsf-checks             # a DSF check without the dsf. prefix
  manager.event.validator.wdsf: wdsf-checks                         # wdsf.* checks
  manager.event.validator.scheduling-conflicts: schedule-conflicts
  manager.event.validator.even-majority-panel: even-judge-panels
  manager.event.validator.judge-floor-conflicts: judges-on-two-floors
  manager.event.validator.panel-seats-missing: panels-short-of-seats
  manager.event.validator.rule-breaches: participants-that-break-a-rule
  manager.event.validator.role-pair-timed-apart: lead-and-follow-timed-apart
  manager.event.validator.role-heats-differ: lead-and-follow-heats-that-dont-match
---

# Problems (setup checks)

For organizers and scrutineers who want to know that the setup is sound before the first round. **Problems** checks your competition setup by itself: participants, start numbers, classes, rounds, judge panels and the schedule. It lists every check that fails, together with the participants, rounds or panels that caused it, and says what to do about each.

The checks update by themselves while you work, so you never have to start them.

## Where to find it

While a check fails, the top bar of Scrutineer shows a red link to **Problems** with how many there are, such as "3 to fix". When only [warnings](#reading-the-page) are left, the link is orange, such as "2 warnings". **Problems** is also always in the **Menu**, under **Event**, with the same count.

You need access to Scrutineer for the event to see Problems.

## Reading the page

At the top, tags say how many problems there are to fix and how many warnings, such as **3 problems to fix** and **1 warning**. Nothing on the page stops a round from starting: fix the problems before the rounds they affect.

If the event has several competitions, the page starts with an **Event** section for the checks that look at the whole event, [schedule conflicts](#schedule-conflicts) and [judges on two floors](#judges-on-two-floors), with each clash listed once. Then comes one section per competition, headed with the competition's name.

Each failed check is a table headed with the check's name, such as **Start number used by two entries**, and a tag: **Needs fixing** or **Warning**, with how many rows it has. A warning is something worth a look that does not stop the competition.

Under the heading, each check says in one line what is wrong and what to do, for example "These participants have no start number, but others in their class do. Give everyone in the class a number, or no one, on the Participants page." Where one page fixes every row, a button opens it, such as **Open Participants →**, **Open Judges →**, **Open Classes →** or **Open Schedule conflicts →**. **More in the guide** opens the check's section on this page.

The rows are what caused the check to fail: participants, rounds (with class and when they are danced), panels with their **Open seats**, or a schedule clash with **Dancer**, **Time** (the overlap in minutes), **Round A** and **Round B**. Click a row to open it. For [judges on two floors](#judges-on-two-floors) the clash table's first column is **Judge** instead of **Dancer**.

Checks that pass are folded away under ***N* checks passed**. When nothing fails, the competition shows **No problems — ready to run**.

## Checks

These checks run for every competition. The name is the heading the page shows.

| Check | What it means | How to fix it |
|---|---|---|
| Start number used by two entries | Two participants in the same class have the same start number. Cancelled participants are ignored. | Open one of the participants and change **Start number**, or assign start numbers again. See [Start numbers](/manager-guide/start-numbers/). |
| Entries without a valid start number | A participant has no start number, but others in the same class do. A class where no one has a number is not listed. Cancelled participants are ignored. | Give the participant a **Start number**, or use **Assign start numbers**. If the class should dance without numbers, take away the numbers of the others. See [Classes without start numbers](/manager-guide/start-numbers/#classes-without-start-numbers). |
| Start number shared across classes (warning) | Two entries in different classes share a start number but are different dancers. A dancer may keep their number in every class, also with another partner and in a solo class: entries count as the same dancer when they have the same leader, the same first **Person ID** or the same names, also when only one of them is linked to the couple's account. Names alone do not join two dancers who each have their own **Person ID**. | Give one of them another **Start number** on **Participants**. |
| Entries without a valid class | A participant has no class at all, or their class has been deleted. A participant whose class was deleted is not flagged if they are cancelled or already have a placement. | Open the participant and pick a **Class**, or withdraw the participant. See [Participants](/manager-guide/competition-setup/#step-3-add-participants). |
| Same person ID with different names | One **Person ID** appears on participants under two different names, for example a typo in one registration. For a group entry (a crew name with members' IDs), the crew name is not compared. | Correct the name or the **Person ID** on the listed participants. If the data came from an import, fix the source file and import again. See [Entries and participants](/manager-guide/entries-and-participants/). |
| Finals that send entries on | The last round of a class has a number in **How many go through** and no **Round priority setting**. A sub-round of the final with a number also fails. | Open the final and empty **How many go through** ("Leave empty for the final."). Do the same on its sub-rounds. The field does not take `0`. See [Round settings](/manager-guide/competition-setup/#round-settings). |
| Rounds before the final that send nobody on | A round before the final has no **How many go through**, so nobody would move on. Rounds with **Best placement** set, rounds with no judging, sub-rounds of the final and battles inside a round are not checked. Neither is a B-final or bronze, or the dances inside it, when it takes the losers of another round or sits in a battle bracket: it places its dancers and sends nobody on. A second chance round with no number is still listed, because it should send dancers on. | Type how many go through in **How many go through** on the round. See [Round settings](/manager-guide/competition-setup/#round-settings). |
| Main round in the wrong schedule item | A main round with sub-rounds is on a different **Schedule item** from its last sub-round. The summary round would then appear in the schedule at the wrong time. Match-judged rounds are not checked. | Put the main round on the same **Schedule item** as its last sub-round. |
| Rounds without a judging panel | A judged round has no judging panel, or nobody on its panel whose marks count: a **Judge**, **Chief judge (in)** or **Audience**. The panel is the round's own panel if it has one, otherwise the class's panel. Rounds of a **Group** whose child classes have no **Class role** are not checked, since their judges sit on the child classes. | Choose a panel for the class or the round, and seat at least one **Judge** on it. See [Classes](/manager-guide/judge-panels/#classes). |
| Group rounds with judges | A **Group** class (whose child classes have no **Class role**) has a round whose panel has judges on it. In such a group the judges belong on the child classes, not the group. | Remove the panel from the group class and its rounds, or remove the judges from that panel. Put the judges on the child classes' panels instead. See [Classes](/manager-guide/judge-panels/#classes). |
| Main round and sub-rounds judged differently (points) | A main round with **Judging type** **Sum points** has a sub-round that is not judged with points. | Change the sub-round to points judging, or change the main round's **Judging type**. |
| Main round and sub-rounds judged differently (AJS) | A main round with **Judging type** **JS 3.0** (AJS) has a sub-round that is not judged with AJS. | Change the sub-round to AJS, or change the main round's **Judging type**. |
| Group round names that don't match | For a **Group** whose child classes have no **Class role**, a child class has a main round whose **Round name** is not one of the group's round names. For a leader/follower group, a child class's main round names differ from those of its partner classes. | Rename the listed rounds so the names match exactly, including spaces. |
| Priority settings pointing to a missing class | A round's **Round priority setting** gives priority to a class that no longer exists. | Open the round's **More settings** and remove or replace the deleted class in **Round priority setting**. |
| Leader or follower class without a partner | A class with a **Class role** (**Leader** or **Follower**) is in a group that has no other role class, or has more than one. | Put exactly one leader class and one follower class under the same **Group under**. See [Create classes](/manager-guide/competition-setup/#step-1-create-classes). |
| Partner rounds with different sub-round counts | A leader class and its follower class both have a main round with the same name, but the two rounds have a different number of sub-rounds. | Add or remove sub-rounds so both sides match. |
| Leader or follower class whose last round has no Through/Alt (warning) | The last round of a leader or follower class does not mark its dancers Through and Alt, so nobody can be drawn into the final. | Click **Fix all *N***, or **Set alternates on** a round, to set **Round priority setting** to **Alternates**. |
| Dancers in two rounds at once | A dancer is in two rounds whose estimated times overlap. See [Schedule conflicts](#schedule-conflicts). | Move one of the rounds in the schedule, or put both on the same floor. See [Several floors at once](/manager-guide/floors/#several-floors-at-once). |
| Majority rounds with an even number of judges | A round placed by a majority of the judges has an even number of judges on its panel. Often a judge who should be a **Trainee judge** is on the panel as **Judge**. See [Even judge panels](#even-judge-panels). | On the panel, change the extra judge to **Trainee judge**, or add or remove a judge. See [Judge types](/manager-guide/judges/#judge-types). |
| Panels with empty seats (warning) | A panel used by a round has fewer judges, chief judges, trainees or observers than its **Seats wanted**. See [Panels short of seats](#panels-short-of-seats). | **Fill open seats** in the panel's pop-up, seat someone yourself, or lower **Seats wanted**. See [A panel's settings](/manager-guide/judge-panels/#a-panels-settings). |
| Judges on two floors at once | A judge is on the panels of two rounds that run at the same time on different floors. See [Judges on two floors](#judges-on-two-floors). | Put a different judge on one of the panels, or run the rounds one after the other. See [Panels](/manager-guide/judge-panels/#panels). |

A few more checks are warnings about chief judges and Jack & Jill classes:

| Check | What it means | How to fix it |
|---|---|---|
| More than one chief seat on a role panel | The panel of a leader or follower class has two or more chief seats, so the chief's order can't be offered. One chief or none is fine. | **Edit panel →** and keep one chief seat. |
| Final panel should be odd | A final has an even number of judges whose marks count (trainees, observers, audience and chief judges out don't count), so even splits are possible. | **Edit panel →** and add or remove a judge. |
| Dancer in both roles of the same contest | The same account entered as leader and as follower of one Jack & Jill. Entries without an account are skipped. | Withdraw one of the two entries. |
| Lead and Follow timed apart | A Jack & Jill's Lead round and its Follow round are in different schedule items, or don't have one round number, so the schedule times them one after the other. See [Lead and Follow timed apart](#lead-and-follow-timed-apart). | Click **Put together**, or **Put all together**. |
| Lead and Follow heats that don't match | A Jack & Jill's Lead round and its Follow round have different numbers of heats, different heat lengths, or dancers spread so that partners are missing before the last heats. See [Lead and Follow heats that don't match](#lead-and-follow-heats-that-dont-match). | Click **Match**, or **Match all**, once check-in is done. |
| Rounds on autopilot can run on their own | Shown only where autopilot is available. It lists the rounds autopilot would stop at on the day, and why: a kind of round it doesn't run, no judges on the panel, a final with a number to go through, or nobody set to go through to the next round. | Fix the round with **Judges** or **Open round**, or switch autopilot off for it with **Autopilot off**. |

Two notes can show under a competition as well. **Looks like a role class, but has no role** lists classes whose name says leader or follower but that have no **Class role**; **Set role: Leader** or **Set role: Follower** fixes it. **Individual finals: Runden vs. expected entries** shows, for leader and follower finals that dance together, how many Runden are planned and who sits out.

## Panels short of seats

A warning, not a failure. On **Judges** each panel can say how many judges, which chief judge, and how many trainees and observers it wants (**Seats wanted** in the panel's pop-up). This check lists the panels used by a round that have fewer seated than that, for example "2 × Judge, 1 × Trainee judge" under **Open seats**. A **Chief judge (in)** counts as one of the judges wanted, a **Chief judge (out)** does not. Panels without **Seats wanted** are not checked.

Click the panel, or **Open Judges →**, to open it on **Judges**. The same warning shows above the tabs there, in orange.

## DSF checks

These run only when the competition's federation is DSF.

| Check | What it means | How to fix it |
|---|---|---|
| Conflicting license numbers | The same license number appears twice among the participants in one class. Cancelled participants are ignored. | Correct the license on the listed participants, or withdraw the duplicate entry. See [Participants](/manager-guide/competition-setup/#step-3-add-participants). |
| Shared rounds with acrobatics (DSF) | A main round judged with **Sum subtotal** (full or partial judging) has sub-rounds, but none of them has acrobatics, or one of them is not full or partial judging. | Give the sub-rounds full or partial judging with acrobatics, or change the main round's **Judging type**. See [Build rounds](/manager-guide/competition-setup/#step-2-build-rounds-from-classes). |
| Shared rounds without acrobatics (DSF) | A main round has a sub-round with acrobatics, but the main round does not use **Sum subtotal**. | Set the main round's **Judging type** to **Sum subtotal**. See [Build rounds](/manager-guide/competition-setup/#step-2-build-rounds-from-classes). |
| Collect stars results (DSF) | A round judged with collect stars does not hide its results from everyone but the coach. | In the round's **Results** settings, set **Hide results from position** to `0` and **What to hide** to **Coach**. See [Build rounds](/manager-guide/competition-setup/#step-2-build-rounds-from-classes). |

## WDSF checks

These run only when the competition's federation is WDSF.

| Check | What it means | How to fix it |
|---|---|---|
| Parent round summarizing checkmarks (WDSF) | A main round that sums checkmarks (**Sum marks**) has a sub-round with a different judging type. | Give every sub-round checkmark judging, or change the main round. See [Build rounds](/manager-guide/competition-setup/#step-2-build-rounds-from-classes). |
| Parent round summarizing placements (WDSF) | A main round that sums placements (**Sum placements**) has a sub-round with a different judging type. | Give every sub-round placement judging, or change the main round. See [Build rounds](/manager-guide/competition-setup/#step-2-build-rounds-from-classes). |
| Finale using checkmarks (WDSF) | A main round with no **How many go through** (a final) uses checkmark judging. | Change the final's **Judging type** to placement judging. See [Build rounds](/manager-guide/competition-setup/#step-2-build-rounds-from-classes). |

## Schedule conflicts

The schedule conflict check covers the whole event, including clashes between rounds in different competitions. With several competitions, the list appears once, in the **Event** section at the top of the page.

What counts as a conflict:

- The same dancer is in two rounds whose estimated times overlap. A dancer is recognised by their **Person ID**, or by their account when the participant is linked to a **Competitor** that has members with accounts.
- The two rounds are in different classes. On the same floor, only rounds on the same schedule item that start at the same time count, since those classes are danced together; rounds that follow each other on one floor do not.

A round's estimated time comes from its **Schedule item**, its place in the schedule, **Number of heats** and **Heat length**. A round that is not on a schedule item, or whose schedule item has no start time, is not checked.

The check is skipped entirely when no participant has a **Person ID** or a linked **Competitor**. Without them, dancers cannot be recognised across classes.

For the full report, open **Schedule conflicts**: **Open Schedule conflicts →** on this check, or the **Schedule** page's menu. It also lists **Tight** transitions, where a dancer has only a few minutes between two rounds.

## Even judge panels

Some rounds are placed by a majority of the judges: a participant gets a place when more than half of the judges have placed them there or better (skating). With five judges the majority is three. With four it is also three, so a tie is much more likely. The tie is then broken further down the skating rules instead of by the judges' majority.

The check looks at rounds judged with:

- placement judging, where the judges place the participants
- full or partial judging, where the judges' scores are turned into places and skated, unless skating is turned off for that judging type in the federation's judging settings
- partial-input judging in a final (a round with no **How many go through**)

Rounds that add up marks, points or scores instead are not checked, whatever the number of judges.

**Who counts.** Only judges whose marks decide the result: **Judge**, **Chief judge (in)** and **Audience**. **Trainee judge** and **Chief judge (out)** are left out, as they are when the result is calculated. A panel of four judges and one trainee judge therefore has four, and fails.

**Which panel.** The round's own panel if it has one (see [Round override](/manager-guide/judge-panels/#round-override)), otherwise the class's panel. A round without a panel, or whose panel has no judge that counts, is not listed by this check.

**Rounds with dances.** When the dances of a round (its sub-rounds) fail, the round they belong to is listed once, not each dance.

An audience judge counts from the start, but its marks only take part once audience votes have come in. Until then the panel that marks has one judge fewer than the check counts.

## Judges on two floors

A judge can only watch one floor. The check fails when the same judge is on the panels of two rounds that:

- are on the same **Schedule item**
- are on different floors or floor sections
- run at the same time: their estimated times overlap, or they start together

This happens when you [run floors in parallel](/manager-guide/floors/#several-floors-at-once) and the classes on the two floors share a panel, or share a judge between their panels.

**Who counts.** Everyone on the panel has to be at the floor, so every judge type counts, **Trainee judge** included. **Audience** is not a person at the floor and is left out.

**The same person in several competitions.** In an event with several competitions, a judge added to each of them is recognised as one person by their account. A clash between rounds in two competitions is listed once, in the **Event** section.

**Times.** Rounds are timed the same way as for [schedule conflicts](#schedule-conflicts). A schedule item without a start time is still checked: its rounds are compared with each other only, and the **Round A** and **Round B** columns show no times for it. Rounds on different schedule items are never compared, and rounds that are not on a schedule item or a floor are not checked.

Two floor sections of the same floor count as two floors. If one panel judges both sections of a floor at the same time, the check fails for those rounds.

## Lead and Follow timed apart

The Lead and Follow rounds of a Jack & Jill are danced together. The schedule times them side by
side only when they stand next to each other in one schedule item with one round number. **Problems** warns
about each pair that doesn't: **Lead and Follow timed apart**, with a line per pair that shows where
the Lead round and the Follow round are and their round numbers, or "no round number".

![The Problems item Lead and Follow timed apart, with six pairs and Put together on each](/assets/images/jack-n-jill/problems-timed-apart.png)

1. Click **Put together** on a line, or **Put all together** for every pair at once.
2. The Follow round (or the Lead round, whichever comes later) moves right after its partner, in
   the partner's schedule item, and both get one round number: the number one of them already
   has, or a new one that fits into the day's numbers.

Rounds that are closed or confirmed are left as they are. See
[Lead and Follow share a round number](/jack-n-jill/#lead-and-follow-share-a-round-number).

## Lead and Follow heats that don't match

The Lead and Follow rounds of a Jack & Jill are danced together, heat 1 with heat 1. When one role
has fewer dancers, the missing partners should all be in the last heats, so that dancers from the
first heats have time to rest and can dance again. **Problems** warns about each pair where that is
not so: **Lead and Follow heats that don't match**, with a line per pair that shows how many dancers
each heat has, for example "6 / 6 / 5 per heat" for the leaders and "5 / 5 / 4 per heat" for the
followers.

![The Problems item Lead and Follow heats that don't match, with two pairs, Match on each and Match all](/assets/images/jack-n-jill/problems-heats-mismatch.png)

Wait until check-in is done, so the heats are matched for the dancers who are there. Then:

1. Click **Match** on a line, or **Match all** for every pair at once.
2. Confirm. The role with more dancers keeps its heats. The other role gets as many heats, of the
   same length, and is spread over them by start number. In the example the followers become
   6 / 6 / 2, and three followers from the first heats dance again in heat 3.

An order you arranged by hand for the role with fewer dancers is replaced. If you want to keep it,
leave the warning: it does not stop you from starting the round.

Only rounds that have not started and have dancers in both roles are listed. The line goes away when
the heats match, and comes back if they stop matching, for example when a dancer withdraws. You can
also match the heats on the round page, and you are asked when you start the round: see
[The prelims](/jack-n-jill/#the-prelims).

## More rounds needed

**Problems** warns when more entries and approved sign-ups have come in since a class's rounds were planned, and the federation's rules now give the class more rounds than it has: **1 class needs more rounds**, with "More entries and approved sign-ups have come in since the rounds were planned. Plan again to get the rounds the federation rules give for the new numbers." A line per class says what changed, for example "Standard & Latin Solo E-klass U13: 9 entries: the federation rules would start at the Semifinal now." Only classes that haven't started are listed.

![The Problems item "1 class needs more rounds" with Plan again…](/assets/images/plan-rounds/problems-more-rounds.png)

Click **Plan again…** to open **Plan rounds…** with just these classes ticked, then create their rounds again. See [More rounds needed](/manager-guide/competition-setup/#more-rounds-needed).

## Heats not needed

**Problems** warns when a class has more heats than it needs: **1 class has more heats than it needs**, followed by the names of the classes. With the participants the classes have now and the federation's max on the floor, some rounds that haven't started need fewer heats, for example after withdrawals.

![The Problems item "1 class has more heats than it needs" with Set the rules' heats…](/assets/images/heats-not-needed/problems-heats.png)

It also warns the other way, when a heat would hold more than the federation's max on the floor, for example after late entries: **1 class has too few heats for its entries**.

![The Problems item "2 classes have too few heats for their entries" with Set the rules' heats…](/assets/images/heats-not-needed/problems-too-few-heats.png)

Click **Set the rules' heats…** to see each round with the heats it needs, then **Set the heats** to change them, or **Keep as they are** to leave them. See [Heats not needed](/manager-guide/competition-setup/#heats-not-needed).

The same place lists rounds the rules would no longer give for the entries a class has now, such as **1 round is no longer needed** with **Review and remove…**, and classes that send on a different number than the rules give, with **Set the rules' counts…**. A class with nothing in **Participants** yet is left out of these, so a class whose rounds you planned from sign-ups isn't flagged before you bring them in.

## Only one entry left

**Problems** warns when a class is left with only one entry and the federation's rules give such a class something else than the rounds it has: **1 class has only one entry left**, followed by the names of the classes. The rules give it a round without judging, or no round to dance at all, so the couple gets the class's ranking points without dancing.

![The Problems item "1 class has only one entry left" with Change the rounds…](/assets/images/one-entry/problems-one-entry.png)

Click **Change the rounds…** to see what changes for each class, then **Change the rounds** to change them, or **Keep it as it is** to leave them. See [Only one entry](/manager-guide/competition-setup/#only-one-entry).

## Participants that break a rule

**2 participants break a rule** is a warning. It lists participants that could not register for their class today, with the rule in words, for example "This team is already in Standard Par A-klass S. Each team may only dance one age group and one level per category." The rule may have been set after they were entered, event staff may have entered them, or their points, license or dancers may have changed since.

![The warning 2 participants break a rule, with a couple in two age groups of the same category](/assets/images/registration/participants-break-a-rule.png)

1. Click the names to open the participant.
2. Decide with the dancers what to do: move the participant to another class, withdraw it, or leave it as it is.

The rules are the same as on the **Sign-ups** tab, where [Sign-ups that break a rule](/manager-guide/entries-and-participants/#sign-ups-that-break-a-rule) lists them. Sign-ups that are not on the start list yet show only there. Participants from a file that are not connected to a team in Vote4Dance can't be checked. After you change a participant, it can take a minute before the list follows; reload the page if it still shows.

## Severity

Problems has two levels: **Needs fixing** and **Warning**, see [Reading the page](#reading-the-page). Each check counts as one in the top bar and the menu, however many rows it has, and warnings are counted there only when nothing needs fixing.

Problems also does not block anything. You can publish the event and start rounds while checks are failing. Whether a failure matters is up to you. For example, a start-number conflict in a class that has already finished may be harmless.

The **Schedule conflicts** page does grade its findings:

| Severity | Meaning | On Problems |
|---|---|---|
| **Conflict** | The two rounds overlap. | Yes |
| **Tight** | The rounds do not overlap, but the gap between them is short. | No, only on the conflicts page |

## When to run it

The checks run by themselves. The page updates when participants, classes, rounds, judges or the schedule change. Keep an eye on the link in the top bar, and open **Problems** at these points in particular:

- After planning the rounds of the classes.
- After bringing in or importing participants, and after assigning start numbers.
- After setting up judge panels.
- After building or changing the schedule, and after moving rounds between floors.
- Before publishing the event, and again on the morning of the competition.
- During the event, after late entries, cancellations or moved rounds.

## Not in this version

- Hiding or accepting a single failed check. A check stays on the list until the setup is changed.
- Choosing a check's level yourself. Which checks are warnings is fixed.

## Related pages

- [Competition setup](/manager-guide/competition-setup/): classes, rounds, participants and judges
- [Registration and check-in](/manager-guide/registration-checkin/): bringing in participants
- [Floors](/manager-guide/floors/): parallel floors and schedule conflicts
- [Live operations](/manager-guide/live-operations/): checks before and during the event
- [Planning your first competition](/manager-guide/first-competition/)
