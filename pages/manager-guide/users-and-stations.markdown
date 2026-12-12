---
layout: page
title: Users, apps and devices
description: Give each person who works at a competition access to the apps they need, and see how shared devices and tablets for the judges fit in.
permalink: /manager-guide/users-and-stations/
parent: Set up the event
nav_order: 3
help:
  manager.event.users: the-apps
  manager.event.users.registration-email: the-registration-email
  manager.event.users.invitation: sending-a-helper-their-invitation
  manager.comp.judges.tablets: judge-tablets
  supervisor.judges.tablets: judge-tablets
---

# Users, apps and devices

Everyone who works at a competition uses one of the Vote4Dance apps. Access is given **per app**: a person is added under `Manager → Event → Users` and ticked for exactly the apps they need. A shared device that runs one app without a personal login, such as a TV or a judge tablet, is set up under **Screens & devices**, see [Screens and devices](/manager-guide/screens-and-devices/). Judges are neither: they are set up under `Manager → Competition → Judges`.

The classic Manager calls the page **Users**; Scrutineer (Beta) calls the same page **People & access** (on the overview, under **Everything else**), and its tick box for the Manager app reads **Runs the event**.

## The apps

| App | Also shown as | Who uses it | What it does |
|---|---|---|---|
| **Manager** | "Scrutineer" in Users and on the tile in English, "Sekretariat" in Swedish | The organizer and the scrutineering desk | Everything: event and competition setup, registration, participants, judges, running rounds, results, publishing. A Manager can also open every other app's data on the server, but see the note below. |
| **Supervisor** | "Kontrollant" in Swedish | Chief scrutineer, chairperson of adjudicators, federation observer | Results oversight: judge marks and result analysis per round, including results that are not yet published, choose the floor, control the screens. Cannot publish results or change the setup, with one exception: on its **Judges** tab a Supervisor can add and remove judges, seat them on panels and choose the panel of a class or a round, as on the [Judges](/manager-guide/judges/) page in Manager. |
| **Speaker** | | The MC or floor manager | The floor console: current round, lineup and heats, live status of the judges, result reveal for the prize ceremony, the schedule, and what the screens show. |
| **Screens** | | A TV or projector in the hall | The fullscreen displays for the audience and the floor: lineups, heats, results, schedule, sponsors and so on. Display only. It is not ticked for a person: a TV is connected under **Screens & devices**, and only a manager does that. See [Screens and devices](/manager-guide/screens-and-devices/#tvs-and-screens). |
| **Lineup** | "Uppställning" in Swedish | The person at the floor entrance | Calls the next heat, marks who is on the floor, keeps the running order. |
| **Check-in** | "Avprickning" in Swedish; the tile reads "Registration" and the event name ("Anmälan" in Swedish) | The check-in desk | Finds dancers (by name, or by scanning a [Vote4Dance ID](/dancer/vote4dance-id/) or a ticket), assigns and prints start numbers, marks arrivals, uses tickets, takes walk-in registrations, sells for cash, and takes dancers in from a class's waiting list or moves them to another class. See [At the door](/manager-guide/the-door/). |
| **Cafe** | | The cafe counter | Products and the live order queue. |
| **Organizer** | "Arrangör" in Swedish | The person who sells to the audience | The event Shop: products, orders, dancer admission and the door checklist. See [Shop](/manager-guide/shop/). |
| **Music (DJ)** | "Musik (DJ)" in Swedish | The DJ | Opens the Music page of the event and nothing else: listen to the dancers' own tracks and download them, named by start number. See [Give the DJ their own login](/manager-guide/music/#give-the-dj-their-own-login). |

The event overview page shows one tile per app the signed-in person has access to. The dancer-facing pages and public results need no access at all.

Two naming traps:

- **"Scrutineer" is the Manager app.** The tick box under Users and the tile on the event page are both labelled Scrutineer in English; this page calls it Manager. The federation-level [Scrutineer](/scrutineer/) role in this documentation is a description of a job, not a tick box in the competition.
- **Manager does not automatically open the other apps.** A person with only Manager can do everything from the Manager app, but the Speaker, Lineup, Check-in and Cafe apps each check for their own tick. The Organizer app is the exception: Manager opens it too. Give the head of scrutineering Manager plus the apps they will actually open. The last Scrutineer (Manager) on a competition cannot be removed.

## Classic Manager and the new Manager

There are two versions of Manager, and everyone with Manager on the event sees both. On the event page, under **Functions**, they are two tiles:

- **Scrutineer** opens the new version. These pages call it Scrutineer (Beta), or the new Manager. Its address starts with `/manager/`.
- **Scrutineer - old** opens the classic Manager. Its address starts with `/manager-react/`.

![The two Manager tiles on the event page: Scrutineer - old and Scrutineer](/assets/images/manager-versions/scrutineer-tiles.png)

The classic Manager will be retired, so start using the new version. Every page of the classic Manager says so at the top, with **Open in new Scrutineer**, which opens the same page in the new version:

![The warning at the top of the classic Manager, with Open in new Scrutineer](/assets/images/manager-versions/old-scrutineer-warning.png)

Both open the same event, with the same entries and results, so you can move between them: **Open in new Scrutineer** or **Switch to new version** at the top of the classic Manager, and **Classic manager** in the new one's menu. Creating a new event opens in the new version.

This guide describes the classic Manager unless a sentence names Scrutineer (Beta). Menus and tabs are sometimes named differently in the two, and a few features exist only in the new one.

**The person who creates the event starts with every app.** You see all the tiles on your event page from the start and can open each app to set it up. Take away the ones you will not use yourself with **Edit access** on your own row. With **Café & sales** on, the Vote4Dance app notifies you of each new cafe order, so take it off if someone else runs the cafe.

Each user can also be given a free-text **role title** (for example "Chairperson" or "Floor manager"). It is only a label shown in the list; access follows the ticked apps.

## Staff under 18

A dancer under 18 can only be given access to an event when a parent or guardian is linked to their account. Without one, adding them is refused, with the message that someone under 18 can only be staff when a parent is linked, and that the parent links it under **Family** in their own account, with **My child already has an account**.

![Adding a dancer under 18 as event staff is refused until a parent is linked](/assets/images/minors/staff-minor-refused.png)

1. Ask the dancer's parent to link the account: see [My child already has an account](/dancer/family/#my-child-already-has-an-account).
2. Add the dancer again under **Users** (**People & access** in Scrutineer (Beta)).

The same rule applies when a dancer under 18 creates an event of their own. It does not apply to adults, or to a dancer whose account has no birth date. You can always remove a person or take access away, whatever their age.

## Getting a helper in before the day

A helper at the check-in desk or the cafe counter does not need the Manager app, and does not need to wait for the event to open. Their tile is on the event page as soon as they have been given access:

1. Under `Manager → Event → Users`, add the helper. Click the pencil on their row, choose **Check-in** (for the check-in desk) or **Café & sales** (for the cafe counter) under **Apps**, and press **Save**. In Scrutineer (Beta), press **Edit access** on their row, tick the app and press **Save changes**.
2. Ask the helper to sign in to Vote4Dance and open your event page.
3. Under **Functions** they tap **Registration** for check-in, or **Café & sales** for the cafe.

![The helper's event page, with the Registration and Café & sales tiles](/assets/images/helpers/event-page-helper-tiles.jpg)

The helper can open the app and look around before the day. Marking people as arrived, and the other desk actions, start working once the event is open.

In Scrutineer (Beta) you do not have to write to the helper yourself: see [Sending a helper their invitation](#sending-a-helper-their-invitation).

## Sending a helper their invitation

In Scrutineer (Beta), **Send invitation** e-mails a helper what they need before the day: which event it is, which function they have, and a link that opens their app. The classic Manager does not have the button.

The helper needs a Vote4Dance account and at least one app ticked. Until they have an app, the button is greyed out and says **Give them an app first**.

1. Open **People & access** and press **Send invitation** on the person's row.

   ![Two people under People & access: one with Check-in and the Send invitation button, one with no app and the button greyed out](/assets/images/helpers/send-invitation-rows.png)

2. The e-mail starts in the helper's own language. Choose another under **Language** if you need to.
3. To add something of your own, such as when and where to meet, write it under **Add a note (optional)**. It is shown in the e-mail as a note from the organizer.
4. Read the e-mail under **Preview** and press **Send**.

   ![The Invite dialog with the language, a note and the preview of the e-mail](/assets/images/helpers/send-invitation-dialog.png)

The helper gets an e-mail from your event with:

- the event's name, dates and place, and your note
- each function they have, with one sentence about the job and a link that opens the app, such as **Open Check-in**
- for the check-in desk, a short video and the [check-in desk staff card](/staff/check-in/), ahead of the link
- the address they sign in with

A reply to the e-mail goes to the event's contact address, when the event has one.

![The invitation e-mail for a check-in helper, with the video picture, the staff card link and the Open Check-in button](/assets/images/helpers/send-invitation-email.png)

A helper who is not signed in is asked to sign in first, and the sign-in page says where they are going, for example "Sign in to open Check-in at" and the event's name. After signing in they are in their app.

Good to know:

- You can send the invitation again, for example after ticking another app. One person can be sent three invitations for an event in a day, and an event can send 200 in a day.
- A shared device, such as a desk tablet or a TV connected under **Screens & devices**, has no person behind it and gets no invitation.
- Judges have an invitation of their own: see [Judges](/manager-guide/judges/).

## The registration email

The people who run the event can get a **Registration email**: a summary of new, paid and cancelled entries since the last one, sent only when something changed. What the email holds is described on [Summary emails](/summary-emails/#the-registration-email).

In Scrutineer (Beta), **People & access** has a **Registration email** column with each person's choice: **Off**, **Immediately**, **Hourly** or **Daily**. As an event manager you can change it for anyone in the list:

1. Open **People & access** (on the overview, under **Everything else**).
2. In the person's row, open the choice under **Registration email**.
3. Pick **Off**, **Immediately**, **Hourly** or **Daily**. It saves at once.

![The Registration email column on People & access](/assets/images/summary-emails/people-and-access.png)

New people start on **Daily** when their access includes **Runs the event** or **Organizer tools**, and on **Off** otherwise. Only people whose access lets them open the registration list (**Runs the event** or **Check-in**) can get it; for the others the column shows a dash. Judges never get it ("Not for judges"). Each person can also change it themselves under **Notification Preferences** in their account, or through the link at the bottom of the email.

## Judges

A judge is not a user in the Users list. Judges are created on `Manager → Competition → Judges`, linked to an existing account or invited by email, and assigned to panels per class. The list shows each judge as `Not invited`, `Invited` or `Active`, and you can send, resend or re-notify the invitation in any of the app's languages (English, Swedish, Spanish, Finnish, Norwegian, Dutch, German or French). See [Judges](/manager-guide/judges/) for the full judge setup.

**The PIN belongs to the judge, not to the event.** There is no event-wide judge code to hand out. The first time a judge opens the Judging app they set their own PIN on their own device ("Keep this PIN private"), and enter it again whenever they come back to the app. A judge has one PIN for the whole event: the same PIN works in every competition of the event they judge. If a judge forgets it, you reset it for them with **Reset PIN** on their row in `Manager → Competition → Judges`, and they set a new one. The reset clears the PIN in every competition of the event. **Reset PIN** is disabled until the judge has set a PIN.

A judge does not need a device of their own. You can hand out tablets instead, and the judge sets or enters the same PIN there; see [Judge tablets](#judge-tablets).

The invitation email also contains a **demo link** to the Judging app, so a judge can try the marking interface before the competition. The demo needs a signed-in Vote4Dance account; any signed-in account can open it, which is also how a manager sees what the judges see.

## Shared devices

A shared device is a **device**, not a person. Use it for tablets and screens that stay in one place all weekend and should not be tied to anyone's personal login: the TV in the hall, the check-in tablet, the line-up tablet at the floor entrance, the café till.

- A device runs **exactly one** thing: a judge tablet, a screen in the hall, a café till, a check-in desk, the speaker or the line-up. Manager and Supervisor cannot be devices; a person who wears several hats signs in as a user.
- You set a device up on **Screens & devices**: the device shows a code, and you approve it by scanning the code with your phone or typing it in Manager. No account, no password. See [Screens and devices](/manager-guide/screens-and-devices/).
- You can hand a computer you are signed in on over to the event as a device. You are signed out on it, so your login is not left behind.

Rule of thumb: people get users, devices get **Screens & devices**.

## Judge tablets

A judge tablet is a tablet you hand to a judge, for a judge who does not mark on a device of their own. Nobody is signed in on it: the judge picks their name on the tablet and proves it with their PIN.

Every tablet gets a name of its own, "Judge tablet 1", "Judge tablet 2" and so on. You don't need to know beforehand how many tablets you will use.

You need the **Manager** app on the event to set up or remove judge tablets, and the event must not be **Closed** or **Archived**.

### Set a tablet up

Set each tablet up the same way as any other device: open **vote4dance.com/setup** on the tablet, scan its code with your phone or type it under **Screens & devices** → **Connect a device**, and choose **Judge tablet**. To connect several tablets quickly, tick **Set up the next one the same way**. The steps, with screenshots, are on [Screens and devices](/manager-guide/screens-and-devices/#set-up-a-device).

The tablet then shows its own name above **Choose your name**, such as "Judge tablet 5". Write that number on a sticker on the tablet: it is how you find the tablet in the list.

The **Tablets** tab under `Manager → Competition → Judges` also shows the event's code as a QR code and as six characters, with the day it works until. If the event has no code yet, press **Make the code**. **Show large** shows the QR code over the whole screen. The code only lets a tablet join the event. To mark, a judge still needs their own PIN, so a code in the wrong hands cannot hand in marks.

### What the judge does

![Choose your name on a judge tablet](/assets/images/judge-tablets/choose-your-name.png)

1. On **Choose your name**, the judge taps their name. The list has every judge of the event who has an account, from all its competitions, also judges whose status is still **Invited**: a judge does not need a password to mark on a judge tablet. Every judge tablet shows the same list, so it does not matter which tablet a judge gets.
2. A judge who has no PIN yet gets **Choose a PIN** ("This will become the PIN for this judge."). A judge who has one gets **Enter PIN**. The PIN has four digits and is the judge's one PIN for the event, the same as on a device of their own.
3. The tablet says "You're now judging as" and the judge's name, and from there it is the Judging app as described under [What the judge sees](/manager-guide/judges/#what-the-judge-sees).

Another judge takes the tablet over with **Switch judge** in the app's menu, their name and their PIN.

### Wrong PINs

- **Five wrong PINs within five minutes on one tablet** remove that tablet. After the fifth, the tablet shows "This tablet has been removed" and that too many wrong PINs were entered on it. The other tablets go on. The tablet shows why and its setup code. An organizer approves it again under **Screens & devices** → **Connect a device**, and the judge picks their name again; see [When a device stops working](/manager-guide/screens-and-devices/#when-a-device-stops-working).
- **Ten wrong PINs for one judge within 15 minutes**, on any of the tablets, lock that judge's PIN. On **Choose your name** the judge is greyed out with "PIN locked. Ask the organizer to reset it." A judge already marking on a tablet goes on. Press **Reset PIN** on the judge's row under `Manager → Competition → Judges`; the judge then chooses a new PIN on the tablet. Without a reset, the lock ends after two days.
- **Many wrong PINs on the event's code in a few minutes**, across its tablets, pause picking a name on every tablet for a few minutes. A tablet that tries shows "Too many wrong PINs on the judge tablets. Picking a name is paused for a few minutes; try again then." Judges already on a tablet keep judging. Scrutineer (Beta) shows "Picking a name is paused on all tablets until" and the time.

### When a judge tablet restarts

A judge tablet stays a judge tablet, and stays with the judge who took it, when the Judging app or the browser is closed and when the tablet is restarted. Nothing is scanned again, and the judge does not pick their name again.

1. The judge opens the browser again. A page of the public site, such as vote4dance.com or the event page, takes the tablet back to the Judging app by itself.
2. The app opens on **Judge screen locked**: "Enter your PIN to continue." The judge enters their PIN.
3. The judge is back in the round. The marks they had saved are still there.

If the tablet still does not reach the Judging app, scan the event's code again from the **Tablets** tab. The tablet keeps its name and its judge, and opens on the same locked screen.

A judge tablet has to be set up from the start only when the browser's data was cleared on it, when the page is opened in a private window or in another browser, or when the tablet was removed. It is then connected again under **Screens & devices**. A judge who moves to another judge tablet picks their name there and enters the same PIN.

### After the competition

When the competition is over, take each judge tablet out of the event so the next person who picks it up does not land on a judge's lock screen. Nobody's PIN is needed for this.

![The lock screen on a judge tablet, with Reset this tablet at the bottom](/assets/images/judge-tablets/lock-screen-reset.png)

1. On the tablet's **Judge screen locked**, press **Reset this tablet** at the bottom.
2. The tablet asks "Reset this tablet?". Press **Reset this tablet** again to confirm.

   ![Reset this tablet? confirmation](/assets/images/judge-tablets/reset-tablet-confirm.png)

3. The tablet leaves the event and opens the start page of vote4dance.com. Marks already saved are kept.

The tablet still shows on the **Tablets** tab until you **Remove** it there. If you scan the event's code on it again, it comes back under the same name, on the lock screen of the judge who last used it; another judge takes it over with **Switch judge**.

Don't use **Reset this tablet** during the competition: the judge would have to scan the code and enter their PIN again. To hand the tablet to another judge, use **Switch judge** instead.

### Keeping track of the tablets

Under the code, the **Tablets** tab lists every tablet that has joined: its name, the judge on it and since when, and whether it is **Online** or **Offline**, with its battery level. A tablet on **Choose your name** shows **Picking a name**.

![The Tablets tab with the event's code and four tablets](/assets/images/judge-tablets/tablets-tab.png)

- **Remove** takes one tablet out of use. The other tablets keep working, and anything already saved from it is kept. If the tablet is in use, the judge on it is disconnected at once. The tablet shows why and its setup code, and an organizer can connect it again under **Screens & devices**.
- **Replace code…** makes a new code and stops the old one. Every tablet stops at once and has to scan the new code, and each judge picks their name and enters their PIN again. Marks already saved are kept. Use it only if the code itself got out. If just one tablet is in the wrong hands, remove that tablet instead.

  ![Replace the code for all judge tablets](/assets/images/judge-tablets/replace-code.png)

- The code stops working by itself at the end of the day after the event's last day. A competition without dates has no such limit.

### Tablets set up before the event had one code

Judge tablets set up earlier each had a code of their own. They keep working and need nothing from you. The **Tablets** tab lists each of them with **Own code** and its code, and a note says how many there are.

To have one code for all, press **Move them to this code…** and confirm. Their own codes stop at once, so do it between rounds: each of those tablets then scans the event's code once, and its judge picks their name and enters their PIN again.

**Remove** on a tablet with its own code stops that code, and every tablet on it.

## Related pages

- [Screens and devices](/manager-guide/screens-and-devices/) — connect, change and disconnect every shared device
- [Screens, projectors and venue technology](/manager-guide/screens/) — what the screen devices plug into, and what each display shows
- [Test run and venue rehearsal](/manager-guide/test-run/) — join every device once, before the day
- [Planning your first competition](/manager-guide/first-competition/) — which positions to staff
