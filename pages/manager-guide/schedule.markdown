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

The schedule is the running order of the whole event: which rounds dance on which day, in what order, from what time, and on which floor. It belongs to the event, so all competitions in the event share one schedule. In Scrutineer, open **Schedule** in **Setup**.

The same schedule is what the public event page, the Speaker app, the screens, the printed schedule, the dressing-room and day-by-day statistics and the conflicts report show.

## How the schedule is built

The schedule is one ordered list with three kinds of rows:

| Row | What it is | Shown as |
|---|---|---|
| **Page** | A day or a hall, optionally with a date. Every row after it, up to the next page, belongs to it. | A tab |
| **Schedule item** | A block in the day with a text and an optional start time: "Doors open", "Block 1", "Lunch". | A row on the tab |
| **Round** | A round of a class, placed on a schedule item. | Inside the item, when you expand it |

Rounds are not created here but under **Classes** (see [Competition setup](/manager-guide/competition-setup/)); each round names the schedule item it belongs to. Here you order them, number them and see the resulting times.

A new event starts with one page per competition day, named after the weekday and dated, each with a **Doors open** comment and a **Competition start** headline. On the first day these get 08:00 and 09:00.

At the top of the page you see whether the schedule is **Hidden** or **Published**, a link to **Schedule conflicts**, **Publish schedule**, **Suggest a schedule…** and **Print or export**.

![The top of the Schedule page with the Hidden tag, the Schedule conflicts link, and the Publish schedule, Suggest a schedule and Print or export buttons](/assets/images/schedule/schedule-header.png)

## Pages

Each page is a tab. The page opens on today's tab when a page is dated today, otherwise on the first page.

- **Add a page** with **+** at the end of the tab bar. The **Schedule page** dialog asks for a **Name** (a day or a hall, for example "Saturday Hall B") and a **Date**. The new page is added last.
- **Edit or delete a page** with the pencil on its tab. **Delete page** is in the same dialog.
- **Reorder pages**: click **Reorder** on any page, then drag the tabs. A page moves together with all its items and rounds. Click **Done** when finished.

Date the pages. The date is what tells the system which day a round is on: the statistics split by day, admission per day at the door, and the conflicts report all read it. A round belongs to the date of the nearest dated page above it.

Two tabs are made by the system and cannot be edited or moved:

| Tab | What it holds |
|---|---|
| **Initial** | Items that sit before the first page. Only shown when there are any. |
| **Unscheduled** | Rounds that are not on any schedule item, with how many there are. |

A page can only be deleted when it is empty, and the schedule must keep at least one page.

### A day outside the event's dates

A schedule page can't be given a date outside the event's dates. A warning under **Date** says which dates the event is set to, and **Save changes** is refused with the event's first and last day. To use another day, change the event's dates first. A page that already has a date outside them stays as it is, and you can still save it.

