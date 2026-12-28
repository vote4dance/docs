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

Everyone who works at a competition uses one of the Vote4Dance apps. Access is given **per app**: a person is added on **People & access** and ticked for exactly the apps they need. A shared device that runs one app without a personal login, such as a TV or a judge tablet, is set up on **Screens & devices**, see [Screens and devices](/manager-guide/screens-and-devices/). Judges are neither: they are set up on **Judges**.

**People & access** is in the **Menu**, and under **Everything else** on the overview.

## The apps

| App | Ticked as | Who uses it | What it does |
|---|---|---|---|
| **Scrutineer** | **Scrutineer** ("Sekretariat" in Swedish): "Sets up and runs the event, including who has access." | The organizer and the scrutineering desk | Everything: event and competition setup, registration, participants, judges, running rounds, results, publishing. This guide describes it. |
| **Supervisor** | **Supervisor** ("Kontrollant" in Swedish) | Chief scrutineer, chairperson of adjudicators, federation observer | Results oversight: judge marks and result analysis per round, including results that are not yet published, choose the floor, control the screens. Cannot publish results or change the setup, with one exception: on its **Judges** tab a Supervisor can add and remove judges, seat them on panels and choose the panel of a class or a round, as on the [Judges](/manager-guide/judges/) page. |
| **Speaker** | **Speaker** | The MC or floor manager | The floor console: current round, lineup and heats, live status of the judges, result reveal for the prize ceremony, the schedule, and what the screens show. |
| **Screens** | not ticked for a person | A TV or projector in the hall | The fullscreen displays for the audience and the floor: lineups, heats, results, schedule, sponsors and so on. Display only. A TV is connected on **Screens & devices**, and only someone who runs the event does that. See [Screens and devices](/manager-guide/screens-and-devices/#tvs-and-screens). |
| **Lineup** | **Lineup** ("Uppställning" in Swedish) | The person at the floor entrance | Calls the next heat, marks who is on the floor, keeps the running order. |
| **Check-in** | **Check-in** ("Avprickning" in Swedish); the tile on the event page reads "Registration" | The check-in desk | Finds dancers (by name, or by scanning a [Vote4Dance ID](/dancer/vote4dance-id/) or a ticket), assigns and prints start numbers, marks arrivals, uses tickets, takes walk-in registrations, sells for cash, and takes dancers in from a class's waiting list or moves them to another class. See [At the door](/manager-guide/the-door/). |
| **Sales** | **Sales** ("Försäljning" in Swedish) | The café counter and the till | Selling over the counter, the café's products, and the **Kitchen**: the live queue of café orders. For people with **Scrutineer** it also holds the event **Shop**: products, orders, dancer admission and the door checklist. See [Shop](/manager-guide/shop/). |
| **Music (DJ)** | **Music (DJ)** | The DJ | Opens the Music page of the event and nothing else: listen to the dancers' own tracks and download them, named by start number. See [Give the DJ their own login](/manager-guide/music/#give-the-dj-their-own-login). |

The event page shows one tile per app the signed-in person has access to. The dancer-facing pages and public results need no access at all.

Two naming traps:

- **Scrutineer is the app, scrutineer is the job.** The tile on the event page and the tick box on **People & access** both read **Scrutineer**. The [Scrutineer](/scrutineer/) role in this documentation is a description of a job at the event, not a tick box. The scrutineer's own app is Supervisor.
- **Scrutineer does not open the other apps.** A person with only **Scrutineer** ticked can do everything from the Scrutineer app, but the Speaker, Lineup and Check-in apps each check for their own tick. The Sales app is the exception: **Scrutineer** opens it too, and only people with **Scrutineer** see its **Shop**. Give the head of scrutineering **Scrutineer** plus the apps they will actually open. At least one person must keep **Scrutineer**.

### Add a person and give them access

1. Open **People & access**.
2. Under **Add a person**, type the "Name or email of someone with a Vote4Dance account" and pick them.
3. Press **Edit access** on their row.
4. Under **Access**, tick the apps they need. Each one says what it is for.
5. If you like, fill in **Shown as (optional)**: "A title for this person on the list, for example Head judge. It doesn't change what they can do."
6. Press **Save changes**.

Someone who has no account yet cannot be found there: see [Inviting someone without an account](#inviting-someone-without-an-account).

![The Edit access window for one person, with the access options and the Shown as field](/assets/images/helpers/people-and-access.png)

To take someone off the event, press **Remove** on their row: "They lose access to the event. Their account stays."

**The person who creates the event starts with every app**, and is marked **Owner** in the list. You see all the tiles on your event page from the start and can open each app to set it up. Take away the ones you will not use yourself with **Edit access** on your own row. With **Sales** on, the Vote4Dance app notifies you of each new café order, so take it off if someone else runs the café.

## The old Scrutineer
{: #classic-manager-and-the-new-manager }

The event page also has a **Scrutineer - old** tile, which opens the previous version of the app on the same event. It is being retired: use **Scrutineer**.

![The Scrutineer and Scrutineer - old tiles on the event page](/assets/images/manager-versions/scrutineer-tiles.png)

## Staff under 18

A dancer under 18 can only be given access to an event when a parent or guardian is linked to their account. Without one, adding them is refused, with the message that someone under 18 can only be staff when a parent is linked, and that the parent links it under **Family** in their own account, with **My child already has an account**.

![Adding a dancer under 18 as event staff is refused until a parent is linked](/assets/images/minors/staff-minor-refused.png)

1. Ask the dancer's parent to link the account: see [My child already has an account](/dancer/family/#my-child-already-has-an-account).
2. Add the dancer again on **People & access**.

The same rule applies when a dancer under 18 creates an event of their own. It does not apply to adults, or to a dancer whose account has no birth date. You can always remove a person or take access away, whatever their age.

## Getting a helper in before the day

A helper at the check-in desk or the cafe counter does not need **Scrutineer**, and does not need to wait for the event to open. Their tile is on the event page as soon as they have been given access:

1. On **People & access**, add the helper (or [invite them](#inviting-someone-without-an-account) if they have no account), press **Edit access** on their row, tick **Check-in** (for the check-in desk) or **Sales** (for the café counter), and press **Save changes**.
2. Press **Send invitation** on their row: see [Sending a helper their invitation](#sending-a-helper-their-invitation). Or ask the helper yourself to sign in to Vote4Dance and open your event page.
3. Under **Functions** they tap **Registration** for check-in, or **Sales** for the café.

![The helper's event page, with the Registration and Sales tiles](/assets/images/helpers/event-page-helper-tiles.jpg)

The helper can open the app and look around before the day. Marking people as arrived, and the other desk actions, start working once the event is open.

## Sending a helper their invitation

**Send invitation** e-mails a helper what they need before the day: which event it is, which function they have, and a link that opens their app.

The helper needs at least one app ticked. Until they have one, the button is greyed out and says **Give them an app first**. Someone who has no Vote4Dance account yet is invited from [a button of its own](#inviting-someone-without-an-account).

1. Open **People & access** and press **Send invitation** on the person's row.

   ![Two people under People & access: one with Check-in and the Send invitation button, one with no app and the button greyed out](/assets/images/helpers/send-invitation-rows.png)

2. The e-mail starts in the helper's own language. Choose another under **Language** if you need to.
3. To add something of your own, such as when and where to meet, write it under **Add a note (optional)**. It is "Shown in the email as a note from the organizer."
4. Read the e-mail under **Preview** and press **Send**.

   ![The Invite dialog with the language, a note and the preview of the e-mail](/assets/images/helpers/send-invitation-dialog.png)

The helper gets an e-mail from your event with:

- the event's name, dates and place, and your note
- each function they have, with one sentence about the job and a link that opens the app, such as **Open Check-in**
- for the check-in desk, a short video and the [check-in desk staff card](/staff/check-in/), ahead of the link
- for Speaker and Lineup, a link to the app's demo, such as **Try the Speaker demo**: it works like the real app with practice dancers and changes nothing at the event. Check-in gets one too. The staff cards for the [speaker](/staff/speaker/) and the [floor entrance](/staff/lineup/) are in the docs
- the address they sign in with

A reply to the e-mail goes to the event's contact address, when the event has one.

![The invitation e-mail for a check-in helper, with the video picture, the staff card link and the Open Check-in button](/assets/images/helpers/send-invitation-email.png)

A helper who is not signed in is asked to sign in first, and the sign-in page says where they are going, for example "Sign in to open Check-in at" and the event's name. After signing in they are in their app.

Good to know:

- You can send the invitation again, for example after ticking another app. One person can be sent three invitations for an event in a day, and an event can send 200 in a day.
- A shared device, such as a desk tablet or a TV connected on **Screens & devices**, has no person behind it and gets no invitation.
- Judges have an invitation of their own: see [Judges](/manager-guide/judges/).

### Inviting someone without an account

A helper who has never used Vote4Dance does not have to create an account first. You fill in who they are and what they will do, and the e-mail lets them set a password.

1. Open **People & access** and press **Invite someone without an account**, under **Add a person**.
2. Fill in **Email**, **First name**, **Last name** and **Nationality**. **Language** is the language of their account and of the e-mail.
3. Under **Access**, tick the apps they need.

   ![The Invite someone to help dialog, with the person's details filled in and Check-in ticked](/assets/images/helpers/invite-new-form.png)

4. Press **Continue**. **Check the address and the access** shows the name, the address and the apps together. Read the address once more: whoever reads that inbox can set a password and use the access. Press **Back** to change something.

   ![The check before access is given: the person, their e-mail address and Check-in](/assets/images/helpers/invite-new-check.png)

5. Press **Give access**. The person is now on the list, and nothing has been sent yet.
6. The e-mail opens. Add a note if you like, read it under **Preview** and press **Send**. If you close it instead, send it later with **Send invitation** on their row.

While you type, the dialog looks for accounts the person may already have, under **Possible existing accounts**:

- If one of them is the person, tick their apps under **Access** and press **Use this account**. You get the same check before they are given access.
- If the address already belongs to an account, you cannot create a new one for it. Use the account.
- If none of them is the person, tick "I have reviewed the list above — none of these is the person I want to invite." to go on.

The e-mail is the same as for other helpers, but its button says **Set your password**. When the helper has set one and signed in, they are in the app you gave them, or on your event page if you gave them several.

![The invitation e-mail for a helper without an account, with the Set your password button](/assets/images/helpers/invite-new-email.png)

The button works for 7 days. After that, press **Send invitation** on their row again to send a new one. The helper can also choose **Forgot your password?** on the sign-in page, or sign in with a code sent to their e-mail: see [Signing in](/signing-in/).

## The registration email

The people who run the event can get a **Registration email**: "A summary of new, paid and cancelled entries since the last one, sent only when something changed." What the email holds is described on [Summary emails](/summary-emails/#the-registration-email).

**People & access** has a **Registration email** column with each person's choice: **Off**, **Immediately**, **Hourly** or **Daily**. You can change it for anyone in the list:

1. Open **People & access**.
2. In the person's row, open the choice under **Registration email**.
3. Pick **Off**, **Immediately**, **Hourly** or **Daily**. It saves at once.

![The Registration email column on People & access](/assets/images/summary-emails/people-and-access.png)

New people start on **Daily** when their access includes **Scrutineer**, and on **Off** otherwise. Only people who can open the registration list (**Scrutineer** or **Check-in**) can get it; for the others the column shows a dash. Judges never get it ("Not for judges"). Each person can also change it themselves under **Notification Preferences** in their account, or through the link at the bottom of the email.

## Judges

A judge is not a person on **People & access**. Judges are created on **Judges**, linked to an existing account or invited by email, and assigned to panels per class. The list shows each judge as **Not invited**, **Invited** or **Active**, and you can send, resend or re-notify the invitation in any of the app's languages (English, Swedish, Spanish, Finnish, Norwegian, Dutch, German or French). See [Judges](/manager-guide/judges/) for the full judge setup.

**The PIN belongs to the judge, not to the event.** There is no event-wide judge code to hand out. The first time a judge opens the Judging app they set their own PIN on their own device ("Keep this PIN private"), and enter it again whenever they come back to the app. A judge has one PIN for the whole event: the same PIN works in every competition of the event they judge. If a judge forgets it, you reset it for them with **Reset PIN** on their row on **Judges**, and they set a new one. The reset clears the PIN in every competition of the event. **Reset PIN** is greyed out until the judge has set a PIN.

A judge does not need a device of their own. You can hand out tablets instead, and the judge sets or enters the same PIN there; see [Judge tablets](#judge-tablets).

The invitation email also contains a **demo link** to the Judging app, so a judge can try the marking interface before the competition. The demo needs a signed-in Vote4Dance account; any signed-in account can open it, which is also how you see what the judges see.

## Shared devices

{% include video.html key="manager-connect-device" %}

A shared device is a **device**, not a person. Use it for tablets and screens that stay in one place all weekend and should not be tied to anyone's personal login: the TV in the hall, the check-in tablet, the line-up tablet at the floor entrance, the café till.

- A device runs **exactly one** thing: a judge tablet, a screen in the hall, a café till, a check-in desk, the speaker or the line-up. Scrutineer and Supervisor cannot be devices; a person who wears several hats signs in as themselves.
- You set a device up on **Screens & devices**: the device opens **vote4dance.com/setup** and shows a code, and you press **Connect a device** and scan the code with your phone or type it. No account, no password. See [Screens and devices](/manager-guide/screens-and-devices/).
- You can hand a computer you are signed in on over to the event as a device. You are signed out on it, so your login is not left behind.

Rule of thumb: people go on **People & access**, devices on **Screens & devices**.

## Judge tablets

{% include video.html key="manager-judge-tablet" %}

A judge tablet is a tablet you hand to a judge, for a judge who does not mark on a device of their own. Nobody is signed in on it: the judge picks their name on the tablet and proves it with their PIN.

Every tablet gets a name of its own, "Judge tablet 1", "Judge tablet 2" and so on. You don't need to know beforehand how many tablets you will use.

You need **Scrutineer** to set up or remove judge tablets, and the event must not be **Closed** or **Archived**.

### Set a tablet up

Set each tablet up the same way as any other device: open **vote4dance.com/setup** on the tablet, scan its code with your phone or type it on **Screens & devices** → **Connect a device**, and choose **Judge tablet**. To connect several tablets quickly, tick **Set up the next one the same way**. The steps, with screenshots, are on [Screens and devices](/manager-guide/screens-and-devices/#set-up-a-device).

The tablet then shows its own name above **Choose your name**, such as "Judge tablet 5". Write that number on a sticker on the tablet: it is how you find the tablet in the list.

The **Tablets** tab on **Judges** also shows the event's code as a QR code and as six characters, with the day it works until. If the event has no code yet, press **Make the code**. **Show large** shows the QR code over the whole screen. The code only lets a tablet join the event. To mark, a judge still needs their own PIN, so a code in the wrong hands cannot hand in marks.

### What the judge does

![Choose your name on a judge tablet](/assets/images/judge-tablets/choose-your-name.png)

1. On **Choose your name**, the judge taps their name. The list has every judge of the event who has an account, from all its competitions, also judges whose status is still **Invited**: a judge does not need a password to mark on a judge tablet. Every judge tablet shows the same list, so it does not matter which tablet a judge gets.
2. The tablet asks "Are you" and the name. The judge checks it and presses **Yes, that's me**, or **No, go back** when they tapped the wrong one.

   ![The tablet asks Are you Cleo Haddon? before the PIN](/assets/images/judge-tablets/are-you.png)

3. A judge who has no PIN yet gets **Choose a PIN**, and then types the same PIN once more under **Enter the same PIN again**. A judge who has one gets **Enter PIN**. The PIN has four digits and is the judge's one PIN for the event, the same as on a device of their own.

   ![The new PIN is typed a second time under Enter the same PIN again](/assets/images/judge-tablets/pin-again.png)

4. The tablet says "You're now judging as" and the judge's name, and from there it is the Judging app as described under [What the judge sees](/manager-guide/judges/#what-the-judge-sees).

Another judge takes the tablet over when the first one hands it back, or with **Switch judge** in the app's menu, their name and their PIN.

### Hand back the tablet

A judge who is done, or who gives the tablet to another judge, signs out first. Then nobody can mark in their name.

1. When the judge has submitted the round and no other round is open, press **Hand back tablet** on the page with their schedule.

   ![Hand back tablet on the judge's page after a round](/assets/images/judge-tablets/hand-back-overview.png)

2. The tablet asks "Hand back this tablet?" Press **Sign out**, or **Stay signed in** to keep judging on it. Results already submitted are kept.

   ![Hand back this tablet? with Sign out and Stay signed in](/assets/images/judge-tablets/hand-back-confirm.png)

3. The tablet shows **Choose your name**. The next judge picks their name and enters their own PIN. The first judge can sign in again the same way, on any judge tablet.

If the tablet says "You are still signed in: the server did not answer. Check the network and try again.", the judge has not been signed out. Press **Sign out** again when the network is back.

A judge who signed in with their own account sees the same button. It signs them out of their account on that device, and they sign in with the account again to judge.

### Someone picked the wrong name

A judge who is asked for a PIN they never chose has had their name picked by someone else. Reset the PIN to put it right:

1. Open **Judges** and press **Reset PIN** in the **⋯** menu on the judge's row. When the judge is on two tablets, the **Tablets** tab says so at the top, with the names of the tablets and its own **Reset PIN** button. Both tablets are marked in the list.

   ![A judge who is on two tablets, with the Reset PIN button, and both tablets marked in the list](/assets/images/judge-tablets/judge-on-two-tablets.png)

2. Press **Reset PIN** again to confirm. Every tablet signed in as that judge goes back to **Choose your name**. Marks already saved are kept.
3. Each judge picks their own name. The judge whose PIN you reset chooses a new one.

A judge who only changed tablet is on two tablets as well. Then press **Remove** on the one they left.

### Wrong PINs

- **Five wrong PINs within five minutes on one tablet** remove that tablet: "Too many wrong PINs on this tablet. It has been removed." The other tablets go on. The tablet shows its setup code. Connect it again on **Screens & devices** → **Connect a device**, and the judge picks their name again; see [When a device stops working](/manager-guide/screens-and-devices/#when-a-device-stops-working).
- **Ten wrong PINs for one judge within 15 minutes**, on any of the tablets, lock that judge's PIN. On **Choose your name** the judge is greyed out with "PIN locked. Ask the organizer to reset it." A judge already marking on a tablet goes on. The top of the **Judges** page, in **Setup** and in **Live**, says who is locked out, with a **Reset PIN** button next to it. After the reset the judge picks their name and chooses a new PIN, also on a tablet they were already marking on, so do it between rounds. Without a reset, the lock ends after two days.
- **Twenty wrong PINs within five minutes on the event's code**, across its tablets, pause picking a name on every tablet for a few minutes. A tablet that tries shows "Too many wrong PINs on the judge tablets. Picking a name is paused for a few minutes; try again then." Judges already on a tablet keep judging. The **Judges** page, in **Setup** and in **Live**, shows "Picking a name is paused on all tablets until" and the time. Right PINs never count, however many judges sign in at the same time. **Reset PIN** does not end the pause.

Only a PIN that was checked and found wrong counts. When a tablet says "The server was too busy to check your PIN. Enter it again.", nothing was counted, and the judge enters the PIN again.

![The Judges page with the pause and two judges who are locked out, each with a Reset PIN button](/assets/images/judge-tablets/judges-locked.png)

During the competition the same notices are at the top of **Live** → **Judges**:

![The Judges page in Live with the pause and two judges who are locked out, each with a Reset PIN button](/assets/images/judge-tablets/live-judges-locked.png)

### When a judge tablet restarts

A judge tablet stays a judge tablet, and stays with the judge who took it, when the Judging app or the browser is closed and when the tablet is restarted. Nothing is scanned again, and the judge does not pick their name again.

1. The judge opens the browser again. A page of the public site, such as vote4dance.com or the event page, takes the tablet back to the Judging app by itself.
2. The app opens on **Judge screen locked**, with the judge's name at the top: "Enter your PIN to continue." The judge enters their PIN.
3. The judge is back in the round. The marks they had saved are still there.

If the tablet still does not reach the Judging app, scan the event's code again from the **Tablets** tab. The tablet keeps its name and its judge, and opens on the same locked screen.

A judge tablet has to be set up from the start only when the browser's data was cleared on it, when the page is opened in a private window or in another browser, or when the tablet was removed. It is then connected again on **Screens & devices**. A judge who moves to another judge tablet picks their name there and enters the same PIN.

### After the competition

When the competition is over, take each judge tablet out of the event so the next person who picks it up does not land on a judge's lock screen. Nobody's PIN is needed for this.

![The lock screen on a judge tablet, with the judge's name at the top and Competition over? at the bottom](/assets/images/judge-tablets/lock-screen-reset.png)

1. On the tablet's **Judge screen locked**, press **Competition over?** at the bottom.
2. The tablet asks "Reset this tablet?" and says which judge it is signed in for. Tick **The competition is over for this tablet** and press **Reset this tablet**.

   ![Reset this tablet? confirmation](/assets/images/judge-tablets/reset-tablet-confirm.png)

3. The tablet leaves the event and opens the start page of vote4dance.com. Marks already saved are kept.

The tablet still shows on the **Tablets** tab until you **Remove** it there. If you scan the event's code on it again, it comes back under the same name, on the lock screen of the judge who last used it; another judge takes it over with **Switch judge**.

Don't use **Reset this tablet** during the competition: the judge would have to scan the code and enter their PIN again. To hand the tablet to another judge, use [**Hand back tablet**](#hand-back-the-tablet) or **Switch judge** instead.

### Keeping track of the tablets

Under the code, the **Tablets** tab lists every tablet that has joined: its name, the judge on it and since when, and whether it is **Online** or **Offline**, with its battery level. A tablet on **Choose your name** shows **Picking a name**.

![The Tablets tab with the event's code and the one tablet that has joined](/assets/images/judge-tablets/tablets-tab.png)

- **Remove** takes one tablet out of use. The other tablets keep working, and anything already saved from it is kept. If the tablet is in use, the judge on it is disconnected at once. The tablet shows why and its setup code, and you can connect it again on **Screens & devices**.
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
