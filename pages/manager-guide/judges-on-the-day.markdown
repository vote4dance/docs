---
layout: page
title: Judges on the day
description: What to do during the competition when a judge is ill, delayed or can't judge a class, and how to separate tied positions.
permalink: /manager-guide/judges-on-the-day/
parent: Classes, rounds and judges
nav_order: 6
help:
  manager.comp.judges.absent: a-judge-who-cant-come
  manager.comp.judges.cantJudgeClass: a-judge-who-cant-judge-one-class
  manager.comp.judges.scoresIn: a-judge-leaves-while-a-round-is-being-judged
---

# Judges on the day

For the organizer or scrutineer at the desk while the competition runs. This page covers a judge who is ill, delayed or has to leave, a judge who can't judge one class, replacing a judge who has already given marks, and separating competitors who share a position.

Replacing a judge is done on **Judges** in **Setup**, on the **Judges** page in **Live**, or on the **Judges** tab of the Supervisor app; ties are separated on the round. A judge who has forgotten their PIN gets a new one with [Reset PIN](/manager-guide/judges/#pin).

The **Judges** page in **Live** is made for the day: who is signed in, each judge's next round, rest and waiting time, and **Next rounds** with who judges and who rests. Open it by typing "judges" in the search at the top and choosing **Live judges**. The **⋮** menu on a judge's row has **Judge absent**, **Replace for the rest of the day**, **Reset PIN** and **Remove from this competition**, and **Swap who rests** in **Next rounds** lets a resting judge take a seat.

![The Judges page in Live with the Next rounds list and each judge's sign-in and next round](/assets/images/judges/live-judges.png)

## A judge who can't come

When a judge is ill, delayed or has to leave, click the **Judge absent** button on the judge's row on the **Judging panels** tab, or choose **Judge absent** in the judge's menu in **Live**. The dialog asks how long the judge is away:

**A time window**, for a judge who is away for a while:

1. Set **Absent from**. It starts at the current time, or at the first round if the event hasn't started yet.
2. Set **Back at**, or leave it empty for the **Rest of the event**. Add a **Reason** if you like.
3. The dialog lists each of the judge's seats in rounds from then on and who would take it under **Goes to**: the best free judge for the same seat. "nobody is free" means you'll have to find someone yourself.
4. Choose **Save and preview replacements**. The time away is saved to the judge's needs, and the replacements are shown as a [preview](/manager-guide/judge-panels/#letting-vote4dance-suggest-seats) to apply or discard.

![Replacing a judge who can't come](/assets/images/judges/judge-absent.png)

A panel that already has scores keeps the judge; the dialog lists those panels. It also lists panels whose rounds have no time yet, since Vote4Dance can't tell whether they fall in the time away; check those yourself.

**This round on**, for a judge who has to stop from a certain round (the choice the dialog starts on in **Live**):

1. Choose the round under **From round**.
2. Under **Replaced by**, choose who takes over, or **Nobody**. Add a **Reason** if you like.
3. The dialog says how many rounds get a panel without the judge, in this class and in the event's other competitions.
4. Choose **Hand over from this round**.

Rounds with scores in and rounds already closed are left as they are, and the panels you have set up are not changed: the rounds get a panel of their own, as with [a judge who can't judge one class](#a-judge-who-cant-judge-one-class).

## A judge who can't judge one class

{% include video.html key="manager-swap-judge" %}

Sometimes a judge can still judge, just not one class, for example because their own student dances in it. You can swap the judge out of that class's rounds and leave everything else as it is:

1. On the **Judging panels** tab, click the **Can't judge a class…** button on the judge's row, the circle with a line through it next to **Judge absent**. If the problems list already says the judge **Must not judge** a class in a round still to come, you can also click **Swap out…** on that problem; the judge and the class are then filled in for you.
2. Choose the **Class**. Only classes where the judge has rounds still to come are listed.
3. Under **Replaced by**, the judge Vote4Dance suggests is chosen and marked **Suggested**, picked by the same rules as **Judge absent**. Choose someone else, or **Nobody** to just take the judge off. Add a **Reason** if you like.
4. The table lists the class's rounds the judge sits in, with the time, the panel judging it now and the panel that will judge it. A round that already has scores, or is closed, keeps the judge and shows **Scores in, stays as it is**.
5. Leave **Add … to … classes not to judge** ticked so that **Suggest** never seats the judge in this class again and the problems list warns if they end up there. When you start from a **Must not judge** problem the box is unticked, because that need is already set.
6. Choose **Swap in … rounds**. A message confirms who now judges the class's rounds.

When every round of the class already has scores or is closed, nothing can be swapped. The button then reads **Add to classes not to judge** and only saves that need, so the judge isn't seated in the class again.

![Swapping a judge out of one class](/assets/images/judges/cant-judge-class.png)

Your panels are not changed. Each panel the judge sits on in those rounds gets a copy named after it with **(substitute)** at the end, with the replacement in the judge's seat, and the class's rounds are given that copy as their own panel. Other classes that use the same panel, and the judge's rounds in other classes and competitions, keep the judge. On the [Classes](/manager-guide/judge-panels/#classes) tab the rounds are then tagged **Own panel**. To undo it for a round that has no scores yet, choose **Class panel** for it again.

The Supervisor app does not have this button. There, add the replacement to a new panel yourself and give the class's rounds that panel in the **Rounds** column of the **Classes** tab.

## A judge leaves while a round is being judged

If a judge has to leave before the round is closed, you can give the seat to another judge, also when scores are in. The scores of the judges who stay are kept:

1. Open the **Judges** page in **Live** and find the round in **Next rounds**. If the new judge is not at the event yet, press **Add judges** first.
2. Press **Swap who rests** on the round's row.
3. Under **Judge who rests instead**, choose the judge who leaves. Under **Resting judge who takes the seat**, choose the new one.
4. Press **Swap**.
5. If the judge who leaves has scores in the round, **Remove the leaving judge's marks?** opens, with how many they are. Choose **Remove marks and change** to go on. The marks can't be restored.

The new judge gets the round on their tablet and marks all of it. The swap also works in a round you have set back to open.

If nobody can take over, close the round without the judge's marks instead:

1. Under the round in **Next rounds**, press **Close without their marks…**. The round opens and asks whether to close without the judge, with their name.
2. Confirm. The round closes with the marks of the judges who have submitted, and you go on from there as usual.

![Swap who rests on a round that already has scores, and Close without their marks under it](/assets/images/judges/scores-in-close-round.png)

Then choose **Judge absent** in the judge's **⋮** menu to give their coming rounds to someone else.

The line under the round can also say why its judges can't be swapped:

- **Scores are in, so the judges can't change.** Another round with scores on the same panel is already closed or confirmed. Close the round without the judge's marks.
- **Part of this round has scores.** Some dances or battles are judged and some are not. Choose **Judge absent** to give the rest of the round to another judge.
- **This panel has scores from another round.** The round itself has no scores yet. Choose **Judge absent** to take the judge off it: the round then gets a panel of its own.

If a swap can't be made, a message says **Nothing was changed**, names the round and has the same button. **Replace for the rest of the day** and **Remove from this competition** name the rounds the judge has to stay on in the same way.

## Replacing a judge who has already given marks

Once a round of the class has started, the class's own **Judging panel** is greyed out, and a panel with scores keeps its seats. What you can still change is the panel of each round, in the **Rounds** column of the **Classes** tab; see [Round override](/manager-guide/judge-panels/#round-override). When the change means that a judge who has already given marks leaves the round, Vote4Dance asks first:

1. On the **Classes** tab, choose the new panel for the round in the **Rounds** column. It must be another panel than the one the round has now, with the replacement seated on it; add one with **New panel** on the **Judging panels** tab if you need to.
2. **Remove the leaving judge's marks?** opens. It names the judge and how many marks they have in the round.

   ![Asked whether to remove the leaving judge's marks](/assets/images/judges/remove-leaving-marks.png)

3. Choose **Remove marks and change** to remove that judge's marks and change the panel. The marks can't be restored. The other judges' marks stay, and the round's result is worked out again without the removed marks. **Cancel** keeps the panel and the marks as they are.

A judge who sits on both the old and the new panel stays in the round and keeps their marks. Rounds of the class that have not been judged yet change the same way, without the question.

## Separating tied positions

When a closed round has competitors sharing a position, the toolbar of the round's page in **Setup** (under **Classes**, open the class and then the round) offers ways to separate them. Each one adds a round under the main round, and the placements it decides come back to the main round with a letter showing how they were decided.

| Button | When it is shown | What happens | Letter |
|---|---|---|---|
| **Redance** | On a closed main round | The tied competitors dance again in a new round, judged by placement. | **R** |
| **Side skating** | On a closed round without sub-rounds, except partial-input rounds | Compares the judges' marks for the competitors that share a position, without anyone dancing again. | **S** |
| **Chief judge** | On a closed round whose panel has a **Chief judge (in)** or **Chief judge (out)** | The chief judge's marks from the round decide the order. Nobody dances or judges again. | **CJ** |
| **Paper redance** | On a closed partial-input round whose panel has no chief judge | All judges rank the tied competitors again on paper, without anyone dancing again. | **PR** |

**Redance**, **Chief judge** and **Paper redance** are greyed out while no position is shared, and **Side skating** while no position can be side-skated. The letter appears as a badge next to the placement in the round's results; hover over it to see how the placement was decided, for example "Placement assigned through chief judge".

### Chief judge

1. Open the closed round and click **Chief judge**.
2. Choose the tied position under **Select the position to separate:** and click **OK**. To separate another tied position, click **Chief judge** again.
3. A round named **Chief judge** appears under the round. It holds the tied competitors with the marks the chief judge already gave them in the round, and it is ranked straight away.

The competitor the chief judge marked higher gets the better placement:

| Round judged with | Ranked first |
|---|---|
| Callback marks (Yes / Alt 1 / Alt 2 / Alt 3) | Yes, then Alt 1, Alt 2 and Alt 3; a competitor without a mark comes last |
| Scores (sliders) | The higher score |
| One-to-five | 1 before 2, and so on to 5 |
| Placement | 1st before 2nd, and so on |

Competitors the chief judge marked the same stay tied. When the panel has more than one chief judge, their orders are combined by majority.

Which chief judge type to use depends on the rules:

- **Chief judge (in)** marks like the other judges and counts in the result. Use it when the head judge sits on the panel, as in DSF West Coast Swing, where the head judge breaks ties in prelims.
- **Chief judge (out)** does not count in the result; only their marks break ties. Use it when the chief judge sits outside the panel, as in WSDC Jack & Jill, where the chief judge gives every competitor a raw score in prelims. See [Jack & Jill](/jack-n-jill/#5-judges-and-run-time-execution).
- Where the rules settle a tie by dancing again, as in Norwegian (ND) semifinals, use **Redance** instead.

**To redo a chief judge decision**, open the **Chief judge** round. If it is **Closed**, re-open it on its round page in **Live** and set it back to **Not started**. Then, on its page in **Setup**, choose **Take all entries out…** and **Delete this round**, and click **Chief judge** on the main round again. A tie separated before the fix in the [2026-10-03 release](/release-notes/2026-10/#2026-10-03) keeps the order it got then, which could rank the chief judge's lower mark first, so redo those.

## Troubleshooting

| Message | Cause | What to do |
|---|---|---|
| "Cannot change panel with results" | The change would take a judge who has given marks out of a round. | Change the round's panel on the **Classes** tab, where you are asked about the marks first; see [Replacing a judge who has already given marks](#replacing-a-judge-who-has-already-given-marks). |
| "A panel already has scores, so its seats can't change." | The panel has marks. | Give the remaining rounds their own panel on the **Classes** tab. |
| "Assign a judging panel to this class or round before starting judging." | The class has no panel and the round no override. | Choose a panel on the [Classes](/manager-guide/judge-panels/#classes) tab. |

## Related pages

- [Judge panels](/manager-guide/judge-panels/): the panels, judge needs and when panels lock
- [Judges](/manager-guide/judges/#judge-types): what **Chief judge (in)** and **Chief judge (out)** mean
- [Live operations](/manager-guide/live-operations/): starting rounds on the day
