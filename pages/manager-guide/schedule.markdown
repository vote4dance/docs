---
layout: page
title: Schedule and conflicts
description: Put the rounds in running order, set start times, publish and print the schedule, and check that no dancer is due in two rounds at once.
permalink: /manager-guide/schedule/
parent: Classes, rounds and judges
nav_order: 7
help:
  manager.event.schedule: pages
  manager.event.schedule.page: schedule-items
  manager.event.schedule.items: programme-items
  manager.event.conflicts: conflicts
  manager.print.schedule: printing
---

# Schedule and conflicts

For organizers and scrutineers who plan the day. Here you put the rounds in running order, give the blocks of the day their start times, publish and print the schedule, and check that no dancer is due in two rounds at once.

The schedule is the running order of the whole event: which rounds dance on which day, in what order, from what time, and on which floor. It belongs to the event, so all competitions in the event share one schedule. Open it at `Manager → Event → Schedule`.

The same schedule is what the public event page, the Speaker app, the screens, the printed schedule, the dressing-room and schedule-load statistics and the conflicts report show.

## How the schedule is built

The schedule is one ordered list with three kinds of rows:

| Row | What it is | Shown as |
|---|---|---|
| **Page** | A day or an arena, optionally with a date. Every row after it, up to the next page, belongs to it. | A tab |
| **Schedule item** | A block in the day with a text and an optional start time: "Doors open", "Block 1", "Lunch". | A row on the tab |
| **Round** | A round of a class, placed on a schedule item. | Inside the item, when you expand it |

Rounds are not created here. You create classes and rounds on the competition (see [Competition setup](/manager-guide/competition-setup/)), and each round names the schedule item it belongs to. The schedule page is where you order them, number them and see the resulting times.

A new event starts with one page per competition day, named after the weekday and dated, each with a **Doors open** comment and a **Competition start** headline. On the first day these get 08:00 and 09:00.

## Pages

Each page is a tab. The page opens on today's tab when a page is dated today, otherwise on the first page.

- **Add a page** with **+** at the end of the tab bar. The **Schedule page** dialog asks for a name (for example "Friday Arena B") and a date. The new page is added last.
- **Edit or delete a page** with the pencil on its tab.
- **Reorder pages**: click **Edit** on the toolbar of any page, then drag the tabs. A page moves together with all its items and rounds. Click **Done** when finished.

Date the pages. The date is what tells the system which day a round is on: the statistics split by day, admission per day at the door, and the conflicts report all read it. A round belongs to the date of the nearest dated page above it.

Two tabs are made by the system and cannot be edited or moved:

| Tab | What it holds |
|---|---|
| **Initial** | Items that sit before the first page. Only shown when there are any. |
| **Unscheduled** | Rounds that are not on any schedule item. |

A page can only be deleted when it is empty, and the schedule must keep at least one page.

### A day outside the event's dates

The event's own dates decide on which days the event is running. On vote4dance.com it is shown as running only from its first day to its last. A page dated outside those days, such as a Sunday page in an event set to Saturday only, is a day the event is not shown as running, even though rounds are planned for it.

Scrutineer (Beta) warns about this at the top of **Schedule**, naming the days and the event's dates, for example "November 22, 2026 is in the schedule, but the event is set to November 21, 2026."

