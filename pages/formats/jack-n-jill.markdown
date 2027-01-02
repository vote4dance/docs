---
layout: page
title: "Jack'n'Jill"
description: "Set up and run a Jack'n'Jill competition: dancers enter alone as leader or follower, and are drawn into couples for the final."
permalink: /jack-n-jill/
parent: Classes, rounds and judges
nav_order: 10
help:
  manager.comp.classes.jnj: in-scrutineer-beta-add-a-jack--jill
  manager.comp.classes.jnj-final: as-couples-or-individually
---

# Jack'n'Jill

In a Jack'n'Jill competition the dancers enter alone, as a leader or as a follower. The prelims
judge the leaders and the followers separately. For the final, leaders and followers are drawn
into couples, and the couples are judged.

In Vote4Dance one Jack'n'Jill is three classes: a leader class, a follower class and a final
class. The steps below set them up and run them, in the order you do it. Manager labels the
choice **Jack & Jill**.

## Prerequisites

- The event and the competition are created. See [Competition setup](/manager-guide/competition-setup/).
- You have Manager access to the event. See [Users, apps and devices](/manager-guide/users-and-stations/).
- You know how a round is run: started, closed, confirmed and published. See [Run a round](/manager-guide/live-operations/#run-a-round).

## 1. Create class triplet per category

For each category, for example Newcomer, you make three classes in one go:

1. In Manager, open **Classes** and click **Add class**.
2. Choose the **Division** and the **Discipline**.
3. Switch from **Single class** to **Jack & Jill**.
4. Three lists appear. Choose the federation's class for the **Leader**, the **Follower** and the **Final**.
5. Click **Save changes**.

![The Add class dialog with Jack & Jill chosen, and a class picked for leaders, followers and the final](/assets/images/jack-n-jill/class-initial.png)

You now have three classes:

1. The leader class, with **Class role** set to **Leader**.
2. The follower class, with **Class role** set to **Follower**.
3. The final class, which the two others are grouped under.

Keep all three, also when the competition only has a final.

If the classes already exist, open each leader and follower class with **Edit**, click **Group**,
choose the final class under **Group under** and set its **Class role**. See
[Step 1: Create classes](/manager-guide/competition-setup/#step-1-create-classes).

**Choose Jack & Jill classes, never a couple class.** For the leader, the follower and the final,
choose the classes your federation has made for Jack & Jill. In a class for couples, a dancer who
signs up alone can be refused.

### In Scrutineer (Beta): Add a Jack & Jill

{% include video.html key="manager-jnj-getting-started" %}

In Scrutineer (Beta), the new version of the Manager app, you don't pick the three classes
yourself. **Add a Jack & Jill** makes them and links them for you, based on your federation's
ready-made Jack & Jill when it has one.

1. On a new event's overview, the **Classes** step asks **What will dancers compete in?**
   Click **Jack & Jill**. You can also click **Add a Jack & Jill** on `Classes` at any time.

   ![The Classes step of the overview, with Federation classes, Jack & Jill and My own classes, or a file](/assets/images/jack-n-jill/scrutineer-checklist-choice.png)

2. The dialog starts with how a Jack & Jill works: dancers sign up alone as a leader or a
   follower, leaders and followers dance their prelims apart, and the best are drawn into
   couples for the final. That's why each Jack & Jill is three classes: Lead, Follow and the
   final. Tick the Jack & Jills you want, for example **Jack & Jill** and **Jack & Jill
   Senior**. Under each one you see its age group, ages and level, such as "Junior · 16–20".
   **What gets made** lists the classes, who signs up to each, and the federation's class it
   is linked to.

   ![Add a Jack & Jill with the three steps on top and the ages under each ready-made Jack & Jill](/assets/images/jack-n-jill/scrutineer-add-dialog.png)

3. Click **Add the Jack & Jill**. On `Classes`, the Lead and Follow classes sit under their
   Jack & Jill, and the Jack & Jill class says who its couples are drawn from. Dancers sign up
   to Lead or Follow; nobody signs up to the Jack & Jill class itself.

   ![Classes with a Jack & Jill, its Lead and Follow classes under it, and the rounds of each class](/assets/images/jack-n-jill/scrutineer-classes-nested.png)

4. Click **Plan rounds…**. Each Jack & Jill is one row: type how many **Leaders** and
   **Followers** you expect, and the row shows the rounds they dance apart, how many go on, and
   the final they're drawn into couples for. Under **Final judged** you choose whether the
   final is judged **As couples** or **Individually**; the sentence under it says what that means
   (see [As couples or individually](#as-couples-or-individually)). Click **Create without arranging**, or
   **Next: arrange the day** to place the rounds in your schedule.

   When you arrange the day, each Lead round and its Follow round get one round number, so they
   start together on the schedule (see [Lead and Follow share a round number](#lead-and-follow-share-a-round-number)).

   ![Plan rounds with a Jack & Jill as one row: leaders, followers, the semi-finals, how the final is judged and the final for 6 couples](/assets/images/jack-n-jill/scrutineer-plan-rounds.png)

   If the rounds would send more leaders than followers to the couple final, or the other way
   round, the row says so, and you can choose one number for both (see
   [The same number of leaders and followers to the final](#the-same-number-of-leaders-and-followers-to-the-final)).

   No one needs to have signed up yet: type how many leaders and followers you expect, and plan
   again with the real numbers when sign-ups close. On the event's overview, the **Rounds** step
   offers **Plan rounds…** for this before anyone has signed up. You don't need test dancers for
   this. Test dancers are for trying out the day, and they stay in the event.

   Once dancers have signed up, **Leaders** and **Followers** start from the approved sign-ups as
   well, for example "40 are sign-ups", so you don't have to bring them into **Participants** first
   (see [Plan the rounds of many classes at once](/manager-guide/competition-setup/#plan-the-rounds-of-many-classes-at-once)).

   ![The overview's Rounds step offering Plan rounds before anyone has signed up](/assets/images/jack-n-jill/scrutineer-plan-ahead.png)

   If your federation has no ready-made Jack & Jill, the rounds come from standard Jack & Jill
   rounds: prelims where judges cross the dancers they want to see again, with alternates, and
   a final judged by placement. Up to 16 leaders or followers dance one prelim before the
   final. You can change every round afterwards.

#### The same number of leaders and followers to the final

The rounds are planned for leaders and followers separately. With different numbers of each, the
rules can send more of one role to the couple final than of the other. With 36 leaders and 45
followers, for example, the row in **Plan rounds** can say "The rounds send 11 leaders and 15
followers to the same final, so 4 followers have no partner."

![A Jack & Jill in Plan rounds: 11 leaders and 15 followers would go to the same final, with 11 of each, 15 of each and a box for another number](/assets/images/jack-n-jill/scrutineer-same-number.png)

Next to **Send the same number of both** you choose:

1. Click one of the suggestions, for example **11 of each** or **15 of each**, or type another
   number in the box.
2. Check the row: the last round before the final now sends that many on for both roles, and
   **Couples in the final** shows the same number.
3. If you change your mind, click **Go back to 11 leaders and 15 followers**.

If you open **Plan rounds** again before anyone is in the rounds, it keeps the number they were made with.

Scrutineer (Beta) doesn't say which number is right. Check your federation's rules, or ask the
chief judge. The rounds before that can still send on different numbers of leaders and followers.
To change how many go through those rounds, click **Change how many go through** (see
[Change how many go through](/manager-guide/competition-setup/#change-how-many-go-through)).

You can mix: a Jack & Jill can sit next to the federation's couple classes in the same event.

Don't use a couple class, such as a federation's adult couple class, for a Jack & Jill: its
rounds and rules are made for fixed couples, and a dancer who signs up alone can be refused.
Scrutineer helps you here:

- If you search the federation's list for "jack", "jnj" or "mix & match" and nothing matches,
  the list explains this and offers **Add a Jack & Jill instead**.

  ![The federation's class list after a search for mix & match, offering Add a Jack & Jill instead](/assets/images/jack-n-jill/scrutineer-picker-search.png)

- If you name a class like a Jack & Jill, for example "Jack N Jill", the class dialog and the
  class list show **Looks like a Jack & Jill. Make it one?** Click the button next to it to add
  a Jack & Jill instead, or to make the class you have into one.

  ![The Add class dialog with Jack N Jill typed as the name, and the suggestion to add a Jack & Jill instead](/assets/images/jack-n-jill/scrutineer-name-nudge.png)

- If a class where dancers sign up alone is linked to a class for couples, the class list and the
  class dialog warn you, for example: **Linked to Bugg Vuxen, where dancers sign up together.
  Dancers can't sign up alone.** The button next to the warning fixes it:

  ![A Jack N Jill class in the class list with the warning that it is linked to Bugg Vuxen, and the button Make it a Jack & Jill](/assets/images/jack-n-jill/scrutineer-wrong-link.png)

  - **Make it a Jack & Jill** shows for a whole Jack & Jill made as one class. The dialog asks for
    the **Ready-made Jack & Jill it is based on**, when your federation has any. Choose the one
    with the right age group and click **Save changes**.

    ![Make Jack N Jill a Jack & Jill, asking for the ready-made Jack & Jill that replaces Bugg Vuxen](/assets/images/jack-n-jill/scrutineer-make-jnj.png)

  - **Edit Jack & Jill** shows in the class list for a leader or follower class that already belongs
    to a Jack & Jill. Choose the ready-made Jack & Jill there, and all three classes get the right link.
  - **Link to…** shows for any other leader or follower class. Choose your federation's Jack & Jill
    class for that role, or **Remove the link**. In the class dialog, click **Save changes** afterwards.

  **Remove the link** only shows when it helps: a class with the same short code as one of the
  federation's classes would be linked to that class again. Change the short code first.

## 2. Run Round guide

Create the rounds of each of the three classes with the Round guide:

1. On **Classes**, click **Round guide** under the class.
2. Fill in **Select a federation**, **Division**, **Discipline** and **Federation Class**, the
   **Schedule item** the rounds belong to, and the **Number of Participants** you expect. A
   **Setup** and a **Floor** are optional.
3. Click **Preview** to see the rounds, then **Create rounds**.

![The Round guide dialog for a leader class, with six participants](/assets/images/jack-n-jill/round-guide.png)

The Round guide refuses a class that already has participants in its rounds: "Cannot create
rounds from guide if participants are already present".

When all three classes are done, the leader class and the follower class have the prelims, with
the same round names in both, and the final class has the final. Check that the leader and
follower classes have no final of their own.

The final class can also have more than one round, for example a ranking round, duels and then
the final. The couples are drawn into its first round, and the later rounds fill from the round
before them like in any other class.

![The Classes page: the final class with one Final round, and the leader and follower classes with Prelims and Semifinal](/assets/images/jack-n-jill/class-setup.png)

Then check the last round of the leader class and of the follower class. This is the round the
finalists are drawn from:

- On the round's **Priority** tab, **Round priority setting** is **Alternates**. The round then
  marks each dancer as through or as an alternate. Without it nobody can be drawn into couples.
- On the round's **Settings** tab, **Number of alternates** is how many alternates you want. See
  [Number of alternates](/manager-guide/competition-setup/#number-of-alternates).
- Its **Judging type** is one that gives yes marks and alternates. In the picture it is "Points
  Yes+Alternates". The judging types come from your federation, so yours can have another name.

**Problems** checks this for you: that each leader and follower class has exactly one partner
class, that their rounds match, and that the last round uses **Alternates**. See
[Problems (setup checks)](/manager-guide/validator/#checks).

## 3. Build schedule and assign round numbers

1. Place the rounds on the schedule. See [Placing a round](/manager-guide/schedule/#placing-a-round).
2. On the **Schedule** page, tick the rounds.
3. Click **Assign round numbers**, enter a **Starting round number** and confirm.

The rounds are numbered in schedule order. A leader round and the follower round of the same
name that follow each other get the same number, so they are announced and danced as one. The
final gets the next number.

![Three rounds ticked on the Schedule page: the leader and follower prelims share number 1, the final has number 2, and Assign round numbers is under the list](/assets/images/jack-n-jill/assign-beat.png)

See [Round numbers](/manager-guide/schedule/#round-numbers).

### Lead and Follow share a round number

The Lead and Follow rounds of a Jack & Jill are danced together, so they should start at the same
time. The schedule times rounds side by side only when they share a round number and stand next
to each other in one schedule item. Without that, it times the Follow round after the Lead round,
and every time after it comes out too late.

Vote4Dance keeps each pair together for you:

- **Plan rounds** gives each Lead round and its Follow round one round number when you arrange
  the day. When two Jack & Jills dance side by side on two sections of one floor, their rounds
  share the number too. The number fits into the numbers the day already has, and the rounds
  after it move up one.
- **Synchronize heats with …** on a round page gives the two rounds one number if they have
  none.
- When you move a Lead or Follow round on the **Schedule** page with **Move to…** or by dragging,
  its partner comes along.

The pair then starts together, and the next round starts when the longer of the two has ended.

![The Schedule page: each Lead and Follow round shares its round number with the other Jack & Jill on the other section, and all four start at 18:10](/assets/images/jack-n-jill/schedule-shared-numbers.png)

If a pair still ends up apart, for example after you typed a number by hand, **Problems** shows
**Lead and Follow timed apart** with **Put together**. See
[Lead and Follow timed apart](/manager-guide/validator/#lead-and-follow-timed-apart).

## 4. Configure registration

Dancers enter the leader class or the follower class. Nobody enters the final class: its couples
are drawn on the day.

1. In Scrutineer, open **Registration** and the **Prices & dates** tab.
2. Open the price group and press **Edit** beside **Classes**.
3. Tick the leader class and the follower class, and press **Save**. The price group counts the two as one class.

For an event where a dancer's level decides which class they may enter, as in WSDC events, add a
rule to each class:

1. On the price group's page, click the class under **Classes**.
2. Press **+ Registration rules** and choose the condition **Level**, for example **Level** **Equal To** `NOV`.
3. Press **Save**.

Vote4Dance reads the dancer's level from the federation's own register, such as the WSDC
registry, with the federation ID on the dancer's account. A dancer the rule keeps out is told
"Denied, your *role* level is *level*", with their own role and level filled in.

When the class has fewer places than dancers who want them, or leaders and followers should stay
even, let Vote4Dance give the places in turn: choose **As places allow** for the price group, and
set the places per role and the largest difference between the roles. See
[As places allow](/manager-guide/registration-periods/#as-places-allow) and
[Leaders and followers](/manager-guide/leaders-and-followers/).

See [Who can enter](/manager-guide/registration-periods/#registration-rules-and-requested-information).
For a WSDC competition, **Verify** on the participants compares each leader's and follower's
level with the class they entered: see [Verify entries](/manager-guide/competition-setup/#verify-entries).

## 5. Judges and run-time execution

### The panel

Use one panel for the leader class, the follower class and the final class. On the **Judges**
page, open the **Classes** tab, tick the three classes and choose the panel on one of them. See
[Classes](/manager-guide/judge-panels/#classes).

If the chief judge does not rank the dancers in the prelims, seat them as **Chief judge (out)**:
their marks do not count in the result and only break ties. See
[Chief judge](/manager-guide/judges-on-the-day/#chief-judge).

### The prelims

Run each leader and follower round as usual: **Start judging**, then **Close round** when the
judges are done. Before you confirm the last round of each class, set how many go through and how
many are alternates, and click **Update priority**: see
[Rounds that use priority](/manager-guide/live-operations/#rounds-that-use-priority). Then press
**Confirm round**.

In Scrutineer (Beta), the round page of a leader round and of the follower round of the same
name has a **pair header** above the status card. It shows both rounds together, so you do not
have to switch between the two pages.

![The pair header on a leader round, with the class chain above it](/assets/images/manager-live/pair-header.png)

The pair header shows:

- **Both roles' state**, for example **Being judged** for the leaders and **Published** for the
  followers, with how many go through and how many are alternates.
- **Which judge still has to hand in which role**, such as "Judge B has handed in the leaders, not
  the followers yet".
- **A warning when the heats do not match.** The leaders' and the followers' heat 1 are danced
  together, so the two rounds need as many heats, and heats of the same length. When one role has
  fewer dancers, the missing partners should be in the last heats, so dancers from the first heats
  can dance again. The warning says what differs, and **Match the followers to the leaders** (or the other way round) fixes
  it after you confirm. The role with more dancers keeps its heats; the other role gets as many
  heats, spread over by start number, so an order you arranged by hand is replaced. The heat length
  is copied too.
- **How the heats pair up on the floor**, heat by heat.
- **The couples the cuts will make**, for example "15 leaders and 15 followers: 15 couples for
  the Final, 3 alternates on each side". On the last round before the draw it also warns when one
  role would be left without a partner, and what you can do about it before you confirm.
  Judging and the number going through are checked for both roles too.

![The pair header when the heats do not match](/assets/images/manager-live/pair-header-heats-mismatch.png)

If you start a round while the heats do not match, Scrutineer (Beta) asks first:

- **Match and start** matches the heats and starts judging.
- **Start anyway** starts judging with the heats as they are.
- **Cancel** goes back without changing anything.

![The question The heats do not match. Start anyway? with Cancel, Start anyway and Match and start](/assets/images/jack-n-jill/start-heats-mismatch.png)

Autopilot does not ask and does not match the heats, so match them before you let it start the
round. **Problems** lists every pair that does not match, and can match them all at once: see
[Lead and Follow heats that don't match](/manager-guide/validator/#lead-and-follow-heats-that-dont-match).

The buttons in the header act on both rounds at once:

| Button | What it does |
|---|---|
| **Start both** | Starts judging in the leaders' and in the followers' round. |
| **Close both…** | Closes judging in both, and asks first when a judge has not handed in. |
| **Confirm both** | Confirms both rounds. On the last round before the draw it asks first when the sides are uneven. |
| **Publish both…** (in the **···** menu) | Puts both results online together. |
| **Draw partners →** | Opens the partner draw once both rounds are confirmed. |

Each button also has a version for one role only, such as **Start the leaders only**. The class chain
above the header shows the rounds of both roles, the draw and the couple final; click one to open it.

#### When a dancer who went through withdraws

If a leader or a follower withdraws before the semifinal, or another round before the draw, open
that round for their role in Scrutineer (Beta). It offers the first alternate, for example
**Fill the place with 626 (Alt 1)?** Press **Fill the place…** and then **Add 1**. The alternate
dances in the heat that is short, so the leaders and the followers still match, and the other
alternates move up. See
[A dancer withdraws after going through](/manager-guide/live-operations/#a-dancer-withdraws-after-going-through).

Before the couple final, you bring in the alternate in the partner draw instead.

#### When alternates are tied

The header can say **No tie at the cut** while alternates still share a place. It then also says
which place, for example **Alternates tied: 4 for Alt 1**, in the box of the role it is about. The tie
doesn't change who goes through, but it has to be settled before that role's results are confirmed:
press **Confirm both**, and Scrutineer (Beta) asks you how to settle it.

![The pair header with no tie at the cut, and four leaders tied for the first alternate place](/assets/images/manager-live/pair-header-alternates-tied.png)

### On the floor: the Lineup and Speaker apps

A leader round and the follower round with the same round number are danced together, so the
**Lineup** app and the **Speaker** app show them as one list. Each heat shows the leaders on the
left and the followers on the right, side by side, in the order they stand: the leader and the
follower at **#1** dance together, then **#2**, and so on. The header names the Jack & Jill and the
round being danced, with the judging and how many go through. The round danced first is on top.

One role can have more heats than the other, for example one heat of leaders and three of
followers. Heat 1 then shows both roles, and heats 2 and 3 show the followers alone.

In both apps:

- **Active heat** marks the heat that is on the floor. The number next to **Heat 1** is how many
  couples dance in it.
- **Start number** and **Name** switch between big start numbers and start numbers with names.
- Tap a dancer's start number when the dancer has lined up. The circle fills in, and the tag
  next to **Leader** or **Follower** goes from **Not ready** to a percentage, then **Ready** when
  everyone on that side is there. Tap again to take it back.
- The **⋮** next to each dancer opens a menu for that dancer only. The partner on the other side
  stays where they are:

  | Menu item | What it does |
  |---|---|
  | **Move to earlier heat** | Moves the dancer to the heat before. |
  | **Move to later heat** | Moves the dancer to the heat after. |
  | **Send to last heat** | Moves the dancer to the last heat, for example one who is not here yet. |
  | **Cancel dancer** | Takes the dancer out of the whole competition, after you confirm. **Un-cancel dancer** in the same menu brings them back. |

  A dancer cannot be moved out of or into a heat that is done.

#### The Lineup app

The person at the floor entrance uses the Lineup app to line up the next heat. Choose the floor
under **Select floor to filter** and press **Lineup**: the leaders' and followers' heats are shown
together.

![The Lineup app with heat 1 of a Jack'n'Jill prelim: leaders on the left, followers on the right, paired by place](/assets/images/jack-n-jill/lineup-heat.png)

1. Call the dancers of the next heat to the entrance, leaders and followers.
2. Tap each dancer's start number when they are there, until both sides say **Ready**.
3. If a dancer is missing, use the **⋮** next to them, for example **Send to last heat**. The
   dancers after them on the same side move up a place, so the later places get new partners.
   Check that both sides of each heat still have as many dancers.

![The menu next to a leader: Move to earlier heat, Move to later heat, Send to last heat and Cancel dancer](/assets/images/jack-n-jill/lineup-dancer-menu.png)

The Lineup app has no **Done** and no **Rotate**. The heat on the floor moves on when the
speaker or the scrutineer marks it as done.

#### The Speaker app

The Speaker app shows the same list under **Lineup**, with two more buttons on the heat on the
floor.

![The Speaker app with heat 1 of a Jack'n'Jill prelim: Done at the top, and Rotate above the leaders and above the followers](/assets/images/jack-n-jill/speaker-heat.png)

- **Rotate** changes partners during a heat. Press it above the leaders or above the followers.
  The dialog draws a random number: that is how many places that side moves along to get a new
  partner. Drag the slider to set the lowest and highest number it can draw, and press
  **Rotate - Leader** (or **Rotate - Follower**) to draw. Press it again to draw another number.
  If you picked a screen under **Overview**, the screen button in the dialog shows the number in
  the hall. **Rotate** only draws and shows the number: the list stays as it is.

  ![The Rotate dialog for the leaders of heat 1, with 5 drawn between 1 and 6](/assets/images/jack-n-jill/speaker-rotate.png)

- **Done** marks the heat as danced, for the leaders and the followers at once. When only one role
  has that heat, it is marked for that role alone. The heat says **Heat danced**, and the next heat
  is now **Active heat**. Press **Done** again to take it back.

When the judges have handed in for one role, that role leaves the list. The other role stays, with
its heats and **Done**, until its judges have handed in too. Then the next round on the schedule
shows.

#### When a heat has more of one role

With uneven numbers of leaders and followers, someone has to dance once more so that everyone in
the heat has a partner. The Speaker app and the Lineup app say so with a yellow box on the heat, for
example **1 Follower short in this heat**. The same box is on the **Say now** card in the Speaker
app and the **Line up next** card in the Lineup app when that heat is next.

![Heat 2 in the Speaker app with four leaders and three followers: 1 Follower short in this heat, someone who has already danced has to dance again](/assets/images/jack-n-jill/heat-short-of-follower.png)

1. Look through the heats before the round starts. The box is there from the beginning, so you know
   early which heat is short, and of which role.
2. Ask for a dancer in that role. The apps do not choose who it is.
   - From heat 2 on, the box says **Someone who has already danced has to dance again.**
   - In heat 1 nobody has danced yet, so it says **Someone from another heat has to dance in this
     one too.**
3. When the heat has been danced, the speaker presses **Done** and the box goes away.

Dancers who are withdrawn are not counted, so the box can also come up when someone withdraws
during the round. If the round has only one heat, the box only says how many are short.

If the box is on the heat but not on the **Say now** card, the leader round and the follower round do
not have the same round number. See
[Lead and Follow share a round number](#lead-and-follow-share-a-round-number).

#### Read out who goes through

Open **Results** in the Speaker app. The leader round and the follower round are listed there, each
with who goes through.

![Results in the Speaker app: the leaders who go through, with Done below](/assets/images/jack-n-jill/speaker-results-prelim.png)

1. Read out who goes through.
2. Press **Done**. The round is published and leaves the list on every device with the Speaker app.

**Results** only lists rounds that are not published yet. When autopilot runs the round, it
publishes as soon as the round is confirmed, so the round is not listed. Open the round under
**Schedule** instead: who goes through is under **Results** on its page.

### Draw the couples

The couples are made in the Speaker app, in the first round of the final class. When the final
class has one round, that is the final. The round page in Manager reminds you with
**Merge competitors**, "Add and merge competitors in the Speaker app", and the button **Open
Speaker app**.

1. In the Speaker app, open **Lineup** and the first round of the final class. The
   **Merge competitors** card only shows on that round.
2. The **Merge competitors** card lists the dancers who went through, under **Leader** and
   **Follower**. The alternates are under **Removed**, marked **Alt 1**, **Alt 2** and so on. To
   bring one in, for example when a finalist withdraws, add them with the plus on their row. To
   take a dancer out, use the button at the end of their row.
3. Choose how to pair, at the top right of the card:
   - **Shuffle**: the dancers are paired row by row, the first leader with the first follower.
     Click **Rotate** above a column to move that column on, as a **Circle** or as a **Line**, until
     the order is the one you want. Then click **Ok** to make the couples.
   - **Draw for Dance**: "Select a dancer and then click on partner to pair them up". Each couple
     is saved as you make it. Select the two again to undo one couple.
4. You see "Competitors merged". Each pair is now a couple in the first round of the final
   class.

![The merge card in the Speaker app with Shuffle chosen: 15 leaders and 15 followers side by side, Rotate above each column, the alternates under Removed, and Ok at the bottom](/assets/images/jack-n-jill/merge-teams.png)

The reset button next to **Ok** starts over. It also deletes the heats of that round, so use it
before the round is on the floor, not during it.

## 6. Judge the final and publish

### As couples or individually

In **Plan rounds** you choose under **Final judged** how the final is judged:

- **As couples**: the leaders and followers who go on are drawn into couples. The judges place
  the couples, and both partners get their couple's place. This is the usual way.
- **Individually**: leaders and followers dance the final apart, like their prelims. The judges
  place each dancer, and there is a leaders' result and a followers' result.

The sentence under the choice in **Plan rounds** says what happens with your numbers.

You can change your mind after the rounds are made, as long as nobody is in them yet: choose the other
way in **Plan rounds** and create again. The old final is replaced, and on **Classes** the Jack & Jill
says **Judged individually** when the final is danced apart.

### Run the final


1. Run the final like any other round: **Start judging**, **Close round**, **Confirm round**. The
   judges now mark the couples.
2. Press **Publish results online** on the final, and on the leader and follower rounds you want
   the public to see. See [Run a round](/manager-guide/live-operations/#run-a-round).
3. The round page of a class in a group can show a warning about the order to confirm in. Follow
   it: see [Classes in a group](/manager-guide/live-operations/#classes-in-a-group).
4. When every class of the competition is done, press **End competition** on the event overview.
   See [Close the competition](/manager-guide/post-event/#close-the-competition).

### Present the leaders' and the followers' winner

When the final is judged individually, **Results** in the Speaker app has one list for the leaders
and one for the followers, each with its own first place. The class name above the list says which
role it is.

1. Confirm both finals before the prize ceremony starts, so the speaker has both lists.
2. Tell the audience that leaders and followers were judged separately, so the two winners did not
   necessarily dance together.
3. Present one role place by place with **Show**, then press **Done**. Take the other role next.

If the second final is confirmed while the speaker presents the first, its list comes last on the
page. The list the speaker is reading from stays where it is.

Let the speaker publish the finals with **Done**. If someone publishes a final from Manager, it
leaves **Results** at once on every device, also while the speaker is presenting it. The speaker
then finds it under **Schedule**.
