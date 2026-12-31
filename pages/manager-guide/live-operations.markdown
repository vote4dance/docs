---
layout: page
title: Live operations
description: "The competition-day runbook for Scrutineer: checks before the first round, the steps for every round, and what to do when something goes wrong."
permalink: /manager-guide/live-operations/
parent: Rehearsal and event day
nav_order: 3
help:
  manager.comp.live: ""
  manager.comp.live.judges-not-finishing: judges-not-finishing   # the round page's "Stuck?" links
  manager.comp.live.wrong-teams-in-round: wrong-teams-in-round
  manager.comp.live.schedule-drift: schedule-drift
  manager.comp.live.send-through: check-where-the-round-sends-its-participants
  manager.comp.live.autopilot-try: let-autopilot-run-a-round
  manager.comp.live.heats-after-cut: when-the-cut-puts-more-on-the-floor-than-allowed
  manager.comp.live.round-passes: a-class-danced-in-passes
  manager.comp.live.change-through: change-how-many-go-through   # the help button in the dialog
  manager.comp.live.withdrawals: withdrawals-the-clubs-report-during-the-day
  manager.comp.live.day-limited-by-event: a-day-shows-no-more-than-its-event
  manager.live.programme-items: programme-items-on-the-run-sheet
  manager.live.ceremony.item: prize-giving-items
---

# Live operations

This is the runbook for the competition day, for the organizer and the scrutineer who run the
rounds in Scrutineer. It covers the checks before the first round, the steps for every round, the
rounds that need something extra, and what to do when something goes wrong.

It assumes the setup is done and tested. If you have not yet rehearsed with the real devices in
the real hall, do that first: [Test run and venue rehearsal](/manager-guide/test-run/).

On the day you work in **Live**: switch from **Setup** to **Live** at the top of Scrutineer. Live
has the tabs **Schedule**, **Classes** and **Participants**, and **Autopilot** where autopilot is
available. The other pages, such as **Check-in**, **Results online** and **Notifications**, are in
the **Menu**.

A **participant** here is one entry on the **Participants** page: a solo dancer, a couple or
a group. Some screens call the same thing a dancer, a couple, a starter or an entry.

## Find a dancer

Someone asks when they dance, or with which number. You can look them up from any page in
Scrutineer:

1. Press the search at the top, or **⌘K** (**Ctrl+K** on Windows).
2. Type the dancer's first name, last name or both. Each dancer is listed once, with club, first
   class and number of entries.
3. Click the dancer. In **Live** you see their classes, partner, rounds and heats. In **Setup**
   their entry opens.

![The search with both dancers of a couple](/assets/images/live-operations/search-dancer.png)

