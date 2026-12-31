---
layout: page
title: Competition setup
description: "Set up a competition in Scrutineer in four steps: create classes, build rounds, add participants with start numbers, and check the setup."
permalink: /manager-guide/competition-setup/
parent: Classes, rounds and judges
nav_order: 1
help:
  manager.event.competitions: ""
  manager.comp.classes: step-1-create-classes
  manager.comp.classes.round: step-2-build-rounds-from-classes
  manager.comp.classes.round.marks: marks-per-judge
  manager.comp.classes.round.second-chance: a-second-chance-in-the-first-round
  manager.comp.classes.heats-not-needed: heats-not-needed
  manager.comp.classes.one-entry: only-one-entry
  manager.comp.classes.plan-rounds: plan-the-rounds-of-many-classes-at-once
  manager.comp.classes.plan-blocks: choose-what-goes-in-each-of-your-blocks
  manager.comp.classes.plan-rounds.rest: give-dancers-a-rest-between-their-rounds
  manager.comp.classes.plan-cuts: change-how-many-go-through
  manager.comp.classes.more-rounds-needed: more-rounds-needed
  manager.comp.teams: step-3-add-participants
  manager.comp.teams.participants-verify: verify-entries
  manager.comp.teams.team-name: add-a-group-or-formation-by-hand
  manager.comp.data: data-transfer
---

# Competition setup

This page is for the organizer who sets up a competition in Scrutineer. When you have done the four steps, every class has its rounds, the participants are in their classes with start numbers, and the setup is checked.

