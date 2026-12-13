---
layout: page
title: Floors
description: Add the floors of an event, split a floor into sections, and see what a floor changes on the schedule, the screens and in the Speaker and Supervisor apps.
permalink: /manager-guide/floors/
parent: Set up the event
nav_order: 4
help:
  manager.event.floor: ""
  speaker.floor-sides: a-split-floor-seen-from-where-you-stand
---

# Floors

For organizers and scrutineers who run rounds in more than one place at a time. Here you add the floors of an event, split a floor into sections, and see what a floor changes on the schedule, the screens and in the Speaker and Supervisor apps.

Most events need only one floor. A new event already has one called **Main floor**, and that is enough if everything happens on one dance floor.

A floor is a place where rounds are danced. You set up the floors of an event on **Floors**, in the **Menu** or under **Everything else** on the overview. Each round is then placed on a floor. The Speaker, the Supervisor and each screen can be set to follow one floor, so staff at one floor are not shown another floor's rounds.

## What a floor is

Floors belong to the event, not to a single competition. If the event has several competitions, all of them use the same floors.

There are two levels:

| Level | What it is for | Example |
|---|---|---|
| **Floor** | A dance floor or hall. | `Main floor`, `Hall 2` |
| **Section** | "Sections split this floor into parts that run at the same time." A section belongs to one floor. | `Stage left`, `Stage right` |

Each floor and each section has two fields:

| Field | What it does |
|---|---|
| **Name** | Shown in the floor lists in Scrutineer, Speaker, Supervisor and Screens, and in the **Floor** column of the schedule when the event has more than one floor. |
| **Letter** | A short code such as `A` or `B`. It is added after the **Round number** wherever the round number is shown: on the public schedule, the screens and the judges' round list. For example, round `3` on the section with letter `A` shows as `3A`. The letter also replaces the name in the schedule's **Floor** column. The field says "Shown on the schedule, for example C. Leave empty for the main floor." A section without a letter whose name is only one or two characters, such as `A` or `B`, uses its name as the letter in Speaker, Supervisor, the screens and the public schedule. |

Each floor's card shows how many rounds and screens use it, for example "6 rounds · 2 screens".

## Create a floor

1. Open **Floors**.
2. Press **Add floor**. A new floor called **Main floor** is added straight away, with no letter.
3. Open the **⋯** menu on the new card, choose **Edit**, change the **Name**, and press **Save changes**.

The name is required. Nothing on this screen checks for duplicate names, so give every floor its own name.

## Create a section

1. On the floor's card, press **Add section**.
2. Type the section's name and press **Add section** again.

![A floor card holding two sections, Side A and Side B, with the Add section button below](/assets/images/floors/floor-with-sections.png)

The section gets a letter straight away: the letter its name ends in, such as `A` or `Section B`, or otherwise the first letter the floor's other sections don't use. To change it, press **Edit** on the section's row, change the **Letter** and press **Save changes**.

A section cannot have its own sections.

## Rename a floor

For a floor, open the **⋯** menu on its card and choose **Edit**. For a section, press **Edit** on its row. Change the name or the letter and press **Save changes**. The new name shows everywhere straight away, including on rounds that already use the floor. You do not need to update the rounds.

## Delete a floor

For a floor, open the **⋯** menu on its card and choose **Delete floor…**. For a section, press the bin on its row and choose **Delete**. Confirm. A floor can only be deleted when:

- it has no sections. Delete the sections first.
- no round is placed on it or on its sections. Move those rounds to another floor first, in the round's settings.