![The warning above the tabs of the schedule when a page is dated after the event's last day](/assets/images/schedule/day-outside-event-dates.png)

When the event really runs on that day, change the event's dates:

1. Click **Change event dates →** in the warning. **Event details** opens.
2. Under **When**, choose **Multiple days**.
3. Set **Date** so it runs from the first day of the schedule to the last.
4. Click **Save changes**. The warning goes away.

When it is the page that has the wrong date, click the pencil on its tab and change **Date** there instead.

The **Schedule page** dialog gives the same warning under **Date** as soon as you pick a day outside the event's dates: "The event is set to November 21, 2026. Change the event's dates to include this day." You can still save the page.

## Schedule items

**Add schedule item** on a page opens **Schedule information**:

| Field | What it does |
|---|---|
| Text | The name of the block, for example "Opening" or "Block 1". Left empty, it is saved as "(No title)". |
| Time | The start time of the block. Rounds on the item get their times from it; see [Times](#times). |
| Type | **Headline (large text)** or **Comment (small text)**. Only affects how the row is shown. |
| Visibility | **Visible for everyone**, or **Visible for staff only**. A staff-only item is never shown on the public event page; it is marked in the list. |

The new item is added at the end of the page. Edit an item with the pencil on its row, where you can also **Delete** it. An item that still has rounds cannot be deleted: move the rounds first.

To reorder items, click **Edit** (shown when a page has more than one item), drag the rows by their handle, and click **Done**.

Each item with rounds shows how many rounds it holds and a coloured dot for their progress:

| Dot | Meaning |
|---|---|
| Red | At least one round is **In progress** |
| Orange | Some, but not all, rounds are **Confirmed** |
| Green | All rounds are **Confirmed** |
| Grey | None started |

Items with rounds in progress or partly confirmed open expanded, so the live part of the day is always in view.

## Rounds on the schedule

### Placing a round

Each round has a **Schedule item** field in its settings. Pick the item there when you create or edit the round; new rounds from a class template default to the last item of the first competition day. A round without an item sits on **Unscheduled**.

Expand an item to see its rounds in a table. The column headings are icons. Hover over an icon to see its name:

| Icon | Name when you hover | What the column shows |
|---|---|---|
| Box | **Round** | The class and the round. A speech bubble marks a round with a comment; hover over it to read the comment. A **+** button (**Add participants**) is shown when there are new participants to add to the round. |
| `#` | **Number** | The round number. |
| Table with rows | **Floor** | The floor's letter code, or its name when it has no code. The column is hidden when no round has a floor. |
| Clock | **Start** | The estimated start time. Shown once times can be calculated; see [Times](#times). |
| Hourglass | **Offset** | How far the round ran over its plan (red, with a plus) or under it (green, with a minus), for example `+02:30`. Empty when the round has no offset. |
| No icon | No name | A ring that fills as the round moves on: started, all judges handed in, closed, confirmed, and full with a tick once the results are published. |
| Open book | **Judging** | The judging system. For a round with sub-rounds, how it adds them up, for example **Sum placements**. |
| Tag | **Status** | **Not started**, **In progress**, **Closed** or **Confirmed**. A tick is added when all judges have handed in, and a trophy when the results are published. |
| People | **Participants** | The number of participants in the round. |
| Arrow turning back | **Advance** | How many go through: the round's **Number to advance**. |
| Branching lines | **Heats** | The number of heats. |
| Crossed-out eye | **Hide results from position** | Only shown when a round hides results: the position results are hidden from, and an icon for what is hidden. Hover over the icon to read it. |

Only two things in a row can be clicked: the round's name opens the round, and **+** adds the new participants to it. The tick box at the start of a row selects the round, and the handle at the end is for dragging; see [Moving and ordering rounds](#moving-and-ordering-rounds). On a narrow screen some of the columns are left out.

Below the table the item shows **Planned end**, and, once the day is running late or early, **Estimated end** and **Total delay**.

Scrutineer (Beta) shows **Estimated end**, **Total delay** and the **Offset** column under **Setup** → **Schedule** once a round of the item has started. An item where nothing has started shows **Planned end** only.

### Moving and ordering rounds

- **Drag a round** by the handle at the end of its row to change its order within the item, or into another expanded item on the same page.
- **Select rounds** with the checkboxes (on a wide screen) to act on several at once:
  - **Move to other** moves them to the end of another schedule item, on any page.
  - **Assign round numbers** numbers them; see below.
  - **Edit** opens the round settings for all selected rounds together.

- **Sort…** below a block's rounds puts them in order in one step. Pick one of:
  - **By class order**: the rounds follow the order of the classes.
  - **By stage (finals last)**: earlier rounds first, finals last.
  - **Alternate the floors**: the rounds take turns between the floors.
  - **By round number**: the rounds follow the round numbers you set with **Assign round numbers**, so 9 comes before 10. Rounds without a number go last, and rounds that share a number keep their order. This option keeps the numbers' order exactly: it does not move a class's final back after its semifinal, because the numbers are yours.

  ![The Sort… menu below a block's rounds, with By round number as the last option](/assets/images/schedule/sort-menu.png)

Every change is saved immediately and the times are recalculated.

### Round numbers

The round number is the short code the speaker announces and the screens show (for example `12`, or `12A` with a floor code). Rounds with the **same number dance at the same time**; that is how you plan parallel floors.

Select the rounds, click **Assign round numbers**, and enter a **Starting round number**. The selected rounds are numbered in schedule order from that number. Sub-rounds that belong together on one floor keep the same number, and matching groups on sibling floors start on the same number. **Clear round numbers** in the same dialog removes the numbers from the selected rounds.

You can also type a number directly in a round's settings under **Round number**.

## Programme items

A pause, a lunch, a prize-giving, a show or an information slot often sits between two rounds, and should move later when the rounds before it run late. In Scrutineer (Beta) you add these as **programme items** in a block's rounds. An item has a length, takes its place in the running order like a round, and its time moves with the rounds around it.

Before, the usual way to do this was an extra class named ".", "-" or "Info" with unjudged rounds called "Paus 10 min" or "Prisutdelning". Events that already have such a class keep it as it is, and it still works. For new events, use programme items: they are not a class, so they never show up in class lists, registration, start lists, results or exports.

A programme item is not the same as a [schedule item](#schedule-items). A schedule item is a block of the day with its own start time; a programme item sits inside a block, among its rounds.

### Adding an item

1. Open **Setup** → **Schedule** and expand the block.
2. Click **Add item** at the bottom of the block's rounds, to add it at the end of the block.

   ![Add item at the bottom of a block's rounds](/assets/images/programme-items/add-item-button.png)

   To add it straight after a certain round, open the **⋯** menu at the end of the round's row and choose **Add item after**.

   ![Add item after in the menu of a round's row](/assets/images/programme-items/add-item-after-menu.png)

3. In **Add item**, fill in:

   | Field | What it does |
   |---|---|
   | **Kind** | **Pause**, **Lunch**, **Prize-giving**, **Show** or **Information**. It decides the item's icon. A **Prize-giving** item is also a prize ceremony in Live. |
   | **Text** | What everyone sees, as written. It is filled in with the kind's name in the event's language, such as "Paus" for a Swedish event; change it if you like. Leave the time out: it is worked out live. |
   | **Length** | How many minutes the item takes, between 1 and 240. It is filled in for the kind: 15 for a pause, 45 for a lunch, 15 for a prize-giving, 10 for a show and 5 for information. |
   | **Floor** | Only shown when the event has more than one floor. **All floors** holds up every floor; pick one floor for an item that only holds up that floor. |
   | **Position** | Which round the item comes after. |

   Under the fields, the dialog shows when the item is estimated to run and how much later the rounds after it move, for example "Estimated 13:30–13:45 · the rounds after it move 15 min later."

   ![The Add item dialog with Pause picked](/assets/images/programme-items/add-item-dialog.png)

4. Click **Add**.

The item shows in the block as a coloured row with its icon, its text and its length, such as **Paus · 15 min**. A prize-giving item also says how many classes it covers, such as "Ends a ceremony · 14 classes since the last one"; see [Prize-giving items](/manager-guide/live-operations/#prize-giving-items).

![A prize-giving item and a pause among the rounds of a block](/assets/images/programme-items/items-in-block.png)

To move an item, drag its row by the handle at the end, like a round.

### Editing or removing an item

1. Open the **⋯** menu at the end of the item's row and choose **Edit item**.
2. Change the fields and click **Save changes**. **Position** here also offers **At the start of the block**.
3. To take the item out of the schedule, click **Remove** in the same dialog. You are asked "Remove … from the schedule?", and told how many minutes earlier the rounds after it move. Click **Remove** to confirm.

If you delete the block an item was in, the item moves to **Unscheduled**. You can still edit or remove it there.

### How the times work

An item takes its length in the running order, just as a round takes **Heat length** × **Number of heats**. Its **Start** column shows the estimated start and end, such as **13:31–13:46**, and the rounds after it start when it is expected to end. When the rounds before it run late, the item and everything after it move later too. How the day is run with items is described in [Programme items on the run sheet](/manager-guide/live-operations/#programme-items-on-the-run-sheet).

A block counts as finished when all its rounds are, whether or not its items are done.

### No round number

An item gets no round number. **Assign round numbers** skips items, also when you have ticked them, so the rounds on either side of a pause are numbered one after the other.

## Times

Times are calculated, not typed per round. For each schedule item:

1. The item's time is the start. An item without a time gives its rounds no planned times.
2. Each round takes **Heat length × Number of heats**, both set in the round settings. **Heat length** is the whole time for one heat, including transitions. A round [danced in parts](/manager-guide/rounds-by-hand/#dance-a-round-in-parts) takes all its parts: two passes take its heats twice, and an opening or closing in heats of its own takes those heats at the part's own length. The schedule names the part on the floor after the round, such as **Final · Runde 1**.
3. Rounds follow each other in the order shown.
4. Rounds with the same round number start together. The next round starts when the longest of them is expected to end.
5. Rounds of a class that follow each other on different sections of a floor also start together.

During the event the plan is compared with reality: when a round is submitted, the difference from its planned end is its **Offset**, and the following rounds' estimated starts move by the accumulated delay. That is what the Speaker, the screens and the public page show as the estimated time.

Scrutineer (Beta) counts a round as finished when it is confirmed, not when it is submitted, so its **Offset** and **Total delay** can be a little larger than Manager's for the same round. They are the figures behind the **behind** and **ahead** tags of its **Live** schedule.

The event's timezone (see [Event setup](/manager-guide/event-setup/)) is the clock all of these times are in.

## Publishing

A new schedule is hidden from the public. The top of the schedule page shows its state:

- **Schedule visibility**, "Schedule is hidden from the public", with **Publish schedule**.
- "Schedule is published", with a print button and a hide button (crossed-out eye) that takes it offline again.

What each audience sees:

| Who | Sees |
|---|---|
| Staff of the event (anyone on `Event → Users`) and shared devices connected to the event, such as Speaker and Screens | The whole schedule, published or not, including staff-only items |
| The public event page and anyone else | Nothing until published; after that, everything except staff-only items |

So the Speaker and the screens work while the schedule is still hidden. Publish when the running order is ready for dancers and audience.

Two related settings sit on `Manager → Audience → Live results`:

- **Show detailed schedule times**: set it to **Disabled** to hide the per-round estimated times on the public page. Item times are still shown.
- The screens pick up schedule items and estimated times without any extra step. To put one schedule item on a screen, use the show-on-screen button next to it in the Speaker app's schedule, or use the **Schedule (no heats)** screen type. See [Screens](/manager-guide/screens/).

Only people who can edit the event can publish or change the schedule, and only while at least one competition in the event is still open. Once the event is closed or archived the schedule is read-only.

## Printing

To print the schedule, publish it first. The line "Schedule is published" at the top of the schedule page then has a print button (a printer icon). Click it to open the print view. While the schedule is hidden from the public, the button is not shown.

| Option | Effect |
|---|---|
| **Group by class** (on by default) | Rounds of the same division and discipline that follow each other are merged into one line, showing the time of the first round. |
| **Show heats** | Adds the number of heats to each line. |
| **Show round times** (on by default) | Prints the time each round is planned to start in front of it. Turn it off for a printout with only the block start times. |
| **Show round number and floor** (on by default) | Prints each round's number on the schedule in front of its name, with the floor's code when the event has several floors, such as **4A**. It is written the same way as on the printed heat lists and judging sheets. A merged line shows each of its numbers, such as **4A / 4B**. |
| **Print** | Opens the browser's print dialog. The settings bar is not printed. |
| **Download .csv file** | Downloads the schedule as a CSV: start, round, number, floor and heats per round, with the page and item rows in between. |

![A printed schedule with each round's number and floor code in front of it](/assets/images/schedule/print-schedule-round-numbers.png)

Each page of the schedule starts on a new sheet, with its date when the event spans several days. The printout is made from your staff view, so it includes staff-only items; remove or rename them before printing a copy for the public.

## Conflicts

**Open conflicts page** at the top of the schedule page opens **Schedule conflicts**. It lists every dancer who is due in two rounds at the same time, or with very little time between them, across all competitions in the event.

Opening it needs the **Supervisor** app on `Event → Users`; see [Users, apps and devices](/manager-guide/users-and-stations/).

### What counts as a conflict

The report takes every round that has an estimated time, works out when each dancer is on the floor, and compares the windows per dancer and per day.

| Severity | Meaning | Time column |
|---|---|---|
| **Conflict** | The two windows overlap. | Minutes of overlap |
| **Tight** | The second round starts only a few minutes after the first ends: 5 minutes or less by default. | Minutes of gap |

A pair is not reported when:

- both rounds are in the **same class**;
- the rounds are on **different days**. Rounds on items with no dated page above them are only compared within the same item;
- either round has no estimated time: it is on **Unscheduled**, or its item has no start time.

Two rounds on the **same floor** are compared too. Rounds on the same schedule item that start at the same time on one floor are danced together, so a dancer in both is a **Conflict**. Other rounds on one floor run one after the other, so a dancer going from one class straight into the next is **Tight**, with 0 minutes when the estimated times touch or overlap.

A dancer's window is narrowed to their own heat. Once heats are drawn, the real heat is used; before that, the heat is predicted from the start numbers the same way the draw will place them. Dancers without a start number are counted for the whole round.

**Also flag tight transitions under** sets how short a gap must be to show as **Tight**, from 0 to 60 minutes, 5 by default. Raise it to see every dancer with less than, say, 15 minutes between rounds.

**Hide tight transitions within the same hall** appears when the event has rounds on a floor's sections, and is ticked when the page opens. It hides **Tight** rows where the dancer moves between two floors of a hall split into sections: between the whole floor and a section, or between two sections, such as a final on the whole floor followed by a first round on section `A`. Dancers only need a moment to move between those, so a short gap there is usually planned. Rows where the dancer has to go to another floor stay, and **Conflict** rows always stay, even in the same hall, because two sections running at the same time still need the dancer in both places. Untick it to see every tight transition. A change that stays on one floor or section is always listed, since the dancer goes straight from one class into the next. See [Floors](/manager-guide/floors/) for how floors and sections are set up.

![The Hide tight transitions within the same hall checkbox next to the tight-transition minutes](/assets/images/schedule/conflicts-hide-same-hall.jpg)

Each row shows **Severity**, **Time**, **Dancer**, **Date**, **Round A** and **Round B**. The round cells show round number and floor code, class, round, estimated time window and floor, and link to the round. Hard conflicts come first, largest overlap at the top. With very many conflicts only the largest are listed, and the page says "Showing the most overlapping conflicts only."

**Export CSV** downloads the rows the table shows, so the **Also flag tight transitions under** value and **Hide tight transitions within the same hall** decide which tight rows are included. Each row has the severity, the minutes of overlap or gap, the dancer and how they were matched, the date, and for both rounds the round, estimated start and end, and floor. The file opens in Excel with å, ä and ö intact.

The file uses the list separator that goes with your browser's language. If it opens with everything in one column, see [Dancer lists](/manager-guide/statistics/#dancer-lists).

### How dancers are recognised

A conflict can only be found when the system knows two entries are the same person. The **Dancer** column says which identity matched:

| Identity | Comes from |
|---|---|
| **Account** | The Vote4Dance accounts in the competitor's registration |
| **Federation ID** | The person IDs on the competitor |
| **Competitor identity** | The competitor as a whole, used when neither of the above is set |

The banner above the table says how many competitors could be checked. When none has any identity, the page says "Dancer identity is not configured for this competition." and cannot find anything: add federation IDs, link accounts, or register through the event so competitors have lineups.

### Resolving a conflict

Click the round in **Round A** or **Round B** and change the plan so the windows no longer meet:

- **Reorder** the rounds within the item, or drag one to a later item.
- **Move to other** to put a round on another item or day.
- **Change the round number** so the two rounds no longer dance in parallel.
- **Adjust Heat length or Number of heats** if the planned length is wrong.
- **Give the item a later time**, if the gap before it is the problem.

The report follows the schedule as you change it. A **Tight** row is a warning, not an error: decide whether the dancer can make the change of floor in that time.

[Problems](/manager-guide/validator/#schedule-conflicts), which appears in the sidebar when a setup check fails, looks for the same clashes. It lists a dancer recognised by account or federation ID who has a **Conflict**, so clear both before the event.

## Troubleshooting

| Message or symptom | Cause and fix |
|---|---|
| "You must remove all schedule items in the page before deleting." | Delete or move the page's items first. |
| "You must keep at least one schedule page break." | The last page cannot be deleted. Rename it instead. |
| "You must remove all rounds in the schedule before deleting." | The item still has rounds. Use **Move to other** or change the rounds' **Schedule item**. |
| "… is in the schedule, but the event is set to …" | A page is dated outside the event's dates. Change the event's dates, or the page's date; see [A day outside the event's dates](#a-day-outside-the-events-dates). |
| No **Start** column and no **Planned end** | The item has no time, or the rounds have no **Heat length** or **Number of heats**. |
| Buttons are greyed out | The event is closed or archived, or you do not have edit access. |
| The public page says there is no schedule | The schedule is not published, or all items are **Visible for staff only**. |
| The conflicts page stays empty with no message | You do not have the **Supervisor** app on the event. |
| A tight change between two sections of the same floor is missing | **Hide tight transitions within the same hall** is ticked. Untick it to list those rows too. |
| "No scheduling conflicts found", but you know of one | Check that both rounds have estimated times, are on dated pages for the same day, and that the dancer has the same account or federation ID in both entries. |

## Not in this version

- A schedule per competition: the schedule always belongs to the event.
- Typing a fixed start time per round. Round times always follow the item time, the order and the round lengths.
- Hiding a single round from the public schedule. Visibility is set per schedule item.
- A per-floor timeline or calendar view.
- Resolving conflicts automatically.

## Related pages

- [Competition setup](/manager-guide/competition-setup/): classes and rounds, including the round settings used here
- [Event setup](/manager-guide/event-setup/): dates, timezone and floors
- [Screens](/manager-guide/screens/): schedule screens and showing a schedule item on a screen
- [Statistics](/manager-guide/statistics/): dressing rooms and schedule load per day
- [At the door](/manager-guide/the-door/): admission by schedule day
- [Live operations](/manager-guide/live-operations/): running the day and handling schedule drift