![The dancer's classes and partner in Live](/assets/images/live-operations/search-dancer-opened.png)

A group or formation is found by its team name and by any of its dancers on the start list. In
**Live** you see the dancer's teammates in each class. To put another dancer in the place of one of
them, open the **⋮** menu of the class and choose **Replace dancer…**: pick the dancer to replace
and type the new dancer's name. Only that class changes.

## Before the first round

Go through this list 30 to 60 minutes before the first round.

| Check | Where to look |
|---|---|
| The setup has no failed checks | [**Problems**](/manager-guide/validator/), in the bar at the top. It says how many there are, such as **2 to fix**. |
| The judges are in the Judging app | **All judges →** on a round page in **Live** lists every judge with **Signed in** or **Not signed in**. Each judge sets their own PIN the first time. See [Judge list](/manager-guide/judges/#judge-list). |
| The shared devices are connected | **Screens & devices**, in the menu under your name. Each screen shows its TVs and whether they are online, and each device row shows whether it is online. See [Screens and devices](/manager-guide/screens-and-devices/). |
| The screens and the speaker show the event | On the devices themselves: the projector picture fills the display, and Speaker opens the event. See [Screens, projectors and venue technology](/manager-guide/screens/). |
| Check-in has been applied, if the clubs check in their dancers | **Check-in** in the **Menu**. Applying withdraws every participant that a club marked as cancelled when it signed, so read [What organization check-in changes](/manager-guide/organization-check-in/#what-organization-check-in-changes) first. |
| The first rounds are on the schedule | **Schedule** in **Live** lists the rounds in their running order, with their times. A round without a place in the schedule is on the **Unscheduled** page of **Schedule** in **Setup**. See [Schedule and conflicts](/manager-guide/schedule/). |
| The first rounds have participants and a judging panel | Open the first round (see [The round page](#the-round-page)). Its status card says **Ready to start**, or **Can't start yet** with the reason and a button to put it right, such as **Choose judges**. |
| What the public may see is set | **Results online** in the **Menu**. See [What the audience sees](#what-the-audience-sees). |
| You have paper to fall back on | Heat lists and judging sheets from **Print** in the round's **⋯** menu, and the clubs' dancer lists from **Print dancer lists** on the **Check-in** page. |

## The run sheet

**Schedule** in **Live**, and the column on the right of every round page, is the run sheet. It
answers one question: what needs me now? It has these cards, from the top:

- **Now** shows the rounds on the floor, with how many judges have handed in. A round where every
  judge is in has **Review & close**.
- **Up next** shows the next round and its time, with **Open**.
- **Needs you** lists every round that waits for a decision, with a button for it:

  | The line says | Button | What it opens |
  |---|---|---|
  | **to confirm** | **Confirm…** | The round, with the confirm step. |
  | **tie to settle** | **Settle…** | The round, with the tie to settle. |
  | **to publish** | **Publish…** | The round, with the publish dialog open. Nothing goes online before you confirm there. |
  | **held for** a prize-giving | **Open** | The round. Its result goes online when you publish the ceremony. |

  When there are more than five, **+ N more** shows the rest.
- **Later** lists what is coming, in order: the rounds still to run, and the prize-givings.
  Each line has its start time, and the planned and the estimated time.
- When everything on the day is done, a card says **Everything on** the day **is done**, with
  **View results**.

![The run sheet: Now, Up next and Needs you, with how far behind the day is next to the title](/assets/images/manager-live/run-sheet.png)

On a round page the same cards stand in the right-hand column, so you can go to the next round that
needs you without going back to the schedule.

![The cards in the right-hand column of a round page](/assets/images/manager-live/needs-you-column.png)

When the day runs late, a small **N min behind** pill stands next to the title. See
[Schedule drift](#schedule-drift).

## The round page

Everything you do to a round on the day, you do on its page in **Live**. Open it from the run
sheet (**Open** on **Up next**, or a button under **Needs you**), or click the round on
**Schedule** or **Classes** in **Live**.

A round danced as several dances, such as a bugg final in Slow and Quick, is one line on the
schedule when its dances follow each other. When other rounds are danced between its dances, each
part has its own line in its place, named after the round and its dances, such as **Final – Slow**
and **Final – Quick**. An earlier part is done once the judges have handed in its dances, and the
round is closed and confirmed on its last part. Every line opens the same round page, and
**You're on it** is shown on the part being danced.

The round page has these parts, from the top:

| Part | What it is for |
|---|---|
| The class's rounds | A strip with every round of the class, the one you are on highlighted. Click one to open it. |
| The round's facts | How many start, how many go **Through**, **Previous on the schedule** and **Next on the schedule**, and the **Round comment**. |
| The status card | Where the round is now, and the button for the next step. |
| **Round settings** | The round's settings, each with **Change**. Before the start they are listed in the status card; after that they fold to one line under it. |
| **Heats**, **Judges** and **Marks** | Who dances in which heat, how far each judge has come, and the judges' marks. To read the marks, see [Reading the marks](/manager-guide/reading-the-marks/). |
| **⋯** | **Print** (heat lists, judging sheets, results, diplomas), **Re-open round**, **Take results offline…**, **Round settings in Setup** and more. |

Before the start the page shows the heats. While the round is judged, the judges stand beside
the heats and the marks under them. Once every judge is in, the marks come first, and the heats
and judges fold into **Heats and judges** under them.

The status card has a small line at the top that says where the round is, and a title that says
what is true now:

| The round is | The top line says | The title says | The button |
|---|---|---|---|
| Not started | **Not started**, or **Cannot start yet** | **Ready to start**, or **Can't start yet** with the reason, and the list of the round's settings | **Start judging** |
| Being judged | **Being judged**, with the heat on the floor, such as **heat 2 of 3 on the floor** | **Waiting for 2 of 5 judges**, then **All 5 judges handed in**, and how many go through | **Close judging…**, or **Close & confirm**, **Close & decide** or **Close & settle the tie** once every judge is in |
| Judging closed | **Judging closed** | Who goes through if you confirm now, such as **If you confirm now, these 6 go through to Semifinal** | **Confirm 6 to Semifinal**, or **Settle the tie** or **Decide** when something is left to settle |
| Confirmed | **Confirmed · not online yet** | Who went through, and to which round | **Publish results…**, and **Start** with the class's next round |
| Published | **Published** | **Results are online**, and in a final the places | |

Under the button, a line says what it does, such as "Sends them on to the next round."

![Before the start: the status card lists the settings, each with Change](/assets/images/manager-live/round-not-started.png)

Judges' names are in the **Judges** card only. The status card shows counts and rings.

From the start on, the settings sit in the **Round settings** card, folded to one line that
reads, for example, "Select judging, 6 crosses · 10 in 2 heats of 1:30 · 6 to Final · Panel 1".
Press **Show** to open the list and **Hide** to fold it. Each row ends with **Change**, or says why
it cannot be changed:

- **judges have marked**: judges have marked the round. Use **Clear marks** first, see
  [Wrong judging type on a round in progress](#wrong-judging-type-on-a-round-in-progress).
- **confirmed**: the round is confirmed. Use **Re-open** first, see
  [A round was closed, confirmed or published too early](#a-round-was-closed-confirmed-or-published-too-early).

What is not in the list, such as the rules or the panel, is under **Round settings in Setup** in
the **⋯** menu.

![A closed round with a tie at the cut: Round settings folded under the status card](/assets/images/manager-live/round-tie-at-cut.png)

![A confirmed round, with Publish results… and Start for the next round](/assets/images/manager-live/round-confirmed.png)

In a final judged by placing, the marks table leads with **Place**, and so does the **Result**
tab of a final danced as several dances.

![The Result tab of a multi-dance final, with Place first](/assets/images/manager-live/result-tab-place-first.png)

## Run a round

{% include video.html key="manager-run-a-round" %}

Do these steps for every round. The buttons are in the status card.

1. **Open the round**, for example with **Open** on the **Up next** card of the run sheet.
2. **Check the participants, the heats and the settings.** The **Heats** card shows every heat
   with its start numbers.
   - If participants of the class are still waiting to be put into the round, the status card
     says so, such as **2 entries waiting**. Press **Add participants**.
   - To change the order, use **Rearrange**: **Draw heats again at random**, **Sort by**,
     **Reverse the order** or **Arrange by dragging**. Once judging of a round is closed, its
     heats can't be rearranged.
   - To move one participant, click its start number and choose another heat. A participant
     without a start number shows its names instead; click them the same way. You can do this
     while the judges are marking too: see
     [Move a participant while the judges are marking](#move-a-participant-while-the-judges-are-marking).
   - Read the settings in the status card. Judges see them as soon as you start.
3. **Press Start judging.** The judges get the round on their tablets.
4. **Watch the judges hand in.** The **Judges** card shows each judge with **Handed in** and the
   time, or how far they have come, such as **Marking · 2 min behind**. The status card counts:
   **Waiting for 2 of 5 judges**.
5. **Close judging** when every judge is in. The status card then offers **Close & confirm**, which
   closes and confirms in one go, or **Close & decide** (or **Close & settle the tie**) when
   something is left to settle. If you press **Close judging…** before every judge is in,
   Scrutineer names the judges who have not handed in and asks first.
6. **Check who goes through.** Not in a final. The status card says it, such as **If you confirm
   now, these 6 go through to Semifinal**, and the **Marks** card marks each participant
   **Through** or **Out**. To change the number, see
   [Change how many go through](#change-how-many-go-through). Check where they go: see
   [Check where the round sends its participants](#check-where-the-round-sends-its-participants).
7. **Confirm.** The button says what it does, such as **Confirm 6 to Semifinal**. The participants
   are sent on to their next round.
8. **Publish the results** when they may be public: press **Publish results…**, read **Who will see
   them**, and press **Publish results**. A result held for a prize ceremony goes online when you
   publish the ceremony instead.

After step 7, the card also offers to start the class's next round: see
[Start the class's next round](#start-the-classs-next-round).

**Confirm…**, **Settle…** and **Publish…** in the **Needs you** card of the
[run sheet](#the-run-sheet) open the round at the right step. A round goes back with **Re-open
round** in its **⋯** menu, and published results are taken offline with **Take results
offline…** in the same menu.

### Move a participant while the judges are marking

You can move a participant to another heat after **Start judging**, as long as neither heat is
marked as done. The judges don't have to reload anything.

1. In the **Heats** card on the round page, click the participant's start number.
2. Choose the other heat.
3. If the judges hand in heat by heat, tell them about the move, so they know to look for the
   participant in the other heat.

The participant moves to the new heat on every judge's screen, and marks already given to the
participant come along.

**In a round with Lock per heat**, a judge may already have handed in the heat you move someone
to. If the participant comes from a heat that judge has not handed in yet, the heat opens again
for the judge, and so do the heats after it. Their marks are still there. The judge marks the
participant who is new in the heat, presses **Submit results**, and then hands in the heats after
it again, one at a time. A judge who had not handed in the heat has nothing extra to do.

The same goes when you change the heats with **Rearrange**.

### Check where the round sends its participants

The round the participants go to is filled in from the class setup, but it can be changed, and a
slip there sends them past a round. Before you confirm, read the status card: **If you confirm
now, these 6 go through to Semifinal** names the round.

To change it, open **Round settings in Setup** in the round's **⋯** menu and choose **Round for
those that qualify**. While judging is closed, the same choice is under **Qualified
participants** on that page.

The field warns you when the round you picked skips a round:

- For a second chance round, when it sends its qualifiers somewhere else than the round it takes
  the rest from does, for example "Preliminary sent its qualifiers to Quarterfinal. This sends
  them to Semifinal instead."
- For any other round, when it sends them past the next round, for example "The next round is
  Quarterfinal. Sending to Semifinal skips it."

The warning doesn't stop you: if you skip a round on purpose, for example because fewer
participants came than planned, save as usual.

![A warning under Round for those that qualify when a second chance round sends its qualifiers past the next round](/assets/images/round-guide/send-through-warning.png)

The participants who do not go through can go to a second chance round or a B-final. Choose it
under **Round for non-qualified participants** in **How many go through?** (see
[Change how many go through](#change-how-many-go-through)). When that round is not a chance
round, **Best placement** is shown under it. It offers to set that round's best placement to the
first place after those who went through, for example "Update best placement to 13", or to keep
the **Previous** value. When the round you are confirming is itself a second chance, the places of
those who went straight on from the round before count too: an extra chance placed from 5 that
sends 2 on offers 7. When the round you chose is also the round for those that qualify,
**Best placement** is not shown and that round keeps its own.

### Changing who goes through by hand

When the result alone doesn't decide who goes on, for example to settle a tie at the line, you
can set the round for a single participant yourself. You do this on the **Result** tab of the
round's **Marks** card:

1. Close judging. The status can be changed while judging is closed, before you confirm.
2. On the **Result** tab, click the participant's **Status**.
3. Choose **Advance to** and the round to send the participant to, or **Not going through** to
   keep it out.

The participant then shows **Moved** (**Changed by hand**). When you confirm the round, the
participants you changed go as you set them, and the others go by their place and the number
going through. If you change the number going through afterwards, every participant is set from
the result again.

A participant that has already been sent on cannot be changed here. See
[Wrong teams in round](#wrong-teams-in-round).

### Edit a participant from the round

A name is misspelled, a club is wrong or a start number has to change. You can correct it without
leaving the round:

1. Open the participant:
   - In **Marks**, click its start number. This also works once the round is closed or confirmed.
   - In **Heats**, click its start number and choose **Edit entry…**. The **⋯** at the end of its
     row in **Marks** has the same choice. Both are there until judging is closed.
2. Change what is wrong. It is the form from **Participants** in **Setup**, but the class can't be
   changed here and the entry can't be deleted, because it is in the round. To change the class, use
   **Change class** in the participant's menu.
3. Press **Save changes**. The form closes and you are still on the round.

Marks that come in while you type do not change what you have written. Only what you changed is
saved, so a withdrawal or a check-in made by someone else at the same time stays.

![The menu of a participant in Marks, with Edit entry… at the top](/assets/images/live-round/edit-entry-menu.png)

To see all the classes a dancer is in, use **Participants** in **Live** or the search at the top
(see [Find a dancer](#find-a-dancer)). In an archived event, or if you may not edit the event, a
start number in **Marks** opens **Participants** instead of the form.

## Rounds that need something extra

### A tie at the line, or in a final

When participants share a place in a final, Scrutineer stops before the round is confirmed and
opens **Shared places in the final**. A shared place is a valid result, so you choose it on
purpose for each shared place: **Keep shared**, or separate it with a redance, by skating them
separately, by the chief judge or with a paper redance, depending on the round and its panel. See
[Separating tied positions](/manager-guide/judges-on-the-day/#separating-tied-positions).

A tie at the line between those who go through and those who don't is settled as described
below.

### A tie at the cut

<span id="a-tie-at-the-cut-in-scrutineer-beta"></span>

When the number going through falls among participants who share a place, Scrutineer stops before
the round is confirmed and opens **Settle the tie at the cut**. Each way says what it leads to:

- **A lower number**, such as **3 to Final**: everyone who shares the place is out, and nobody
  dances again. The round is confirmed with that number at once.
- **A higher number**, such as **10 to Final**: everyone who shares the place goes through.
- **Dance again**: those who share the place dance again in a redance round of their own, for the
  places that are left. The round waits for the redance; then the planned number goes through.
- **Let the chief judge decide** or **Settle with a paper redance**, when the round's panel or
  judging has them.

On a computer, **Result preview** beside the choices shows what the one you picked leads to, with a
line where the round is cut. It lists those who share the place and the last five above them. When
more are through, the first line says how many, for example "1 more above, also through".

![The result preview starts with "1 more above, also through" and has a line at exactly 7 to the final](/assets/images/manager-live/tie-result-preview.png)

**Dance again first, then the number.** Choose the redance straight away; how many go through is
settled after it. For example, a second chance should send 5 on to the final. 3 participants
have a majority of the crosses and 7 share 4th place with one cross each. **3 to Final** says
"All 7 who share the place are out, and nobody dances again": it would confirm the round with 3.
**Dance again** says "The 7 who share the place dance again for the last 2 places. This round
waits until the redance is confirmed; then 5 go to Final." To let the 7 dance for those places:

1. Under **Settle the tie at the cut**, choose **Dance again**.
2. **Where it dances** shows where the redance goes in the running order. Drag it, or use ↑ ↓,
   to move it. See [Where a redance dances](#where-a-redance-dances).
3. Press **Confirm: dance again**. The redance is on the run sheet, and the round waits for it.
4. Start, judge and confirm the redance like any other round.
5. Go back to the round and confirm it. The redance's places now separate the 7, so the planned
   5 go through. If participants still share the place at the cut, Scrutineer asks again.

**If you chose the lower number by mistake**, re-open the round and settle the tie again:

1. On the round's page, open **⋯** and choose **Re-open round**.
2. Under **What needs fixing?**, choose **Something else**, then **Judging closed — keep the
   marks, decide the cut again**. Leave **Take those it sent on back out of the next round**
   ticked.
3. Press **Re-open round**. Then press **Settle the tie** and choose **Dance again**.

### Participants left out with a majority of the crosses

A round judged with crosses can stop when the number going through leaves out participants who
have more than half of the judges' crosses. Leaving them out is then a choice you make, not
something that passes unnoticed.

It is on in events of Norges Danseforbund, whose rules send everyone with a majority through. In
other events it is off until you turn it on (see below). It only applies to a round with crosses
that sends participants on to a next round.

When it applies, the round can't be confirmed until you have chosen:

1. After judging is closed, the round page says "Settle what is open, then confirm." In the
   marks, the participants it is about have **Decide** where the others have **Through** or
   **Out**.
2. Press **Decide**. **Left out with a majority of the crosses** lists them, each with their
   crosses, such as "4 of 7".
3. Choose one of the two ways:
   - **6 go through** (with the number that takes all of them): everyone with a majority goes on
     to the next round.
   - **Leave them out: 4 go through** (with the round's own number): they are out, although they
     have a majority.
4. Press the confirm button, which now says what you chose. The round is confirmed with it.

A tie at the cut is settled first. When everyone who is tied has a majority, taking them all
through is the suggested way, ahead of a redance. If you settle the tie by leaving them out,
this question comes next.

Autopilot stops and asks you in the same way, and never leaves participants with a majority out
by itself.

**Turn it on or off for an event.** In **Live**, open the **Autopilot** tab and press
**Settings in Setup**. Under **Event defaults**, **A majority left out** has three choices:

- **As the federation's rules say**: asks in events of a federation whose rules send everyone
  with a majority through, and nowhere else. This is the built-in choice.
- **Ask me**: every crosses round of the event stops and asks.
- **Leave them out**: no round of the event asks.

Unlike the other defaults on that page, this one counts for every round of the event, on
autopilot or confirmed by hand. A round that is on autopilot can have its own choice on the
round's **Autopilot** tab; it counts while autopilot is on for that round. A round you run by
hand follows the event's choice. A final has no such choice, since nobody is left out of it.

### Rounds that use priority

A round can give its participants a priority instead of only sending them on. This is the
**Round priority setting** in the round's settings in **Setup**. Once every judge is in, the
status card of such a round offers **Close & set priorities**, and once judging is closed,
**Set priorities**. Set them, then confirm the round as usual. How many alternates the round keeps is
set in its settings: see [Number of alternates](/manager-guide/competition-setup/#number-of-alternates).

A round split into groups by place has **Confirm groups** instead. Once it is confirmed, the card
offers to send the groups on to their classes.

### Classes in a group

The round page of a class in a group shows one of these warnings. Follow it:

- "Group child rounds should NOT be confirmed until all rounds are finished and competitors have
  been sent through in group class"
- "Wait until all group child rounds are closed before confirming this round"

### Battle rounds

A battle round is run battle by battle. See [Battle bracket](/battle-bracket/) for how it is
built and judged, and [Battle rounds](/manager-guide/reading-the-marks/#battle-rounds) for how to
read its result.

### A dancer withdraws before the first round

When you withdraw a participant with **Withdraw…** on **Participants** in **Live**, with
check-in, or in its own form, while it is only in the first round of its class and no judge has
marked it there yet, it is taken out of that round as well. This works while the round is not
started or is being judged. It gets no place in the result, and the results file shows it as
withdrawn (**S**). The **Withdraw** dialog says when this will happen.

Take the withdrawal back with **Undo** in the message that confirms it, with **Undo withdraw** on
**Participants**, or in the participant's form. The participant goes back into the same heat, in
the same place, as long as judging of the round is not closed. A participant you took out of a
round yourself is not put back.

A participant you withdraw on the round page itself (click its start number in **Heats** and
choose **Withdraw from the class…**) stays in the round, struck through, so you can take the
withdrawal back from the same menu. So does a participant that has already been marked, or that
is in a round whose judging is closed or confirmed. Such a participant is placed last. To leave it
out of the heats, choose **Take out of this round** in the same menu.

A participant can't be taken out of a round once a judge has given it marks, also when the judge has only
filled in some of the scores. The marks stay, and a message says why.

If you withdrew the wrong participant after its round was closed, take back the withdrawal and
add the participant to the round again.

### A dancer withdraws after going through

When a participant that went through withdraws before the next round is judged, you can fill the
place without re-opening the round before. In Jack & Jill the first alternate is the one who comes
in.

1. Open the round they were going to dance, in **Live**. For Jack & Jill, open the round of the
   dancer's own role: the offer does not show on the other role's page.
2. Under the round's status it says who withdrew and who is next, for example **Fill the place with
   626 (Alt 1)?** Press **Fill the place…**.

   ![The round page after a withdrawal: 465 withdrew after going through, with Fill the place with 626 (Alt 1)?](/assets/images/live-operations/fill-place-offer.png)

3. Check that the right one joins, and press **Add 1**.

   ![The dialog with 626 added to those who go through, and the note that the other alternates move up](/assets/images/live-operations/fill-place-dialog.png)

The one who comes in dances in the heat that is short, and everyone else stays in their heat. The
other alternates move up: Alt 2 becomes Alt 1. If Alt 1 has withdrawn too, the next alternate is
offered. In a round without alternates, the next one in the result is offered.

If the next round is under way, its heat lists have changed: print or show them again.

You cannot fill the place this way when:

- **The next round has marks.** The judges have to remove them first; the dialog says how.
- **The order of the alternates was set by hand**, or the round also sends those who did not go
  through to another round. Re-open the round before instead: see
  [A round was closed, confirmed or published too early](#a-round-was-closed-confirmed-or-published-too-early).

### Withdrawals the clubs report during the day

A club that has signed its check-in can report a participant withdrawn later, one at a time (see
[Withdrawals after signing](/manager-guide/organization-check-in/#withdrawals-after-signing)).
Nothing is withdrawn until you apply it: until then the couple is still drawn to dance, and
nothing stops you from starting its round. So a waiting withdrawal shows in red in three places:

- At the top of the run sheet, **Withdrawals to apply** lists every withdrawal waiting in the
  event. **Reported after signing** marks a report the club made after it signed. Under a class's
  first line, a warning says what its withdrawals change in the class's next round that is not
  judged yet, such as fewer heats being enough, or a selection round that may not be needed.
  Nothing changes by itself: change the heats or take out the round as you otherwise would.
- In the **Now** and **Up next** cards, when the round's class has a withdrawal waiting.
- On the round page, above the round's status, for its own class.

![Withdrawals to apply at the top of the run sheet, with three couples and Apply all 3](/assets/images/live-operations/withdrawals-to-apply-card.png)

![The Up next card with a withdrawal waiting in its class](/assets/images/live-operations/withdrawals-up-next.png)

![The round page with a withdrawal waiting, above Ready to start](/assets/images/live-operations/withdrawals-round-page.png)

To apply them, check with the club if you are unsure, then press **Apply** to withdraw that
participant, or **Apply all** for every one listed. In the **Now** and **Up next** cards and on the
round page, the button applies only that class's withdrawals.

The withdrawal then disappears from all three places, and the participant is withdrawn as
described under [A dancer withdraws before the first round](#a-dancer-withdraws-before-the-first-round).
On the schedule and the run sheet, a round still to be danced shows **1 withdrawn** (or more).

### Round comment

A round comment is a short note about the round, such as "Presentation dance 1 min" or "Final
dances solo first". It is shown on the judging sheets and in the public app, and under the
round's name on the round page. You can change it right on the round's page, for example while
you walk through the rounds before the event:

1. Open the round in **Live**. The comment is the last row of the round's facts, under
   **Round comment**.
2. Click the comment. With no comment yet, click **Add round comment**.
3. Type the new comment and press **Enter**, or click somewhere else, to save it. Press **Esc**
   to leave it as it was. On a phone, tap **Save** or **Cancel**.

![The round comment as the last row of the round facts](/assets/images/live-round/round-comment.png)

Once a round is confirmed and published, its comment is still shown but can't be changed.

### Start the class's next round

Once a round is confirmed you usually start the next round of the same class straight away, so
its judges have it. The confirmed round's card leads with that:

1. Confirm the round. Its card now shows **Start** and the name of the class's next round, for
   example **Start Second chance**: the class's second chance round while it is still to be
   danced, otherwise the round the participants were sent to.
2. Press it. Judging starts in that round and you stay on the confirmed round, so you can
   publish it. **Publish results…** stands beside the button.
3. To open the started round, click it in the class's rounds at the top of the page.

If that round can't start yet, for example nobody is in it or it has no judging panel, the
button is greyed out and the card says why, with a link to open the round and put it right. If
you want to change how many go through to it first, open it from the class's rounds and start it
there. **Previous on the schedule** and **Next on the schedule** in the round's facts follow the
running order of the event, whatever class comes next.

### Change how many go through

On a round's page in **Live**:

1. Click **Through** in the round's facts, at the top of the page.
2. While the round is not started or being judged, a box opens with the number. Use **−** and
   **+**, or type it, and click **Save** (or press **Enter**). On a round being judged, the box
   warns you first.
3. Under the number the box says what judges cross. If it says, for example, **Judges cross 5,
   but 6 go through**, click **Save** without changing the number: the judges then cross 6 again.
   This works until the first mark is in.
4. Once judging is closed, **Through** opens **How many go through?** instead, where you pick the
   number from the result. **Choose how many go through…** in the status card opens it too.
   You can't choose more than there are participants in the round. Once the round is confirmed,
   its alternates are locked.

On a confirmed round, **Change how many go through…** in the **⋯** menu says who comes out of the
next round or joins it. To replace someone who has withdrawn, see
[A dancer withdraws after going through](#a-dancer-withdraws-after-going-through). See also
[A round was closed, confirmed or published too early](#a-round-was-closed-confirmed-or-published-too-early).

### When the cut puts more on the floor than allowed

When fewer participants go through than planned, the rest go to the second chance round, so it
gets bigger. A tie can also send more to the next round. Each round keeps the number of heats it
was planned with, so a heat can end up with more on the floor than the rules allow, for example
11 in one heat where the floor takes 10. **How many go through?** warns you before you confirm:

1. Pick how many go through. If a round that gets participants from this one would have a heat
   that is too big, a warning shows above **Round for non-qualified participants**, for example
   "Second chance: 11 in 1 heat — max 10 on the floor". You see it with the section closed too.

   ![The warning in How many go through? when the second chance round would get too many in one heat](/assets/images/heats-after-cut/warning-collapsed.png)

2. Open **Round for non-qualified participants**. Under **How many go through from** the round,
   **Number of heats in** the round shows its heats and how the participants are split over them,
   for example "1 heat: 11".

   ![Number of heats in the second chance round, with 11 participants in 1 heat](/assets/images/heats-after-cut/heats-field.png)

3. Raise the number of heats until the warning goes away. The split shows what each heat gets,
   for example "2 heats: 6 + 5".

   ![The second chance round with 2 heats: 6 + 5, and the warning gone](/assets/images/heats-after-cut/heats-field-after.png)

4. Press **Confirm**. The new number of heats is saved with it, and the participants are spread
   evenly over the heats.

When the round the qualified go to is the one that gets too big, **Number of heats in** that
round shows below the section instead. If other rounds still send participants to it, such as
the second chance round, it says how many it counts on from them.

The most allowed on the floor comes from the federation's rules for the class (the same rules the
**Round guide** uses). When the rules don't give one, the warning compares with the round's own
plan instead, for example "planned up to 10 per heat". A final is only checked against the rules:
one more participant after a tie is a final as usual.

If you confirm without changing the heats, the round is marked in the class's rounds at the top
of the page. Point at it to see the warning, and click **Change heats in** the round to open it
and change the number of heats there.

![The class's rounds with the second chance round marked, and the warning when you point at it](/assets/images/heats-after-cut/strip-mark.png)

When there are more heats than needed, the **Classes** page says so: see
[Heats not needed](/manager-guide/competition-setup/#heats-not-needed).

### A class danced in passes

Some classes dance their round more than once in the same block of the schedule, with the other
classes in between. Under 11 in Norway, for example, dances **Runde 1** of every class in the
block, then **Runde 2** of every class. The class still has one round: the judges fill in one
judging sheet over both passes and hand it in once, at the end.

The parts of a round are set up in its settings: see
[Dance a round in parts](/manager-guide/rounds-by-hand/#dance-a-round-in-parts).

Such a round shows its parts above its heats: in the **Speaker** app's lineup and in the
**Heats** card of the round page. The part being danced is highlighted, a part danced after the
other classes says **After the other classes**, and a part that is over has a tick. The **Lineup**
app shows the parts and the same button too; it does not mark heats as danced.

On top of the lineup, the Speaker app has a **Say now** card and the Lineup app a **Line up next**
card: the class, the part, the heat and its start numbers, who is withdrawn, and what comes after.
On the last heat of a final, the Speaker card says **Last heat of …: the judges hand in after it,
then results and prizes can follow.** When you press **Done** on the last heat of a round, the card
goes on to the next class with a heat to dance, also while the judges of the round before are still
at work.

![The Speaker lineup of an under 11 block with Runde 1 on the floor](/assets/images/round-parts/speaker-runde-1.png)

When the last heat of Runde 1 has been danced, the bar says **Every heat of Runde 1 is danced. End it
to send the next class on.** and the button turns from grey to coloured:

1. Press **Runde 1 over, next class** above the class on the floor, in the Speaker app, in the
   Lineup app or in the **Heats** card of the round page.
2. You are asked **End Runde 1 for …?**, with the name of the class, and told that the class comes
   back for Runde 2 after the other classes in the block. Press **End Runde 1**. A message confirms
   **Runde 1 ended for …**.

   ![The question before Runde 1 ends](/assets/images/round-parts/end-runde-1.png)

3. The class moves to the end of its block, so the next class there is on the floor. When the
   class comes back for Runde 2, its heats start again from heat 1. The judges keep the marks
   they have given.

   The round page you are on now says which class is on the floor, for example
   **Freestyle U11 dobbel is on the floor now**, with a button to open it. Until the classes ahead
   of it have danced their Runde 1, the round you ended says **Runde 2 waits until these classes
   have danced**, has no button and marks no heat as dancing. A class that has danced and only
   waits for its last judges or for judging to close no longer holds it back, and neither does a
   prize ceremony, show or pause run as a round in the same block. On the **Schedule** in **Live**
   and on the run sheet, the class says **Runde 1 danced · Runde 2 after the other classes**, with
   the time it is about back on the floor. The Lineup app says the same, such as **Runde 2 after
   Freestyle U11 dobbel · about 10:04**.

   ![After Runde 1: the next dobbel class is on the floor, the first waits with Runde 1 ticked](/assets/images/round-parts/speaker-next-class.png)

   ![After Runde 1, the round page names the class on the floor now](/assets/images/round-parts/runde-2-next.png)

4. When the class is back on the floor, it shows Runde 1 with a tick and offers **Runde 2 over**.
   The Speaker and Lineup cards say **Same heats and order as Runde 1.**
   Close judging as usual once the judges have handed in. If you close judging while a part is
   still to dance, also while the class is waiting for Runde 2 or before every heat of Runde 2 is
   marked done, you are asked first: **Runde 2 has not been danced yet. Close judging anyway?**
   Press **Keep dancing** unless you really mean to end the round there.

Pressing the button twice does not move the class twice. The scrutineer, the speaker and the
line-up staff may all end a pass, the same people who mark heats as danced.

A class only moves behind the other classes of its own block, so put the classes that dance their
passes together in a block of their own. If doubles dance both passes before the singles start,
make one block for the dobbel classes and one for the singel classes. A class alone in its block
dances Runde 2 straight after Runde 1.

### A round with an opening and a closing

Many disco rounds open with the dancers on the floor together, dance a spot in the round's own
heats, and close together again. When the floor holds fewer dancers than the class has, the opening
and the closing are danced in heats of their own: heats of up to 12 with **Opening, spot,
closing**, or fewer on a small floor. Set this up in the round's parts: see
[Dance a round in parts](/manager-guide/rounds-by-hand/#dance-a-round-in-parts).

The judges keep the round's own heats and fill in one judging sheet for the whole round. The
opening and closing heats exist only on the floor: the participants in running order, shared
evenly over as few heats as the size allows. They are titled by their part, such as **Opening heat
1**, so they are not mixed up with the round's own heats.

Until a part starts, its heats are cut from the participants still in: a participant withdrawn in
the morning leaves no empty place, and 13 dancers in heats of up to 12 dance 7 + 6. Once the first
heat of the part is done, the heats stay as they are: a participant withdrawn later keeps a place.
You can change the number per heat on the floor card of the round page, which shows what it
makes, such as **= 2 heats: 7 + 6**. The Lineup app and the hall screen show the big heat on the
floor, such as **Opening · heat 1 of 2**.

While the opening or the closing is on the floor, the **Speaker** app's lineup shows its heats in
place of the round's heats, with who dances in each. The round page shows them above the round's
heats in the **Heats** card, and says that the round's own heats below are danced in a later part:
none of them is marked as dancing until the spot. The **Lineup** app shows the opening heats and
the **Opening over** button too, without **Done** on the heats.

![The Speaker lineup with the opening on the floor in heats of up to 6](/assets/images/round-parts/speaker-opening.png)

1. When a heat has danced, press **Done** on it. The next heat is now the one on the floor. If you
   pressed it too early, **Not done after all** beside the last **Done** takes it back.

   ![The first opening heat done](/assets/images/round-parts/speaker-opening-danced.png)

2. The **Done** on the last heat ends the opening: the round's own heats come back for the spot.
   If that was too early, **Opening not over after all** on the parts bar takes it back, as long as
   no heat of the spot is done. You can also end the opening with **Opening over** before every
   heat is marked.
3. After the spot, press **Spot over**. The closing shows its heats the same way.

   ![The closing heats on the round page, above the round's own heats](/assets/images/round-parts/manager-closing.png)

### What the judges see in a round danced in parts

The judges' sheet in the **Judging** app names the parts above the marks, with the part on the
floor highlighted. In an opening or a closing danced in heats of its own, it also says which heat
is on the floor and the start numbers dancing in it, and it follows along as the heats are marked
done. The judges mark the round's own heats as usual, over all the parts.

![The judge's sheet with the opening on the floor](/assets/images/round-parts/judge-parts.png)

For Runde 2, the sheet says **Same dancers and heats as Runde 1. Fill in what you have not marked
yet; change a mark if you want to.**

A judge who presses **Submit results** before the last part has been danced is told which parts
have not started yet, for example **Still to dance: Spot, Closing. You can hand in now anyway, or
keep judging and hand in after the last part.** The judge can press **Hand in now** or **Keep
judging**. A closing that follows a finished spot does not count: the judges hand in during it, as
usual.

### What spectators see

In the public schedule and in the favorites timetable, a class that has danced Runde 1 and waits
for Runde 2 keeps a row for Runde 1 marked **Danced**, so families still find it. A round danced in
one pass in several parts is named by all of them, such as **Final · Opening, Spot, Closing**. The
heats dialog of such a round lists the big heats still to come with their start numbers, and for a
followed dancer **Your next heat: …**.

### Say now with several classes on the floor

When several classes dance at the same time, the Speaker app's **Say now** card and the Lineup
app's **Line up next** card show all of them:

- **A Jack & Jill whose leaders and followers dance together:** one heading with the class and the
  heat, for example **Balboa Mix & Match Amateur · heat 1 of 2**, then the start numbers under
  **Leader** and under **Follower**. **Then:** names the next heat once for both.
- **A floor split in two halves**, or other classes on the floor at once: each class gets its own
  line with its heat, a half of the floor with its letter.
- **A battle:** the card names the battle, for example **Battle Barn2 · Quarter-final · Battle 1**,
  and says **After this battle the judges pick the winner, who goes on to Semi-final.** In a round
  where everyone meets several others, and in a B-final or bronze battle, no one goes on by one win,
  so the card doesn't say that. After the final's last battle it says the class's last heat is
  danced.

![The Say now card for a Jack & Jill whose leaders and followers dance together](/assets/images/speaker/say-now-jack-and-jill.png)

### When the judges change

In the **Lineup** of the **Speaker** app you are told when the judges on the floor change from one
round to the next, so you can thank the judges who leave and welcome the ones who come on.

1. When the round on the floor is on its last heat before a change, the **Say now** card adds
   **Judges change after this heat**. **Thank** lists the judges who leave the floor, **Welcome**
   the judges who come on, and **Staying**, in smaller text, those who judge the next round too.
2. After the heat, thank and welcome them as the card says. Do it before you press **Done** on
   the heat, or before **Done** is pressed elsewhere, because the card then moves on.
3. To see changes ahead, scroll down the list. A **Judges change** strip stands above each coming
   class whose judges differ from the round before it on that floor, with **out** and the names of
   those who leave, and **in** and the names of those who come on.

![The Say now card telling the speaker whom to thank and whom to welcome after the heat](/assets/images/speaker/say-now-judges-change.png)

![A Judges change strip above the next class in the lineup](/assets/images/speaker/lineup-judges-change-strip.png)

When the lineup shows several floors, both headings name the floor: **Judges change on … after
this heat** and **Judges change on …**.

A Jack & Jill's final can be listed in the same card as its prelims, above the classes danced in
between. The strip for it then stands where the final comes in the running order and names it:
**Judges change before …**, with the name of the round.

**Who is named.** The judges on the floor: judges, trainee judges and a **Chief judge (in)**.
**Audience** seats and a **Chief judge (out)** are not named, and neither are observers. On a
split floor the judges of both halves are counted together. A Jack & Jill whose leaders and
followers dance together counts as one round with the judges of both.

**When nothing shows.** Nothing is shown when the same people judge the next round, also when it
has another panel with the same people on it, or when one of the rounds has no judges yet.

**Set up the panels.** The names come from the judging panels: each round's own panel, or else
the panel of its class. Give every class or round its panel in **Scrutineer** before the day, or
there is nothing to announce: see [Judge panels](/manager-guide/judge-panels/#classes). The **Lineup**
app and the Supervisor app do not announce judge changes.

### Where a redance dances

When you settle a tie with **Dance again**, **Where it dances** lists the run sheet from the tied
round on. Each round has its number from the run sheet, such as **#12**, and on a hall with
several floors also the floor, such as **#12 · B**, so you can find it on a printed run sheet. The
redance starts **Up next**, right after the tied round, and can be dragged, or moved with the
arrows, to any place before the class's next round, which waits for it.

It can go before any round that hasn't been danced yet, even when a round further down the run
sheet was danced earlier than planned. It can't stand before a round that is being danced or is
done (judging closed, or at least one judge handed in): the arrows and dragging pass such a round,
and **Up next** comes after the ones danced right after the tied round. A round whose judging was
started ahead of its turn, with no judge in yet, says **started, no judge in yet** and the redance
can go before it. If the redance has only one place, the list says why instead of how to move it.

## Let autopilot run a round

{% include video.html key="manager-autopilot" %}

Autopilot can take the routine steps of a round off your hands: starting it, closing judging,
confirming who goes through and publishing the results. You don't have to switch it on for the
whole event to try it. Start with one round, see how it goes, and let it run more rounds once you
trust it.

In the video, the class's Final is already on autopilot, and the Semi-Final is handed over while
it is being judged. To switch a round on ahead of time, tick it on the **Schedule** page in **Setup** and
press **Autopilot on…**, or choose **Autopilot on for this round** in the round's **⋯** menu in
**Live**. A round that is on and waits for the one before it says so on the run sheet, for
example "Autopilot starts it when Solo Jazz Open · Semi-Final is confirmed": once that round is
confirmed, autopilot starts it.

1. Open the round in **Live**. Under the round's buttons, where the round page says what comes
   next, press **Let autopilot do it**.

   ![The round's status card with Let autopilot do it under the Start judging button](/assets/images/autopilot/try-offer-ready.png)

2. A short window says what autopilot will still do in this round, for example "It starts the
   round when its couples and floor are ready, closes judging when the last judge is in, sends 8
   on, and publishes the results".
3. Under **Confirm who goes through**, choose how the round is confirmed:
   - **After 60 s countdown**: autopilot confirms by itself once the countdown runs out (the
     event's own countdown, 60 seconds unless you changed it). You can hold it before then.
   - **When I press Confirm**: autopilot does everything up to Confirm and then waits for you.
     A good choice for your first try. The sentence above then says it "waits for you to press
     Confirm".
4. Press **Turn on**. The round now has an **Autopilot** tag at the top of the page.

   ![Autopilot takes over this round: what it will do, Confirm who goes through, and Turn on](/assets/images/autopilot/try-confirm.png)

You stay in control: press any of the round's buttons yourself whenever you want. At a tie it
can't settle, autopilot stops and asks you, unless you
[let the chief judge's scores settle ties](#let-the-chief-judges-scores-settle-ties).
**How autopilot works** opens the **Autopilot** tab,
with everything autopilot is doing and has done.

**Let autopilot do it** isn't shown for a round autopilot can't start by itself: the first round
on a floor that day or after a break (a person starts it), a round that isn't on the schedule, a
round without a judge panel, or any round when the event's autopilot settings leave starting
rounds to you. Once you have started such a round, the offer comes back for the next steps. It
isn't shown either while there is something for you to decide, such as a tie, because autopilot
would hand that straight back to you.

### Let it run the next round

When autopilot has run a round of a class, the class's next round says so, with when the round
was closed and confirmed, and that there was nothing for you to settle.

![Autopilot ran the Preliminary, with Run the Semifinal on autopilot and Whole class from here…](/assets/images/autopilot/try-class-row.png)

- **Run the Semifinal on autopilot** (with the name of this round) opens the same short window
  for this round.
- **Whole class from here…** lists this round and the rest of the class, says step by step what
  autopilot will do in them, and switches them all on with **Switch on for 2 rounds** (with the
  number of rounds). Tick **Wait for me to press Confirm in these rounds** to keep confirming
  yourself.

### Confirm yourself in preliminary rounds, let finals confirm by themselves

A tie at the line matters in a preliminary round, so you may want to press **Confirm** there
yourself, while a final can confirm by itself. You set this once for the whole event:

1. Open **Autopilot** in the menu under your name at the top right. **Event settings** in the
   window that switches rounds on opens the same page.
2. Under **Event defaults**, set **Confirm preliminary rounds** to **Wait for me to press
   Confirm**.
3. Set **Confirm finals** to a countdown, for example **After a 30 s countdown**. With **The same
   as preliminary rounds**, finals confirm the way the row above says.
4. Click **Save changes**.

![Confirm preliminary rounds waits for you, Confirm finals after a 30 s countdown](/assets/images/autopilot/event-confirm-finals.png)

When you then switch rounds on with **Autopilot on…**, leave **Wait for me to press Confirm in
these rounds** unticked. The window lists the two ways, for example **Wait for you to press
Confirm** for the preliminary rounds and **Confirm after a 30 s countdown** for the finals. You
can still hold a final's countdown with **Hold**.

![Switching on a preliminary round and a final: the preliminary round waits, the final counts down](/assets/images/autopilot/switch-on-confirm-finals.png)

Good to know:

- Ticking **Wait for me to press Confirm in these rounds** stores the wait on each round you
  switch on, finals too, and a round's own setting goes before the event's. Switching rounds on
  with the box unticked takes that wait off again, so they follow the event's settings. A round
  that is already on is not offered by **Autopilot on…**: switch it off with **Autopilot off**
  first.
- A change on a round's own **Autopilot** tab goes before the event's settings too.

### Let the chief judge's scores settle ties

When a tie doesn't fit the round's limits on more or fewer going through, autopilot stops and
asks you. If the chief judge scores every participant in the round, autopilot can settle the tie
with those scores instead. It then also settles the order of the alternates. Nobody dances again,
and the chief judge doesn't have to do anything more. You choose this once for the whole event:

1. Open **Autopilot** in the menu under your name at the top right.
2. Under **Event defaults**, set **If a tie doesn't fit** to **Use the chief judge's scores**.

   ![If a tie doesn't fit, with the choices Ask me, Redance everyone tied and Use the chief judge's scores](/assets/images/autopilot/chief-judge-choice.png)

3. Click **Save changes**.

To choose it for one round only, set it on the round's own **Autopilot** tab.

When autopilot has settled a tie this way, the round's status card says so, for example "Place 31
settled by the chief judge: 540 ahead of 118 ahead of 121 ahead of 571". The places the chief
judge settled are marked **CJ**. If you want to look at this before the round is confirmed, set
**Confirm preliminary rounds** to **Wait for me to press Confirm**.

![Ready to confirm: place 31 settled by the chief judge, and the alternates marked CJ](/assets/images/autopilot/chief-judge-settled.png)

Autopilot still stops and asks you when:

- **The chief judge's scores don't settle the tie**: a score is missing, or the scores leave
  participants level at the cut or among the alternates.
- **Someone is withdrawn, or comes back, after the tie was settled**. The places the chief judge
  settled no longer fit. Press **Undo** on the status card, settle the tie again, then resume
  autopilot.
- **You undo the chief judge's decision.** Settle the tie another way, then resume. If you resume
  with the tie still open, autopilot uses the chief judge's scores again.

Without a chief judge on the panel it works like **Ask me**. In a final, shared places are always
yours to settle.

### When autopilot waits for you

Autopilot stops a round when a person has to act. You get an alert on every **Live** page, and the
**Autopilot** tab lists the round at the top.

**A judge hasn't handed in.** When the first judge has handed in a round, or every heat is marked
**Done**, the others have three minutes, unless you
[choose another time](#choose-when-you-are-told-about-a-late-judge). After that the alert names the
judges who are missing.

![Waiting for judges: the alert names the judge who hasn't handed in](/assets/images/autopilot/late-judge-alert.png)

1. Press **Open** in the alert to go to the round.
2. Ask the judge to hand in. When the last judge has handed in, autopilot closes judging by itself.
3. If the judge can't hand in, press **Close judging…** to go on without them.

![The round page says which judge autopilot is waiting for, with Close judging… beside it](/assets/images/autopilot/late-judge-round.png)

Autopilot can't tell that a round is waiting if nobody has handed in and the heats aren't marked
**Done**. Keep an eye on finals with a single judge.

**Two or more share a place in a final.** Autopilot doesn't confirm the final by itself.

1. Press **Settle the tie** in the alert.
2. Choose **Keep the place shared**, or one of the other ways to settle it.
3. Confirm. Autopilot carries on from there.

![Settle the shared place, with Keep the place shared chosen](/assets/images/autopilot/final-shared-place.png)

**A judge wants to change marks after judging has closed.** A closed round takes no more marks. Re-open
it first, see
[A round was closed, confirmed or published too early](#a-round-was-closed-confirmed-or-published-too-early).

### Choose when you are told about a late judge

Three minutes is short if your judges like to look through their marks before they hand in. You
choose the time once for the whole event:

1. Open **Autopilot** in the menu under your name at the top right.
2. Under **Event defaults**, find **A judge hasn't handed in** and choose a time, for example
   **Alert after 10 minutes**.
3. Click **Save changes**.

![A judge hasn't handed in, set to Alert after 10 minutes](/assets/images/autopilot/late-judge-minutes.png)

The time counts from when the first judge has handed in the round, or every heat is marked
**Done**. Judging still closes by itself when the last judge has handed in.

To choose another time for one round only, open the round's own **Autopilot** tab and press
**Change for this round** next to **A judge hasn't handed in**.

![The round's own time, Alert after 5 minutes, with a link back to the event's 10 minutes](/assets/images/autopilot/late-judge-round-own.png)

### Start leaders and followers together

Autopilot starts up to two rounds ahead of the one being judged on a floor. Give the leaders' and
the followers' round the same round number, and they open for the judges together: they then count
as one. See [Round numbers](/manager-guide/schedule/#round-numbers) and choose **All selected rounds
one number**.

## When things go wrong

When judges are late handing in a round being judged, the status card has a **Stuck?** link. It
opens **Common problems during a round**, with three links to this page: **Judges not finishing**
opens [Judges not finishing](#judges-not-finishing), **Wrong participants in the round** opens
[Wrong teams in round](#wrong-teams-in-round), and **Schedule running late** opens
[Schedule drift](#schedule-drift).

### Judges not finishing

The **Judges** card on the round page shows who has not handed in: **Not submitted**, or how far
behind the judge is, such as **Marking · 3 min behind**. Point at a judge at the top of the
**Marks** card to see **Online** or **Offline** and the battery. Then check, in this order:

1. **Has the round started?** The judges only have a round on their tablets while it is being
   judged.
2. **Is the judge on the round's panel?** A judge only gets the rounds of the panels they sit
   on. If the round has no panel at all, it can't start: the status card says "Assign a judging
   panel to this class or round before starting judging." and offers **Choose judges**. See
   [Classes](/manager-guide/judge-panels/#classes) on the Judges page.
3. **Is the judge's tablet connected?** If the judge shows **Offline**, see
   [A judge's tablet loses the network](#a-judges-tablet-loses-the-network).
4. **Is the judge stuck at the PIN?** The Judging app locks itself after 10 minutes without use.
   If the judge has forgotten the PIN, press **Reset PIN** for the judge on **All judges →** in
   **Live**, or on **Judges** in **Setup**. If the app says "The server did not answer", the PIN
   is fine: the tablet has no connection yet, so the judge waits a moment and enters it again.
   See [PIN](/manager-guide/judges/#pin).
5. **Does the app refuse to submit?** The Judging app says why, for example "Must have results
   on all participants". The judge completes the marks and presses **Submit results** again.

Other cases:

- **A judge submitted too early and needs to change a mark.** Click the judge at the top of the
  **Marks** card and press **Unlock marks**. The judge's sheet opens again on their tablet, and the
  round goes back to being judged until they submit; everyone else's marks stay. This works until
  the round is confirmed.
- **A judge cannot submit on the tablet.** Open the judge's menu in the **Judges** card and choose
  to submit the judge's sheet (**Submit A's sheet?**, with the judge's letter). The marks the judge
  has given so far count, as if they had submitted. Scrutineer does not check that they are
  complete. **Phone problem?** in the same menu lists the other ways out.
- **A judge has to leave.** See
  [Replacing a judge who has already given marks](/manager-guide/judges-on-the-day/#replacing-a-judge-who-has-already-given-marks).
- **You close judging although a judge has not submitted.** Scrutineer asks first and names the
  judge. The result then counts only the marks that were handed in. Avoid going on from here: get
  the judge to submit, or submit the judge's sheet yourself as described above, so that it is clear
  which marks the result is built on. If you closed too early, see
  [A round was closed, confirmed or published too early](#a-round-was-closed-confirmed-or-published-too-early).

### A judge's marks come after judging has closed

A round takes marks only while it is being judged. When you close judging, it goes away from the
judges' tablets. A judge who was still marking, or whose tablet was offline, sees "Judging of this
round is closed. Your last changes were not saved. Talk to the scrutineer if something is missing."
The marks that were saved before you closed are kept; the others are thrown away.

![The judge's tablet says that judging of the round is closed](/assets/images/judges/round-closed-message.png)

To let the judge finish:

1. On the round's page, open **⋯** and choose **Re-open round**.
2. Choose **Something else**, then **In progress — judges can mark and submit again**. If the judge
   had already submitted, choose **One judge's marks** instead and press **Unlock marks**.
3. Ask the judge to give the missing marks again and press **Submit results**.
4. Close judging when the judge has submitted.

This also goes for trainee judges: autopilot doesn't wait for them, so a trainee who is still marking
when it closes the round can't finish the sheet.

### A judge's tablet loses the network

- The Judging app shows "Disconnected, retrying connection..." and, when it is back, "Connection
  has been re-established."
- The judge can go on marking. Marks that could not be sent are kept on the tablet, and a
  warning triangle shows next to the heat. The app tries to send them again every few seconds,
  also after the page is reloaded.
- The judge cannot submit until the marks are sent. The app says "Could not save all scores.
  Please check your connection and try again."

So get the same tablet back on the network, for example on a phone hotspot. The unsent marks
are on that tablet, not on another one.

If many devices drop at once, the fault is in the hall's network. See
[Network](/manager-guide/screens/#network).

### A judge's tablet restarts

A tablet that was restarted, or whose Judging app was closed, needs only the judge's PIN. The
judge opens the Judging app again, gets **Judge screen locked** and enters the PIN. The marks the
judge had saved are still there.

On a judge tablet you handed out, the judge does not pick their name again, and any page of the
public site takes the tablet back to the Judging app. See
[When a judge tablet restarts](/manager-guide/users-and-stations/#when-a-judge-tablet-restarts).

### A judge's tablet stops working

Scrutineer does not let you type in marks for a judge, for example from a paper judging sheet.
Marks are only given in the Judging app, by the judge. So when a tablet fails:

1. Give the judge another phone or tablet. On a judge tablet you hand out, the judge taps
   their name, presses **Yes, that's me** and enters the same PIN; connect the new tablet first under
   [Screens & devices](/manager-guide/screens-and-devices/#set-up-a-device). On a borrowed phone,
   the judge signs in. The marks the judge had saved before the tablet failed are still there. If
   the judge has forgotten the PIN, press **Reset PIN**.
2. If the judge went on marking on paper meanwhile, the judge enters those marks in the Judging
   app on the new device and presses **Submit results**.
3. If the judge cannot go on at all, submit the judge's sheet with the marks given so far, as
   described under [Judges not finishing](#judges-not-finishing), or replace the judge: see
   [Replacing a judge who has already given marks](/manager-guide/judges-on-the-day/#replacing-a-judge-who-has-already-given-marks).

**Phone problem?** in the judge's menu in the **Judges** card of the round page lists the same
ways out.

### Wrong teams in round

The tools are in the **Heats** card on the round page. Click a participant's start number to
move it to another heat, take it out of the round or withdraw it.

| What is wrong | What to do |
|---|---|
| A participant is missing | Press **Add participants** in the status card. It is shown while participants of the class who start in this round are not in it yet. If it is not shown, check the participant's class and first round on **Participants**. |
| A participant withdrew | Click its start number and choose **Withdraw from the class…**. See [A dancer withdraws before the first round](#a-dancer-withdraws-before-the-first-round). |
| A participant should not be in the round | Click its start number and choose **Remove from this round…**. It stays in the class. To remove several, use **Remove from this round…** in the round's **⋯** menu and tick them. |
| A participant is in the wrong heat | Click its start number and choose another heat, or use **Arrange by dragging** under **Rearrange**. If judging has started, see [Move a participant while the judges are marking](#move-a-participant-while-the-judges-are-marking). |
| A name, club or start number is wrong | Click its start number and choose **Edit entry…**. See [Edit a participant from the round](#edit-a-participant-from-the-round). |
| A participant is in the wrong class | Click its start number and choose **Change class**. This works for a participant that has not come from an earlier round and has no round to go on to yet. |
| The whole round is wrong | Use **Remove from this round…** in the **⋯** menu with **Select all**, then **Add participants** for those who start in this round. Those who came from the round before are sent again from that round, as described below. |

Removing is refused for a participant a judge has marked or who has been sent on.

If the mistake was made in the round before, correct it there. On a confirmed round, **Change how
many go through…** in the **⋯** menu says who comes out of the next round and who joins it. To
decide the cut again, re-open the round before with **Re-open round** in its **⋯** menu, choose
**Something else** and **Judging closed — keep the marks, decide the cut again**, leave **Take
those it sent on back out of the next round** ticked, and confirm it again.

If a round sent its participants to the wrong round, for example a second chance round that sent
them to the semifinal instead of the quarterfinal, re-open it the same way, change **Round for
those that qualify** (see
[Check where the round sends its participants](#check-where-the-round-sends-its-participants)),
and confirm again.

### Wrong judging type on a round in progress

You can change a round's judging type while it is being judged until the first judge gives a
mark. After that the type is locked, so marks are never counted under a type they weren't given
for.

If you notice the type is wrong once judging has begun, for example a chance round set to 1–5
marks that should have been judged by placement, clear the marks and change the type. The
participants, their heats and their starting order stay as they are, including a drawn order.

1. Open the round in **Live** and look at **Round settings** (press **Show** if they are folded).
   The **Judging** row has a padlock and says **judges have marked**.
2. Click **Clear marks** on that row and confirm with **Clear marks**. Every mark given so far in
   this round is removed.
3. Click **Change** on the **Judging** row and choose the right judging type. The judges' tablets
   open the round again, and they mark it once more.

![The Judging row of the round settings: judges have marked, with Clear marks](/assets/images/live-marks/clear-marks-judging-type.png)

**Clear marks** also shows under **Judging type** in the round's settings in **Setup**. It is only
there while the round is being judged. To change a round whose judging is closed, re-open it
first.

### A round was closed, confirmed or published too early

**Re-open round** in the round's **⋯** menu takes a round back. It asks **What needs fixing?**:

- **One judge's marks**: choose the judge and press **Unlock marks**. Only that judge's sheet
  opens again; the round goes back to being judged until they submit. This is not possible once
  the round is confirmed.
- **Something else**: choose where the round goes back to:
  - **In progress — judges can mark and submit again**.
  - **Judging closed — keep the marks, decide the cut again**. On a confirmed round, **Take those
    it sent on back out of the next round** takes back the participants it sent on, and published
    results are taken offline.

Then press **Re-open round**.

To take only the results offline, use **Take results offline…** in the **⋯** menu. To take a round
that is being judged back to the start, use **Back to Not started…** in the same menu: the judges'
sheets are taken back, and the dialog says what happens to the marks already given.

### Schedule drift

The **Schedule** in **Live** shows the delay in whole minutes as a small pill next to the title
once it is 5 minutes or more, for example **42 min behind** or **7 min ahead**. Next to the pill,
**Move start times…** moves the start times of what follows. Each round on the **Live** schedule
shows how many start in it and, when it is danced in two or more heats, how many heats, such as
**15 starters** and **2 heats** under it.

For the figures, open **Schedule** in **Setup**: under the rounds of a block where a round has
started you see **Planned end** and, once the day runs late or early, **Estimated end** and
**Total delay**. The **Offset** column shows how far each round ran over its plan.

The estimated start of the rounds that follow moves by itself, and the Speaker, the screens and
the public page show the new times. You do not have to change anything for that.

To win time back, or to change the plan:

- **Change the order.** Drag a round to another place, or select rounds and use **Move to…**.
  See [Moving and ordering rounds](/manager-guide/schedule/#moving-and-ordering-rounds).
- **Change how long a round takes.** A round takes its heat length times its number of heats,
  both in the round's settings. See [Times](/manager-guide/schedule/#times).
- **Change when a block starts.** Each block has its own start time. See
  [Schedule items](/manager-guide/schedule/#schedule-items).
- **Tell people.** Send a notification from **Notifications** in the **Menu**. See
  [Notifications](/manager-guide/notifications/).

If a screen does not follow the schedule, the speaker may have put something else on it. See
[Who controls what is shown](/manager-guide/screens/#who-controls-what-is-shown).

### Programme items on the run sheet

Pauses, lunches, prize-givings, shows and information slots added as
[programme items](/manager-guide/schedule/#programme-items) appear on the **Schedule** in **Live**
and on the run sheet beside it, in their place among the rounds. An item has no judges, heats or
participants. It only needs one thing from you: **Done** when it is over.

An item goes through these steps:

| Step | When | The run sheet shows |
|---|---|---|
| Coming up | Until the round before it on its floor is closed | Its length and estimated time, such as **15 min · ~13:31–13:46** |
| On | Once the round before it on its floor is closed | **15 min · back at ~13:46**, and **Done** |
| Done | When someone presses **Done** | **Done 13:52 · 21 min**: when it ended and how long it took |
| Passed | Nobody pressed **Done**, and a later round on its floor is being danced | **Passed · counted as 15 min** |

While an item is on, the **Now** card shows it with the time the floor is expected back, when it
started against the plan, and a bar that fills as the minutes go, such as "0 of 15 min · press
Done when the floor is ready again".

![The Now card during a pause, with Done](/assets/images/programme-items/now-card-item.png)

When the floor is ready again:

1. Press **Done** on the **Now** card, or on the item's row on the run sheet or the **Schedule**.
2. A message confirms it with the item's name, such as **Pause is done**. Pressed by mistake?
   Press **Undo** in the message, and the item is on again.
3. Open and start the next round as usual. **Done** does not start it for you.

**Done** moves the estimated times of the rounds after the item by how much the item ran over or
under its length. A 15-minute pause that took 21 minutes moves them 6 minutes later; one that
took 10 minutes moves them 5 minutes earlier. The Speaker app, the screens, the public page and
the app show the new times. Pressed before the item's estimated start, for example when the day
runs well ahead, **Done** shows only the time, such as **Done 13:20**.

When nobody presses **Done**, the item counts as **Passed** once a later round on its floor is
being danced. It then counts its planned length. Once that later round has ended, the item only
counts up to when that round started, so a pause cut short because the next round started early
does not make the day look later than it is.

![A prize-giving that passed without Done, and a pause marked Done before its estimated start](/assets/images/programme-items/run-sheet-passed-and-done.png)

Autopilot never runs an item and never presses **Done** for one. An item on one part floor, such
as A, only holds up the rounds on that floor; the other floors carry on.

### Prize-giving items

A programme item of the kind **Prize-giving** is a prize ceremony. It covers the rounds since the
previous ceremony on the page, or since the start of the page, up to the item, and it shows on
the **Schedule** in **Live** with **Prepare ceremony**, as other ceremonies do.

On the ceremony page, the **Timing** card shows the item's planned time and its estimated time,
such as "Planned 13:25–13:40 · estimated 13:24–13:25 · 15 min", and **Done** while it is on.

![The top of the ceremony page of a prize-giving item, with its timing](/assets/images/programme-items/ceremony-item-timing.png)

Publishing the results and ending the item are two separate steps:

- **Publish together** on the ceremony page publishes the results of the classes, as for any
  ceremony.
- **Done** ends the item and moves the rounds after it, as described under
  [Programme items on the run sheet](#programme-items-on-the-run-sheet). It does not publish.
  If results are still held, the card says so, such as "Done 13:52 · 2 results still held".

## What the audience sees

- **Results** are public once the round is published.
- **Results online**, in the **Menu**, decides what the public sees while a round is still going
  on: **Judges' marks**, **Live placings in the app** and **Audience voting**. It also has
  switches for the public page of the whole event: **Show exact times in the schedule**, **Show
  the list of entries**, **Show registrations** and **Show who judges each class**. See
  [Show registrations before the start list is in](#show-registrations-before-the-start-list-is-in).
- **The same everywhere.** The public site, the app, the hall screens and the results on
  club websites all follow these settings, and the event's hidden entries, schedule times
  and judges, the same way. A round that hides results from a position says so above its
  results, such as "Judge marks are hidden from place 4." Private and practice events are not
  shown to the public.
- **Notifications** send official updates to the event's followers. See
  [Notifications](/manager-guide/notifications/).
- **Programme items** such as a pause or a prize-giving show in the public schedule on the
  web and in the app as a line with an icon, the item's text and its estimated time, such as
  **13:31–13:46 (est.)**. They have no class, heats or results, and cannot be opened. See
  [Programme items](/manager-guide/schedule/#programme-items).

  ![A prize-giving and a pause in the public schedule](/assets/images/programme-items/public-schedule-items.png)

- **Screens** show the hall what is on the floor, and the **Speaker** app is what the speaker
  runs the floor from. See [Screens, projectors and venue technology](/manager-guide/screens/).

### A day shows no more than its event

An event with several days, such as one competition per day, has **Judges' marks** and **Live
placings in the app** both on the event and on each day. The public page, the app and the
screens use the stricter of the two: a day can show less than its event, never more. New events
start with **Live placings in the app** set to **Before the final**, so choosing **All rounds**
on a day changes nothing until the event allows it too.

On a day's **Results online** page, each of the two settings shows the event's choice, such as
**Event setting: Before the final**, and the choices the event rules out are greyed out. If the
day already has such a choice saved, the page says that the public page uses the event's
setting instead.

To show more on a day:

1. Open the day's **Results online** page.
2. Under the setting, click **Change it on the event**. This opens the event's own
   **Results online** page.
3. Choose the setting you want for the event and click **Save changes**. Every day of the event
   can now use it.
4. If a day should show less, go back to that day and choose a stricter setting there.

![A day's Results online page with the event setting under Live placings in the app](/assets/images/results-online/day-limited-by-event.png)

### Show registrations before the start list is in

Until you bring the approved registrations onto the start list, the public **Competitors** tab
only shows the entries already on it. Dancers, parents and clubs then can't see that their
registration went through, and they ask you instead. With **Show registrations** on, the
approved registrations that are not on the start list yet are listed under each class, so
everyone can check for themselves that they are registered.

**Show registrations** needs **Show the list of entries**. While the list of entries is
hidden, the switch is greyed out and the page says "Turn on Show the list of entries to use
this."

To turn it on:

1. Open **Results online** from the **Menu**.
2. Make sure **Show the list of entries** is on.
3. Turn on **Show registrations**, just below it. Scrutineer describes it like this: "Approved
   registrations that aren't on the start list yet are listed under each class on the public
   Competitors tab."
4. Press **Save changes**. When the event is already public, Scrutineer first lists what will
   change; press **Save and update the public page**.

![Results online with Show the list of entries and Show registrations on](/assets/images/public-registrations/manager-show-registrations.png)

Like the switches around it, it is marked **Whole event**: it applies to every competition in
the event. **Open the public page** at the top of the page lets you check the result.

What the public then sees:

- On the **Competitors** tab, each class shows how many registrations are waiting next to its
  number of entries, such as **+3 registered**.
- Opening the class lists them under **Registered, not on the start list yet**, without a start
  number.
- Once you bring them onto the start list with **Bring in**, they move to the ordinary list of
  the class.
- The organization filter and the search on the **Competitors** tab find them too.
- A registration in a class that you later joined with another class is shown under the joined
  class.
- A couple or team already on the start list of the competition is shown only there. A
  registration of theirs in another class that is not on the start list is not listed
  publicly; it stays flagged on the **Sign-ups** list for you to deal with.
- Nothing is shown while the event is hidden, or for a practice event.

For how this looks to the public, see
[Registered dancers who are not on the start list yet](/spectator/following-the-schedule/#registered-dancers-who-are-not-on-the-start-list-yet).

## After the last round

1. Check that every round you want public is published: the **Needs you** card of the run sheet
   lists every round still **to publish**, with **Publish…**.
2. Send the last notifications.
3. Print the results and the diplomas you need, from **Print** in each round's **⋯** menu.
4. Close the day as described in [Post-event and exports](/manager-guide/post-event/).