![The Schedule page window refusing a date after the event's last day](/assets/images/schedule/date-outside-event.png)

The event's own dates decide on which days the event is running. On vote4dance.com it is shown as running only from its first day to its last. A page dated outside those days, such as a Sunday page in an event set to Saturday only, is a day the event is not shown as running, even though rounds are planned for it.

A warning at the top of **Schedule** names the days and the event's dates, for example "November 22, 2026 is in the schedule, but the event is set to November 21, 2026."

![The warning above the tabs of the schedule when a page is dated after the event's last day](/assets/images/schedule/day-outside-event-dates.png)

When the event really runs on that day, change the event's dates:

1. Click **Change event dates →** in the warning. **Event details** opens.
2. Under **When**, choose **Multiple days**.
3. Set **Date** so it runs from the first day of the schedule to the last.
4. Click **Save changes**. The warning goes away.

When it is the page that has the wrong date, click the pencil on its tab and change **Date** there instead.

The **Schedule page** dialog gives the same warning under **Date** as soon as you pick a day outside the event's dates: "The event is set to November 21, 2026. Change the event's dates to include this day." You can still save the page.

## Schedule items

**Add schedule item** on a page opens a dialog of the same name:

| Field | What it does |
|---|---|
| **Text** | The name of the block, for example "Doors open", "Lunch" or "Block 2". Left empty, it is saved as "(No title)". |
| **Start time** | The start time of the block. Rounds on the item get their times from it; see [Times](#times). |
| **Style** | **Headline**, **Comment** or **Prize ceremony**. Headline and comment only change how the row is shown. A **Prize ceremony** is a note that **Live** shows as the prize ceremony; rounds don't go in it. |
| **Who sees it** | **Everyone**, or **Staff only**. A staff-only item is never shown on the public event page; it is tagged **Staff only** in the list. |

The new item is added at the end of the page. Edit an item with the pencil on its row, where you can also delete it. An item that still has rounds cannot be deleted: the dialog says "Move its 4 rounds first."

To reorder items, click **Reorder** (shown when a page has more than one item), drag the rows by their handle, and click **Done**. With the keyboard, press Tab until you reach a row's handle, press Space, move the row with the arrow keys and press Space again; Escape puts it back.

Each item with rounds shows tags for how far its rounds have come: **6 rounds**, **2 confirmed** and **1 published**, for example. Items with a round in progress, or with some but not all rounds confirmed, open expanded, so the live part of the day is always in view.

### Suggesting a schedule

When the competition has rounds, **Suggest a schedule…** at the top puts them into blocks the way events usually run. You choose **Which rounds** (**Rounds in Unscheduled**, or all rounds that haven't started), a **Shape** (**Class by class**, **By level, a block per discipline and category**, or **Sessions with rotation**), the **Days**, when the **Day starts at**, the **Longest block**, a lunch, **Prize ceremonies** and a **Short pause after each block**. **Suggest** shows the blocks; rename them, move blocks and rounds, or remove a ceremony or pause, then press **Add 5 blocks to the schedule** (the button counts them). Rounds that have started stay where they are.

## Rounds on the schedule

{% include video.html key="manager-schedule" %}

### Placing a round

Each round has a **Schedule item** field in its settings. Pick the item there when you create or edit the round; new rounds from a class template default to the last item of the first competition day. A round without an item sits on **Unscheduled**.

Expand an item to see its rounds in a table:

| Column | What it shows |
|---|---|
| **Round** | The class and the round; the round's name opens it. Once the round has started, a tag shows how far it has come, such as **In progress** or **Confirmed**. A speech bubble marks a round with a comment; hover over it to read the comment. **Add participants** is shown when there are new participants to add to the round. |
| **Round no.** | The round number. Click it to change it; see [Round numbers](#round-numbers). |
| **Floor** | The floor's letter, or its name when it has none. Only shown when the event has more than one floor. |
| **Start** | The estimated start time. Shown once times can be calculated; see [Times](#times). |
| **Offset** (hourglass) | Shown once a round of the item has started. How far the round ran over its plan (red, with a plus) or under it (green, with a minus), for example `+02:30`. |
| **Judging** | The judging system. For a round with sub-rounds, how it adds them up, for example **Sum placements**. |
| **Participants** | The number of participants in the round. |
| **Through** | How many go through: the round's **How many go through**. |
| **Heats** | The number of heats. |
| Crossed-out eye | Only shown when a round hides results: the position results are hidden from, and an icon for what is hidden. Hover over it to read it. |
| **Autopilot** | Only where Vote4Dance runs rounds on autopilot: a switch per round. See [Live operations](/manager-guide/live-operations/). |
| **⋯** | **Add item after**, and **Open round** for a round or **Edit item** for a programme item. |

The tick box at the start of a row selects the round, and the handle at the end is for dragging; see [Moving and ordering rounds](#moving-and-ordering-rounds). On a narrow screen some of the columns are left out.

Below the table the item shows **Planned end**. Once a round of the item has started, it also shows **Estimated end** and **Total delay**, the same figures **Live** shows for the block.

### Moving and ordering rounds

- **Drag a round** by the handle at the end of its row to change its order within the item, or into another expanded item on the same page.
- **Select rounds** with the tick boxes (on a wide screen) to act on several at once. The bar under the rounds says how many are selected:
  - **Move to…** moves them to the end of another schedule item, on any page. A message confirms the move, with **Undo**. Moving a round that has started asks first.
  - **Assign round numbers** numbers them; see below.
  - **Clear selection** unticks them.
- **Sort…** below a block's rounds puts them in order in one step. Pick one of:
  - **By class order**: the rounds follow the order of the classes.
  - **By stage (finals last)**: earlier rounds first, finals last.
  - **Alternate the floors**: the rounds take turns between the floors. Only offered when the event has more than one floor.
  - **By round number**: the rounds follow their round numbers, so 9 comes before 10. Rounds without a number go last, and rounds that share a number keep their order. This option keeps the numbers' order exactly: it does not move a class's final back after its semifinal, because the numbers are yours.

  ![The Sort… menu below a block's rounds, with By round number as the last option](/assets/images/schedule/sort-menu.png)

Every change is saved immediately and the times are recalculated.

### Round numbers

The round number is the short code the speaker announces and the screens show (for example `12`, or `12A` with a floor code). Rounds with the **same number dance at the same time**; that is how you plan parallel floors.

To number several rounds:

1. Select the rounds and click **Assign round numbers**.
2. Under **How to number**, choose **Rounds that run side by side on two floors share a number**, **Each round its own number**, or **All selected rounds one number**.
3. Enter the first number in **Start at**. The dialog says what will happen, for example "The 6 selected rounds are numbered from 12 in schedule order."
4. Click **Assign numbers**.

**Clear round numbers** in the same dialog removes the numbers from the selected rounds, after asking. The start times are worked out again: rounds that ran side by side now run one after the other.

To change one round's number, click it in the **Round no.** column, type the new number and click **Save changes**, or **Clear** to remove it. You can also set it in a round's settings under **Round number**.

#### When you move rounds

When you move a round with **Move to…** or drag it, the round numbers of each day the move touched follow the new order: the moved round takes the number of its new place, and the rounds after it move up or down one. **Sort…** keeps the numbers as they are; **Undo** after **Move to…** puts the round back and numbers the day in order again. What you chose stays:

- Days numbered straight through, where each day goes on from the last number of the day before (day 1 is 1–3, day 2 is 4–6), are numbered as one. When you move a round from one day to another, the days in between follow, so no two rounds end up with the same number. A day that starts its own count, from 1 or from 101, keeps its own count.
- Rounds that share a number, such as two rounds side by side on two floors, keep sharing it, also when you drop another round between them. A round you move away from them gets its own number. Apart from rounds that already shared a number, no two rounds on a day get the same number.
- Each day starts at the number it started at before the move, also when you moved its first round away.
- A round that is closed, confirmed or published keeps its number, since its results may already be printed or shown under it. The other rounds are numbered around it and never take that number. If you move such a round to a day that keeps its own count and already has a round with its number, change one of the two numbers by hand.
- A round that is ready (judges are marking it) keeps its number as long as it still fits its place. When you move a round in front of it, it takes the number of its new place like the others.
- Rounds without a number stay without one.
- A Jack & Jill's Lead and Follow rounds that start together move together: move one and its partner comes along, and the two keep one number. See [Lead and Follow share a round number](/jack-n-jill/#lead-and-follow-share-a-round-number).
- A day with a number you typed yourself that is not a plain number, such as `4A`, is not renumbered.

Gaps in the numbers on that day close up as well.

## Programme items

A pause, a lunch, a prize-giving, a show or an information slot often sits between two rounds, and should move later when the rounds before it run late. You add these as **programme items** in a block's rounds. An item has a length, takes its place in the running order like a round, and its time moves with the rounds around it.

Some events have an older extra class named ".", "-" or "Info" with unjudged rounds for pauses and prize-givings. It still works. For new events, use programme items: they are not a class, so they never show up in class lists, registration, start lists, results or exports.

A programme item is not the same as a [schedule item](#schedule-items). A schedule item is a block of the day with its own start time; a programme item sits inside a block, among its rounds.

### Adding an item

1. In **Setup**, open **Schedule** and expand the block.
2. Click **Add item** at the bottom of the block's rounds, to add it at the end of the block.

   ![Add item at the bottom of a block's rounds](/assets/images/programme-items/add-item-button.png)

   To add it straight after a certain round, open the **⋯** menu at the end of the round's row and choose **Add item after**.

   ![Add item after in the menu of a round's row](/assets/images/programme-items/add-item-after-menu.png)

3. In **Add item**, fill in:

   | Field | What it does |
   |---|---|
   | **Kind** | **Pause**, **Lunch**, **Prize-giving**, **Show** or **Information**. It decides the item's icon. A **Prize-giving** item is also a prize ceremony in **Live**. |
   | **Text** | What everyone sees, as written. It is filled in with the kind's name in the event's language; change it if you like. Leave the time out: it is worked out live. |
   | **Length** | How many minutes the item takes, between 1 and 240. It is filled in for the kind: 15 for a pause, 45 for a lunch, 15 for a prize-giving, 10 for a show and 5 for information. |
   | **Floor** | Only shown when the event has more than one floor. **All floors** holds up every floor; pick one floor for an item that only holds up that floor. |
   | **Position** | Which round the item comes after. |

   Under the fields, the dialog shows when the item is estimated to run and how much later the rounds after it move, for example "Estimated 13:30–13:45 · the rounds after it move 15 min later."

   ![The Add item dialog with Pause picked](/assets/images/programme-items/add-item-dialog.png)

4. Click **Add**.

The item shows in the block as a coloured row with its icon, its text and its length, such as **Pause · 15 min**. A prize-giving item also says how many classes it covers, such as "Ends a ceremony · 14 classes since the last one"; see [Prize-giving items](/manager-guide/live-operations/#prize-giving-items).

![A prize-giving item and a pause among the rounds of a block](/assets/images/programme-items/items-in-block.png)

To move an item, drag its row by the handle at the end, like a round.

### Editing or removing an item

1. Open the **⋯** menu at the end of the item's row and choose **Edit item**.
2. Change the fields and click **Save changes**. **Position** here also offers **At the start of the block**.
3. To take the item out of the schedule, click **Remove** in the same dialog. You are asked "Remove … from the schedule?", and told how many minutes earlier the rounds after it move. Click **Remove** to confirm.

If you delete the block an item was in, the item moves to **Unscheduled**. You can still edit or remove it there.

### How the times work

An item takes its length in the running order, like a round (see [Times](#times)). Its **Start** column shows the estimated start and end, such as **13:31–13:46**, and it moves with the rounds before it. How the day is run with items is described in [Programme items on the run sheet](/manager-guide/live-operations/#programme-items-on-the-run-sheet).

A block counts as finished when all its rounds are, whether or not its items are done.

### No round number

An item gets no round number. **Assign round numbers** skips items, also when you have ticked them, so the rounds on either side of a pause are numbered one after the other.

## Times

Times are calculated, not typed per round. For each schedule item:

1. The item's time is the start. An item without a time gives its rounds no planned times.
2. Each round takes **Heat length × Number of heats**, both set in the round settings. **Heat length** is the whole time for one heat, including transitions. A round [danced in parts](/manager-guide/rounds-by-hand/#dance-a-round-in-parts) takes all its parts: two passes take its heats twice, and an opening or closing in heats of its own takes those heats at the part's own length. The schedule names the part on the floor after the round, such as **Part: Round 1**.
3. Rounds follow each other in the order shown.
4. Rounds with the same round number start together. The next round starts when the longest of them is expected to end.
5. Rounds of a class that follow each other on different sections of a floor also start together.

During the event the plan is compared with reality. A round counts as finished when it is confirmed: the difference from its planned end is its **Offset**, and the following rounds' estimated starts move by the accumulated delay. That is what the Speaker, the screens and the public page show as the estimated time, and what the **behind** and **ahead** tags of the schedule in **Live** show.

The event's timezone (see [Event setup](/manager-guide/event-setup/)) is the clock all of these times are in.

## Publishing

A new schedule is hidden from the public, and the top of the schedule page says **Hidden**.

1. Click **Publish schedule**.
2. You are asked, for example, "Publish the schedule? Dancers and the public see all 48 rounds and times." Click **Publish schedule** to confirm.

The tag then says **Published**. To take the schedule offline again, choose **Unpublish schedule** under **Print or export**.

In a practice event the top says "Practice events are not public unless you publish them.", and **Publish schedule** is under **Print or export**, with a question first.

What each audience sees:

| Who | Sees |
|---|---|
| Staff of the event (anyone under **People & access**) and shared devices connected to the event, such as Speaker and Screens | The whole schedule, published or not, including staff-only items |
| The public event page and anyone else | Nothing until published; after that, everything except staff-only items |

So the Speaker and the screens work while the schedule is still hidden. Publish when the running order is ready for dancers and audience.

Two related settings:

- **Show exact times in the schedule**, on **Results online**: turn it **Off** to hide the per-round estimated times on the public page. Item times are still shown.
- The screens pick up schedule items and estimated times without any extra step. To put one schedule item on a screen, use the show-on-screen button next to it in the Speaker app's schedule, or use the **Schedule (no heats)** screen type. See [Screens](/manager-guide/screens/).

Only people who can edit the event can publish or change the schedule, and only while at least one competition in the event is still open. Once the event is closed or archived the schedule is read-only.

## Printing

Choose **Print schedule ↗** under **Print or export** at the top of the schedule page. The print view opens in a new tab, published or not.

| Option | Effect |
|---|---|
| **Group by class** (on by default) | Rounds of the same division and discipline that follow each other are merged into one line, showing the time of the first round. |
| **Show heats** | Adds the number of heats to each line. |
| **Show round times** (on by default) | Prints the time each round is planned to start in front of it. Turn it off for a printout with only the block start times. |
| **Show round number and floor** (on by default) | Prints each round's number on the schedule in front of its name, with the floor's letter when the event has several floors, such as **4A**. It is written the same way as on the printed heat lists and judging sheets. A merged line shows each of its numbers, such as **4A / 4B**. |
| **Page** | **All pages**, or one page of the schedule. |
| **Print** | Opens the browser's print dialog. The settings panel is not printed. |
| **Download .csv file** | Downloads the schedule as a CSV: start, round, round number, floor and heats per round, with the page and item rows in between. |

![A printed schedule with each round's number and floor code in front of it](/assets/images/schedule/print-schedule-round-numbers.png)

Each page of the schedule starts on a new sheet, with its date when the event spans several days. The printout is made from your staff view, so it includes staff-only items; remove or rename them before printing a copy for the public.

## Conflicts

**Schedule conflicts**, at the top of the schedule page and under **Print or export**, lists every dancer who is due in two rounds at the same time, or with very little time between them, across all competitions in the event. When dancers are in overlapping rounds, a warning above the tabs says so, for example "3 dancers are in overlapping rounds.", with **Review conflicts**.

Opening it needs the **Supervisor** app under **People & access**; see [Users, apps and devices](/manager-guide/users-and-stations/).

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

**Also flag gaps under** sets how short a gap must be to show as **Tight**, from 0 to 60 minutes, 5 by default. Raise it to see every dancer with less than, say, 15 minutes between rounds.

**Hide tight transitions within the same hall** appears when the event has rounds on a floor's sections, and is ticked when the page opens. It hides **Tight** rows where the dancer only moves between the whole floor and one of its sections, or between two sections of it: a short gap there is usually planned. **Conflict** rows, and moves to another floor or within one floor or section, always stay. Untick it to see every tight transition. See [Floors](/manager-guide/floors/) for floors and sections.

![The Hide tight transitions within the same hall checkbox next to the tight-transition minutes](/assets/images/schedule/conflicts-hide-same-hall.jpg)

Each row shows **Severity**, **Time**, **Dancer**, **Date**, **Round A** and **Round B**. The round cells show round number and floor, class, round, estimated time window and floor, and link to the round. Hard conflicts come first, largest overlap at the top. With very many conflicts only the largest are listed, and the page says "Showing the most overlapping conflicts only."

**Export CSV** downloads the rows the table shows, with how each dancer was matched and both rounds' estimated start, end and floor. It uses the list separator of your browser's language; if it opens in one column, see [Dancer lists](/manager-guide/statistics/#dancer-lists).

### How dancers are recognised

A conflict can only be found when the system knows two entries are the same person. The **Dancer** column says which identity matched:

| Identity | Comes from |
|---|---|
| **Account** | The Vote4Dance accounts in the competitor's registration |
| **Federation ID** | The person IDs on the competitor |
| **Competitor identity** | The competitor as a whole, used when neither of the above is set |

The line above the table says how many entries could be checked, for example "Checking 112 of 120 entries"; hover over the question mark next to it for how dancers are matched. When none has any identity, the page says "Dancer identity is not configured for this competition." and cannot find anything: add federation IDs, link accounts, or register through the event so competitors have lineups. **Open participants** takes you there.

### Resolving a conflict

Click the round in **Round A** or **Round B** and change the plan so the windows no longer meet:

- **Reorder** the rounds within the item, or drag one to a later item.
- **Move to…** to put a round on another item or day.
- **Change the round number** so the two rounds no longer dance in parallel.
- **Adjust Heat length or Number of heats** if the planned length is wrong.
- **Give the item a later time**, if the gap before it is the problem.

The report follows the schedule as you change it. A **Tight** row is a warning, not an error: decide whether the dancer can make the change of floor in that time.

[Problems](/manager-guide/validator/#schedule-conflicts), at the top of Scrutineer, looks for the same clashes. It lists a dancer recognised by account or federation ID who has a **Conflict**, so clear both before the event.

## Troubleshooting

| Message or symptom | Cause and fix |
|---|---|
| "The last page can't be deleted." or "You must keep at least one schedule page break." | The last page cannot be deleted. Rename it instead. |
| "Remove its schedule items first." | Delete or move the page's items first. |
| "Move its 4 rounds first." | The item still has rounds. Use **Move to…** or change the rounds' **Schedule item**. |
| "… is in the schedule, but the event is set to …" | A page is dated outside the event's dates. Change the event's dates, or the page's date; see [A day outside the event's dates](#a-day-outside-the-events-dates). |
| No **Start** column and no **Planned end** | The item has no time, or the rounds have no **Heat length** or **Number of heats**. |
| Buttons are greyed out | The event is closed or archived, or you do not have edit access. |
| The public page says there is no schedule | The schedule is not published, or all items are **Staff only**. |
| The conflicts page stays empty with no message | You do not have the **Supervisor** app on the event. |
| A tight change between two sections of the same floor is missing | **Hide tight transitions within the same hall** is ticked. Untick it to list those rows too. |
| "No dancer is in two rounds at once.", but you know of one | Check that both rounds have estimated times, are on dated pages for the same day, and that the dancer has the same account or federation ID in both entries. |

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
- [Statistics](/manager-guide/statistics/): dressing rooms and day by day
- [At the door](/manager-guide/the-door/): admission by schedule day
- [Live operations](/manager-guide/live-operations/): running the day and handling schedule drift