Do the steps in order: classes, then rounds, then participants, then the check. Rounds are planned from the number of dancers in each class: its entries in **Participants** and its approved sign-ups that are not on the start list yet. So you can plan the rounds while registration is still open, and bring the sign-ups in once it has closed (see [Step 3](#step-3-add-participants)). Judges and panels have their own page, [Judges](/manager-guide/judges/).

## Before you start

- You can sign in and open **Scrutineer** for your event.
- The event's basics are done: name, date, venue and visibility. If not, do [Event setup](/manager-guide/event-setup/) first.
- You know your federation's rules for the competition: which classes it has and who needs a license.
- At least one more person can manage the event, as a backup.

## Where the work is done

At the top of Scrutineer you switch between **Setup**, where you prepare the event, and **Live**, where you run it. In **Setup**, the tabs under the event's name are the pages you use most: **Overview**, **Classes**, **Participants**, **Judges**, **Schedule** and **Registration**. **Menu** lists every page, under **Competition** and **Event**.

Rounds have no page of their own in the menu: you find them inside their class, on **Classes**. While a check of your setup needs a look, the top bar shows a link to [**Problems**](/manager-guide/validator/), such as "3 to fix".

An event can hold several competitions, each with its own classes, rounds and participants. Pick the competition in the top bar before you start; the keys **,** and **.** switch between them. The **Competitions** page in the menu lists them.

You can delete a competition from that page: open it and use the delete button at the bottom of the window. Its classes and entries go with it. Two cases are refused:

- **It has judged rounds**, which means a judge's mark is saved in one of them. **Reset results**, under **Danger zone** on **Registration** → **Import & export**, removes the marks; use it only for test data.
- **It is the event's last competition.** Delete the event instead, and the competition goes with it (see [Can I delete an event?](/manager-guide/event-setup/#can-i-delete-an-event)).

## Step 1: Create classes

A class is what participants enter, for example "Couple National A". Entries, rounds and judges all hang on a class. Create every class of the competition before you build rounds.

1. Open **Classes**.
2. While the competition has no classes, the page offers these ways to start:
   - **Pick from ready-made classes**: **Create classes** opens **Create classes from federation**, which lists your federation's classes by division and discipline. Tick the classes you want; ticking a division or a discipline ticks every class in it. Then click **Create *N* classes**. Each class gets the federation's name and code and is linked to that Federation Class, so the rounds can be planned for you.
   - **Add a Jack & Jill**: a leader class, a follower class and a final class, made and linked for you. See [Jack'n'Jill](/jack-n-jill/).
   - **Add one class by hand**: name it yourself and choose the dances.
   - **Import classes and entries from a file**: **Import a file** opens [Data transfer](#data-transfer). A file with one row per entry creates the classes and the entries together.
3. To add one more class later, use **Create classes**, **Add a Jack & Jill** or **Add a class by hand** above the list.

To change a class, click the pencil next to its name. Drag a class by its handle to change the order the classes are listed in everywhere: results, programme and speaker. With the keyboard, press Tab until you reach the class's handle, press Space, move the class with the arrow keys and press Space again; Escape puts it back.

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
| **Federation Class** | The federation's class this maps to. It carries the age and level rules, so you do not enter ages on the class yourself. **Use its name and code** copies the federation's name and code into the fields below. |
| **Class name** | The name people read: in results, the programme and on screens. |
| **Short code** | The short form used on start lists and by the speaker. When you leave it empty, Scrutineer suggests one from the name: click **Use it**. |

Further down the dialog, folded away, are the ways classes belong together:

- **Show it under another class** shows **Group under**, where you pick the class this one belongs under, and **Class role** (**Leader** or **Follower**) for leader/follower classes. Each such class needs exactly one partner class, and **Problems** checks that.
- **Join with another class** shows **Join with**, where you pick the class to join this one with, then **Join classes**. See [Join classes with few entries](#join-classes-with-few-entries).
- **Split a joined class** shows on a joined class, and on a class joined the old way, whose short code contains `/`, such as `BJITT/BVITT`. **Split into separate classes** splits it again.
- **Delete class…** removes the class. It can't be deleted while it has entries: move or delete them in **Participants** first. Its rounds are removed from the schedule too.

If the class's short code is one of the federation's class codes, such as `BJITT`, the class is linked to that **Federation Class** by itself when you save it, and its division, discipline and category are filled in from the federation. This also works for older codes the federation still lists, and for each class when you split a joined class such as `BJITT/BVITT`. If two of the federation's classes share the code, set the **Discipline** first so the right one is picked. A Federation Class you chose yourself is never changed.

Good to know:

- Keep the class name easy to read. It is what dancers see when they register, and it is on the printouts.
- In a competition that follows a federation's rules, use the federation's names.
- Pick the Federation Class with care. The rules follow from it.

### When you change the event's federation

Each class is linked to a **Federation Class** of the event's federation. When you change the federation, the classes move with it, so their age and level rules and their promotion points come from the new federation.

1. Open **Event details** and choose the new federation in **Federation**.
2. Click **Save changes**.
3. Open **Classes** and check them:
   - A class whose short code is one of the new federation's class codes, such as `BJITT`, is now linked to that **Federation Class**. Its division, discipline and category come from the new federation.
   - Any other class that was linked to the old federation loses its **Federation Class**, **Division**, **Discipline** and category. Click the pencil and choose the new federation's ones.
   - A class that was not linked to a Federation Class is left as it is.

Changing back to the federation you had before puts the classes back as they were before the last change, also a Federation Class you had chosen yourself. A class you edited after the change keeps your edit.

Promotion points already given in the competition are calculated again for the new links. If the event has rounds, **Save changes** may also ask about their judging types: see [Rounds that show "Judging type not active"](#rounds-that-show-judging-type-not-active).

### Join classes with few entries

When few have registered in a class, it can dance together with another class, usually one in the same discipline. Click the pencil on the class, open **Join with another class**, pick the other class in **Join with**, and click **Join classes**.

What the join does:

- **A new class dances.** The two classes become one class, named after both, such as `STPCS/STPCGS`. It has every participant of both, and the rounds the first class had. Rounds, heats, judging, results and diplomas belong to it. The classes you joined are no longer listed under **Classes** or in the results; a link to one of them opens the joined class. The joined class lists them under **Classes joined into this one**, each with its own edit button.
- **The classes you joined stay.** They keep their names and their registrations, and registration still shows them. Someone who registers in one of them after the join is put straight into the joined class.
- **Each participant counts in their own class.** Promotion points, rankings and the age group go to the class they registered in. The placement and the number of starters are those of the whole joined class, so a participant from another age group is placed with everyone but keeps their own age group's points and ranking. A join never moves anyone up on its own.
- **A participant you add by hand** to a joined class needs an **Original class**: pick the class they belong to. Only the classes joined into it are offered. Once a participant has results in a round, their **Original class** can no longer be changed.
- **The joined class takes over** what belongs to its classes: a sponsor of one of them shows on the joined class, the diplomas use the joined class's template or else the first class's, and a judge who must avoid one of the classes is kept out of its rounds.

A join is refused when:

- the same couple, or the same dancer, is registered in both classes. The message names them; withdraw one of the entries first.
- a class is part of a group or a Jack & Jill, or is linked to a WDSF competition, or the competition follows WSDC rules.
- the class is already joined into another class. Join with the joined class instead. A joined class can take more classes.
- judges have given marks in the first class's rounds. Join classes before their first round is judged: a judged class's heats hold only its own participants, and the join could not be undone.

To undo a join, open the joined class and click **Split into separate classes** under **Split a joined class**. Each participant goes back to their own class, also those added after the join, and the rounds go back to the first class. It is refused while participants are in the rounds: take them out first, with **Take all entries out…** on each round's **Heats & entries** tab.

In the phone app, joined classes show this way from its next release. Classes joined before this change, by name with `/`, work as they did.

## Step 2: Build rounds from classes

Every class needs its rounds, for example a semifinal and a final. Scrutineer plans them for you from your federation's rules for the Federation Class and the number of entries. There are two ways:

- **Plan rounds…** above the class list plans the rounds of every class at once, and puts them in the blocks of your day. This is the way for most events: see [Plan the rounds of many classes at once](#plan-the-rounds-of-many-classes-at-once).
- **Create rounds** under one class's rounds plans that class alone: see [Create the rounds of one class](#create-the-rounds-of-one-class).

Creating rounds doesn't move any dancers into them: see [Put the participants in their first round](#put-the-participants-in-their-first-round). A class without rounds shows **Needs rounds**, with a **Create rounds** link.

For battle disciplines, the plan creates the whole structure: the placing round, the bracket layers and the B-final. See [Battle bracket](/battle-bracket/) for the seeding steps that follow.

### Plan the rounds of many classes at once

{% include video.html key="manager-plan-rounds" %}

**Plan rounds…** on the **Classes** page creates the rounds of many classes in one go. Each class gets the rounds its federation's rules give for its number of entries; an event without a federation gets the standard rounds. It has two steps: **1 · Rounds**, where you check each class's plan, and **2 · Arrange the day**, where the rounds are put in the blocks of your schedule.

1. On **Classes**, click **Plan rounds…**. While sign-ups are waiting, the **Rounds** step of the overview checklist offers **Plan rounds…** as well.
2. Check the **Planned for** number of each class. It starts from the class's entries in **Participants** plus its approved sign-ups that are not on the start list yet. Under the number, the guide says how many of them are sign-ups, for example "2 are sign-ups", until you type a number of your own. When nobody has signed up yet, enter how many you expect.

   ![A class planned for 9: 8 entries and 1 approved sign-up, which gives a semifinal and a final](/assets/images/plan-rounds/planned-for-signups.png)
 The class is ticked as soon as you enter a number. **Plan** shows the rounds each class gets, **Rounds** how many, and **Time** how long they take. To send another number through than the rules give, see [Change how many go through](#change-how-many-go-through).
3. In **Panel**, you can choose each class's judging panel now (**Assign by discipline** sets one for a whole discipline), or later on [Judges](/manager-guide/judge-panels/#classes).
4. Click **Next: arrange the day →** to place the rounds in your blocks, or **Create without arranging** to create them now and place them later on the **Schedule** page.
5. In **Arrange the day**, check the blocks, then click **Create *N* rounds on the schedule**. Every round gets a floor, a block (a stretch of the day) and an estimated start. Later changes go on the [Schedule](/manager-guide/schedule/) page.

You don't need to put the sign-ups on the start list before you plan. Plan while registration is open; if the numbers change, plan again (see [More rounds needed](#more-rounds-needed)). [Update the start list](/manager-guide/entries-and-participants/#updateimport-participants) once registration has closed: they need to be in **Participants** to get start numbers.

A Jack & Jill counts its sign-ups the same way, for leaders and followers apart:

![A Jack & Jill planned for 40 leaders and 40 followers, all of them sign-ups](/assets/images/plan-rounds/jnj-signups.png)

The plan also fills in where each round sends its participants: the next round, a B-final or a second chance. If some of these links could not be set, Scrutineer says so: see [Change where a round sends its participants](/manager-guide/rounds-by-hand/#change-where-a-round-sends-its-participants).

#### Change how many go through

The plan starts from your federation's numbers, or from the standard rounds when the rules have none for the class. You can change how many go through each round before you create the rounds, for example because you have floor time for more dancers in the quarterfinal.

1. In **Plan rounds…**, click **Change how many go through** under the class's plan. A table opens with the class's rounds.
2. Under **How many go through**, type the number for each round you want to change. The next round's **Dancing** and **Heats** follow, and so does the number of marks when each judge gives a set number of them. The class is ticked when you change a number.
3. Click **Done**, and create the rounds as usual.

![A Jack & Jill in Plan rounds where 93 and 41 go through instead of 80 and 39, with the rules' number and a Use link under each](/assets/images/plan-rounds/change-how-many-go-through.png)

When your number is not the one in the rules, the table says so, for example "WSDC's rules give 80." You can still create the rounds. Click **Use 80** to take that number back, or **Use WSDC's numbers** to take them all back. For the standard rounds, the button is **Use the standard numbers**.

Two things stop a class from being created, and only that class: a number you left empty, and a number that cuts nobody, such as 60 through when 50 dance. The number is marked in red, and the table says what is wrong.

If you plan the class again on the same computer, it starts from the numbers you chose.

In a Jack & Jill, one number counts for both leaders and followers. Click **Different numbers for Lead and Follow** to give each their own. When the final is judged as couples, the last number before it is always the same for both, because they dance one final together (see [The same number of leaders and followers to the final](/jack-n-jill/#the-same-number-of-leaders-and-followers-to-the-final)).

![The same Jack & Jill with one number for leaders and one for followers in the first two rounds, and one shared number to the final](/assets/images/plan-rounds/different-numbers-lead-follow.png)

#### A class without a ready-made class

When no class in your federation's rules matches, the class shows **No ready-made class** and can't be planned yet. You can:

- Choose a class to plan from under **Base on…**, and check that its rounds suit your class.
- Click **Add rounds by hand** to set up the class's first round yourself (see [Add a round](/manager-guide/rounds-by-hand/#add-a-round)).

![A class with no ready-made class, with Base on, Choose and Add rounds by hand](/assets/images/plan-rounds/no-ready-made-class.png)

#### Plan a class again

A class keeps its rounds until you create them again. As long as no dancers are in its rounds, you can open **Plan rounds…** again and replace them, for example when you expect more dancers than you planned for.

The class shows **Has rounds**, and **Planned for** shows the number you created its rounds for. Tick the class, change the number if you like, and create its rounds again. The tag then reads **Has rounds — will be replaced**.

![Two classes with rounds: one opens on the number it was planned for, the other on 0 with a hint](/assets/images/plan-rounds/plan-again.png)

To start over with every class at once, click **Plan all again: *N* classes with rounds** above the list. It ticks every class whose rounds can be replaced. Ticking every class at the top of the list leaves these classes out, so you don't replace rounds by accident. When you create the rounds, you are asked to confirm, with the names of the classes whose rounds are replaced. A class whose rounds already have dancers is never ticked.

![The panel choice and the note on how many classes with rounds have no number to plan for](/assets/images/plan-rounds/plan-all-again.png)

The number is remembered on the computer you created the rounds on. On another computer, **Planned for** shows 0 until people sign up, with the hint "Enter how many to plan for to create its rounds again". Enter the number, and the class is ticked.

#### Choose what goes in each of your blocks

In **Arrange the day**, **Your blocks** lists the blocks already on your schedule, and each block shows what it **Takes**. To start with, a block takes the classes whose dance and category its name mentions, marked **Read from the name**. A name never picks a class level or only some of the rounds: you choose those yourself. When the day is already arranged, click **Change preferences** to get back to **Your blocks**.

To choose what a block takes:

1. Click **Change** next to the block, or **Choose classes** when it takes nothing yet. **What goes in** the block opens.
2. Tick the **Dances** this block takes, for example **Latin**.
3. To take only some of their classes, tick **Class levels** or **Categories**. If you leave **Class levels** unticked, the block takes every level. The same goes for **Categories**.
4. Under **Rounds**, choose **All rounds**, **Rounds before the final** or **Finals only**. A class with one round counts as a final.
5. To add classes that your ticks don't cover, search for them under **Also these classes**.
6. When the block should also take other classes with other choices, click **Add more classes with other choices** and repeat steps 2 to 5. For example, one block can take Latin E to C with all their rounds, and Standard B and A with the rounds before the final. **Change** and **Remove** work on one of these sets of choices at a time.
7. Check the line at the bottom, for example **Takes 21 rounds of 18 classes**, with the rounds per dance and about how many minutes they take. Click **Done**.

![What goes in Block 1: Latin C, D and E with all rounds, and Standard A and B with the rounds before the final](/assets/images/plan-rounds/block-pick-dialog.png)

The block is now marked **Chosen by you**. Here is a whole day in five blocks, where the Standard and Latin A and B classes dance their finals in blocks of their own:

| Block | What it takes | Rounds |
|---|---|---|
| Block 1 | Latin C, D and E | **All rounds** |
|  | and Standard A and B | **Rounds before the final** |
| Block 2 | Standard A and B | **Finals only** |
| Block 3 | Standard & Latin | **All rounds** |
| Block 4 | Standard C, D and E | **All rounds** |
|  | and Latin A and B | **Rounds before the final** |
| Block 5 | Latin A and B | **Finals only** |

![The same five blocks in Your blocks, each with what it takes and how many rounds of how many classes](/assets/images/plan-rounds/blocks-five.png)

##### When two blocks take the same rounds

- A class picked by name under **Also these classes** goes to the block that picked it, not to a block that takes it by dance.
- A block that narrows the same choice further gets the rounds. A block with **Latin** and **Finals only** gets the Latin finals before a block with just **Latin**.
- When neither choice is narrower than the other, the rounds are shared between the blocks in order, about evenly by time, and each block says **Shared with** the other. **Latin** with **Solo**, and **Latin** with **Finals only**, share the Latin solo finals. So do two blocks that both narrow by class level, such as **Latin** C to E and **Latin** C.

![Block 3 and Block 4 both take the Standard C, D and E finals, and each says it is shared with the other](/assets/images/plan-rounds/blocks-shared.png)

Shared rounds never put a final before its class's earlier rounds when another of the blocks can take it in the right order. A block whose rounds all go elsewhere says so: **Its rounds go to** the other block, and why.

To end the sharing, change the choices in one of the blocks. When a block takes a dance as well as classes you picked by name, **Take only the classes picked by name** under its warning unticks the dance. Also, when a block's ticks still come from its name and you pick a class they already cover, the dances, class levels and categories are unticked, so the block takes only the classes you pick. A note under the field says so.

##### Rounds that none of your blocks take

**Rounds in none of your blocks**, under the list, says what is left over before you arrange the day. **Arrange the day** adds new blocks for these rounds. Rounds before a final go in a block before the one that has the final, and finals go in a block after the earlier rounds. A block whose name matches no dance says **The name matches no dance.** and gets rounds the other blocks don't take, before a new block is added.

![Under the five blocks, the rounds before the final of seven Latin A and B classes are in none of them](/assets/images/plan-rounds/blocks-rest.png)

##### Start over, or keep a block empty

- **Use what the name says**, in the dialog, drops your choices for that block.
- **Go back to reading the names**, above the blocks, drops your choices for all of them.
- **Keep this block empty** leaves the block without classes.

Your choices in **Arrange the day** are kept if you reload the page in the same browser tab. Closing the plan or creating the rounds drops them.

Your choices are used when you create the rounds from **Arrange the day**. **Create without arranging** does not use them: it puts all the rounds in one block. So when you have chosen what goes in a block, it asks **Create without your block choices?** first. Click **Cancel** and then **Arrange the day** to place the rounds in the blocks you chose.

![The question Create without your block choices?, with Cancel and Create without arranging](/assets/images/plan-rounds/create-without-arranging-asks.png)

### Create the rounds of one class

1. On **Classes**, click the class. Its rounds open under it.
2. Click **Create rounds**, or **Create rounds again…** when the class already has rounds. **Plan rounds for** and the class's name opens.
3. Check **Plan for this many entries**. It starts from the class's entries; when nobody has signed up yet, enter the number you expect.
4. Pick where the first round goes in **First round starts in** (a block of your schedule) and the **Floor**.
5. Under **Base it on a ready-made federation class**, check **Division**, **Discipline** and **Federation Class**. They are filled in from the class. The **Federation** is the event's own and can't be changed here; to plan from another federation's classes, change the federation in **Event details** first. **Setup** shows only when your federation has more than one round setup for the class.
6. The plan shows the rounds you will get: for each round how many dance in it, how many go through, its heats, the length of a heat and what the judges give. A point summary from the federation's rules is marked **Unscheduled · calculated after the final**, so it takes no floor time.

   ![The Plan rounds window for one class, with a semi-final and a final and the button that creates the rounds](/assets/images/round-guide/round-guide-point-summary.png)

7. Click **Create *N* rounds**. The rounds are placed in the block you picked.

   ![The class opened on its two rounds, Semi-Final and Final, with the buttons under them](/assets/images/round-guide/round-guide-created.png)

When the first round would cut just one entry, or nobody, the plan says so and leaves that round out, so every entry starts in the next round. Tick **Keep the first round anyway** to dance it all the same.

You can change every round afterwards in its settings: see [Round settings](#round-settings).

### A second chance in the first round

Some federations' setups add a second chance to the first round, for example **Extrachans** under **Setup**. The dancers who don't go straight through dance it, and the best of them join the next round. The plan shares the next round's places between the two: when the next round has 12 places and the second chance sends 2 on, the first round sends 10 straight through, and the other 10 dance the second chance and are placed from 11th.

In the plan, the second chance is listed under the first round's name, and **Go through** shows how many the first round sends straight through.

![The plan for one class: the quarter-final with Extrachans sends 10 straight through to a semi-final of 12](/assets/images/round-guide/round-guide-second-chance.png)

If your federation's setup doesn't say how many the second chance sends on, the plan says so under the round: "No number through is set for the second chance…". The first round then sends the next round's full number straight through, and the second chance sends nobody on. After you click **Create *N* rounds**, open the second chance round's settings and set **How many go through**, then lower the first round's own **How many go through** by the same number, so the two together fill the next round.

![The warning in the plan that no number through is set for the second chance Extrachans](/assets/images/round-guide/round-guide-second-chance-missing.png)

### Run the Round guide again

Creating a class's rounds again replaces the rounds it has, for example after registration closes: use **Plan rounds…** (see [Plan a class again](#plan-a-class-again)) or **Create rounds again…**. This works until entries are in one of the class's rounds; then the plan says "Rounds can't be created again: entries are already in this class's rounds. Add a single round instead." Change the rounds one at a time: see [Adding rounds by hand](/manager-guide/rounds-by-hand/).

#### Give dancers a rest between their rounds

A dancer who is in several classes can be called back to the floor a few minutes after their last round, for example from one class's semifinal straight into another class's final. In **Arrange the day**, you can ask for a shortest rest in minutes. Every class a dancer is entered in is counted, finals too, and the rounds are ordered so that as few dancers as possible get less rest than you asked for.

1. In **Arrange the day**, click **More choices: class order, breaks and prize-giving**. When the day is already arranged, click **Change preferences** first.
2. Under **Order of the classes**, set **A dancer's rest between rounds** to the rest you want, for example **At least 20 minutes**. It starts at **Not counted**.
3. Click **Arrange the day**. The rounds are put in a new order, and **Your day** shows **Dancers rest 20 min**.

![A dancer's rest between rounds set to At least 20 minutes, under Order of the classes](/assets/images/plan-rounds/dancer-rest-setting.png)

Rounds change places inside their block only. No round moves to another block, so every block keeps its classes and its prize-giving. The rounds of a class stay in order, and a round you have moved yourself stays in the block you put it in.

Nobody knows yet who goes through, so every dancer of a class is counted in each of its rounds. A dancer is counted across classes when the entries belong to the same person; an entry without a linked dancer is counted in its own class only.

When the order can't give everyone the rest, **Check** says how many dancers get less, and between which rounds: first the total, then each pair of rounds with the number of dancers and the rest they get, the largest first.

![Check says 4 dancers get less than 20 minutes of rest, and lists the rounds they are between](/assets/images/plan-rounds/dancer-rest-check.png)

To give those dancers more rest:

- Choose a longer **Longest block (a stretch of dancing) before a break** and click **Arrange the day** again. A longer block has more rounds to put between a dancer's two rounds.
- Move a round to another block yourself: drag it, or use **Move to…**. **Check** follows each move.

The warnings are notes. They never stop you from creating the rounds.

While the rest is counted in minutes, **Between two rounds of the same class** is hidden: it counts rounds of other classes instead of minutes, and the minutes replace it.

### Rounds that show "Judging type not active"

A round's judging type belongs to a federation. A round whose judging type belongs to another federation than the competition's shows **Judging type not active** in red, and its settings cannot be saved until you choose another judging type. It still judges and calculates. This happens when the competition's federation was changed after its rounds were made.

The **Classes** page then says how many rounds this is, with a button to switch them:

![The Classes page saying that 8 rounds use judging types of another federation](/assets/images/judging-switch/classes-notice.jpg)

1. Click **Switch judging types…**. The list shows each judging type the rounds use **Now**, what it **Becomes**, and how many **Rounds** it is. Each round gets the competition's judging of the same kind that its class's division can use, the one with the same name when there are several.

   ![The list of judging types before and after the switch](/assets/images/judging-switch/switch-dialog.jpg)

2. Click **Switch** with the number of rounds. The notice goes away when no round is left to switch.

Some rounds are not switched:

- A round that judges have already marked keeps its judging type, so the marks stay as they were given.
- A judging type the competition has nothing of the same kind for shows **No match: choose one in the round's settings**. Open the round and choose a **Judging type** yourself.

When you change the federation in **Event details**, **Save changes** asks the same question before it saves. Switching the rounds is chosen for you; **Keep them as they are.** leaves the rounds for later.

### More rounds needed

When you plan the rounds early, more dancers can sign up afterwards. If a class then has so many entries and approved sign-ups that the federation's rules give it more rounds than it has, for example a semifinal before the final, Scrutineer points it out, so the class doesn't go into the day with too few rounds.

On **Classes**, the class gets the orange tag **More rounds needed**. Hold the pointer over it to see why, for example "9 entries: the federation rules would start at the Semifinal now." The same classes are listed on [**Problems**](/manager-guide/validator/#more-rounds-needed) under **1 class needs more rounds**.

![A class with one round, a final, and the tag More rounds needed: 9 entries, so the federation rules would start at the semifinal now](/assets/images/plan-rounds/more-rounds-needed-tag.png)

To fix it:

1. Click the tag on the class, or **Plan again…** on **Problems**. **Plan rounds…** opens with only these classes ticked.
2. Check **Planned for**. It shows the class's entries and approved sign-ups now. Raise it if you expect still more dancers.
3. Check the plan. The class's status reads **Has rounds — will be replaced**.

   ![The class ticked in Plan rounds, planned for 9 with a semifinal and a final, and Has rounds — will be replaced](/assets/images/plan-rounds/plan-again-more-rounds.png)

4. Click **Next: arrange the day →** to place the new rounds in your blocks, or **Create without arranging**. The class's rounds are replaced by the new ones.

Only classes that haven't started are checked: once dancers are in a class's rounds, add a round by hand instead (see [Adding rounds by hand](/manager-guide/rounds-by-hand/)).

It works the other way too: when fewer dance than planned, the class shows tags such as **1 round not needed** (see [Heats not needed](#heats-not-needed)). Those tags wait until the class has entries in **Participants**, so a class you planned ahead isn't flagged while sign-ups are still coming in.

### Heats not needed

When fewer participants come than the rounds were created for, for example after withdrawals, a round can be left with more heats than it needs, and each heat with only a few dancers on the floor. Scrutineer points this out for you, from the federation's max on the floor for the class.

On **Classes**, the class gets an orange tag, such as **1 heat not needed**. Hold the pointer over it to see each round with the heats it needs, for example "Semifinal: 2 heats for 14 entries (now 3)". The same classes are listed on [**Problems**](/manager-guide/validator/#heats-not-needed) under **1 class has more heats than it needs**.

![A class on Classes with the tag "1 heat not needed" and the rounds it lists](/assets/images/heats-not-needed/heats-tag.png)

To fix it:

1. Click the tag on the class, or **Set the rules' heats…** on **Problems** to fix every class at once.
2. Check the rounds in the list.
3. Click **Set the heats**. The participants are spread over the heats that are left, also in a round whose heats are already drawn.

   ![The question "Set the heats as the federation rules give?" with Keep as they are and Set the heats](/assets/images/heats-not-needed/set-the-heats.png)

If you want to keep the heats, for example because the floor is small, click **Keep as they are**. The warning is then not shown again on this computer until the number of participants changes.

#### Too few heats

It also works the other way: after late entries, a heat can hold more dancers than the federation allows on the floor. The class then gets a tag such as **1 more heat needed**, and **Problems** lists it under **1 class has too few heats for its entries**.

![A class on Classes with the tag "1 more heat needed" and the round it lists](/assets/images/heats-not-needed/too-few-heats-tag.png)

Fix it the same way, with **Set the heats**. A round where every heat still fits within the max on the floor is left as it is.

Only rounds that haven't started are checked. A class whose number of participants means a whole round is no longer needed shows **1 round not needed** first; once that round is removed, its heats are checked. A class whose rounds send on a different number than the rules give shows **Go-through counts differ**.

### Only one entry

Some federations' rules treat a class with only one entry differently: the couple dances a round without judging, such as an **Uppvisning**, or doesn't dance at all and gets the class's ranking points straight from the [point summary](/point-summary/#how-points-are-counted). When a class was planned for more couples and is left with one, for example after a withdrawal, its rounds still say otherwise. Scrutineer (Beta) points this out for you, from the federation's rules for the class.

On **Classes**, the class gets an orange tag, **Only one entry**. Hold the pointer over it to see what the rules give, for example "Final → Uppvisning, without judging", or "Uppvisning is removed: the entry gets the ranking points in Summering av poäng without dancing". The same classes are listed on [**Problems**](/manager-guide/validator/#only-one-entry-left) under **1 class has only one entry left**.

![A class on Classes with the tag "Only one entry" and what the federation rules give for it](/assets/images/one-entry/one-entry-tag.png)

To fix it:

1. Click the tag on the class, or **Change the rounds…** on **Problems** to fix every class at once.
2. Check the changes in the list.
3. Click **Change the rounds**. A round that should have no judging is renamed and set to no judging. A round the couple no longer needs to dance is removed, with its dances, and the point summary stays.

   ![The question "Change the rounds as the federation rules give for one entry?" with Keep it as it is and Change the rounds](/assets/images/one-entry/one-entry-confirm.png)

If you want to keep the rounds, for example because the couple wants to dance, click **Keep it as it is**. The warning is then not shown again on this computer until the number of entries changes.

Only rounds that haven't started are changed. A class with one entry and only its point summary counts as planned: it doesn't ask for rounds on **Classes** or in the overview.

### Round settings

On **Classes**, click the class and then a round's name to open it. The round has three tabs: **Settings**, **Heats & entries** and, where autopilot is available, **Autopilot**. On **Settings**, **Round information** groups the round's settings:

| Part | Settings |
|---|---|
| **The round** | **Round name**, **Judging type**, **Marks per judge** (Yes and alternates only), **How many go through** (with **Round for those that qualify** and **Round for non-qualified participants**), **Number of alternates** (rounds with **Alternates** as priority setting only), **Number of heats**, **Schedule item**, **Round number** |
| **When and where** | **Heat length**, **Lock per heat**, **Floor**, **Round comment** |
| **Results** | **Best placement**, **Hide results from position**, **What to hide**, **No placement for non-qualified**, **Judging panel** |
| **How it's danced** | Parts of a round danced in passes. See [Dance a round in parts](/manager-guide/rounds-by-hand/#dance-a-round-in-parts). |
| **More settings** (folded) | **Round priority setting**, **Weight**, **Tolerance** |

**How many go through** is how many participants go on to the next round. Leave it empty for the final.

**Rounds with dances.** When you change **How many go through** on a round, its dances that had the old number get the new one too, as long as nobody has started or marked the round or any of its dances. A dance with a number of its own keeps it. Nothing changes on the dances when you change to or from an empty number, or when a judge would have to give more marks than there are participants.

Change what you need and click **Save changes**; **Discard** drops your changes. You can change a round while it is **Not started** or **In progress**. Once judging is closed, the settings say "Round can not be edited when closed".

#### Give sub-rounds the same number of heats or round number

A round can have sub-rounds, for example one for each dance. You don't have to open each of them to give them the same **Number of heats** or **Round number**:

1. Open the main round, the one the sub-rounds sit under in **Class order**.
2. Type the value in **Number of heats** or in **Round number**.
3. Click **Apply to child rounds** under that field.
4. Click **OK** under "Are you sure?".

The rounds directly under the main round get the value at once. A round number is saved on the main round as well, so the round and its sub-rounds show one number in **Class order**, on the schedule and on the screens. A sub-round whose judging is closed keeps the round number it has, since its results may already be shown under it.

![Round settings of a final with three dances: Apply to child rounds sits under Number of heats and under Round number, and Class order shows round number 14 on the final and on each dance](/assets/images/round-settings/apply-to-child-rounds.png)

Save your other changes first. The settings go back to what is saved when the sub-rounds change, so anything else you had typed is dropped. The link is grey while the field is empty and when the round can no longer be changed.

#### Marks per judge

In a round judged with Yes and alternates, each judge gives an exact number of marks: a number of **Yes**, and a number of **Alt1**, **Alt2** and **Alt3** if the round uses them. A judge with more or fewer marks than this can't hand in. **Marks per judge**, just under **Judging type**, says how many in a sentence, for example "Each judge gives exactly 6 Yes, 2 Alt1, 1 Alt2 and 1 Alt3".

![Marks per judge: each judge gives exactly 6 Yes, 2 Alt1, 1 Alt2 and 1 Alt3, with a number field for each alternate](/assets/images/marks-per-judge/marks-per-judge.png)

- **Yes** follows **How many go through**. Change that number, and the number of Yes changes with it.
- Fixed numbers of marks also follow a new **Judging type**, unless you set the marks yourself in the same save. They stay as they are once the round is marked or closed.
- **Alternates per judge** sets how many of each alternate a judge gives. Fill in a number for **Alt1**, **Alt2** and **Alt3**; **0** means the alternate is not used. They stay the same when **How many go through** changes.
- When the marks add up to more than the participants in the round, a warning says so. A judge then can't give them all, so lower **How many go through** or the alternates. You can still save.
- **Let judges give any number** takes the counts away: judges hand in however many marks they give. **Set exact counts** brings them back, with Yes from **How many go through**.

Click **Save changes** when you are done.

When you change several rounds together, **Marks per judge** has **Keep as they are** and 0 to 3. A number gives every chosen round that many alternates, one of each: with **2**, each judge gives one Alt1 and one Alt2, and no Alt3. This replaces other numbers you have set for the alternates in those rounds. Each round keeps its own number of Yes.

Once a round is closed, the sentence says what the judges gave, for example "Each judge gave exactly 6 Yes, 1 Alt1 and 1 Alt2", and can't be changed.

#### Number of alternates

A round can keep a few participants as alternates, ready to step in if someone who goes through can't dance. **Number of alternates** says how many. Set it before the round starts, and autopilot confirms the round with the right number by itself.

1. Open the round and its **Settings** tab.
2. Under **More settings**, check that **Round priority setting** is **Alternates**. The number only shows for such a round, and only when **How many go through** is filled in.
3. Fill in **Number of alternates**, under **How many go through**. Count only the alternates: with 6 going through and 2 alternates, type 2. **0** means no alternates.
4. Click **Save changes**.

![How many go through set to 6, and under it Number of alternates set to 2](/assets/images/round-settings/number-of-alternates.png)

- This is not the same as **Alternates per judge** under [Marks per judge](#marks-per-judge). That is how many alternate marks each judge gives; **Number of alternates** is how many participants end up as alternates.
- The number stays the same when you change **How many go through**.
- To set it for several rounds at once, tick them on **Classes** or in **Schedule** and click **Edit**. It works for rounds that have not started, and the field shows when all of them use **Alternates**. Leave it empty to let each round keep its own number.
- Once the round has started you can also change it in **Live**, with **−** and **+** at **Alternates**, until the round is confirmed.
- If two participants share an alternate place, autopilot stops and asks you, unless you let [the chief judge's scores settle ties](/manager-guide/live-operations/#let-the-chief-judges-scores-settle-ties).

The round's status (start, close, confirm, publish) is not changed here: the round page says **Status changes happen in Live**, with **Run in Live →**. See [Live operations](/manager-guide/live-operations/).

When a class needs a round the plan did not create, such as an extra round before the first round, a second chance or a B-final, see [Adding rounds by hand](/manager-guide/rounds-by-hand/).

## Step 3: Add participants

Participants are on **Participants**, listed class by class. Click a class to open its list. One entry can be a single dancer, a couple or a group.

Entries get there in one of these ways:

- **From approved sign-ups.** This is the normal way. When approved sign-ups are not in **Participants** yet, the pages say how many, with **Bring in**. There is no rush: the rounds are planned for them already, so bring them in once registration has closed, before you assign start numbers. See [Entries and participants](/manager-guide/entries-and-participants/).
- **From a file**, for a competition without online registration: the arrow next to **Add entry** has **Import a file**. See [Data transfer](#data-transfer).
- **By hand**, for a participant who did not register. Click **Add entry**, pick the **Class**, type the names and save. In a class's list, **Add entry to this class** does the same for that class. A group or formation can have its own team name and all its dancers: see [Add a group or formation by hand](#add-a-group-or-formation-by-hand).
- **Test dancers**, in a practice event only. The arrow next to **Add entry** has **Generate test dancers**: pick the classes, how many **Entries per class** and **Dancers per entry**, and click **Create *N* entries**. See [Test run and venue rehearsal](/manager-guide/test-run/).

Each participant's club shows by its full name, with its short code in brackets when the name doesn't already contain it, for example Dansstudio Shake Vzw (SHAKE). A participant with no full club name on file shows the short code instead.

Do not delete participants in bulk once judging has started.

### Add a group or formation by hand

Give a group or formation its team name and write down everyone who dances in it. The audience and the judges see the team name. You and your helpers can look up the team by any of its dancers, and the [dancer lists](/manager-guide/statistics/#dancer-lists) and [dressing rooms](/manager-guide/statistics/#dressing-rooms) count everyone.

1. On **Participants**, click **Add entry**, or **Add entry to this class** in the class's list.
2. Pick the **Class** and check **Start number**.
3. If the team is registered in Vote4Dance, find it in the search under **Dancers** and choose it. Its team name and dancers are filled in. If the team has signed up for the class, you get the dancers who dance that class. Check them, type a **Team name** if it is empty, and go to step 7.
4. If it is not, tick **The entry has its own team name** and type the name in **Team name**.
5. Type the first dancer's name, and the club and year of birth if you have them. Click **Add dancer** for each of the others. An entry can have up to 500 dancers. The first three each have a box of their own; from the fourth, all of them become numbered rows. At the fourth dancer, **The entry has its own team name** is ticked for you if you haven't ticked it, and you have to fill in **Team name**.

   ![The entry has its own team name is ticked, with the team name Northern Lights and a numbered row for each of its seven dancers](/assets/images/entry-teams/team-name-and-dancers.png)

6. For a dancer's **License** and **Person ID**, click **⋯** (**More**) on the dancer's row. In a box, **License** is already there, and **More** shows **Person ID**.
7. Check **Club shown in results**. It is filled from the dancers' clubs.
8. Click **Save**, or **Save and add another** to go on with the next team.

In the class's list, the team is shown by its name with the number of dancers under it, for example **7 dancers**. Point at the number, or click it, to see who they are. The search above the list finds the team by its name and by any of its dancers.

![The class's list with the team Northern Lights: 7 dancers is pointed at, and a box lists the seven names](/assets/images/entry-teams/participants-list-team.png)

To change the team later, click **Edit** on its row. Correct the name or the dancers, use the arrows (**Move up** and **Move down**) to change their order and the bin (**Remove**) to take a dancer out, and click **Save changes**.

Good to know:

- **An entry with more than three dancers needs a team name.** You can't untick **The entry has its own team name** while it has more than three. An entry without a team name is called after its dancers, and there is only room for three names.
- **You can save a team name without dancers** and add them later. Until then the team counts as one dancer.
- **The dancers you type for a team are for you and your helpers.** Public pages show the team name, not those names.
- **Copy to another class** at the bottom of the entry takes the team name and all the dancers along.
- **A couple** doesn't need a team name. With two dancers, each has a **Role**, **Leader** or **Follower**, and the leader is named first.

### Assign start numbers

Click **Assign start numbers** on **Participants** to number the whole competition, or **Number this class** in a class's list to number only that class. The choices in the dialog are explained in [Start numbers](/manager-guide/start-numbers/). To set one number by hand, open the entry and change **Start number**. **Print start numbers** prints them.

Assign the numbers before you put participants in rounds.

### Put the participants in their first round

1. On **Classes**, click the class.
2. Click **Add participants** on the class's first round.

The button shows only when the class has participants who are not in the round yet. A participant starts in the class's first round, unless **First round** in their entry names a later round. The round's page in **Live** has the same button.

### Verify entries

After you have brought in the participants, **Verify** checks all of them and warns you about what looks wrong, so you can fix it before the event. It only warns: nothing is changed.

It has these checks:

- **License number**: when the participants have license numbers (for example after an import from the federation's system), it lists every participant where a dancer has no license number. It tells you which dancer (dancer 1, 2 or 3) and their birth year. It only checks that a number is there. Whether a license is valid is still checked in the federation's own system.
- **WSDC level** (WSDC competitions only): looks up each Jack & Jill leader and follower in the WSDC registry and compares their level with the class they entered. A dancer's points decide the lowest level they must dance, and the registry also says how far up they may go. Verify lists every dancer who is below their level ("Leader must dance Intermediate or higher · 22 points in Novice") or above it ("Follower may dance up to Novice"). A dancer the registry doesn't know may dance Newcomer and Novice. Participants without a WSDC id, and dancers the registry didn't answer for, are listed under **Not checked**. The registry shows today's points, so run it before the event.

To run it:

1. Open **Participants**.
2. Click **Verify**, next to **Print start numbers**. The **Verify entries** panel opens. Each row shows the start number, what is missing and the participant's classes.

   ![The Verify entries panel listing dancers without a license number](/assets/images/verify-entries/verify-entries-panel.png)

3. Click **Open entry** on a row to open that participant and fix it, for example by adding the license number.
4. To work through all findings in one go, click **Show these *N* in the list**. The participants list then shows only those participants, and a **Verify findings** tag appears next to the filter buttons. Click **×** on the tag to show all participants again.

   ![The participants list showing only the participants Verify found, with the Verify findings tag](/assets/images/verify-entries/verify-entries-filter.png)

5. When you have fixed them, click **Verify again** to run the checks again. When nothing is found, the panel says "No problems in the *N* entries that could be checked".

## Step 4: Check the setup

1. On **Participants**, open each class and check that the right participants are in it, and that nobody is missing a class or a start number.
2. Add the judges and give every class a panel. See [Judges](/manager-guide/judges/).
3. Open [**Problems**](/manager-guide/validator/). It checks the setup for you, for example start-number conflicts, rounds without a panel and dancers in two rounds at once.
4. [Run one rehearsal round](#run-one-rehearsal-round) from start to finish.

The setup is done when:

- All classes exist, with a name, a short code and the right Federation Class.
- All rounds exist, with a schedule item, a floor and the right number going through.
- Participants are brought in, numbered and in their classes.
- Judges are added, and every class has a panel.
- One rehearsal round has been run from start to finish.
- **Problems** says "No problems — ready to run".

### Run one rehearsal round

Run one round at your desk before the event day. For the full rehearsal at the venue, with projector and tablets, see [Test run and venue rehearsal](/manager-guide/test-run/).

1. Pick a test class and open its first round. Click **Run in Live →**.
2. Click **Start judging**.
3. Mark the round as the judges would.
4. Close judging, confirm the round and publish the test results with **Publish results…**.
5. Check the printouts: heat list, judging sheet and results.

If anything fails, fix it before you start the real rounds. Each step of a round on the day is described in [Live operations](/manager-guide/live-operations/).

For step 3, someone has to mark as a judge. Marks are only given in the Judging app, by a judge on the round's panel: Scrutineer has no button that makes up marks or results.

- In a practice event, **Judges** has **Judge it myself**. It adds you as a judge, creates a panel, seats you on it and uses the panel for your classes. In a live competition the button is **Add me as a judge**, and you seat yourself on a panel. See [Judges](/manager-guide/judges/).
- The **Demo** in the Judging app's menu does not put marks in your round. It shows made-up teams, and nothing you mark there is saved.

## Data transfer

The **Import & export** tab of **Registration** fills the start list and downloads the results. What it shows first depends on where your entries come from.

**When the event has sign-ups,** the tab starts with **Update the start list from the sign-ups**. Press **Update the start list…** to bring over the approved sign-ups of the classes you tick (see [Update the start list](/manager-guide/entries-and-participants/#updateimport-participants)). Importing a file is folded away below it, because you should not mix entries from a file and entries from sign-ups in the same competition. If you do need it, press **Import from a CSV file instead** and the upload opens.

![Import & export at an event with sign-ups: Update the start list from the sign-ups comes first, and the file import is folded away](/assets/images/registration/import-folded.png)

![The same tab with Import from a CSV file instead pressed: the upload of a file has opened](/assets/images/registration/import-open.png)

**When nobody has signed up,** the tab starts with **Import registrations**, where you upload a file. Use it for a competition without online registration.

![Import & export at an event without sign-ups, with the upload of a file first](/assets/images/registration/import-no-sign-ups.png)

Further down are the downloads, and **Danger zone — reset results, delete all entries**.

**Import registrations** shows a preview of what will be added and updated before anything is saved. You can upload the same file again: participants already there are updated and new ones are added. Participants no longer in the file leave their classes only when you tick **Take out *N* entries that are not in the file**; entries with marks are kept.

### The import file

**Import registrations** takes one `.csv` file. It has the same layout as the result file from **Download .csv file**, so a downloaded result file can be uploaded again.

- **Separator:** semicolon, comma or tab. Scrutineer uses the one that splits the row of column names into the most columns.
- **Text:** save the file as UTF-8. A file that is not UTF-8 is read as Western European (ISO 8859-1).
- **Lines that start with `#`** above the column names are skipped.
- **The first other line holds the column names.** They must be spelled exactly as in the table, capital letters included. If one column is called `Class name`, Scrutineer reads the English names. Otherwise it reads the Swedish names. Columns with any other name are ignored.
- **No column has to be there**, but every participant needs a class, in **Starting class** or **Original class**. The preview marks a row without one **Missing class name**.

| English name | Swedish name | What it holds |
|---|---|---|
| `Class name` | `Klassrubrik` | A class title. A row with a value here is a heading, not a participant: the title goes for the rows under it, when their class is created. |
| `Startnr` | `Startnr` | The start number. Empty means no number yet. Two participants of a class with the same number are marked **Duplicate start number**. |
| `Plac` | `Plac` | The place. `S` means the participant has withdrawn. So does `C` in a file with English names. |
| `Points` | `UP` | The promotion points earned at this competition. |
| `Team name` | `Lagnamn` | The team name of a group or formation. Leave it empty for an entry that is called after its dancers. An entry with more than three dancers needs one. |
| `Name 1`, `Name 2`, `Name 3` | `Namn 1`, `Namn 2`, `Namn 3` | The first three dancers. For more, see [Teams with more than three dancers](#teams-with-more-than-three-dancers). |
| `Club` | `Klubb` | The club's short code. |
| `Original class` | `Klass` | The class's short code. Used as the class when **Starting class** is empty. |
| `Starting class` | `Startar i` | The short code of the class the participant starts in. A class with exactly this short code is used. If there is none, the class is created. |
| `Starting round` | `Startande runda` | The round the participant starts in. |
| `Warning`, `Note` | `Varning`, `Notering` | A warning and a note on the participant. |
| `Club 1`, `Club 2`, `Club 3` | `Klubb 1`, `Klubb 2`, `Klubb 3` | The club of each dancer. |
| `Lic 1`, `Lic 2`, `Lic 3` | the same | The license number of each dancer. |
| `Person-ID 1`, `Person-ID 2`, `Person-ID 3` | the same | The person ID of each dancer. |
| `Year 1`, `Year 2`, `Year 3` | `Född 1`, `Född 2`, `Född 3` | The birth year of each dancer. |
| `Show name` | `Shownamn` | The name of the show. |
| `Country`, `City`, `Choreographer` | `Land`, `Stad`, `Koreograf` | **City** and **Choreographer** are cut at 128 characters. |
| `Complete clubs` | `Fullständiga klubbnamn` | The club's full name. |

#### Teams with more than three dancers

A file can hold every dancer of a group or formation. Add columns for dancer 4, 5 and so on, with the number last, without skipping a number:

| English name | Swedish name | What it holds |
|---|---|---|
| `Name 4` | `Namn 4` | The dancer's name. |
| `Club 4` | `Klubb 4` | The dancer's club. |
| `Year 4` | `Född 4` | The dancer's birth year. |
| `Lic 4` | the same | The dancer's license number. |
| `Person-ID 4` | the same | The dancer's person ID. |

Only the name column is needed. The others are there if you want them.

- Put the team's name in `Team name` and its dancers in the name columns, starting with `Name 1`.
- A team with more than three dancers needs a name. If one is missing, nothing is imported, and the page lists the rows under "An entry with more than three dancers needs a team name." Write the names in the file and choose it again.
- A file without these columns works as before.
- The file from **Download .csv file** has `Team name` when a participant in the competition has a team name or more than three dancers, and as many dancer columns as the largest team needs.

The import is refused when a participant it should add or change has no class in the competition, for example because you unticked the new classes in the preview. It then answers "Some participants are in a class that isn't in the competition. Tick the new classes in the import, or untick those participants."

## Troubleshooting

| What you see | Why | What to do |
|---|---|---|
| A round can't be started: "Add participants to put them in the round". | The round has no participants yet. | Click **Add participants** on the round. See [Put the participants in their first round](#put-the-participants-in-their-first-round). |
| **Start judging** is greyed out, with "Assign a judging panel to this class or round before starting judging." | Neither the class nor the round has a judging panel. | Give the class a panel on the **Classes** tab of **Judges**. See [Judge panels](/manager-guide/judge-panels/#classes). |
| A participant is not in the class. | The sign-up is not approved, or it was approved after you last updated the start list. | Approve it and [update the start list](/manager-guide/entries-and-participants/#updateimport-participants). For a participant added by hand, check the class on the entry. |
| A panel cannot be changed. | A panel locks once a round that uses it has scores. | See [When assignment locks](/manager-guide/judge-panels/#when-assignment-locks). |
| A file import put participants in the wrong class. | The file names the wrong class for them. | Correct the file and upload it again on **Import & export**. The preview shows what will change. |

## Related pages

- [Adding rounds by hand](/manager-guide/rounds-by-hand/): single rounds, second chance and B-final
- [Judges](/manager-guide/judges/): judges, panels and which panel judges each class
- [Schedule and conflicts](/manager-guide/schedule/): when each round is danced
- [Registration and check-in](/manager-guide/registration-checkin/): sign-ups, putting them on the start list, and start numbers
- [Problems](/manager-guide/validator/): every setup check and how to fix it
- [Test run and venue rehearsal](/manager-guide/test-run/): proving the setup with real devices
