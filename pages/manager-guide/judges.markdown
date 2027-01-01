---
layout: page
title: Judges
description: "Set up the judging of a competition: who judges, which panel each judge sits on, and which panel judges each class and round."
permalink: /manager-guide/judges/
parent: Classes, rounds and judges
nav_order: 3
help:
  manager.comp.judges: ""
  manager.comp.judges.judges: judge-list
  manager.comp.judges.earlier: judges-from-earlier-events
  manager.comp.judges.types: judge-types
  manager.comp.judges.cantRemove: when-a-judge-cant-be-removed
  supervisor.judges: ""
  supervisor.judges.judges: judge-list
---

# Judges

For organizers and scrutineers who set up the judging of a competition. On the Judges page you decide who judges, which panel each judge sits on, and which panel judges each class and round.

In Scrutineer, open **Judges** in **Setup**. People with the **Supervisor** app get the same page as the **Judges** tab of the Supervisor app.

The guide to it is on four pages:

| Page | What is on it |
|---|---|
| **Judges** (this page) | Adding and inviting judges, the judge list and letters, PINs, the demo, judge types, removing a judge, and the judge's own notes. |
| [Judge panels](/manager-guide/judge-panels/) | Seating judges on panels, judge needs, letting Vote4Dance suggest seats, problems with the panels, the panel of each class and round, and when panels lock. |
| [Judge schedules](/manager-guide/judge-schedules/) | A schedule for each judge: printed, in the Judging app and in the invitation email. |
| [Judges on the day](/manager-guide/judges-on-the-day/) | A judge who can't come or can't judge one class, replacing a judge who has given marks, and separating tied positions. |

The page has four tabs:

