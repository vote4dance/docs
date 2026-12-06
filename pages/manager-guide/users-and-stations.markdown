---
layout: page
title: Users, apps and stations
description: Give each person who works at a competition access to the apps they need, and set up shared devices as stations, including tablets for the judges.
permalink: /manager-guide/users-and-stations/
parent: Set up the event
nav_order: 3
help:
  manager.event.users: the-apps
  manager.event.users.registration-email: the-registration-email
  manager.event.stations: stations-shared-devices
  public.station.activate: stations-shared-devices
  manager.comp.judges.tablets: judge-tablets
  supervisor.judges.tablets: judge-tablets
---

# Users, apps and stations

Everyone who works at a competition uses one of the Vote4Dance apps. Access is given **per app**: a person is added under `Manager → Event → Users` and ticked for exactly the apps they need. A shared device that runs one app without a personal login is a **station** (`Manager → Event → Stations`). Judges are neither: they are set up under `Manager → Competition → Judges`.

The classic Manager calls the page **Users**; Scrutineer (Beta) calls the same page **People & access** (on the overview, under **Everything else**), and its tick box for the Manager app reads **Runs the event**.

## The apps

| App | Also shown as | Who uses it | What it does |
|---|---|---|---|
| **Manager** | "Scrutineer" in Users and on the tile in English, "Sekretariat" in Swedish | The organizer and the scrutineering desk | Everything: event and competition setup, registration, participants, judges, running rounds, results, publishing. A Manager can also open every other app's data on the server, but see the note below. |
| **Supervisor** | "Kontrollant" in Swedish | Chief scrutineer, chairperson of adjudicators, federation observer | Results oversight: judge marks and result analysis per round, including results that are not yet published, choose the floor, control the screens. Cannot publish results or change the setup, with one exception: on its **Judges** tab a Supervisor can add and remove judges, seat them on panels and choose the panel of a class or a round, as on the [Judges](/manager-guide/judges/) page in Manager. |
| **Speaker** | | The MC or floor manager | The floor console: current round, lineup and heats, live status of the judges, result reveal for the prize ceremony, the schedule, and what the screens show. |
| **Screens** | | Whoever runs the TVs and projectors | The fullscreen displays for the audience and the floor: lineups, heats, results, schedule, sponsors and so on. Display only. |
| **Lineup** | "Uppställning" in Swedish | The person at the floor entrance | Calls the next heat, marks who is on the floor, keeps the running order. |
| **Check-in** | "Avprickning" in Swedish; the tile reads "Registration" and the event name ("Anmälan" in Swedish) | The check-in desk | Finds dancers (by name, or by scanning a [Vote4Dance ID](/dancer/vote4dance-id/) or a ticket), assigns and prints start numbers, marks arrivals, uses tickets, takes walk-in registrations and sells for cash. See [At the door](/manager-guide/the-door/). |
| **Cafe** | | The cafe counter | Products and the live order queue. |
| **Organizer** | "Arrangör" in Swedish | The person who sells to the audience | The event Shop: products, orders, dancer admission and the door checklist. See [Shop](/manager-guide/shop/). |
| **Music (DJ)** | "Musik (DJ)" in Swedish | The DJ | Opens the Music page of the event and nothing else: listen to the dancers' own tracks and download them, named by start number. See [Give the DJ their own login](/manager-guide/music/#give-the-dj-their-own-login). |

The event overview page shows one tile per app the signed-in person has access to. The dancer-facing pages and public results need no access at all.

Two naming traps:

- **"Scrutineer" is the Manager app.** The tick box under Users and the tile on the event page are both labelled Scrutineer in English; this page calls it Manager. The federation-level [Scrutineer](/scrutineer/) role in this documentation is a description of a job, not a tick box in the competition.
- **Manager does not automatically open the other apps.** A person with only Manager can do everything from the Manager app, but the Speaker, Screens, Lineup, Check-in and Cafe apps each check for their own tick. The Organizer app is the exception: Manager opens it too. Give the head of scrutineering Manager plus the apps they will actually open. The last Scrutineer (Manager) on a competition cannot be removed.

## Classic Manager and the new Manager

There are two versions of Manager, and everyone with Manager on the event sees both. On the event page they are two tiles, both labelled **Scrutineer**:

- the tile with a blue **Beta** tag opens the new version. These pages call it Scrutineer (Beta), or the new Manager. Its address starts with `/manager/`.
- the other tile opens the classic Manager. Its address starts with `/manager-react/`.

Both open the same event, so you can move between them: **Try new version** at the top of the classic Manager, and **Classic manager** in the new one's menu. Creating a new event opens in the new version.

This guide describes the classic Manager unless a sentence names Scrutineer (Beta). Menus and tabs are sometimes named differently in the two, and a few features exist only in the new one.

**The person who creates the event starts with every app.** You see all the tiles on your event page from the start and can open each app to set it up. Take away the ones you will not use yourself with **Edit access** on your own row. With **Café & sales** on, the Vote4Dance app notifies you of each new cafe order, so take it off if someone else runs the cafe.

Each user can also be given a free-text **role title** (for example "Chairperson" or "Floor manager"). It is only a label shown in the list; access follows the ticked apps.

## Getting a helper in before the day

A helper at the check-in desk or the cafe counter does not need the Manager app, and does not need to wait for the event to open. Their tile is on the event page as soon as they have been given access:

1. Under `Manager → Event → Users`, add the helper. Click the pencil on their row, choose **Check-in** (for the check-in desk) or **Café & sales** (for the cafe counter) under **Apps**, and press **Save**. In Scrutineer (Beta), press **Edit access** on their row, tick the app and press **Save changes**.
2. Ask the helper to sign in to Vote4Dance and open your event page.
3. Under **Functions** they tap **Registration** for check-in, or **Café & sales** for the cafe.

