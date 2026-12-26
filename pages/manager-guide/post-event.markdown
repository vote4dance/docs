---
layout: page
title: Post-event and exports
description: "What to do in Scrutineer after the last round: publish the results, close the competition, download and print files, and correct a result."
permalink: /manager-guide/post-event/
parent: After the event
nav_order: 1
---

# Post-event and exports

What you do in Scrutineer after the last round: publish the results, close the competition,
download and print what you need, and correct a result if something was wrong.

Do it in this order:

1. [Publish every round](#publish-every-round).
2. Go through [Check before you close](#check-before-you-close).
3. [Close the competition](#close-the-competition).
4. [Download the result files](#download-the-result-files) and
   [print results and diplomas](#print-results-and-diplomas). Both also work after closing.

Closing deletes nothing, and you can open a closed event again. See
[Correct a result](#correct-a-result).

## Publish every round

A round's result is on the public results page when the round is **Published**. **Confirmed**
is not enough: Scrutineer describes **Confirmed** as "Approved for presentation" and
**Published** as "Available online".

1. Switch to **Live** at the top right and open the **Classes** tab. Each class shows where its
   rounds stand: **Not started**, **In progress**, **Judging closed**, **Confirmed** or
   **Published**. The filter **Finished** shows the classes that are done.
2. Open a round that is not **Published**. Its **Round status** card shows where it stands and
   offers the next step.
3. Press the step until the round is published. For a confirmed round that is
   **Publish results…**. The window "Publish the … results?" says who will see them. Press
   **Publish results**.

For what each step of a round does, see [Live operations](/manager-guide/live-operations/).

**Publish them all at once.** When every round of the last day is confirmed but some results
are not online yet, the run sheet in **Live** shows **Publish all results…**. The window says how
many rounds go online, including how many finals. Press **Publish … rounds**.

A final can be held for a prize ceremony. Its round then shows "Confirmed · held for the" and
the ceremony, and its result goes online when you publish the ceremony's results. See
[Live operations](/manager-guide/live-operations/#prize-giving-items).

### What the public sees

- **A published round** is on the event's public results page. For what a dancer sees, see
  [Results, points and rankings](/dancer/creating-and-getting-a-ranking/#1-your-result).
- **The judges' marks** follow the setting **Judges' marks** on **Results online** ("What the
  audience can see of the judges' marks online."):

  | Setting | Are the marks public? |
  |---|---|
  | **As each round is published** | Yes. |
  | **After the competition closes** | Only after you close the competition. |
  | **Hidden** | No, never. |

  While the marks are held back, the public results page holds back more than each judge's marks:

  - **What is worked out from the marks:** each participant's sum, the majority columns and the
    scores for each part of the judging. The places are still shown.
  - **The order of the list:** a round's participants are listed by start number, not by place.
  - **In a battle bracket,** the judges' votes.
  - **A paper redance:** the round, and the mark that a place was decided by it.

  The page says why: "Judge marks will only be shown after the competition is closed." or, with
  **Hidden**, "Judge marks are not published for this competition."

  With **Hidden**, a dancer's own page for the event does not show the dancer's results either:
  a finished round is shown as waiting for its results, and the dancer gets no result card to
  share and no diploma there.

- **A hidden event** is in no public list, and nobody outside your team can see its results.
  Its registration page still opens for someone who has the link while a price group is
  open: see [Prices and dates](/manager-guide/registration-periods/).
- **A practice event** never has public results.

The settings on **Results online** cannot be changed once the competition is closed.

## Check before you close

Once the competition is closed, most pages are read-only. Check this first:

1. **Every round that should count is Published**, or at least **Confirmed**. A round that is
   still **In progress** or **Judging closed** cannot be confirmed after you close.
2. **The results are right.** Look through the final of each class: the placings, and who is
   withdrawn or disqualified.
3. **Judges' marks** on **Results online** is set the way you want it. See
   [What the public sees](#what-the-public-sees).
4. **For a federation event, the person numbers are right.** Promotion points are matched to
   couples by the person numbers on each participant. A wrong number creates a second couple.
   See [Before you close: check the data](/organizer/creating-and-getting-a-ranking/#before-you-close-check-the-data)
   and [Problems](/manager-guide/validator/).
5. **For a federation event, each class is mapped to the right Federation Class.** See
   [Competition setup](/manager-guide/competition-setup/#step-1-create-classes).

## Close the competition

{% include video.html key="manager-close-competition" %}

There are two places to do it.

**From the run sheet, at the end of the day.** When every round is confirmed and every result
is online, the run sheet in **Live** says "Every class is finished and every result is online."

1. Press **Close the competition…**.
2. The window "Close …?" lists what closing does. Press **Close the competition**.

   ![The Close Riverside Open? window: what closing does, with Cancel and Close the competition](/assets/images/post-event/close-competition.png)

If rounds are still open, the run sheet lists them under "Left before the competition can
close", each with a link to the round.

**From the overview, at any time.** The event must be **Published**.

1. On the overview, click the **Published** tag at the top. Once every class is finished, the
   overview also has a **Close the competition…** button.
2. The window "Close …?" says "The competition is over. It no longer shows in listings,
   results that are already online stay online and most pages become read-only." Press
   **Close the competition**.

Scrutineer shows "Event is now closed", and the tag now reads **Closed**.

**Rounds confirmed but not published.** On a closed event the overview has a **Publish
results** button. Press it and confirm "Are you sure?". It publishes every **Confirmed** round
in the whole event. It does not touch rounds that are not confirmed.

### What closing does

- **The event and all its competitions get the status Closed.** An event with several
  competitions is closed in one go.
- **The results stay online.** Every published round stays public. The event leaves the public
  lists, but its page and results still open for anyone with the link.
- **Most pages become read-only.** You cannot change a round's status, edit a participant,
  import a file or change **Results online**. The top of each page says "Closed. Results already
  online stay online. Most pages are read-only."
- **The judges' marks become public**, if you chose **After the competition closes**.
- **For a federation event, promotion points and class moves are worked out.** This happens
  when you close, not before. Rankings follow later, when the federation recalculates them. See
  [Results, points and rankings](/organizer/creating-and-getting-a-ranking/) for your part and
  [Promotion points](/federation/progression/#everything-happens-at-competition-close) for the
  rules.

Still possible on a closed event: opening every page, the downloads, the prints and
**Statistics**.

For a federation event, the federation's administrators and owners can now open the event too,
sign-ups and payments included. They can't change anything. See
[Open a finished event](/federation/competitions/#open-a-finished-event).

## Download the result files

The downloads are on **Registration**, on the **Import & export** tab, under **Download
results**. Each file covers the competition you have open. In an event with several
competitions, switch to each competition in turn and download its file.

![Download results on the Import & export tab, with Download .csv file and Download partial average](/assets/images/post-event/download-results.png)

Download after the last round is confirmed, so every class has its final placings. Until then
the tab says "No confirmed rounds yet. The export lists the entries without results."

| Button | What you get |
|---|---|
| **Download .csv file** | The result list: one row per participant, class by class. |
| **Download partial average** | The average mark of each participant for each part the judges score, with one decimal. Columns: **Startnr**, **Name**, **Org**, **Class**, then one column per part. See [What is in the partial average file](#what-is-in-the-partial-average-file). |

### What is in the result file

- **The top lines** start with `#` and give the competition's name, date, place and federation.
- **Each class** starts with a row that holds only the class title. Its participants follow.
  Until a class has results its rows follow the start numbers; afterwards they follow the
  placings.
- **Plac** is the place. **D** means disqualified. **C** means withdrawn without a place.
- **Sum**, the names, the clubs, the license numbers, the person IDs and the birth years have
  their own columns. So do **Show name**, **Country**, **City** and **Choreographer**.
- **Club** holds the club's short code and the last column, **Complete clubs**, its full name.
- **The file has no column for promotion points.**

The columns are separated by semicolons, and the file opens in Excel with accented letters
intact. The column names are Swedish (**Klassrubrik**, **Namn 1**, and **S** for withdrawn) when
you use Scrutineer in Swedish, and always for a DSF or SDO event. For a WSDC event the button
downloads a results file for WSDC instead.

### What is in the WSDC results file

For an event of the federation WSDC, **Download .csv file** gives a file laid out like WSDC's
event form. It is still a `.csv` file with semicolons between the columns. Its parts follow one
another, each under a line such as `=== Sheet: Info Summary ===`:

| Part | What it holds |
|---|---|
| **Info Summary** | The event's name, date and location, and the name, e-mail and phone of the event owner, the chief judge and the scoreperson. The event owner and the scoreperson are taken from the people with **Scrutineer** on the event. **Scoring Software** is Vote4Dance. |
| **WSDC Jack & Jill Contestants Recap** | One row for each WSDC division: Newcomer, Novice, Intermediate, Advanced, All-Stars, Champions, Masters, Juniors and Sophisticated. It gives the number of leaders and followers, the total, whether there were prelims, quarters and semis, and the number of couples in the final. |
| **Judges** | The names of the judges, without the chief judge. |
| **Competitions / Divisions Offered (In addition to WSDC J&J)** | The titles of the classes that belong to no WSDC division. |
| One part for each division | The couples of the final, by place: **Place**, the leader's and the follower's first name, last name and **WSDC ID**, and **Leader Points** and **Follower Points**. |
| **Competitors List** | The name of every leader and follower. |
| **Dual / Multiple Roles List** | The dancers who danced both as leader and as follower. |

A class counts for a division when its **Class title** contains the division's name, for example
"Novice Jack & Jill". The **WSDC ID** is the dancer's person ID on the participant.

### What is in the partial average file

**Download partial average** is for rounds where the judges score each participant in parts.

- **One row for each round a participant danced**, when the round has something to average. A
  participant who danced three such rounds has three rows. The file has no column that names the
  round.
- **One column for each part**, with the average of the judges' scores for that part, to one
  decimal. A part a judge left empty or scored 0 is left out of that average.
- **Other judging types can add columns of their own.** A round with full judging has the
  average of the judges' marks in a column named **Default**, and a round judged by placement can
  add a column named **Slider**. A row has an empty cell in a column its round does not use.
- **Only the ordinary judges of the class's panel are counted.** A chief judge is not, and
  neither is a judge who sits only on a panel set on the round itself.
- **Name** holds the dancers' names with " & " between them, **Org** the club and **Class** the
  class title.

The columns are separated by semicolons. The decimal sign follows your browser's language: a
comma where numbers are written with a decimal comma, a point elsewhere. While no participant is
in any round, there is nothing to download and the button gives an error.

For placements 1 to 6 per club, open **Statistics**, the **Medals** tab, and press
**Export CSV**. Until the competition is closed the tab says "Results are provisional". See
[Statistics](/manager-guide/statistics/).

## Print results and diplomas

From a round:

1. Open the round, normally the final: in **Live**, from the **Classes** tab, or in **Setup**,
   from **Classes**.
2. In **Live**, open the round's **⋯** menu and choose **Print**. In **Setup**, open the
   **Print** menu in the round's toolbar.
3. Choose **Results** or **Diplomas**. The print page opens in a new tab.

When every class is finished, the overview has buttons for the result sheets and the diplomas
of the finals too.

| Print | What is on it | Options |
|---|---|---|
| **Results** | The event, the class, the round's result and the judges of the panel. Set the options in the bar at the top, then print. The bar itself is not printed. | **Paper** (landscape or portrait) and **Show how many judges agreed (majority)**. |
| **Diplomas** | A PDF with one page per dancer, or per couple or team. From a final: every dancer in the final. From an earlier round: the dancers who were not sent on to another round. The round has to be confirmed. | **Edit design** opens the event's **Diplomas** page. See [Customizing diplomas](/manager-guide/diploma-customization/). |

For the other prints, such as start numbers, heat lists, judging sheets and the schedule, see
[What you can print](/manager-guide/event-setup/#what-you-can-print).

## Correct a result

A result is corrected in its round, on the round page in **Live**. That is only possible while
the event is **Hidden** or **Published**.

### Before you close

1. Open the round in **Live**, open its **⋯** menu and choose **Re-open round** ("To correct
   marks or the cut").
2. The window shows what re-opening does to this round: a published result is taken offline,
   and promotion points in the class are worked out again. Choose where the round goes back to:
   **Judging closed — keep the marks, decide the cut again**, or **In progress — judges can
   mark and submit again**. If the round already sent participants on, choose whether to take
   them back out of the next round.
3. Make the correction on the round page.
4. Confirm the round, then press **Publish results…**. Confirming sends the round's
   participants on to the next round again. If the wrong participants went through before, see
   [Wrong participants in the round](/manager-guide/live-operations/#wrong-teams-in-round).

To take a result offline without re-opening the round, choose **Take results offline…** in the
round's **⋯** menu. "The results disappear from the public results page. The round stays
confirmed."

### After you have closed

Open the event again first. The public cannot see the event or its results while it is
**Hidden**, so do this in one sitting.

1. On the overview, click the **Closed** tag, choose **Make hidden** and confirm.
2. Correct the round as described under [Before you close](#before-you-close).
3. Press **Publish event…** and **Publish**. The event is **Published** again.
4. Close the competition again. For a federation event, promotion points are worked out again.
   It is safe to repeat.

Do not leave a finished federation event **Hidden**. A hidden event does not count towards the
federation's rankings. See [Rankings and rules](/federation/competitions/#rankings-and-rules).

### Change a judge's mark

Scrutineer cannot change a mark. Only the judge can, in the Judging app. You open the judge's
sheet again:

1. If the round is confirmed, re-open it first to **Judging closed**, as under
   [Before you close](#before-you-close). "A judge's marks cannot be unlocked once the round is
   confirmed."
2. On the round page, press **Re-open for judging…**. Under "What needs fixing?", choose
   **One judge's marks**, pick the judge, and press **Unlock marks**. The judge's sheet opens
   again on their device, and the round goes back to **In progress** until they submit;
   everyone else's marks stay.
3. The judge changes the mark and submits.
4. Close judging, confirm the round and publish the results as before.

To take away all the marks of a round instead, see
[Wrong judging type on a round in progress](/manager-guide/live-operations/#wrong-judging-type-on-a-round-in-progress).

### What a correction affects

- **The public result** changes when you publish the round again.
- **Later rounds** can change. When you confirm the round again, its participants are sent on
  again. See [Wrong participants in the round](/manager-guide/live-operations/#wrong-teams-in-round).
- **The result file and the prints** show the new result the next time you download or print.
  Send the new file to whoever got the old one.
- **Promotion points** are taken back when a round is re-opened, and worked out again when you
  confirm the round again. See
  [Where a value comes from](/federation/progression/#where-a-value-comes-from).
- **A couple's class, its points balance and the rankings** are the federation's. Tell the
  federation what you changed.

### Promotion points of one participant

Promotion points are worked out from the results. So:

- **If the result is wrong,** correct the round. The points follow.
- **If the result is right but the points should be different,** ask the federation. A federation
  administrator can set the points of one result, and that number stays. See
  [Correct a result's points](/federation/class-point-limits/#correct-a-results-points).

Scrutineer also has a field for it. Open **Participants** and click the participant. Under
**Promotion points** it says "Points earned at this competition. Computed when the final is
confirmed; edit to override." You can save it while the event is **Hidden** or **Published**,
not while it is **Closed**. Know what happens to the number you type:

- **A participant who danced in the class's rounds** gets the worked-out points back the next
  time they are worked out: when a round of the class is confirmed, and when the competition is
  closed.
- **A participant whose result came from an imported file** keeps the number you typed.

The same editor has **Placement** and **Sum**. They come from the confirmed rounds, so correct
the round instead.

To check the points, look at the list on **Participants**. It has a **Points** column in every
class where a participant has points. A value such as `22 + 6` means 22 points brought into the
class and 6 earned here. A participant whose result takes it up a class has a green arrow. Point
at the arrow to see the class it moves to.

If you import results from a file, its **Points** column (**UP** in a Swedish file) means the
points earned at this competition, not the couple's total. For the one exception, see
[Where a value comes from](/federation/progression/#where-a-value-comes-from).

## What stays available afterwards

- **Nothing is deleted when you close.** Classes, participants, rounds, marks and results stay,
  and you can open the event in Scrutineer at any time.
- **Hiding the event.** **Make hidden** on the **Closed** tag takes a closed event out of
  public view. It also makes the event editable again.
- **Deleting the event.** **Delete event…** on **Event details** removes the event for good,
  with its classes, participants, rounds and results. It is greyed out on a closed event.
  Scrutineer refuses while the event has more than one competition, when judges have marked any
  of its rounds, and when it has paid shop orders. See [Can I delete an event?](/manager-guide/event-setup/#can-i-delete-an-event)
- **Archiving.** Only Vote4Dance's administrators can archive an event. An archived event is
  read-only: the overview says "This event is archived and read-only."

## Troubleshooting

| What you see | What it means | What to do |
|---|---|---|
| The top of the page says "Closed. Results already online stay online. Most pages are read-only." and buttons are greyed out. | The event is **Closed**. | Open the event again. See [After you have closed](#after-you-have-closed). |
| The overview has no way to close the competition. | The event is not **Published**: closing follows publishing. | Publish the event first, or check that it is not closed already. |
| You pressed **Publish results** on the overview, but a round is still not published. | The button only publishes rounds that are **Confirmed**. | Open the event again, confirm the round and publish it. See [After you have closed](#after-you-have-closed). |
| Saving a participant fails with "The federation has corrected this result's points. It has to remove the correction before they can change." | The federation has set these points itself. | Ask the federation. See [Correct a result's points](/federation/class-point-limits/#correct-a-results-points). |
| The result file has Swedish column names. | You use Scrutineer in Swedish, or the event belongs to DSF or SDO. | Switch to another language and download again. A DSF or SDO file is always Swedish. |
| **Medals** says "Results are provisional". | The competition is not closed yet. | Close the competition. |
| **Reset results** is greyed out: "Results can't be reset once the competition has been made public." | It is for test data, before a real event. | Nothing. Do not use it after a real event. See [Data transfer](/manager-guide/entries-and-participants/#data-transfer). |
| The overview says the event is archived. | The event is archived and read-only. | Scrutineer cannot change it. See [Getting help](/getting-help/). |
| The federation sees no points, or a couple's points are on a second couple. | The competition is not closed, or a person number is wrong. | See [Common problems](/organizer/creating-and-getting-a-ranking/#common-problems). |
