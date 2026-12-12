---
layout: page
title: Live operations
description: "The competition-day runbook for Manager: checks before the first round, the steps for every round, and what to do when something goes wrong."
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
  manager.comp.live.withdrawals: withdrawals-the-clubs-report-during-the-day
  manager.comp.live.day-limited-by-event: a-day-shows-no-more-than-its-event
  manager.live.programme-items: programme-items-on-the-run-sheet
  manager.live.ceremony.item: prize-giving-items
---

# Live operations

This is the runbook for the competition day, for the organizer and the scrutineer who run the
rounds in Manager. It covers the checks before the first round, the steps for every round, the
rounds that need something extra, and what to do when something goes wrong.

It assumes the setup is done and tested. If you have not yet rehearsed with the real devices in
the real hall, do that first: [Test run and venue rehearsal](/manager-guide/test-run/).

A **participant** here is one row on Manager's **Participants** page: a solo dancer, a couple or
a group. Some screens call the same thing a competitor, a couple, a starter or a team.

The steps describe the classic Manager. In Scrutineer (Beta), the new version of the Manager app,
the rounds are run under **Live**, and this page says where that version differs.

## Before the first round

Go through this list 30 to 60 minutes before the first round.

| Check | Where to look |
|---|---|
| The setup has no failed checks | [**Problems**](/manager-guide/validator/), at the top of the Manager sidebar. The link is only there while a check fails. |
| The judges are in the Judging app | `Manager → Competition → Judges`. The dot on a judge's row is green when the judge has the Judging app open and connected. Hover over it for the battery level. Each judge sets their own PIN the first time. See [Judge list](/manager-guide/judges/#judge-list). |
| The shared devices are connected | `Manager → Screens & devices`. Each screen shows its TVs and whether they are online, and each device row shows whether it is online. See [Screens and devices](/manager-guide/screens-and-devices/). |
| The screens and the speaker show the event | On the devices themselves: the projector picture fills the display, and Speaker opens the event. See [Screens, projectors and venue technology](/manager-guide/screens/). |
| Check-in has been applied, if the clubs check in their dancers | `Manager → Competition → Check-in`. Applying cancels every participant that an organization marked **Cancelled** when it signed, so read [What organization check-in changes](/manager-guide/organization-check-in/#what-organization-check-in-changes) first. |
| The first rounds are on the schedule | `Manager → Event → Schedule`. Open the first schedule item and check **Number**, **Floor**, **Start** and **Participants** on each round. A round without a schedule item is on the **Unscheduled** page. See [Schedule and conflicts](/manager-guide/schedule/). |
| The first rounds have participants and a judging panel | Open the first round (see [The round page](#the-round-page)). **Start judging** is not shown while the round has no participants, and is greyed out while the round has no panel. |
| What the public may see is set | `Manager → Audience → Live results`. See [What the audience sees](#what-the-audience-sees). |
| You have paper to fall back on | Printed heat lists and judging sheets from the round page (see [The round page](#the-round-page)), and the clubs' dancer lists from **Print dancer lists** on the Check-in page. |

## The run sheet

In Scrutineer (Beta), **Live** → **Schedule**, and the column on the right of every round page, is the run sheet. It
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

![The run sheet: Now, Up next and Needs you, with 42 min behind next to the title](/assets/images/manager-live/run-sheet.png)

On a round page the same cards stand in the right-hand column, so you can go to the next round that
needs you without going back to the schedule.

![The cards in the right-hand column of a round page](/assets/images/manager-live/needs-you-column.png)

When the day runs late, a small **N min behind** pill stands next to the title. See
[Schedule drift](#schedule-drift).

## The round page

Everything you do to a round, you do on its page. There are two ways to open it:

- **The list on the right side of Manager.** It shows the rounds of one schedule page that are
  not yet confirmed. Choose the schedule page at the top of the list, then click a round. The
  list is not shown on a phone.
- **`Manager → Event → Schedule`**, or `Manager → Competition → Classes`: click the round's name.

In Scrutineer (Beta), a round danced as several dances, such as a bugg final in Slow and Quick,
is one line in that list when its dances follow each other. When other rounds are danced
between its dances, each part has its own line in its place in the schedule, named after the
round and its dances, such as **Final – Slow** and **Final – Quick**. An earlier part is done
once the judges have handed in its dances, and the round is closed and confirmed on its last
part. Every line opens the same round page, and **You're on it** is shown on the part being
danced.

The round page has these parts, from the top:

| Part | What it is for |
|---|---|
| **Round status** | The five statuses of the round, and the buttons that move it from one to the next. |
| **Round information** | The round's settings. They can be changed while the round is **Not started** or **In progress**. After that the card says "Round can not be edited when closed". |
| **Qualified participants** | Who goes on, and to which round. Shown only while the round is **Closed**, and not in a final. |
| **Judge results** | The participants heat by heat, with every judge's marks. Its buttons change the order and the heats, remove participants and print. To read the marks, see [Reading the marks](/manager-guide/reading-the-marks/). |

A round has one status at a time:

| Status | Manager says | What it means |
|---|---|---|
| **Not started** | "Round settings" | The round is being prepared. |
| **In progress** | "Ready for judging" | The judges on the round's panel have the round in the Judging app. They only have it while it is **In progress**. |
| **Closed** | "Results and placements overview" | Judging is over. You decide who goes on. |
| **Confirmed** | "Approved for presentation" | The participants have been sent to their next round. |
| **Published** | "Available online" | The results are public. |

In Scrutineer (Beta), the top of the round page is one status card that changes with the status of
the round. It says what is true now and what you can do:

| Status | The card says | Buttons |
|---|---|---|
| **Not started** | **Ready to start**, or **Can't start yet** with the reason. Under it, "Check the settings before you start. Judges see them as soon as you start." and the list of the round's settings. | **Start judging** |
| **In progress** | **Being judged**, how many judges have handed in, how many go through and, with a tie at the cut, which start numbers share the place. | **Close judging…**, or **Close & confirm** or **Close & decide** or **Close & settle the tie** when every judge is in |
| **Closed** | **Judging closed**, and who is through. With a tie at the cut: "Tie at the cut", with the start numbers. | **Confirm**, or **Decide** when something is left to settle |
| **Confirmed** | **Confirmed**, who went through and to which round, and whether the result is online yet. | **Publish results…** and the next round |
| **Published** | **Results are online**, and the final result with its places. | |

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

![A closed round with a tie at the cut: Round settings folded under the status card](/assets/images/manager-live/round-tie-at-cut.png)

![A confirmed round, with Publish results… and Start for the next round](/assets/images/manager-live/round-confirmed.png)

In a final judged by placing, the marks table leads with **Place**, and so does the **Result**
tab of a final danced as several dances.

![The Result tab of a multi-dance final, with Place first](/assets/images/manager-live/result-tab-place-first.png)

Above the status card, the class chain shows the rounds of the class, with the round you are on
highlighted. Click one to open it.

The printer button in the **Judge results** card prints the heat list, the judging sheets, the
diplomas and the result.

## Run a round

Do these steps for every round. The buttons are in the **Round status** card.

1. **Open the round** from the list on the right side of Manager.
2. **Check the participants and the heats.** The **Judge results** card has one table for each
   heat, headed **Heat 1**, **Heat 2** and so on, with the number of participants in the heat.
   - If participants of the class are waiting to be put into the round, **Round status** has an
     **Add participants** button. Press it.
   - To change the order, use the buttons at the top of the card: **Randomize participants**,
     **Sort participant order** or **Reverse participants order**. **Number of heats** adds or
     removes a heat. Hover over a button to see its name. They work while the round is
     **Not started** or **In progress**.
   - To move one participant, open the menu at the start of its row and choose **Change heat**.
3. **Press Start judging.** The round goes to **In progress** and the judges get it on their
   tablets.
4. **Watch the judges submit.** In **Judge results**, every judge has a button with their letter
   at the top of a column. An open padlock means the judge is still marking. A closed padlock on
   a filled button means the judge has submitted. On a narrow screen only the letters are shown.
   In the list on the right, the round gets a check mark, **All results submitted**, when every
   judge has.
5. **Press Close round** when every judge has submitted. The round goes to **Closed**. If a judge
   has not submitted, Manager asks first: "Warning! All judges have not submitted their
   results!!"
6. **Set who goes on.** Not in a final. Under **Qualified participants**:
   - Set **Number to advance**. The slider only stops at numbers the result allows: it does not
     cut between participants that share a place. If the planned number falls between
     participants that share a place, the slider starts at the number that takes all of them.
     Move it down to leave them out. Under it you see the **Position** and the **Result average**
     at the line.
   - Check **Round for those that qualify**: see
     [Check where the round sends its participants](#check-where-the-round-sends-its-participants).
   - If the others go to a second chance round or a B-final, choose it under **Round for
     non-qualified participants**.
   - Click **Save changes**. Every row in **Judge results** now shows the round it goes to, under
     **Advance to**.
7. **Press Confirm round.** This sends the participants to the rounds you chose, and the round
   goes to **Confirmed**.
   - "Are you sure? No targets have been set from the round result." means nobody has a round to
     go to. Cancel, and do step 6 first.
   - "You have unsaved changes. Leave without saving?" means you changed **Qualified
     participants** without saving. Cancel, and click **Save changes** first.
8. **Press Publish results online** when the results may be public. The round goes to
   **Published**. Only a main round and a chance round have this button. A sub-round, such as
   one dance of a round, has none.

**Previous status** takes the round one status back. See
[A round was closed, confirmed or published too early](#a-round-was-closed-confirmed-or-published-too-early).

In Scrutineer (Beta), steps 3 to 8 are the buttons in the status card, and the settings you check
in step 2 are the list in the card before the start. **Confirm…**, **Settle…** and **Publish…** in
the **Needs you** card of the [run sheet](#the-run-sheet) open the round at the right step. A
round goes back with **Re-open round**, and published results are taken
offline with **Take results offline…** in the round's **⋯** menu.

### Check where the round sends its participants

Before you press **Confirm round**, check **Round for those that qualify** under **Qualified
participants**. It is filled in from the class setup, but you can change it, and a slip there
sends the participants past a round. A round can only be chosen while it is **Not started**.

The field warns you when the round you picked skips a round:

- For a second chance round, when it sends its qualifiers somewhere else than the round it takes
  the rest from does, for example "Preliminary sent its qualifiers to Quarterfinal. This sends
  them to Semifinal instead."
- For any other round, when it sends them past the next round, for example "The next round is
  Quarterfinal. Sending to Semifinal skips it."

The warning doesn't stop you: if you skip a round on purpose, for example because fewer
participants came than planned, save as usual.

![A warning under Round for those that qualify when a second chance round sends its qualifiers past the next round](/assets/images/round-guide/send-through-warning.png)

When you choose a round under **Round for non-qualified participants**, and it is not a chance
round, **Best placement** is shown under it. It offers to set that round's best placement to the
first place after those who went through, for example "Update best placement to 13", or to keep
the **Previous** value. When the round you are confirming is itself a second chance, the places of
those who went straight on from the round before count too: an extra chance placed from 5 that
sends 2 on offers 7. When the round you chose is also the **Round for those that qualify**,
**Best placement** is not shown and that round keeps its own.

### Changing who goes through by hand

When the result alone doesn't decide who goes on, for example to settle a tie at the line, you
can set the round for a single participant yourself.

1. Close the round, and save **Qualified participants** as in step 6 above.
2. In **Judge results**, find the participant's row. In the **Advance to** column, choose the
   round to send it to, or **Not advanced** to keep it out. The column is not shown on a narrow
   screen.
3. The row gets a warning icon. Hover over it: **Manually changed**.
4. Press **Confirm round**.

Change the number first and the single participants after. When you click **Save changes** under
**Qualified participants** again, every participant is set from the result again.

A participant that has already been sent on cannot be changed here. See
[Wrong teams in round](#wrong-teams-in-round).

In Scrutineer (Beta), you do this on the **Result** tab of the round's **Marks** card:

1. Close the round. The status can be changed while the round is closed, before you confirm it.
2. On the **Result** tab, click the participant's **Status**.
3. Choose **Advance to** and the round to send the participant to, or **Not going through** to
   keep it out.

The participant then shows **Moved** (**Changed by hand**). When you confirm the round, the
participants you changed go as you set them, and the others go by their place and the number
going through. If you change the number going through afterwards, every participant is set from
the result again.

## Rounds that need something extra

### A tie at the line, or in a final

When participants share a place in a closed round, the **Judge results** card offers **Redance**,
**Side skating**, **Chief judge** or **Paper redance**, depending on the round and its panel. See
[Separating tied positions](/manager-guide/judges-on-the-day/#separating-tied-positions).

In a closed final, a participant that shares a place has a warning icon next to the place:
**Shared placement**. If you press **Confirm round** while places are still shared, Manager asks
first: "Warning! Some participants share a placement."

### A tie at the cut in Scrutineer (Beta)

When the number going through falls among participants who share a place, Scrutineer (Beta)
stops before the round is confirmed and opens **Settle the tie at the cut**. Each way says what
it leads to:

- **A lower number**, such as **3 to Final**: everyone who shares the place is out, and nobody
  dances again. The round is confirmed with that number at once.
- **A higher number**, such as **10 to Final**: everyone who shares the place goes through.
- **Dance again**: those who share the place dance again in a redance round of their own, for the
  places that are left. The round waits for the redance; then the planned number goes through.
- **Let the chief judge decide** or **Settle with a paper redance**, when the round's panel or
  judging has them.

**Dance again first, then the number.** Choose the redance straight away; how many go through is
settled after it. For example, a second chance should send 5 on to the final. 3 participants
have a majority of the crosses and 7 share 4th place with one cross each. **3 to Final** says
"All 7 who share the place are out, and nobody dances again": it would confirm the round with 3.
**Dance again** says "The 7 who share the place dance again for the last 2 places. This round
waits until the redance is confirmed; then 5 go to Final." To let the 7 dance for those places:

1. Under **Settle the tie at the cut**, choose **Dance again**.
2. **Where it dances** shows where the redance goes in the running order. Drag it, or use ↑ ↓,
   to move it.
3. Press **Confirm: dance again**. The redance is on the run sheet, and the round waits for it.
4. Start, judge and confirm the redance like any other round.
5. Go back to the round and confirm it. The redance's places now separate the 7, so the planned
   5 go through. If participants still share the place at the cut, Scrutineer asks again.

**If you chose the lower number by mistake**, re-open the round and settle the tie again:

1. On the round's page, open **···** and choose **Re-open round**.
2. Under **What needs fixing?**, choose **Something else**, then **Judging closed — keep the
   marks, decide the cut again**. Leave **Take those it sent on back out of the next round**
   ticked.
3. Press **Re-open round**. Then press **Settle the tie** and choose **Dance again**.

### Participants left out with a majority of the crosses

In Scrutineer (Beta), a round judged with crosses can stop when the number going through leaves
out participants who have more than half of the judges' crosses. Leaving them out is then a
choice you make, not something that passes unnoticed.

It is on in events of Norges Danseforbund, whose rules send everyone with a majority through. In
other events it is off until you turn it on (see below). It only applies to a round with crosses
that sends participants on to a next round. Manager does not ask.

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
**Round priority setting** in the round's settings. While such a round is **Closed**:

- With **Alternates**, the **Qualified participants** card also has **Number of alternates**, and
  its button is called **Update priority** instead of **Save changes**.
- With **Groups**, the round has an **Update priority** card instead of **Qualified
  participants**. Click **Update priority**. Manager answers "Priorities updated, please
  confirm!". **Reset priority** resets them.

Every row in **Judge results** then shows its **Priority**, which you can change for a single
participant. Then press **Confirm round**.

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

When you withdraw a participant in its own form, with check-in, or with **Withdraw…** in the
**⋮** menu of its entry on **Participants** under **Live**, while it is only in the first round of
its class and no judge has marked it there yet, it is taken out of that round as well. This works
while the round is not started or is being judged. It gets no place in the result, and the
results file shows it as withdrawn (**S**). The **Withdraw** dialog on **Participants** says when
this will happen.

Take the withdrawal back with **Undo** in the message that confirms it, with **Undo withdraw** on
the entry, or in the participant's form. The participant goes back into the same heat, in the same
place, as long as the round is still not closed. A participant you took out of a round yourself
is not put back.

A participant you withdraw from the round itself, from the menu on its row (**Cancel
competitor**) or from the lineup, stays in the round, struck through, so you can take the
withdrawal back with **Undo cancel**. So does a participant that has already been marked, or
that is in a round that is closed or confirmed. Such a participant is placed last. To leave it
out of the result, take it out of the round before judging starts.

If you withdrew the wrong participant after its round was closed, take back the withdrawal and
add the participant to the round again.

### Withdrawals the clubs report during the day

In Scrutineer (Beta), a club that has signed its check-in can report a participant withdrawn
later, one at a time (see
[Withdrawals after signing](/manager-guide/organization-check-in/#withdrawals-after-signing)).
Nothing is withdrawn until you apply it: until then the couple is still drawn to dance, and
nothing stops you from starting its round. So Vote4Dance shows a waiting withdrawal in red in
three places:

- At the top of the run sheet under **Live**, **Withdrawals to apply** lists every withdrawal
  waiting in the event, with the number in the header. Each line names the participant, class,
  club, reason and time; **Reported after signing** marks a report the club made after it signed.
  Under a class's first line, a warning says what its withdrawals change in the class's next
  round that has participants and is not judged yet, also once the class is under way: fewer
  heats are enough, such as "Kvartfinale: 2 heats are enough for the 14 left (now 3)", or a
  selection round would leave out at most one, such as "Semifinale: 7 left and 6 go through, so
  the round may not be needed". Nothing changes by itself: change the heats or take out the round
  as you otherwise would.
- In the **Now** and **Up next** cards on the run sheet, when the round's class has a withdrawal
  waiting, such as "1 withdrawal to apply in this class: the couple is still drawn to dance".
- On the round page, above the round's status, for its own class.

![Withdrawals to apply at the top of the run sheet, with three couples and Apply all 3](/assets/images/live-operations/withdrawals-to-apply-card.png)

![The Up next card with a withdrawal waiting in its class](/assets/images/live-operations/withdrawals-up-next.png)

![The round page with a withdrawal waiting, above Ready to start](/assets/images/live-operations/withdrawals-round-page.png)

To apply them:

1. Check the withdrawal with the club if you are unsure.
2. Press **Apply** to withdraw that participant, or **Apply all** for every one listed. In the
   **Now** and **Up next** cards and on the round page, the button applies only that class's
   withdrawals.

When you apply:

- The withdrawal disappears from all three places.
- A participant already drawn in a round stays there struck through, and the round is worked out
  again; one only in its first round and not yet marked there is taken out of it, as described
  above.
- On the schedule and the run sheet, a round still to be danced shows **1 withdrawn** (or more)
  when a participant drawn in it has been withdrawn.

In the classic Manager, apply them with **Import check-in** on the Check-in page.

### Round comment

A round comment is a short note about the round, such as "Presentation dance 1 min" or "Final
dances solo first". It is shown on the judging sheets and in the public app, and under the
round's name on the round page.

To change it, type it under **Round comment** in the **Round information** card and click **Save
changes**. This works while the round is **Not started** or **In progress**.

In Scrutineer (Beta), you change it right on the round's page in **Live**, for example while you
walk through the rounds before the event:

1. Open the round in **Live**. The comment is the last row of the box with the round's facts,
   under **Round comment**.
2. Click the comment. With no comment yet, click **Add round comment**.
3. Type the new comment and press **Enter**, or click somewhere else, to save it. Press **Esc**
   to leave it as it was. On a phone, tap **Save** or **Cancel**.

![The round comment as the last row of the round facts](/assets/images/live-round/round-comment.png)

There, once a round is confirmed and published, its comment is still shown but can't be changed.

### Start the class's next round

In Scrutineer (Beta), once a round is confirmed you usually start the next round of the same
class straight away, so its judges have it. The confirmed round's card leads with that:

1. Confirm the round. Its card now shows **Start** and the name of the class's next round, for
   example **Start Second chance**: the class's second chance round while it is still to be
   danced, otherwise the round the participants were sent to.
2. Press it. Judging starts in that round and you stay on the confirmed round, so you can
   publish it. **Publish results…** stands beside the button.
3. To open the started round, click it in the class's rounds at the top of the page.

If that round can't start yet, for example nobody is in it or it has no judging panel, the
button is greyed out and the card says why, with a link to open the round and put it right. If
you want to change how many go through to it first, open it from the class's rounds and start it
there. The **Previous on the schedule** and **Next on the schedule** boxes under the round's facts follow the running
order of the event, whatever class comes next.

### Change how many go through

In Scrutineer (Beta), on a round's page in **Live**:

1. Click **Through** in the round's facts, at the top of the page.
2. While the round is **Not started** or **In progress**, a box opens with the number. Use
   **−** and **+**, or type it, and click **Save** (or press **Enter**). On a round being judged,
   the box warns you first.
3. Under the number the box says what judges cross. If it says, for example, **Judges cross 5,
   but 6 go through**, click **Save** without changing the number: the judges then cross 6 again.
   This works until the first mark is in.
4. Once judging is closed, **Through** opens **How many go through?** instead, where you pick the
   number from the result.

On a confirmed round the number can't be changed there: see
[A round was closed, confirmed or published too early](#a-round-was-closed-confirmed-or-published-too-early).

### When the cut puts more on the floor than allowed

When fewer participants go through than planned, the rest go to the second chance round, so it
gets bigger. A tie can also send more to the next round. Each round keeps the number of heats it
was planned with, so a heat can end up with more on the floor than the rules allow, for example
11 in one heat where the floor takes 10. In Scrutineer (Beta), **How many go through?** warns you
before you confirm:

1. Pick how many go through. If a round that gets participants from this one would have a heat
   that is too big, a warning shows above **Round for non-qualified participants**, for example
   "Andra Chansen: 11 in 1 heat — max 10 on the floor". You see it with the section closed too.

   ![The warning in How many go through? when Andra Chansen would get 12 in one heat](/assets/images/heats-after-cut/warning-collapsed.png)

2. Open **Round for non-qualified participants**. Under **How many go through from** the round,
   **Number of heats in** the round shows its heats and how the participants are split over them,
   for example "1 heat: 11".

   ![Number of heats in Andra Chansen, with 11 participants in 1 heat](/assets/images/heats-after-cut/heats-field.png)

3. Raise the number of heats until the warning goes away. The split shows what each heat gets,
   for example "2 heats: 6 + 5".

   ![Andra Chansen with 2 heats: 6 + 5, and the warning gone](/assets/images/heats-after-cut/heats-field-after.png)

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
and change the number of **Heats** there.

![The class's rounds with Andra Chansen marked, and the warning when you point at it](/assets/images/heats-after-cut/strip-mark.png)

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
**Heats** card in Scrutineer (Beta). The part being danced is highlighted, a part danced after the
other classes says **After the other classes**, and a part that is over has a tick. The **Lineup**
app shows the parts and the same button too; it does not mark heats as danced.

On top of the lineup, the Speaker app has a **Say now** card and the Lineup app a **Line up next**
card: the class, the part, the heat and its start numbers, who is withdrawn, and what comes after.
On the last heat of a round, the Speaker card says **Last heat of …: the judges hand in after it,
then results and prizes can follow.**

![The Speaker lineup of an under 11 block with Runde 1 on the floor](/assets/images/round-parts/speaker-runde-1.png)

When the last heat of Runde 1 has been danced, the bar says **Every heat of Runde 1 is danced. End it
to send the next class on.** and the button turns from grey to coloured:

1. Press **Runde 1 over, next class** above the class on the floor, in the Speaker app, in the
   Lineup app or in the **Heats** card in Scrutineer (Beta).
2. You are asked **End Runde 1 for …?**, with the name of the class, and told that the class comes
   back for Runde 2 after the other classes in the block. Press **End Runde 1**. A message confirms
   **Runde 1 ended for …**.

   ![The question before Runde 1 ends](/assets/images/round-parts/end-runde-1.png)

3. The class moves to the end of its schedule item, so the next class there is on the floor. When
   the class comes back for Runde 2, its heats start again from heat 1. The judges keep the marks
   they have given.

   In Scrutineer (Beta) the round page you are on now says which class is on the floor, for example
   **Freestyle U11 dobbel is on the floor now**, with a button to open it. Until the classes ahead
   of it have danced their Runde 1, the round you ended says **Runde 2 waits until these classes
   have danced**, has no button and marks no heat as dancing. A class that has danced and only
   waits for its last judges or for judging to close no longer holds it back, and neither does a
   prize ceremony, show or pause run as a round in the same schedule item. On the **Schedule** in Live and on the run sheet,
   the class says **Runde 1 danced · Runde 2 after the other classes**, with the time it is about
   back on the floor. The Lineup app says the same, such as **Runde 2 after Freestyle U11 dobbel ·
   about 10:04**.

   ![After Runde 1: the next dobbel class is on the floor, the first waits with Runde 1 ticked](/assets/images/round-parts/speaker-next-class.png)

   ![After Runde 1, the round page in Scrutineer (Beta) names the class on the floor now](/assets/images/round-parts/runde-2-next.png)

4. When the class is back on the floor, it shows Runde 1 with a tick and offers **Runde 2 over**.
   The Speaker and Lineup cards say **Same heats and order as Runde 1.**
   Close the round as usual once the judges have handed in. If you press **Close round…** while a
   part is still to dance, also while the class is waiting for Runde 2 or before every heat of
   Runde 2 is marked done, you are asked first: **Runde 2 has not been danced yet. Close judging
   anyway?** Press **Keep dancing** unless you really mean to end the round there.

Pressing the button twice does not move the class twice. The scrutineer, the speaker and the
line-up staff may all end a pass, the same people who mark heats as danced.

A class only moves behind the other classes of its own block, so put the classes that dance their
passes together in a block of their own. If doubles dance both passes before the singles start,
make one block for the dobbel classes and one for the singel classes. A class alone in its block
dances Runde 2 straight after Runde 1.

Closing judging in the classic Manager asks first too when a part has not been danced, from
**Close round** and from the **Closed** step.

### A round with an opening and a closing

Many disco rounds open with the dancers on the floor together, dance a spot in the round's own
heats, and close together again. When the floor holds fewer dancers than the class has, the opening
and the closing are danced in heats of their own: heats of up to 12 with **Opening, spot,
closing**, or fewer on a small floor. Set this up in
the round's parts: see
[Dance a round in parts](/manager-guide/rounds-by-hand/#dance-a-round-in-parts).

The judges keep the round's own heats and fill in one judging sheet for the whole round. The
opening and closing heats exist only on the floor: the participants in running order, shared
evenly over as few heats as the size allows. They are titled by their part, such as **Opening heat
1**, so they are not mixed up with the round's own heats.

Until a part starts, its heats are cut from the participants still in: a participant withdrawn in
the morning leaves no empty place, and 13 dancers in heats of up to 12 dance 7 + 6. Once the first
heat of the part is done, the heats stay as they are: a participant withdrawn later keeps a place.
In Scrutineer (Beta) you can change the number per heat on the floor card, which shows what it
makes, such as **= 2 heats: 7 + 6**. The Lineup app and the hall screen show the big heat on the
floor, such as **Opening · heat 1 of 2**.

While the opening or the closing is on the floor, the **Speaker** app's lineup shows its heats in
place of the round's heats, with who dances in each. Scrutineer (Beta) shows them above the round's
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

   ![The closing heats in Scrutineer (Beta), above the round's own heats](/assets/images/round-parts/manager-closing.png)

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

### Where a redance dances

When you settle a tie at the line with **Redance** in Scrutineer (Beta), **Where it dances**
lists the run sheet from the tied round on. Each round has its number from the run sheet, such as
**#12**, and on a hall with several floors also the floor, such as **#12 · B**, so you can find it on
a printed run sheet. The redance starts **Up next**, right after the tied round, and can be dragged, or moved with the arrows, to any place before the class's next round,
which waits for it.

It can go before any round that hasn't been danced yet, even when a round further down the run
sheet was danced earlier than planned. It can't stand before a round that is being danced or is
done (judging closed, or at least one judge handed in): the arrows and dragging pass such a round,
and **Up next** comes after the ones danced right after the tied round. A round whose judging was
started ahead of its turn, with no judge in yet, says **started, no judge in yet** and the redance
can go before it. If the redance has only one place, the list says why instead of how to move it.

## Let autopilot run a round

In Scrutineer (Beta), autopilot can take the routine steps of a round off your hands: starting
it, closing judging, confirming who goes through and publishing the results. You don't have to
switch it on for the whole event to try it. Start with one round, see how it goes, and let it
run more rounds once you trust it.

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
can't settle, autopilot stops and asks you. **How autopilot works** opens the **Autopilot** tab,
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

## When things go wrong

While a round is **In progress**, the **Round status** card has a **Stuck?** link next to the
buttons. It opens **Common problems during a round**, with three links to this page: **Judges
not finishing** opens [Judges not finishing](#judges-not-finishing), **Wrong participants in the
round** opens [Wrong teams in round](#wrong-teams-in-round), and **Schedule running late** opens
[Schedule drift](#schedule-drift).

### Judges not finishing

Look at the judges' letters at the top of the **Judge results** card to see who has not
submitted: their padlock is open. Then check, in this order:

1. **Is the round In progress?** The judges only have a round on their tablets while it is
   **In progress**.
2. **Is the judge on the round's panel?** A judge only gets the rounds of the panels they sit
   on. If the round has no panel at all, **Start judging** is greyed out and Manager says
   "Assign a judging panel to this class or round before starting judging." The warning links to
   **Judges**. See [Classes](/manager-guide/judge-panels/#classes) on the Judges page.
3. **Is the judge's tablet connected?** The small dot, or battery, next to the padlock shows it.
   Hover over it: **Connected**, **Connected, battery 80%** (with the tablet's own level) or
   **Disconnected**. See
   [A judge's tablet loses the network](#a-judges-tablet-loses-the-network).
4. **Is the judge stuck at the PIN?** The Judging app locks itself after 10 minutes without use.
   If the judge has forgotten the PIN, press **Reset PIN** on their row in
   `Manager → Competition → Judges`. If the app says "The server did not answer", the PIN is
   fine: the tablet has no connection yet, so the judge waits a moment and enters it again.
   See [PIN](/manager-guide/judges/#pin).
5. **Does the app refuse to submit?** The Judging app says why, for example "Must have results
   on all participants". The judge completes the marks and presses **Submit results** again.

Other cases:

- **A judge submitted too early and needs to change a mark.** Hover over the judge's letter and
  click the judge's name. The padlock opens, and the judge has the round on the tablet again.
  This works while the round is **In progress**.
- **A judge cannot submit on the tablet.** The same click on a judge with an open padlock marks
  the judge as submitted, with the marks the judge has given so far. Manager does not check that
  the marks are complete.
- **A judge has to leave.** See
  [Replacing a judge who has already given marks](/manager-guide/judges-on-the-day/#replacing-a-judge-who-has-already-given-marks).
- **You close the round although a judge has not submitted.** Manager asks first: "Warning! All
  judges have not submitted their results!!" Avoid going on from here. Get the judge to submit, or
  mark the judge as submitted yourself, as described under
  [Judges not finishing](#judges-not-finishing), so that it is clear which marks the result is
  built on. If you closed too early, set the round back with **Previous status**.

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

Neither the classic Manager nor Scrutineer (Beta) lets you type in marks for a judge, for example
from a paper judging sheet. Marks are only given in the Judging app, by the judge. So when a
tablet fails:

1. Give the judge another phone or tablet. The judge signs in there, opens the Judging app and
   goes on. If you hand out judge tablets, nobody signs in: connect the new tablet under
   [Screens & devices](/manager-guide/screens-and-devices/#set-up-a-device) as a judge tablet, and the judge picks their
   name on it and enters the same PIN. The marks the judge had saved before the tablet failed are
   still there. If the judge has forgotten the PIN, press **Reset PIN** on their row in
   `Manager → Competition → Judges`.
2. If the judge went on marking on paper meanwhile, the judge enters those marks in the Judging
   app on the new device and presses **Submit results**.
3. If the judge cannot go on at all, mark the judge as submitted with the marks given so far, as
   described under [Judges not finishing](#judges-not-finishing), or replace the judge: see
   [Replacing a judge who has already given marks](/manager-guide/judges-on-the-day/#replacing-a-judge-who-has-already-given-marks).

In Scrutineer (Beta), the judge's row on the round's page in **Live** has **Phone problem?**,
which lists the same ways out.

### Wrong teams in round

The tools are in the **Judge results** card on the round page. The menu at the start of a
participant's row works while the round is **Not started** or **In progress**.

| What is wrong | What to do |
|---|---|
| A participant is missing | Press **Add participants** in **Round status**. It is shown while participants of the class who start in this round are not in it yet. If it is not shown, check the participant's class and **First round** on `Manager → Competition → Participants`. |
| A participant withdrew | In the menu on its row, choose **Cancel competitor**. See [A dancer withdraws before the first round](#a-dancer-withdraws-before-the-first-round). |
| A participant should not be in the round | In the menu on its row, choose the delete item at the bottom, and confirm. |
| A participant is in the wrong heat | In the menu on its row, choose **Change heat**. |
| A participant is in the wrong class | In the menu on its row, choose **Change class**. This works in a main round, for a participant that has not come from an earlier round and has no round to go on to yet. |
| The whole round is wrong | Click **Remove participants** at the top of the card. It only works while the round is **Not started**. Then press **Add participants** for those who start in this round. Those who came from the round before are sent again from that round, as described below. |

If the mistake was made in the round before, correct it there: set that round back to
**Closed** with **Previous status**, save **Qualified participants** and press **Confirm round**
again. Participants that were already sent on are not sent twice.

If a round sent its participants to the wrong round, for example a second chance round that sent
them to the semifinal instead of the quarterfinal:

1. In the round they went to by mistake, use **Remove participants** while it is **Not started**.
2. Set the round that sent them back with **Previous status** until it is **Closed**.
3. Under **Qualified participants**, choose the right **Round for those that qualify**, then
   click **Save changes** and **Confirm round** again.

### Wrong judging type on a round in progress

You can change a round's judging type while it is **In progress** until the first judge gives a
mark. After that the type is locked, so marks are never counted under a type they weren't given
for.

If you notice the type is wrong once judging has begun, for example a chance round set to 1–5
marks that should have been judged by placement, clear the marks and change the type. This is
done in Scrutineer (Beta): the classic Manager has no **Clear marks**. To get there from the
classic Manager, press **Try new version** at the top. The participants, their heats and their
starting order stay as they are, including a drawn order.

1. Open the round in **Live** and choose **Edit round…**.
2. Click the **Judging type** button. Under the type it says **Locked by the marks given.**
3. Click **Clear marks** and confirm with **Clear marks**. Every mark given so far in this round
   is removed.
4. Choose the right judging type. The judges' tablets open the round again, and they mark it
   once more.

![The judging type locked by the marks given, with Clear marks under it](/assets/images/live-marks/clear-marks-judging-type.png)

**Clear marks** also shows under **Judging type** in the round's settings in Setup. It is only
there while the round is **In progress**. To change a round whose judging is closed, open it
again first.

In the classic Manager, **Judging type** in **Round information** is greyed out as long as the
round has marks. Setting the round back to **Not started** does not remove them. The only way to
remove the marks of one round there is to empty the round, which also loses its heats and
starting order:

1. Press **Previous status** until the round is **Not started**.
2. Click **Remove participants** at the top of the **Judge results** card and confirm. The
   participants are taken out of the round, and their marks in it are deleted. This is refused
   once the round has sent participants on to another round.
3. Change **Judging type** in **Round information** and click **Save changes**.
4. Put the participants back, as described for a whole round under
   [Wrong teams in round](#wrong-teams-in-round), then press **Start judging**. The judges mark
   the round again.

### A round was closed, confirmed or published too early

**Previous status** in the **Round status** card takes the round one status back each time you
press it:

| From | To | What to know |
|---|---|---|
| **Published** | **Confirmed** | The results are taken offline. |
| **Confirmed** | **Closed** | The participants that were sent on stay in their next round. To move them, see [Wrong teams in round](#wrong-teams-in-round). |
| **Closed** | **In progress** | The judges that had submitted are still locked. Open the padlock of each judge who needs to change a mark: hover over the judge's letter and click the judge's name. |
| **In progress** | **Not started** | The judges no longer have the round on their tablets. |

### Schedule drift

Open `Manager → Event → Schedule` to see how late the day is running. Under the rounds of a
schedule item you see **Planned end** and, once the day runs late or early, **Estimated end**
and **Total delay**. The **Offset** column shows how far each round ran over its plan.

In Scrutineer (Beta) the same figures are under **Setup** → **Schedule** for every schedule item
where a round has started. Its **Live** schedule shows the delay in whole minutes as a small pill next to the title once
it is 5 minutes or more, for example **42 min behind** or **7 min ahead**. Next to the pill,
**Move start times…** moves the start times of the items that follow. There is no banner for the
delay any more.
Each round on the **Live** schedule shows how many start in it and, when it is danced in two or
more heats, how many heats, such as **15 starters** and **2 heats** under it.

The estimated start of the rounds that follow moves by itself, and the Speaker, the screens and
the public page show the new times. You do not have to change anything for that.

To win time back, or to change the plan:

- **Change the order.** Drag a round to another place, or select rounds and use **Move to
  other**. See [Moving and ordering rounds](/manager-guide/schedule/#moving-and-ordering-rounds).
- **Change how long a round takes.** A round takes **Heat length** × **Number of heats**, both
  in the round's settings. See [Times](/manager-guide/schedule/#times).
- **Change when a block starts.** Each schedule item has its own **Time**. Edit the item to
  change it. See [Schedule items](/manager-guide/schedule/#schedule-items).
- **Tell people.** Send a notification from `Manager → Audience → Notifications`. See
  [Notifications](/manager-guide/notifications/).

If a screen does not follow the schedule, the speaker may have put something else on it. See
[Who controls what is shown](/manager-guide/screens/#who-controls-what-is-shown).

### Programme items on the run sheet

Pauses, lunches, prize-givings, shows and information slots added as
[programme items](/manager-guide/schedule/#programme-items) appear in Scrutineer (Beta) under
**Live**, on the **Schedule** and on the run sheet beside it, in their place among the rounds.
An item has no judges, heats or participants. It only needs one thing from you: **Done** when it
is over.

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
2. A message confirms it, such as **Paus is done**. Pressed by mistake? Press **Undo** in the
   message, and the item is on again.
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

- **Results** are public once the round is **Published**.
- **`Manager → Audience → Live results`** decides what the public sees while a round is still
  going on. Manager describes it like this: "Live results will allow the audience to follow
  judge results live while dancers are still on the floor." **Show live placement on web** can be
  **Disabled**, **Show only rounds before final** or **Show all rounds**. **Show judges marks on
  web** can be **Disabled**, **Show all marks** or **Only show marks after competition is
  closed**.
- **The same everywhere.** The public site, the app, the hall screens and the results on
  club websites all follow these settings, and the event's hidden competitors, schedule times
  and judges, the same way. A round that hides results from a position says so above its
  results, such as "Judge marks are hidden from place 4." Private and practice events are not
  shown to the public.
- In Scrutineer (Beta), the same settings are on the **Results online** page. Besides
  **Judges' marks**, **Live placings in the app** and **Audience voting**, it has switches for
  the public page of the whole event: **Show exact times in the schedule**, **Show the list of
  entries**, **Show registrations** and **Show who judges each class**. See
  [Show registrations before the start list is in](#show-registrations-before-the-start-list-is-in).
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

To turn it on, in Scrutineer (Beta):

1. Open **Results online** from the menu.
2. Make sure **Show the list of entries** is on.
3. Turn on **Show registrations**, just below it. Manager describes it like this: "Approved
   registrations that aren't on the start list yet are listed under each class on the public
   Competitors tab."
4. Press **Save changes**. When the event is already public, Manager first lists what will
   change; press **Save and update the public page**.

![Results online with Show the list of entries and Show registrations on](/assets/images/public-registrations/manager-show-registrations.png)

Like the switches around it, it is marked **Whole event**: it applies to every competition in
the event. **Open the public page** at the top of the page lets you check the result.

What the public then sees:

- On the **Competitors** tab, each class shows how many registrations are waiting next to its
  number of entries, such as **+3 registered**.
- Opening the class lists them under **Registered, not on the start list yet**, without a start
  number.
- Once you bring them onto the start list with **Update/import participants** (**Bring in** in
  Scrutineer (Beta)), they move to the ordinary list of the class.
- The organization filter and the search on the **Competitors** tab find them too.
- A registration in a class that you later joined with another class is shown under the joined
  class.
- A couple or team already on the start list of the competition is shown only there. A
  registration of theirs in another class that the import did not bring in is not listed
  publicly; it stays flagged on the **Sign-ups** list for you to deal with.
- Nothing is shown while the event is hidden, or for a practice event.

For how this looks to the public, see
[Registered dancers who are not on the start list yet](/spectator/following-the-schedule/#registered-dancers-who-are-not-on-the-start-list-yet).

## After the last round

1. On `Manager → Event → Schedule`, check that every round you want public is published: a
   published round has a trophy icon next to its status. Hover over it: **Published**.
2. Send the last notifications.
3. Print the results and the diplomas you need, from the printer button on each round page.
4. Close the day as described in [Post-event and exports](/manager-guide/post-event/).
