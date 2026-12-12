---
layout: page
title: Competition setup
description: "Set up a competition in Manager in four steps: create classes, build rounds, add participants with start numbers, and check the setup."
permalink: /manager-guide/competition-setup/
parent: Classes, rounds and judges
nav_order: 1
help:
  manager.event.competitions: ""
  manager.comp.classes: step-1-create-classes
  manager.comp.classes.round: step-2-build-rounds-from-classes
  manager.comp.classes.round.second-chance: a-second-chance-in-the-first-round
  manager.comp.classes.heats-not-needed: heats-not-needed
  manager.comp.classes.plan-rounds: plan-the-rounds-of-many-classes-at-once
  manager.comp.classes.plan-blocks: choose-what-goes-in-each-of-your-blocks
  manager.comp.teams: step-3-add-participants
  manager.comp.teams.participants-verify: verify-entries
  manager.comp.data: data-transfer
---

# Competition setup

This page is for the organizer who sets up a competition in Manager. When you have done the four steps, every class has its rounds, the participants are in their classes with start numbers, and the setup is checked.

Do the steps in order: classes, then rounds, then participants, then the check. Judges and panels have their own page, [Judges](/manager-guide/judges/).

## Before you start

- You can sign in, open **Manager** and select your event.
- The event's basics are done: name, date, venue and visibility. If not, do [Event setup](/manager-guide/event-setup/) first.
- You know your federation's rules for the competition: which classes it has and who needs a license.
- At least one more person can manage the event, as a backup.

## Where the work is done

Manager's sidebar is grouped the way the work is:

| Group | Contains |
|---|---|
| **Event overview** | The event's start page, and **Problems** (the automatic checks of your setup) while any check fails. See [Problems](/manager-guide/validator/). |
| **Event** | Competitions, Floor, Users, Screens & devices, Café, Schedule |
| **Competition** | Registration, Classes, Participants, Judges, Check-in, Statistics |
| **Audience** | Notifications, Sponsors, Live results, Shop |

All four steps are done in the **Competition** group. Rounds have no sidebar item of their own: you find them inside their class, on `Competition → Classes`.

An event can hold several competitions. They are listed on `Event → Competitions`, and each one has its own classes, rounds and participants. When the event has several, choose the competition in the tabs at the top of the page before you start.

## Step 1: Create classes

A class is what participants enter. Create every class of the competition before you build rounds.