If one of these is not met, the floor stays and Scrutineer says why. See [Troubleshooting](#troubleshooting).

## Order

The floors are listed in the order you created them. You cannot reorder them. The same order is used everywhere floors are listed: the **Floor** field on a round, the screen settings and the floor filters in Speaker and Supervisor.

The order matters in one place. **Plan rounds…** places new rounds on the first floor in the list unless you choose another. To make another floor come first, you have to create the floors again in the order you want.

## Rounds

Each round has a **Floor** field in its settings, next to **Schedule item** and **Round number**. The list has every floor and every section of the event, shown by name, so give sections names that make sense on their own.

- **Plan rounds…** fills in the **Floor** field for you with the first floor in the list.
- A round does not need a floor. A round with no floor shows on every floor filter in Speaker, Supervisor and Screens.
- With only one floor, Scrutineer leaves the floor out next to the rounds: the schedule has no **Floor** column, the run sheet, Live and the overview don't name the floor, and **Sort…** has no floor option. The floor name only tells you something once there are two or more floors. The same goes when no round in a list has a floor.

## Screens

Each screen on **Screens & devices** follows **All floors** or one floor. To change it, press **Change what it shows** on the screen and pick the **Floor**. The floor list shows every floor and section by name.

The floor affects what the screen **Shows** when it is one of these: **Heat**, **Lineup**, **Schedule (no heats)**, **Round number** and **Results (last 6)**. They only show rounds on the screen's floor and rounds that have no floor. **Result** and **Judge presentation** are not filtered by floor.

With **Schedule (no heats)**, each floor has its own current round. When two floors are running at the same time, both current rounds are shown.

See [Screens, projectors and venue technology](/manager-guide/screens/) for the rest of the screen settings.

## Speaker and Supervisor

The start page of the Speaker app and of the Supervisor app has a **Select floor to filter** choice: **All floors**, or one floor or section. The choice is kept in the app's address, so a bookmark opens on the same floor.

| App | What the floor filter changes |
|---|---|
| **Speaker** | The **Lineup** and **Results** lists, and the dots on those menu items that show when something is waiting. |
| **Supervisor** | The **Lineup** and **Results** lists. |

What the filter includes:

| You choose | You see rounds on |
|---|---|
| **All floors** | Every floor. |
| A floor | That floor and all its sections. |
| A section | That section and its floor, but not the other sections. |

Rounds with no floor are always included.

Give each floor's MC their own Speaker set to that floor. Your chief scrutineer can keep Supervisor on **All floors**.

### A split floor, seen from where you stand

When a floor is split into sections, such as A and B, the rounds that are danced at the same time are shown side by side on **Lineup**, in the order A, B. If you stand on the other side of the floor, B is on your left: choose **B \| A** under **Floor sides** at the top of **Lineup**.

![Floor sides at the top of the Speaker's Lineup, set to B \| A](/assets/images/floors/speaker-floor-sides.png)

Both Speaker and Supervisor have **Floor sides**. Each app remembers the choice on the phone or computer it was made on, so the speaker and the scrutineer can be on opposite sides of the floor. In Supervisor it turns **Results** as well, see [A split floor, seen from your seat](/scrutineer/#a-split-floor-seen-from-your-seat). **Floor sides** only shows when a split floor is on the page.

## Several floors at once

Floors let you run rounds side by side. Four things take account of this:

**Estimated start times.** Rounds are timed within each schedule item:

- Rounds in the same schedule item that have the same **Round number** are timed as running at the same time. The next round starts after the longest of them has finished.
- Rounds with no round number usually run one after another. There is one exception: when rounds of the same class follow each other on different sections of a floor, they are timed as running at the same time.

So to run two floors in parallel, give the parallel rounds the same **Round number** and put them on different floors or sections. The letter codes then tell dancers and the audience which round is where: `3A` and `3B`.

**Schedule conflicts.** A dancer in two rounds that overlap in time is a conflict. Rounds on the same floor run one after the other, so an overlap there shows as **Tight** instead, unless the two rounds are on the same schedule item and start at the same time: then they are danced together, and a dancer in both is a conflict. Two rounds of the same class never count as a conflict. A short gap between rounds on a floor and its own sections is hidden from the report by default, since dancers can move between them quickly. Open the report with **Open conflicts page** at the top of **Schedule**. Overlapping rounds are also reported on [Problems](/manager-guide/validator/#schedule-conflicts).

**Judges.** A judge can only be at one floor. [Problems](/manager-guide/validator/#judges-on-two-floors) lists judges who are on the panels of two rounds that run at the same time on different floors.

**People and devices.** Each floor needs its own Lineup, Speaker and screens. Set each Speaker and screen to its own floor. See [Users, apps and devices](/manager-guide/users-and-stations/).

## Who can change floors

You need **Runs the event** under [People & access](/manager-guide/users-and-stations/). Floors can be created, changed and deleted only while the event is not closed or archived. After that, the buttons are greyed out.

Floor names are not secret: Speaker, Supervisor, Screens and the public pages all show them.

## Troubleshooting

### "This floor has sections. Delete its sections first."

The floor still has sections. Delete its sections first, then delete the floor.

### "This floor still has rounds"

At least one round is still placed on this floor or one of its sections, in any competition of the event. The window lists the rounds and says "Move these rounds to another floor first." Open those rounds, choose another **Floor**, and delete again. The schedule's **Floor** column helps you find them.

### A screen or Speaker shows rounds from another floor

Check two things. The round may have no floor, and rounds with no floor show on every floor. Or the screen or Speaker may be set to a floor, which also includes all its sections. Set it to the section instead.

## Not in this version

- Reordering floors or sections.
- Moving a section to another floor, or turning a section into a floor.
- Removing the floor from a single round. You can choose another floor, but not clear the field.

## Related pages

- [Screens, projectors and venue technology](/manager-guide/screens/): the screen **Floor** setting
- [Users, apps and devices](/manager-guide/users-and-stations/): who gets Speaker, Supervisor and Lineup
- [Competition setup](/manager-guide/competition-setup/): building rounds
- [Problems](/manager-guide/validator/): checks your setup, including schedule conflicts
- [Planning your first competition](/manager-guide/first-competition/)