![The helper's event page, with the Registration and Café & sales tiles](/assets/images/helpers/event-page-helper-tiles.jpg)

The helper can open the app and look around before the day. Marking people as arrived, and the other desk actions, start working once the event is open.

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

## Stations: shared devices

A station is a **device**, not a person. Use it for tablets and screens that stay in one place all weekend and should not be tied to anyone's personal login: the TV in the hall, the check-in tablet, the lineup phone at the floor entrance, the cafe till.

- A station runs **exactly one** app: Cafe, Lineup, Check-in, Screens or Speaker. Manager and Supervisor cannot be stations; a person who wears several hats signs in as a user. A tablet for a judge is a station too, set up in its own way; see [Judge tablets](#judge-tablets).
- Create the station under `Manager → Event → Stations` with a name and the app. The manager shows a **QR code** and a join link. Scan it with the device (or open the link, or type the six-character code) and the device becomes that station. No account, no password.
- Several devices can join the same station.
- A Screens station is display-only.
- **Revoke** disconnects the device; it can no longer be used until it joins a station again. Stations can also be given an expiry.
- The Stations page shows which devices are connected, and their battery level.

### Turning a signed-in device into a station

Often the screen laptop or check-in tablet is already signed in as a Manager, because that is how you set things up. You don't need to sign out first:

1. Create the station under `Manager → Event → Stations` if you haven't already.
2. On that device, open the event page and tap the **Stations** tile. Only Managers see it.
3. Choose **Activate** next to the station.

The device signs out of your personal account and opens the station's app, straight into the event. Your Manager login is not left behind on the shared device.

The device stays a station through restarts and new tabs. It stops being one when someone chooses **Leave station** in the app's menu, or when you revoke the station. On a revoked station the device goes back to the join screen within about 20 seconds.

Rule of thumb: people get users, devices get stations.

## Judge tablets

A judge tablet is a tablet you hand to a judge, for a judge who does not mark on a device of their own. It is a station that runs the Judging app. Nobody is signed in on it: the judge picks their name on the tablet and proves it with their PIN.

You need the **Manager** app on the event to set up or remove a judge tablet, and the event must not be **Closed** or **Archived**. There are two ways to set one up.

### On the tablet itself

Nothing to scan and no code to type, so this also works on a tablet without a camera.

1. On the tablet, sign in with your own account.
2. Open the event page and tap the **Judges** tile. The Judging app opens on **Set this tablet up for a judge**. If you are also a judge at this event, the tile opens your own rounds instead: choose **Set up tablet** in the app's menu.
3. Press **Set up this tablet**.

You are signed out on the tablet, and it opens on **Choose your name**, ready for a judge. Do this once on each tablet.

If judge tablets exist that no device is using, the screen lists them under **Judge tablets free to pick up**, each marked "Never used" or "Last used by" and the judge's name. Press **Use on this tablet** to take one over, or **Set up a new tablet instead** to make another.

### With a QR code

1. Open `Manager → Competition → Judges` and the **Tablets** tab.
2. Press **Add tablets**, enter how many, and press **Add tablets** again. They are named "Judge tablet 1", "Judge tablet 2" and so on.
3. **Judge tablet codes** opens with a QR code and a six-character code for each tablet. **View tablets** opens it again, and **Print** gives a page to print. In Scrutineer (Beta) the codes are in the **Code** column of the list, and **Print the codes ↗** opens the page to print.
4. Scan a tablet's QR code with the camera of the tablet that is to be that judge tablet.

The codes belong to the tablets, not to the judges: "Judge tablet 3" has its own code, whoever ends up judging on it. The judge chooses who they are on the tablet itself; see [What the judge does](#what-the-judge-does).

Give each tablet its own code. Two devices on the same code act as the same judge.

### What the judge does

1. On **Choose your name**, the judge taps their name. The list has every judge of the event who has an account, from all its competitions, also judges whose status is still **Invited**: a judge does not need a password to mark on a judge tablet. Every judge tablet shows the same list, so it does not matter which tablet a judge gets.
2. A judge who has no PIN yet gets **Choose a PIN** ("This will become the PIN for this judge."). A judge who has one gets **Enter PIN**. The PIN has four digits and is the judge's one PIN for the event, the same as on a device of their own.
3. The tablet says "You're now judging as" and the judge's name, and from there it is the Judging app as described under [What the judge sees](/manager-guide/judges/#what-the-judge-sees).

Another judge takes the tablet over with **Switch judge** in the app's menu, their name and their PIN.

Five wrong PINs within five minutes lock the tablet: "Too many attempts — this tablet has been locked. Ask a manager for a new station code." The tablet is then removed, as if you had removed it yourself. Set it up again.

### Keeping track of the tablets

The **Tablets** tab lists each judge tablet as **Online** or **Offline**.

- **Remove** takes a tablet out of use: "Its code stops working for good. Anything already saved from it is kept." A judge who is using it is disconnected at once, and the tablet shows "This tablet has been removed". The marks they had saved are safe.
- A judge tablet stops working by itself at the end of the day after the event's last day. A competition without dates has no such limit.
- Judge tablets are also listed under `Manager → Event → Stations`.

## Related pages

- [Screens, projectors and venue technology](/manager-guide/screens/) — what the screen devices plug into, and what each display shows
- [Test run and venue rehearsal](/manager-guide/test-run/) — join every device once, before the day
- [Planning your first competition](/manager-guide/first-competition/) — which positions to staff