1. Go to `Competition → Classes`.
2. While the competition has no classes, the page offers two ways to start:
   - **Create classes** opens **Create classes from federation**, which lists your federation's classes by division and discipline. Tick the classes you want. Ticking a division or a discipline ticks every class in it. Then click **Create selected classes**. Each class gets the federation's name and code, and is linked to that Federation Class.
   - **Go to import**, under **Import from file**, opens [Data transfer](#data-transfer). A file of participants creates their classes too.
3. To add one more class later, click **Add class**, fill in the fields below and click **Save changes**.

To change a class, click the pencil next to its name.

In Scrutineer (Beta), the new version of the Manager app, a new event's overview asks
**What will dancers compete in?** in its **Classes** step: **Federation classes** opens the same
list of your federation's classes, **Jack & Jill** adds a Jack & Jill (see
[Jack'n'Jill](/jack-n-jill/#in-scrutineer-beta-add-a-jack--jill)), and **My own classes, or a
file** lets you add a class by hand or import a file. You can mix them.

A class has these fields:

| Field | What it means |
|---|---|
| **Division** | The federation's division the class belongs to. |
| **Discipline** | The dance discipline within that division. |
| **Single class** or **Jack & Jill** | Shown only when you add a class. **Jack & Jill** creates three classes in one go: one for leaders, one for followers and one for the final. See [Jack'n'Jill](/jack-n-jill/). |
| **Federation Class** | The federation's class this maps to. It carries the age and level rules, so you do not enter ages on the class yourself. |
| **Class title** | The name people read: on the public page, in registration and on printouts. |
| **Class short letter** | The short form used where space is tight, such as on screens and lists. |
| **Class role** | Only for leader/follower classes: `Leader` or `Follower`. Each such class needs exactly one partner class, and **Problems** checks that. |

Buttons at the bottom of the dialog change how classes belong together:

- **Group** shows **Group under**, where you pick the class this one belongs under, and **Class role**.
- **Merge class** shows **Merge with**, where you pick the class to join this one with, then **Save**. It is refused while the other class has rounds. See [Join classes with few entries](#join-classes-with-few-entries).
- **Separate classes** splits a joined class again. It shows on a joined class, and on a class joined the old way, whose short letter contains `/`, such as `BJITT/BVITT`.
- **Delete** removes the class. It is refused while the class has participants or rounds, or is part of a registration period.

If the class's short letter is one of the federation's class codes, such as `BJITT`, the class is linked to that **Federation Class** by itself when you save it, and its division, discipline and category are filled in from the federation. This also works for older codes the federation still lists, and for each class when you split a merged class such as `BJITT/BVITT`. If two of the federation's classes share the code, set the **Discipline** first so the right one is picked. A Federation Class you chose yourself is never changed.

Good to know:

- Keep the class title easy to read. It is what dancers see when they register, and it is on the printouts.
- In a competition that follows a federation's rules, use the federation's names.
- Pick the Federation Class with care. The rules follow from it.

### When you change the event's federation

Each class is linked to a **Federation Class** of the event's federation. When you change the federation, the classes move with it, so their age and level rules and their promotion points come from the new federation.

1. Open **Event details** and choose the new federation in **Federation**.
2. Click **Save changes**.
3. Open **Classes** and check them:
   - A class whose short letter is one of the new federation's class codes, such as `BJITT`, is now linked to that **Federation Class**. Its division, discipline and category come from the new federation.
   - Any other class that was linked to the old federation loses its **Federation Class**, **Division**, **Discipline** and category. Click **Edit class** and choose the new federation's ones.
   - A class that was not linked to a Federation Class is left as it is.

Changing back to the federation you had before puts the classes back as they were before the last change, also a Federation Class you had chosen yourself. A class you edited after the change keeps your edit.

Promotion points already given in the competition are calculated again for the new links. If the event has rounds, **Save changes** may also ask about their judging types: see [Rounds that show "Judging type not active"](#rounds-that-show-judging-type-not-active).

### Join classes with few entries

When few have registered in a class, it can dance together with another class, usually one in the same discipline. Open the class, press **Merge class**, pick the other class in **Merge with**, and press **Save**.

What the join does:

- **A new class dances.** The two classes become one class, named after both, such as `STPCS/STPCGS`. It has every participant of both, and the rounds the first class had. Rounds, heats, judging, results and diplomas belong to it. The classes you joined are no longer listed under **Classes** or in the results; a link to one of them opens the joined class.
- **The classes you joined stay.** They keep their names and their registrations, and registration still shows them. Someone who registers in one of them after the join is put straight into the joined class.
- **Each participant counts in their own class.** Promotion points, rankings and the age group go to the class they registered in. The placement and the number of starters are those of the whole joined class, so a participant from another age group is placed with everyone but keeps their own age group's points and ranking. A join never moves anyone up on its own.
- **A participant you add by hand** to a joined class needs an **Original class**: pick the class they belong to. Only the classes joined into it are offered. Once a participant has results in a round, their **Original class** can no longer be changed.
- **The joined class takes over** what belongs to its classes: a sponsor of one of them shows on the joined class, the diplomas use the joined class's template or else the first class's, and a judge who must avoid one of the classes is kept out of its rounds.

A join is refused when:

- the same couple, or the same dancer, is registered in both classes. The message names them; withdraw one of the entries first.
- a class is part of a group or a Jack & Jill, or is linked to a WDSF competition, or the competition follows WSDC rules.
- the class is already joined into another class. Join with the joined class instead. A joined class can take more classes.
- judges have given marks in the first class's rounds. Join classes before their first round is judged: a judged class's heats hold only its own participants, and the join could not be undone.

To undo a join, open the joined class and press **Separate classes**. Each participant goes back to their own class, also those added after the join, and the rounds go back to the first class. It is refused while participants are in the rounds: take them out first.

In Scrutineer (Beta), the new version of the Manager, you join from the class's dialog under **Join with another class**, with **Join classes**, and split under **Split a joined class**, with **Split into separate classes**. A joined class there lists its classes under **Classes joined into this one**, each with its own edit button.

In the phone app, joined classes show this way from its next release. Classes joined before this change, by name with `/`, work as they did.

## Step 2: Build rounds from classes

Every class needs its rounds, for example a semifinal and a final. The **Round guide** creates all rounds of a class in one go, from your federation's rules for the Federation Class and the number of participants. Use it for every class.

1. Go to `Competition → Classes` and click the class. Its rounds open under it.
2. Click **Round guide**.
3. Check **Division**, **Discipline** and **Federation Class**. They are filled in from the class. The **Federation** is the competition's own and cannot be changed in the Round guide. To plan from another federation's classes, change the federation in the event's details first.
4. Pick the **Schedule item** the rounds go on, and the **Floor**. See [Schedule and conflicts](/manager-guide/schedule/) for schedule items.
5. Enter the **Number of Participants**. If the class already has participants, their number is filled in. If not, enter the number you expect.
6. Click **Preview** to see the rounds you will get: for each round its name, how many participants dance in it, its judging type, its heats and how many go on. A point summary from the federation's rules is marked **Unscheduled · calculated after the final**.

   ![The Round guide preview with a semifinal, a final and a point summary](/assets/images/round-guide/round-guide-point-summary.png)

7. Click **Create rounds**. The rounds are placed on the schedule item you picked. The point summary is placed last in the class, in the unscheduled block, so it takes no floor time.

   ![The created rounds, with the semifinal and final on the schedule](/assets/images/round-guide/round-guide-created.png)

**Setup** is only for a federation that has more than one round setup for the class. Otherwise leave it empty.

A class with three rounds can look like this:

```
Class: Junior Solo - Contemporary
	Quarterfinal: 24 go on
	Semifinal: 12 go on
	Final: nobody goes on
```

The Round guide also fills in each round's **Round for those that qualify** and **Round for non-qualified participants** (the next round, a B-final or a second chance), so the class is ready to advance as soon as results are in. If the rounds are created but some of these links could not be set, the Round guide says so, and you set those under **Qualified participants** when the round is closed. See [Check where the round sends its participants](/manager-guide/live-operations/#check-where-the-round-sends-its-participants).

For battle disciplines, the Round guide creates the whole structure: the placing round, the bracket layers and the B-final. See [Battle bracket](/battle-bracket/) for the seeding steps that follow.

In Scrutineer (Beta), the new version of the Manager app, the button is **Create rounds**, or **Create rounds again…** when the class already has rounds.

### A second chance in the first round

Some federations' setups add a second chance to the first round, for example **Extrachans** under **Setup**. The dancers who don't go straight through dance it, and the best of them join the next round. The Round guide shares the next round's places between the two: when the next round has 12 places and the second chance sends 2 on, the first round sends 10 straight through, and the other 10 dance the second chance and are placed from 11th.

In the preview, the second chance is listed under the first round's name, and **Go through** shows how many the first round sends straight through.

![The Round guide preview: the quarterfinal with Extrachans sends 10 straight through to a semifinal of 12](/assets/images/round-guide/round-guide-second-chance.png)

If your federation's setup doesn't say how many the second chance sends on, the Round guide says so under the round: "No number through is set for the second chance…". The first round then sends the next round's full number straight through, and the second chance sends nobody on. After you click **Create rounds**, open the second chance round and set **How many go through**, then lower the first round's own **How many go through** by the same number, so the two together fill the next round.

![The Round guide warning that no number through is set for the second chance Extrachans](/assets/images/round-guide/round-guide-second-chance-missing.png)

### Run the Round guide again

The Round guide replaces the rounds the class already has. So you can run it again when the number of participants has changed, for example after registration closes.

It works until participants have been put in one of the class's rounds. After that it answers "Cannot create rounds from guide if participants are already present". Then change the rounds one at a time: see [Adding rounds by hand](/manager-guide/rounds-by-hand/).

### Plan the rounds of many classes at once

In Scrutineer (Beta), **Plan rounds…** on the **Classes** page creates the rounds of many classes in one go, the same rounds the Round guide would give each class. It has two steps: **Rounds**, where you check each class's plan, and **Arrange the day**, where the rounds are put in the blocks of your schedule.

1. On the **Classes** page, click **Plan rounds…**.
2. Check the **Planned for** number of each class. It starts from the class's entries. When nobody has signed up yet, enter how many you expect. The class is ticked as soon as you enter a number.
3. Click **Next: arrange the day →** to place the rounds in your blocks, or **Create without arranging** to create them now and place them later on the **Schedule** page.

#### Plan a class again

A class keeps its rounds until you create them again. As long as no dancers are in its rounds, you can open **Plan rounds…** again and replace them, for example when you expect more dancers than you planned for.

The class shows **Has rounds**, and **Planned for** shows the number you created its rounds for. Tick the class, change the number if you like, and create its rounds again. The tag then reads **Has rounds — will be replaced**.

![Two classes with rounds: one opens on the number it was planned for, the other on 0 with a hint](/assets/images/plan-rounds/plan-again.png)

To start over with every class at once, click **Plan all again** above the list. It ticks every class whose rounds can be replaced. **Select all** at the top of the list leaves these classes out, so you don't replace rounds by accident. When you create the rounds, you are asked to confirm, with the names of the classes whose rounds are replaced. A class whose rounds already have dancers is never ticked.

![Plan all again above the list, and how many classes have no number to plan for](/assets/images/plan-rounds/plan-all-again.png)

The number is remembered on the computer you created the rounds on. On another computer, **Planned for** shows 0 until people sign up, with the hint "Enter how many to plan for to create its rounds again". Enter the number, and the class is ticked.

#### Choose what goes in each of your blocks

In **Arrange the day**, **Your blocks** lists the blocks already on your schedule. Each block takes the classes whose dance and category its name mentions, marked **Read from the name**. A block named "Hip Hop Solo Rising Talent" takes every Hip Hop solo class, so when another block is named "Hip Hop Solo Ultimate Talent", both take the same classes. They show **Shared with** and the other block's name, and the classes are split between them in order.

![Two blocks that both take every Hip Hop solo class](/assets/images/plan-rounds/blocks-shared.png)

To choose the classes yourself:

1. Click **Change** next to the block.
2. Under **Also these classes**, pick the classes that go in this block. When a class you pick already belongs to a dance ticked under **Dances**, that dance and its categories are unticked, so the block takes only the classes you pick. A note under the field says so. Tick the dance again if the block should take every class of it as well.

   ![A block that takes only the three classes picked by name](/assets/images/plan-rounds/block-picked-classes.png)

3. Click **Done**. The block is marked **Chosen by you** and lists the classes it takes.

   ![The Rising Talent block takes its three classes, and the Ultimate Talent block takes the rest](/assets/images/plan-rounds/blocks-picked.png)

A class you pick for a block goes only to that block. The other blocks keep the classes nobody picked.

If a block you chose still shares classes because a dance is ticked as well as the classes you picked, click **Take only the classes picked by name** under its warning. The dance is unticked, and the block keeps only the classes you picked.

![A block with a dance and picked classes, and the link that keeps only the picked classes](/assets/images/plan-rounds/blocks-take-only-picked.png)

**Go back to reading the names** above the blocks undoes every choice, and each block takes what its name says again.

Your choices are used when you click **Arrange the day**. **Create without arranging** does not use them: it puts all the rounds in one block. So when you have chosen what goes in a block, it asks **Create without your block choices?** first. Click **Cancel** and then **Arrange the day** to place the rounds in the blocks you chose.

![The question Create without your block choices?, with Cancel and Create without arranging](/assets/images/plan-rounds/create-without-arranging-asks.png)

### Rounds that show "Judging type not active"

A round's judging type belongs to a federation. A round whose judging type belongs to another federation than the competition's shows **Judging type not active** in red, and its settings cannot be saved until you choose another judging type. It still judges and calculates. This happens when the competition's federation was changed after its rounds were made.

In Scrutineer (Beta), the **Classes** page then says how many rounds this is, with a button to switch them:

![The Classes page saying that 8 rounds use judging types of another federation](/assets/images/judging-switch/classes-notice.jpg)

1. Click **Switch judging types…**. The list shows each judging type the rounds use now, what it becomes, and how many rounds it is. Each round gets the competition's judging of the same kind that its class's division can use, the one with the same name when there are several.

   ![The list of judging types before and after the switch](/assets/images/judging-switch/switch-dialog.jpg)

2. Click **Switch** with the number of rounds. The notice goes away when no round is left to switch.

Some rounds are not switched:

- A round that judges have already marked keeps its judging type, so the marks stay as they were given.
- A judging type the competition has nothing of the same kind for shows **No match: choose one in the round's settings**. Open the round and choose a **Judging type** yourself.

When you change the federation in the event's details, **Save changes** asks the same question before it saves. **Switch** is chosen for you; **Keep them as they are** leaves the rounds for later.

### Heats not needed

When fewer participants come than the rounds were created for, for example after withdrawals, a round can be left with more heats than it needs, and each heat with only a few dancers on the floor. Scrutineer (Beta) points this out for you, from the federation's max on the floor for the class.

On **Classes**, the class gets an orange tag, such as **1 heat not needed**. Hold the pointer over it to see each round with the heats it needs, for example "Semifinal: 2 heats for 14 entries (now 3)". The same classes are listed on [**Problems**](/manager-guide/validator/#heats-not-needed) under **1 class has more heats than it needs**.

![A class on Classes with the tag "1 heat not needed" and the rounds it lists](/assets/images/heats-not-needed/heats-tag.png)

To fix it:

1. Click the tag on the class, or **Set the rules' heats…** on **Problems** to fix every class at once.
2. Check the rounds in the list.
3. Click **Set the heats**. The participants are spread over the heats that are left, also in a round whose heats are already drawn.

   ![The question "Set the heats as the federation rules give?" with Keep as they are and Set the heats](/assets/images/heats-not-needed/set-the-heats.png)

If you want to keep the heats, for example because the floor is small, click **Keep as they are**. The warning is then not shown again on this computer until the number of participants changes.

#### Too few heats

It also works the other way. When participants are added after the rounds were created, for example a late entry, a round can end up with a heat that holds more dancers than the federation allows on the floor. The class then gets a tag such as **1 more heat needed**, and **Problems** lists it under **1 class has too few heats for its entries**. Hold the pointer over the tag to see the round, for example "Semifinal: 2 heats for 11 entries (now 1)".

![A class on Classes with the tag "1 more heat needed" and the round it lists](/assets/images/heats-not-needed/too-few-heats-tag.png)

Fix it the same way: click the tag, check the rounds, and click **Set the heats** to add the heats. The participants are spread over the heats again. A round with fewer heats than the federation would give, but where every heat still fits within the max on the floor, is left as it is.

Only rounds that haven't started are checked. A class whose number of participants means a whole round is no longer needed shows **1 round not needed** first; once that round is removed, its heats are checked.

### Round settings

Click a round's name to open it. Its settings are in **Round information**, in four tabs:

| Tab | Settings |
|---|---|
| **Basic** | **Round name**, **Judging type**, **Number to advance**, **Number of heats**, **Schedule item**, **Round number** |
| **Schedule** | **Heat length**, **Lock per heat**, **Floor**, **Round comment** |
| **Results** | **Best placement**, **Hide results from position**, **What to hide**, **No placement for non-qualified**, **Judging panel** |
| **Priority** | **Round priority setting**, **Submit rules**, **Weight**, **Tolerance** |

**Number to advance** is how many participants go on to the next round. On a final it is disabled. In Scrutineer (Beta) the same field is called **How many go through**.

Change what you need and click **Save changes**. You can change a round while it is **Not started** or **In progress**. After that the form says "Round can not be edited when closed".

When a class needs a round the Round guide did not create, such as an extra round before the first round, a second chance or a B-final, see [Adding rounds by hand](/manager-guide/rounds-by-hand/).

## Step 3: Add participants

Participants are on `Competition → Participants`, listed class by class. Click a class to open its list.

One participant row can be a single dancer, a couple or a group. Some buttons still say "competitor", and Scrutineer (Beta) says "entry". They all mean a participant.

Participants get there in one of these ways:

- **From approved registrations.** This is the normal way. On `Competition → Registration`, click **Update/import participants**. See [Update/import participants](/manager-guide/entries-and-participants/#updateimport-participants).
- **From a file**, for a competition without online registration. See [Data transfer](#data-transfer).
- **By hand**, for a participant who did not register. Click **Add participants**. In **Competitor information**, pick the class in **Starting in**, type the names and click **Save changes**. **Register new competitor**, under a class's list, opens the same dialog.
- **Test participants**, in a practice event only. Under a class's list, the arrow next to **Register new competitor** has **Generate random competitors**. See [Test run and venue rehearsal](/manager-guide/test-run/).

Each participant's club shows by its full name, with its short code in brackets when the name doesn't already contain it, for example Dansstudio Shake Vzw (SHAKE). A participant with no full club name on file shows the short code instead.

Do not delete participants in bulk once judging has started.

### Assign start numbers

1. On `Competition → Participants`, click **Assign start numbers** to number the whole competition. The same button under a class's list numbers only that class. The choices in the dialog are explained in [Start numbers](/manager-guide/start-numbers/).
2. To set one number by hand, click the participant's name and change **Start number**.
3. Click **Print start number** to print the numbers.

Assign the numbers before you put participants in rounds. Once a participant is in a round, **Assign start numbers** refuses.

### Put the participants in their first round

1. Go to `Competition → Classes` and click the class.
2. Click **Add participants** on the class's first round.

The button shows only when the class has participants who are not in the round yet. A participant starts in the class's first round, unless **First round** in their details names a later round.

### Verify entries

**Verify** is in Scrutineer (Beta), the new version of the Manager app. The classic Manager does not have it. To get there from the classic Manager, press **Try new version** at the top.

After you have imported participants, **Verify** checks all of them and warns you about what looks wrong, so you can fix it before the event. It only warns: nothing is changed.

It has these checks:

- **License number**: when the participants have license numbers (for example after an import from the federation's system), it lists every participant where a dancer has no license number. It tells you which dancer (dancer 1, 2 or 3) and their birth year. It only checks that a number is there. Whether a license is valid is still checked in the federation's own system.
- **WSDC level** (WSDC competitions only): looks up each Jack & Jill leader and follower in the WSDC registry and compares their level with the class they entered. A dancer's points decide the lowest level they must dance, and the registry also says how far up they may go. Verify lists every dancer who is below their level ("Leader must dance Intermediate or higher · 22 points in Novice") or above it ("Follower may dance up to Novice"). A dancer the registry doesn't know may dance Newcomer and Novice. Participants without a WSDC id, and dancers the registry didn't answer for, are listed under **Not checked**. The registry shows today's points, so run it before the event.

To run it:

1. Go to `Competition → Participants`.
2. Click **Verify**, next to **Print start numbers**. The **Verify entries** panel opens. Each row shows the start number, what is missing and the participant's classes.

   ![The Verify entries panel listing dancers without a license number](/assets/images/verify-entries/verify-entries-panel.png)

3. Click **Open entry** on a row to open that participant and fix it, for example by adding the license number.
4. To work through all findings in one go, click **Show these N in the list**. The participants list then shows only those participants, and a **Verify findings** tag appears next to the filter buttons. Click **×** on the tag to show all participants again.

   ![The participants list showing only the participants Verify found, with the Verify findings tag](/assets/images/verify-entries/verify-entries-filter.png)

5. When you have fixed them, click **Verify again** to run the checks again. When nothing is found, the panel says "No problems in the N entries that could be checked".

## Step 4: Check the setup

1. On `Competition → Participants`, open each class and check that the right participants are in it, and that nobody is missing a class or a start number.
2. Add the judges and give every class a panel. See [Judges](/manager-guide/judges/).
3. Open [**Problems**](/manager-guide/validator/). It checks the setup for you: start-number conflicts, invalid start numbers, the same person ID used with two different names, and participants without a placement who have no class to start in. For DSF competitions it also checks conflicting license numbers. **Problems** is in the sidebar only while a check fails.
4. [Run one rehearsal round](#run-one-rehearsal-round) from start to finish.

The setup is done when:

- All classes exist, with a title, a short letter and the right Federation Class.
- All rounds exist, with a schedule item, a floor and the right number to advance.
- Participants are imported, numbered and in their classes.
- Judges are `Active`, and every class has a panel.
- One rehearsal round has been run from start to finish.
- **Problems** shows no failed checks.

### Run one rehearsal round

Run one round at your desk before the event day. For the full rehearsal at the venue, with projector and tablets, see [Test run and venue rehearsal](/manager-guide/test-run/).

1. Pick a test class and open its first round.
2. Click **Start judging**. The round goes to **In progress**.
3. Enter marks as the judges would.
4. Close the round, confirm it and publish the test results.
5. Check the printouts: heat list, judging sheet and results.

If anything fails, fix it before you start the real rounds.

For step 3, someone has to mark as a judge. Marks are only given in the Judging app, by a judge on the round's panel: Manager has no button that makes up marks or results.

- Add yourself as a judge and put yourself on the panel of the test class, then mark the round in the Judging app. See [Judges](/manager-guide/judges/).
- In Scrutineer (Beta), the **Judges** page of a practice event has **Judge it myself**. It adds you as a judge, creates a panel, seats you on it and uses the panel for your classes. In a live competition the button is **Add me as a judge**, and you seat yourself on a panel.
- The **Demo** in the Judging app's menu does not put marks in your round. It shows made-up teams, and nothing you mark there is saved.

A round goes through these statuses, in this order:

| Status | What it means | Button that takes the round there |
|---|---|---|
| **Not started** | Setup. The round's settings can be changed. | |
| **In progress** | Judges can mark. | **Start judging** |
| **Closed** | Judging has ended. | **Close round** |
| **Confirmed** | Results are checked and approved for presentation. | **Confirm round** |
| **Published** | Results are visible online. | **Publish results online** |

**Previous status** steps a round back. See [Live operations](/manager-guide/live-operations/) for running rounds on the day.

## Data transfer

`Competition → Registration`, tab **Data transfer**. Use it only when you need it. It has four parts:

| Part | What it does |
|---|---|
| **Import registrations** | Imports participants, and their classes, from a CSV file. A preview shows what will be added, changed and removed before anything is saved. You can upload the same file again: participants already there are updated, participants no longer in the file are removed, and new ones are added. |
| **Download results** | **Download .csv file** downloads the results. **Download partial average** downloads the partial averages. |
| **Reset results** | Removes all results and takes the participants out of the rounds. Participants, rounds and judges are kept. |
| **Delete registrations** | Deletes all participants. Rounds and judges are kept. |

**Reset results** and **Delete registrations** cannot be undone. Use them for test data. Both work only while the event is **Hidden**. Do not delete all participants when online check-in has started.

Do not mix participants from a file and participants from registrations in the same competition. See [Update/import participants](/manager-guide/entries-and-participants/#updateimport-participants).

### The import file

**Import registrations** takes one `.csv` file. It has the same layout as the result file from **Download .csv file**, so a downloaded result file can be uploaded again.

- **Separator:** semicolon, comma or tab. Manager uses the one that splits the row of column names into the most columns.
- **Text:** save the file as UTF-8. A file that is not UTF-8 is read as Western European (ISO 8859-1).
- **Lines that start with `#`** above the column names are skipped.
- **The first other line holds the column names.** They must be spelled exactly as in the table, capital letters included. If one column is called `Class name`, Manager reads the English names. Otherwise it reads the Swedish names. Columns with any other name are ignored.
- **No column has to be there**, but every participant needs a class, in **Starting class** or **Original class**. The preview marks a row without one **Missing class name**.

| English name | Swedish name | What it holds |
|---|---|---|
| `Class name` | `Klassrubrik` | A class title. A row with a value here is a heading, not a participant: the title goes for the rows under it, when their class is created. |
| `Startnr` | `Startnr` | The start number. Empty means no number yet. Two participants of a class with the same number are marked **Duplicate start number**. |
| `Plac` | `Plac` | The place. `S` means the participant has withdrawn. So does `C` in a file with English names. |
| `Points` | `UP` | The promotion points earned at this competition. |
| `Name 1`, `Name 2`, `Name 3` | `Namn 1`, `Namn 2`, `Namn 3` | The dancers, at most three. |
| `Club` | `Klubb` | The club's short code. |
| `Original class` | `Klass` | The class's short letter. Used as the class when **Starting class** is empty. |
| `Starting class` | `Startar i` | The short letter of the class the participant starts in. A class with exactly this short letter is used. If there is none, the class is created. |
| `Starting round` | `Startande runda` | The round the participant starts in. |
| `Warning`, `Note` | `Varning`, `Notering` | A warning and a note on the participant. |
| `Club 1`, `Club 2`, `Club 3` | `Klubb 1`, `Klubb 2`, `Klubb 3` | The club of each dancer. |
| `Lic 1`, `Lic 2`, `Lic 3` | the same | The license number of each dancer. |
| `Person-ID 1`, `Person-ID 2`, `Person-ID 3` | the same | The person ID of each dancer. |
| `Year 1`, `Year 2`, `Year 3` | `Född 1`, `Född 2`, `Född 3` | The birth year of each dancer. |
| `Show name` | `Shownamn` | The name of the show. |
| `Country`, `City`, `Choreographer` | `Land`, `Stad`, `Koreograf` | **City** and **Choreographer** are cut at 128 characters. |
| `Complete clubs` | `Fullständiga klubbnamn` | The club's full name. |

The import is refused when a participant it should add or change has no class in the competition, for example because you unticked the new classes in the preview. It then answers "Some participants are in a class that isn't in the competition. Tick the new classes in the import, or untick those participants."

## Troubleshooting

| What you see | Why | What to do |
|---|---|---|
| A round has no **Start judging** button. | The round has no participants yet. | Click **Add participants** on the round. See [Put the participants in their first round](#put-the-participants-in-their-first-round). |
| **Start judging** is greyed out, with "Assign a judging panel to this class or round before starting judging." | Neither the class nor the round has a judging panel. | Give the class a panel on the **Classes** tab of `Competition → Judges`. See [Judges](/manager-guide/judge-panels/#classes). |
| A participant is not in the class. | The registration is not **Approved**, or it was approved after the last import. | Approve it and click **Update/import participants** again. For a participant added by hand, check **Starting in**. |
| A participant is in the class but not in the round. | Participants are put in the first round with a button, not by themselves. | Click **Add participants** on the round. |
| The Round guide says "Cannot create rounds from guide if participants are already present". | A round of the class already has participants. | Change the rounds one at a time. See [Adding rounds by hand](/manager-guide/rounds-by-hand/). |
| A round shows **Judging type not active** in red. | The round uses a judging type of another federation than the competition's. | Switch it on the **Classes** page in Scrutineer (Beta). See [Rounds that show "Judging type not active"](#rounds-that-show-judging-type-not-active). |
| A panel cannot be changed. | A panel locks once a round that uses it has scores. | See [When assignment locks](/manager-guide/judge-panels/#when-assignment-locks). |
| A file import put participants in the wrong class. | The file names the wrong class for them. | Correct the file and upload it again on **Data transfer**. The preview shows what will change. |

## Related pages

- [Adding rounds by hand](/manager-guide/rounds-by-hand/): single rounds, second chance and B-final
- [Judges](/manager-guide/judges/): judges, panels and which panel judges each class
- [Schedule and conflicts](/manager-guide/schedule/): when each round is danced
- [Registration and check-in](/manager-guide/registration-checkin/): registrations, importing participants and start numbers
- [Problems](/manager-guide/validator/): every setup check and how to fix it
- [Test run and venue rehearsal](/manager-guide/test-run/): proving the setup with real devices