| Tab | What you do there |
|---|---|
| **Judges** | Add and invite judges, give them letters, reset PINs, see each judge's needs, and print each judge's schedule. |
| **Judging panels** | Seat judges on panels in one grid, let Vote4Dance suggest seats, and handle a judge who can't come. See [Panels](/manager-guide/judge-panels/#panels). |
| **Classes** | Choose the panel for each class, and give single rounds a panel of their own. See [Classes](/manager-guide/judge-panels/#classes). |
| **Tablets** | The tablets you hand out to the judges, who is on each, and their PINs. See [Judge tablets](/manager-guide/users-and-stations/#judge-tablets). |

Above the tabs, the page lists any [problems with the judging panels](/manager-guide/judge-panels/#problems-with-the-panels).

Until the competition has judges and a panel, **Get the judging ready** above the tabs takes you through it in four steps: **How many judges per class?**, **Add the judges**, **Seat them on a judging panel** (with **Put everyone on one panel** for a small event, or **Set up panels myself**) and **Give each class its panel**. In a practice event, **Judge it myself** adds you as the only judge and sets up a panel for your classes in one click.

In an event with several competitions, each competition has its own judges and panels. In Scrutineer you are already in one competition; in the Supervisor app, pick it under **Competition** at the top of the page. See [Events with several competitions](#events-with-several-competitions).

Judges are not added under **People & access**, and they need no app tick there. Being on the judge list is what gives a person the Judging app for this event. See [Users, apps and devices](/manager-guide/users-and-stations/).

## Who can change judges

You need the **Manager** or **Supervisor** app on the event. Either one lets you add and remove judges, seat them on panels and choose the panel of a class or a round. The page is read-only once the event is **Closed** or **Archived**.

## Adding judges

**Add judges** under the judge list (on an empty list, in the middle of it) opens the **Add judges** dialog. There you tick the judges of your earlier events, or find anyone who has a Vote4Dance account. **Invite new judge** under the list is for someone who has no account yet.

Adding a judge sends nothing. A judge gets an email only when you press **Send invitation** or **Notify**; see [Invitations](#invitations).

### An existing account

At the bottom of the **Add judges** dialog, under **Not listed? Find them by name or e-mail**, type at least three letters of the judge's name, or their whole email address, in **Find a person by name or e-mail**. The search starts when you stop typing. Matching accounts appear with a shortened email address, such as j•••@g•••.com, and a count, such as `3x`, that shows how many competitions they have judged before. Searching by email needs the whole address.

Pick one: they join the selection, as if you had ticked them. People already on the judge list are marked **Already added**. Disabled accounts are not listed.

### Invite by email

Use **Invite new judge** under the judge list, or **Invite a new judge** at the bottom of the **Add judges** dialog, for someone who has no Vote4Dance account. The **Invite a new judge** dialog asks for:

| Field | Notes |
|---|---|
| **Email** | Required. Becomes the judge's username. |
| **First name**, **Last name** | Required. |
| **Nationality** | Required. Pre-filled with a guess from your browser. |
| **Language** | The language of the new account and of the invitation. Starts on your own language. |

While you type, the dialog searches for existing accounts by email and by name under **Possible existing accounts**. This is to stop you creating the same person twice:

- If one of them is the person, press **Use this account**. They are added as a judge on their existing account.
- If the email you typed already belongs to an account, the dialog says "A user with this email already exists — pick them from the list." and will not create a new one.
- If there are matches but none of them is the person, tick "I have reviewed the list above — none of these is the person I want to invite." to go on.

**Create new judge account** creates the account and adds the person as a judge. The dialog then opens the invitation for them. The invitation is not sent until you press **Send invitation** in that dialog.

### Judges from earlier events

You can add the judges you usually work with without searching for them one by one. Press **Add judges** under the judge list.

![Add judges under the judge list](/assets/images/judges/add-earlier-judges-button.png)

The **Add judges** dialog lists people who have judged before:

| Group | Who is in it |
|---|---|
| **Judged at your events** | Judges of earlier events where you have the **Manager** or **Supervisor** app. Those who judged at the most of your events come first, with how many and the last one, such as "4 of your events · last Spring Open 2026, Apr 2026". |
| **Judged in** your federation | Judges of the federation's other events, such as **Judged in Norges Danseforbund**. Only for events that belong to a federation, and only once you have run an event in that federation before, as **Manager** or **Supervisor**, or if you work for the federation. |

The first time you organize an event in a federation, you see only **Judged at your events**, or "No judges from earlier events yet. Find them by name or e-mail below."; find your judges with the search at the bottom of the dialog instead. Only names are shown, never email addresses. People who already judge in this competition are ticked and marked **Already added**.

![The Add judges dialog](/assets/images/judges/add-earlier-judges-dialog.png)

To add judges:

1. Tick the people you want. A long group shows its first eight; press **Show all** to see everyone.
2. To find someone, type part of their name in **Filter by name**. The lists are filtered while you type; this is not a search, so you can use it as much as you like.
3. To use a whole panel again, press one of your recent events under **Add a panel from an earlier event**, such as "Winter Trophy 2026 · Feb 2026 · 7". Everyone who judged that event and is not added yet is ticked. The six most recent of your events are offered.
4. Check the names next to **Selected:**. Press the × on a name to leave that person out.
5. Press **Add 5 judges** (the button counts the people you ticked). The dialog can't be closed while it works, and closes by itself when everyone is added.

![A panel from an earlier event selected](/assets/images/judges/add-earlier-judges-panel.png)

The judges get the next free [letters](#letters), and no email is sent. If someone could not be added, the dialog stays open, names them under **Not added**, and keeps them ticked so you can try again.

## Judge list

Each row has:

| Column | What it shows |
|---|---|
| **Letter** | The judge's letter. Type it in; it saves when you leave the field or press Enter. |
| Dot | Green when the judge has the Judging app open and connected; hover for battery level. |
| **Judge** | The judge's name, with a shortened email address under it, such as j•••@g•••.com, so you can tell judges with the same name apart. The full address stays private to the judge; invitations still reach it. |
| **Photo** | A photo used for this competition only, shown for the judge on screens and in judge lists. A judge without one shows a placeholder; their Vote4Dance ID photo is never shown here. |
| **Account** | See [Statuses](#statuses). |
| **Needs** | **None**, or **Set by supervisor**, **Sent by judge** or **New from judge** when the judge has [needs](/manager-guide/judge-panels/#judge-needs). Click it to open them. |
| **WDSF MIN** | Only in WDSF and [DanceSport Europe](/manager-guide/dse/) competitions. The judge's WDSF number. In WDSF competitions there is a lookup button too. |
| **⋯** | **Print schedule**, **Reset PIN** and **Remove from this competition**. See [Judge schedules](/manager-guide/judge-schedules/), [PIN](#pin) and [Removing a judge](#removing-a-judge). |
| Last | **Send invitation**, **Resend invitation**, **Notify** or **Notify again**, with the date of the last email under it. See [Invitations](#invitations). |

### Letters

Each judge has a letter. It is shown before the name on the panels, for example `B) Anna Berg`.

How a new judge gets a letter depends on how you add them:

| You add the judge | Letter |
|---|---|
| From an existing account: in **Add judges**, or with **Use this account** | The first letter from A to Z that no judge in the competition has. After Z it goes on with AA, AB, AC… |
| With **Create new judge account** | **A**, even when another judge already has it. |

So after you create new accounts, check that no two judges share a letter. Type a letter in the **Letter** column, or set them all at once.

**Set letters A, B, C…** under the judge list sets every judge's letter in one go. You are asked first: "This replaces the letters of all judges."

| Option | What it does |
|---|---|
| **By firstname** | Sorts judges by first name, then last name, and gives them A, B, C… After Z it goes on with AA, BB, CC… |
| **By lastname** | The same, sorted by last name first. |
| **Use as firstname** | Sets each judge's letter to their first name. |

## Statuses

The **Account** column shows:

| Status | Meaning |
|---|---|
| **Not invited** | The account has no password yet, and no invitation has been sent. |
| **Invited** | The account has no password yet, and an invitation has been sent. Hover to see the date. |
| **Active** | The account has a password, so the person can sign in. |
| **No email** | The account has no email address, so no invitation can be sent. |

The status describes the person's account, not this competition. A judge you add from an existing account is usually **Active** at once, even if you have never sent them anything.

### Invited judges can judge

There is nothing for a judge to accept. An **Invited** judge is on the judge list and on their panels like any other judge. What they have not done yet is choose a password for their account, and whether that matters depends on the device they judge on:

| The judge marks on | Needs a password? |
|---|---|
| A [judge tablet](/manager-guide/users-and-stations/#judge-tablets) you hand out | No. They pick their name on the tablet and choose a PIN. **Invited** judges are on the tablet's list too. |
| Their own phone, tablet or computer | Yes. They sign in to their account first, so they set the password with the **Set your password** button in the invitation email. The QR code on the [printed schedule](/manager-guide/judge-schedules/) and the [demo](#demo) need the same sign-in. |

If all your judges will mark on judge tablets, **Invited** judges need nothing more from you. If some will use their own devices, make sure those judges are **Active** before the day, and press **Resend invitation** for a judge whose link has expired.

The event's overview has a checklist item **Check the judges are Active**. It counts **Invited** judges as not done, even when they will mark on judge tablets, because Vote4Dance can't tell which judges will use one. For a judge who will use a judge tablet, you can leave it as it is.

## Invitations

<span id="in-scrutineer-beta"></span>Every judge with an email address has a button at the end of their row that opens the invitation dialog. Its label depends on the status, and on whether an email has gone out before:

| Status | Button | Email the judge gets |
|---|---|---|
| **Not invited** | **Send invitation** | "You have been invited to judge", with a **Set your password** button. The link expires after 7 days. |
| **Invited** | **Resend invitation** | The same email with a new link, valid for another 7 days. |
| **Active** | **Notify**, or **Notify again** once one has gone out | "You have been added as a judge", with a **Sign in** button and a reminder about "Forgot password". When the judge has classes to judge, the button reads **Open my schedule** and opens the Judging app. |

Once an email has gone out, its date shows under the button: **Invited** and the date for a judge who has not set a password yet, **Emailed** and the date for an **Active** judge.

![Notify and Notify again at the end of each judge's row](/assets/images/judges/judge-list-notify.png)

Once a judge has classes to judge, every invitation also lists **Your classes**: the rounds they judge each day, finals included, each with its estimated start. Set the times on the schedule and fill the panels before you send it. See [In the invitation email](/manager-guide/judge-schedules/#in-the-invitation-email).

The button is greyed out if the judge has no email address.

In the dialog:

- **Language** chooses the language of the email. It starts on the judge's own account language, or English. You can choose English, Svenska, Español, Suomi, Norsk, Nederlands, Deutsch or Français.
- **Email preview** shows the subject and text exactly as they will be sent, with the competition name and picture as the heading.

Every invitation also contains the [demo link](#demo). The email comes from the same sender as other Vote4Dance emails; see [Emails and the check-in QR code](/manager-guide/emails/). Send again as often as you need to; each send updates the date.

## PIN

There is no shared judge PIN. Each judge sets their own four-digit PIN on their own device the first time they open the Judging app. The app asks for it again when they come back, and locks itself after 10 minutes without use or with the screen hidden.

Closing the app or restarting the device does not sign the judge out. To sign out, the judge presses **Hand back tablet** between rounds; see [Hand back the tablet](/manager-guide/users-and-stations/#hand-back-the-tablet). The Judging app opens on **Judge screen locked** again, and the PIN is all the judge needs. A tablet you handed out goes back to the Judging app by itself; see [When a judge tablet restarts](/manager-guide/users-and-stations/#when-a-judge-tablet-restarts).

While the app checks the PIN, **Checking PIN…** shows under the boxes. A tablet that has been asleep sometimes wakes up without a working connection. The app then says "The server did not answer. Check the network and enter your PIN again." within a few seconds. The judge waits a moment for the tablet to reconnect and enters the PIN again; it was not wrong. A wrong PIN says "Incorrect PIN. Please try again." instead.

![The lock screen when the server did not answer](/assets/images/judges/pin-server-did-not-answer.png)

A judge has **one PIN for the whole event**. If they judge in several competitions of the same event, the same PIN works in all of them.

If a judge forgets their PIN, choose **Reset PIN** in the **⋯** menu on their row and confirm. The PIN is cleared for every competition in the event, and the judge sets a new one: on their own device the next time they open the Judging app, on a judge tablet after picking their name again. Every judge tablet signed in as the judge goes back to the list of names, so reset between rounds if you can. Marks already saved are kept. **Reset PIN** is greyed out until the judge has set a PIN.

Reset the PIN only for the same judge. If someone else is going to judge instead, [replace the judge](/manager-guide/judges-on-the-day/#replace-a-judge); otherwise their marks are saved in the first judge's name. In **Live**, the dialog has a **Replace judge…** link for this.

![Reset PIN in Live, with the link to replace the judge instead](/assets/images/judges/reset-pin-replace.png)

**Reset PIN** also unlocks a judge whose PIN was locked on the judge tablets after ten wrong PINs within 15 minutes. On the tablets, a locked judge shows greyed out with "PIN locked. Ask the organizer to reset it.", and the top of the **Judges** page says who it is, with a **Reset PIN** button. See [Wrong PINs](/manager-guide/users-and-stations/#wrong-pins).

## Demo

The judge demo lets a judge practise before the competition:

- It shows one practice round for each judging system used in the competition's rounds, filled with made-up couples. **Reset** starts a round again and **Next** moves to the next one. Nothing is saved.
- It needs a signed-in Vote4Dance account, but not a PIN.
- On the event page, a Manager who is not judging opens it with the **Judges** tile. It is also linked from every invitation email and from the **Demo** item in the Judging app's menu.

Open it yourself to see what your judges will see for the systems you have set up. It shows nothing until the competition has rounds.

## Judge types

A judge sits on a panel as one of five types. You choose the type when you seat the judge.

| Type | What it means |
|---|---|
| **Judge** | Marks the dancers; the marks count in the result. |
| **Trainee judge** | Practises by marking; the marks don't count in the result. |
| **Chief judge (in)** | Marks like the other judges and counts in the result; also breaks ties. |
| **Chief judge (out)** | Doesn't count in the result; their marks only break ties. |
| **Audience** | Scores come from public audience voting; counts toward final placements. |

The **Audience** judge follows the votes while the round is being judged and hands in by itself when the last of the other judges hands in; votes after that no longer change its result. It then shows as handed in with the other judges in the round's results. If you re-open the round and want the votes to count again, unlock the **Audience** judge there the same way as any other judge.

There is no observer type to choose.

When you seat a judge on the **Judging panels** tab, the seat menu says what each type does. The legend above the grid lists the letters used in the grid: **J** Judge, **C** Chief judge, **T** Trainee judge and **A** Audience. Hover over one of them to read what the type does. **How it works** in the menu and the legend opens this section.

The type is set per panel, so the same person can be a **Judge** on one panel and a **Trainee judge** on another.

Rounds placed by a majority of the judges need an odd number of judges. [Problems](/manager-guide/validator/#even-judge-panels) lists the rounds whose panel has an even number, counting only the types that mark the result.

## Events with several competitions

In an event with several competitions, such as a championship week, each competition has its own judges and panels. In the Supervisor app, choose the competition under **Competition** at the top of the Judges page.

When the same person judges in more than one competition of the event (the same Vote4Dance account), Vote4Dance links them:

- A link icon after their name lists the other competitions they judge in.
- Their rounds in the other competitions count too: a seat at the same time is marked, rounds per day and breaks count every competition, and Suggest takes them into account.
- Their needs are shared. Saving them in one competition saves them in all of them, except **Classes not to judge** and **What they judge**, which name one competition's classes, levels and categories and so are set in each competition. Adding or removing a judge under **Not on the same panel as** carries over to the competitions where both judges judge. **Judge absent** saves the time away everywhere and tells you how many of their rounds in the other competitions fall in that time; replace those seats on that competition's Judges page.

![Choosing the competition, and a judge who also judges in another competition](/assets/images/judges/several-competitions.png)

## Removing a judge

**Remove from this competition** in the **⋯** menu on a judge's row removes them from the competition. It is on the **Judges** page in both **Setup** and **Live**.

1. Open the **⋯** menu on the judge's row and choose **Remove from this competition**.
2. **Remove … from this competition?** opens. It names the panels the judge sits on, for example "They also leave their seats on 2 panels: Panel 1, Final. If you add them again later, the seats are not put back." For a judge without a seat it says "They are not on any panel. They can be added again later."
3. Choose **Remove from this competition**, or **Cancel** to keep the judge.

Removing a judge takes them off every panel they sit on and out of other judges' **Not on the same panel as**. It does not delete their account, and it does not send them an email.

If you add the same person again later, they come back as a new judge, with the next free [letter](#letters) and no seats. Seat them again on the **Judging panels** tab; see [Seating a judge](/manager-guide/judge-panels/#seating-a-judge).

To take a judge off one panel and keep them on the list, don't remove them here. Click their seat on the **Judging panels** tab and choose **Remove from panel**. That can be undone, and the judge keeps their letter and their other seats.

### When a judge can't be removed

A judge can't be removed from the competition in two cases:

- **They have given marks.** Their marks count in the results of those rounds, so a judge who has marked stays in the competition. This holds also after you have taken them off the panel.
- **They sit on a panel that already has scores**, also when they have given no marks themselves while others on the panel have.

**… can't be removed** then opens and says which case it is. For marks it names the rounds, for example "They have given marks in Solo Jazz Open – First round. Their marks count in the results of that round, so a judge who has marked stays in the competition." For a panel it names the panel, for example "They sit on Panel 1, which already has scores, and a panel with scores keeps its judges." **How it works** in the message opens this section.

![A judge with marks can't be removed](/assets/images/judges/cant-remove-marks.jpg)

The judge stays on the list. To keep them out of the rounds still to come, mark them absent for the time they should not judge; see [Judges on the day](/manager-guide/judges-on-the-day/). To let someone else judge a panel's remaining rounds, give those rounds their own panel on the [Classes](/manager-guide/judge-panels/#classes) tab.

For a judge with marks and no seat, the question **Remove … from this competition?** may still open first, saying they are not on any panel. When you confirm, **… can't be removed** follows, and nothing is removed. The same happens on a page that has been open since before the scores came in; reload the page to see the panels as they are now.

A panel with scores keeps its judges so that marks are not given by a panel that has changed since; see [When assignment locks](/manager-guide/judge-panels/#when-assignment-locks).

## What the judge sees

1. The judge opens the event page and taps the **Judges** tile. They must be signed in with the account you added. Anyone else gets an access-denied page.
2. The first time, they set a PIN and confirm it ("Keep this PIN private. Supervisors can reset it if needed."). After that, they enter it.
3. They see the rounds that are open for judging and that their panel judges. With nothing to judge, the screen says "Great job! Waiting for a round..." and shows their next round and their schedule; see [In the Judging app](/manager-guide/judge-schedules/#in-the-judging-app).
4. The toolbar has **Theme Light/Dark**, **Lock** (asks for the PIN again) and **Hide screen** (blanks the screen between heats).

Marks are saved by themselves while the judge works. A mark made just before the judge opens another page, locks the screen or hands the tablet to another judge is saved too, for the judge who made it.

If the scrutineer moves a participant to another heat, the sheet changes by itself and the marks come along. In a round that is handed in heat by heat, a heat the judge has already handed in can open again, because someone new is in it; see [Move a participant while the judges are marking](/manager-guide/live-operations/#move-a-participant-while-the-judges-are-marking).

The judge's app also has the schedule and the café. At DSF competitions its menu has **Results** too: a class's results show there once every round of the class is confirmed, so judges don't see results from a class they are still judging. A [point summary](/point-summary/) that has not been run yet doesn't hold the results back.

### Dancers' names

The judge's sheet shows start numbers. In rounds judged with points, with buttons or with a slider, and in placement rounds, the judge can show the names too:

1. Turn on **Name** above the dancers. The names show under every start number in the round, in all heats and in both **Start number** and **Ranked**.
2. Turn it off to see only the numbers again.

![A slider sheet with Name turned on: the show name with a tag, then the dancers' names](/assets/images/judges/judge-app-names.png)

- Each judge chooses for themselves, one round at a time. In rounds judged with points, **Name** is off when a round opens.
- An entry with a show name has it next to a tag, also while **Name** is off.
- A long name is cut short on a small screen.

## The judge's own notes

Next to each start number the Judging app has a row of small buttons. They help the judge keep track of the dancers while the round is danced. None of them counts in the result; only the mark does.

| Button | What it does |
|---|---|
| **−** and **+** | Keeps a count for the dancer, shown as a badge on the button, for example **+2** or **-1**. |
| Paint bucket | Gives the dancer colors and a pattern, so the judge finds them again on the floor. |
| Smiley | Puts icons on the dancer as quick notes. |
| Warning triangle | Sends a warning about the dancer to the officials. This one is not a private note. |

Which buttons a round has depends on how it is judged. The **−** and **+** buttons are on rounds where the judge selects who advances, one-to-five rounds and placement rounds. One-to-five rounds have no smiley. The warning triangle is only there when the round's judging has remarks set up; see [Judging](/federation/judging/).

### Colors and pattern

The paint bucket opens two rows of colors and a row of patterns. The first row colors the upper half of the button, the second row the lower half, and the pattern is laid over both. A judge can use them for the top and the bottom the dancer wears, for example, or in any way that helps them recognize the dancer.

![The two rows of colors and the row of patterns, opened from the paint bucket](/assets/images/judges/judge-app-colors.png)

- A color picked in one row is used for both halves until a color is picked in the other row.
- Tap the chosen color or pattern again to take it away.

### Note icons

The smiley opens two rows with the same eight themes: the upper row in green, the lower row in red.

![The green and the red row of note icons, opened from the smiley](/assets/images/judges/judge-app-notes.png)

The icons have no labels and no set meaning. Each judge decides what an icon stands for and uses the ones that suit how they judge. A judge can put several icons on one dancer; tap an icon again to take it away. The button shows up to four of the chosen icons, and a dot when there are more.

### In the Ranked view

On some rounds the judge can switch between **Start number** and **Ranked** above the dancers. **Ranked** orders the dancers by the mark the judge has given them. Dancers with the same mark are ordered by their count, where the round has **−** and **+**. On other rounds they are ordered by their note icons: each green icon counts one up and each red icon one down.

In placement judging, **Ranked** lists the dancers from first place down, and the judge changes the placements by dragging a dancer up or down in the list.

### Who sees them

- The colors, the pattern and the note icons are only shown to the judge who set them.
- The count is saved with the mark. **Changes this judge saved**, with the round's marks in **Live**, shows it as stars, for example "2 stars".
- A warning goes to the scrutineer and the supervisor; see [Warnings from the judges](/scrutineer/#warnings-from-the-judges).

## Troubleshooting

| Message | Cause | What to do |
|---|---|---|
| "A user with this email already exists — pick them from the list." | You tried to create a new account with an email that already has one. | Press the name under the message, or pick them under **Possible existing accounts**. |
| "Already a judge in this competition" | You tried to add someone who is on the judge list already. | Nothing; find them in the list. |
| "This judge has no email address on file." | The judge's account has no email. | Invitations cannot be sent; give the judge the link yourself. |
| "This judge sits on a panel that already has scores, so they can't be removed from the competition." | You confirmed removing a judge whose panel has scores, on a page that had not shown the scores yet. | The judge stays on the list. Reload the page, and see [When a judge can't be removed](#when-a-judge-cant-be-removed). |
| "A dancer you marked is no longer in this round. That mark was not saved." | The judge marked a participant who was taken out of the round at the same time. | Nothing; the other marks are kept and the judge can hand in. If the participant should be in the round, tell the scrutineer. |

## Not in this version

- No event-wide judge list: add judges to each competition separately. Their PIN is shared across the event, and a person judging in several competitions [shares their needs](#events-with-several-competitions).
- No reminder or confirmation from the judge: the status shows the account, not whether the judge has accepted.

## Related pages

- [Competition setup](/manager-guide/competition-setup/): where judges and panels fit in the setup order
- [Users, apps and devices](/manager-guide/users-and-stations/): staff access, and why judges are separate
- [Emails and the check-in QR code](/manager-guide/emails/): the other emails Vote4Dance sends
- [Test run and venue rehearsal](/manager-guide/test-run/): let every judge set their PIN before the day
