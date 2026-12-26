---
layout: page
title: Event setup
description: Create an event in Vote4Dance with the right name, dates, place, timezone and picture, and publish it when you are ready.
permalink: /manager-guide/event-setup/
parent: Set up the event
nav_order: 1
help:
  manager.new: step-1-create-a-new-event
  manager.event: ""
  manager.event.edit: step-3-event-details-page
---

# Event setup

This page is for the organizer who is about to create an event in Vote4Dance, often for the first or second time. At the end you have an event with the right name, dates, place and timezone, its picture uploaded, and you know how to publish it when you are ready. Classes, rounds and judges come after that, in [Competition setup](/manager-guide/competition-setup/).

## Before you start

- **A Vote4Dance account, signed in.** There is no separate organizer account and no approval step: whoever creates the event can run it. See [Your organizer account](/organizer/account-creation/).
- **If you are under 18:** a parent or guardian has to be linked to your account first, under [Family](/dancer/family/#my-child-already-has-an-account). Without one, creating an event is refused.
- **The name, the date or dates and the venue** of the event.
- **Practice or live.** A practice event is for trying things out and is not billed. A live competition is a real one, and needs billing information before it can be published.
- **Which federation, if any.** Its classes, rules and license checks follow from that choice. See [Running an event under a federation](/organizer/joining-a-federation/).

## What you create

An event holds one or more competitions. Classes, participants, judges and rounds all belong to a competition, not to the event. The event itself carries:

- the name, the dates, the venue, the country and the timezone
- the status, which decides whether the public can see it
- the event image and the descriptions shown on the public event page
- for a live competition, who Vote4Dance invoices

You do this once per event.

## Where to go

1. Sign in on the Vote4Dance home page.
2. Open the **My competitions** tab.
3. Click **Create a competition** at the top right.

![The Create a competition link on the My competitions tab](/assets/images/event-setup/my-competitions-create-link.png)

The link is there once you have organized or taken part in a competition. If your tab is still empty, open **About** in the menu at the top of the home page and press **Create a competition** there.

Both open the **Create event** form in Scrutineer, the app you set up and run the event in.

To get back to an event you have already created, open it from the **My competitions** tab and press the **Scrutineer** tile.

## Step-by-step: Create your event

### Step 1: Create a new event

{% include video.html key="manager-create-event" %}

1. In **Event name**, type the name the audience will see. It is "Shown on the event page, tickets, prints and screens."
2. Under **When**, choose **One day** or **Several days**, then pick the date or the first and last day.
3. Under **What kind of event?**, choose one:

   | Choice | When to pick it |
   |---|---|
   | **Practice event** | "Try it out with test dancers. It's free, and results don't give federation points." The right choice for a first look and for a rehearsal. It is chosen for you when the form opens. |
   | **Live competition** | "A real competition, with federation rules, levels and points." Vote4Dance invoices you per dancer, so you add billing details before sign-up opens. |

4. In **Federation**, choose the federation.
   - For a practice event this is optional. Leave **No federation (I make my own classes)**, or pick a federation to try out its classes. No points are given.
   - For a live competition you must pick the federation. Its rules, classes and license checks apply. There is no approval step: picking the federation is what puts the event on the federation's [Competitions](/federation/competitions/) list.
   - You can change the federation later on **Event details** (see [Step 3](#step-3-event-details-page)). If the event already has rounds, the field says how many of them use judging types the new federation does not have, and **Save changes** asks whether to switch them to the new federation's judging of the same kind. See [Rounds that show "Judging type not active"](/manager-guide/competition-setup/#rounds-that-show-judging-type-not-active). The classes move to the new federation's classes too: see [When you change the event's federation](/manager-guide/competition-setup/#when-you-change-the-events-federation).
5. For a live competition, fill in **Live competition details**:
   - **Level**: optional, a reusable level from that federation.
   - **Organizer**: the organizing club or company, as it should be shown.
   - **Contact email**: optional. "Dancers' replies to their registration emails go to this address."
   - **Venue**: where the event is held.
6. Check **Country** and **Timezone**. Both are "Taken from this device. The schedule uses this time zone." The timezone drives every time shown in schedules, on screens and in the apps, so check it even for a local event.
7. Press **Create event**.

![The Create event form filled in for a live competition, with the event name, event kind, federation and venue](/assets/images/event-setup/create-event-form.png)

A **Setting up your event** window shows the event being built. Then the event opens on its overview in **Setup**, with a checklist that takes you through classes, entries, rounds, judges and the schedule. Each step is ticked off by itself once it is done.

![The Competition plan checklist on the new event's overview, with the first steps ticked off and Go live next](/assets/images/event-setup/overview-checklist.png)

If the form answers "Couldn't create the event", it lists the fields to check. If the window says "The event was created, but its main floor, screen or schedule could not be set up", press **Open the event anyway** and add them from the event. Do not fill in the form again: the event already exists.

**What gets created with it.** A new event does not arrive empty. You get:

- a floor called **Main floor**. See [Floors](/manager-guide/floors/).
- one screen, **Main floor screen**. See [Screens and devices](/manager-guide/screens-and-devices/).
- four cafe products: Water, Coffee, Fruit and Candy
- a schedule with a heading for each day and the items **Doors open** and **Competition start**. On the first day they are set to 08:00 and 09:00.

Classes, rounds, judges and participants are yours to add. See [Competition setup](/manager-guide/competition-setup/).

**Several competitions in one event**, such as one per day? Split the event before you add classes or judges. The checklist's first step has **Split into competitions** for it. See [Competition setup](/manager-guide/competition-setup/).

### Step 2: Event status

An event is **Hidden**, **Published** or **Closed**. It starts **Hidden**, and you change the status at the top of the overview:

| Status | What it means | How you move on |
|---|---|---|
| **Hidden** | Only the people who manage the event can see it. This is where you build it. | **Publish event…** |
| **Published** | The event page is public and dancers can find the event in listings. | Click the **Published** tag and choose **Close the competition**. |
| **Closed** | The competition is over. Results already online stay online, and most pages are read-only. For a federation event, closing is what works out the promotion points. See [What closing does](/manager-guide/post-event/#what-closing-does). | Click the **Closed** tag and choose **Make hidden**. Then you can publish it again. |

To publish the event:

1. On the overview, press **Publish event…**. The checklist's **Go live** step has a **Publish** button that does the same.
2. The window says "The event page goes public and dancers can find the event in listings." It lists what publishing needs, each with a tick or with **Fix in Event details**:
   - **Billing information**: who Vote4Dance invoices. Only for a live competition.
   - **Event image**: see [Event image](/manager-guide/event-image/).

   ![The Publish window listing Billing information and Event image, each with a Fix in Event details link, and Publish switched off](/assets/images/event-setup/publish-window.png)

3. Once both are in place, press **Publish**. Until then the window says "Publishing is available once everything above is in place."

A **practice event** shows no status tag while it is hidden. Press **More** (**⋯**) next to **Event details** and choose **Publish**. A practice event needs no billing information, and its results are never public.

There is a fourth status, **Archived**. Only Vote4Dance's own administrators can set it. An archived event is read-only.

Registration is **not** a status. Dancers can register while one of your price groups is open, and they have to be able to find the event, so publish it before registration opens. See [Registration and check-in](/manager-guide/registration-checkin/).

**Timeline example:**

```
Today:              Hidden (you are building)
8 weeks before:     Published, registration opens
Competition day:    Published (rounds run, results publish per round)
After the event:    Closed (ends the competition, works out promotion points)
```

### Step 3: Event details page

The overview shows the event's name, dates, venue and country at the top. To change any of them, press **Event details** at the top of the overview. It is also in the **Menu**. The page has these parts:

| Part | Field | What it is |
|---|---|---|
| **Basics** | **Event name** | The name the audience sees. |
| | **Organizer** | The organizing club or company, as it should be shown. |
| | **Contact email** | Optional. "Dancers' replies to their registration emails go to this address." |
| | **When** and **Date** | **Single day** or **Multiple days**, then the date or the first and last day. "Moving the date doesn't move the schedule. Check Schedule after a change." |
| | **Kind** | **Practice event** or **Live competition**. Changing it asks first: "Change the kind of event?" |
| | **Federation** | The federation whose rules, classes and license checks apply. |
| | **Level** | Optional, and only for a live competition under a federation: a reusable level from that federation. Retired levels are not offered, unless the event already uses one. |
| | **Require championship-eligible licenses**, **Require international-eligible licenses** | Only for a live competition, when the federation asks for it. |
| **Where** | **Venue** | Where the event is held. Use the **Check on Google Maps ↗** link under it, because this is what people navigate by. |
| | **Country** | Used for formats and public presentation. |
| | **Timezone** | Drives every time shown in schedules, on screens and in the apps. |
| **Event page** | **Event image** | The event's picture. "Saves as soon as you upload it." See [Step 4](#step-4-upload-the-event-image). |
| | **Short description** | Maximum 150 characters. Shown on the public event page. |
| | **About the event** | "Shown on the event page and linked from registration emails. A good place for your FAQ." |
| **Billing** | **Billing information** | Only for a live competition. "1. Who Vote4Dance invoices", then "2. Get paid with Stripe". |

![The Event details page with the Basics and Where cards and the Unsaved changes bar after the event name was edited](/assets/images/event-setup/event-details.png)

When you change a field, a bar at the bottom says **Unsaved changes** and names the fields. Press **Save changes**, or **Discard** to undo. Leaving the page with unsaved changes asks "Leave without saving?" first.

**Billing information.** Your own recent customers are shown under **Your customers**, each with the competition it was last used for: pick one. For anybody else's customer, use **Search for another customer by name** (type at least 4 letters; if more customers match, type more of the name). If the customer does not exist yet, choose **New customer**: pick **Club or company** or **Private person**, and fill in name, email and country. The form starts from the organizer, contact email and country of the event, and an address can be added with **Add address**. **Save changes** saves the new customer and the event in one press. Taking payment for registrations with Stripe is described in [Prices and dates](/manager-guide/registration-periods/#what-each-choice-means).

To turn a practice event into a live competition, change **Kind** to **Live competition** and confirm. The **Billing** part appears, and the checklist on the overview asks for the billing information.

At the bottom of the page, under **Danger zone**:

- **Split into competitions**: "Only when each part has its own classes, judges and results." See [Competition setup](/manager-guide/competition-setup/).
- **Delete event…**: see [Can I delete an event?](#can-i-delete-an-event)

### Step 4: Upload the event image

Your event needs one picture. It is used on the public event page, on the event
cards, in the mobile app and in the emails sent to judges and sponsors, and an
event cannot be published without it.

1. Open **Event details**.
2. Under **Event page**, click the **Upload** box at **Event image**.
3. Select the image from your computer. It saves as soon as it is uploaded.

**What image to use:** a landscape **1600 × 900 JPG or PNG** with the important
part in the middle. Do not upload HEIC photos straight from an iPhone: they
cannot be processed.

See [Event image](/manager-guide/event-image/) for the full guidance, including
what gets cropped on each screen and how to convert an iPhone photo.

## Where the rest is set up

The overview lists every other page under **Everything else**, and the **Menu** at the top left has them too. Each has its own page in this guide:

| Page | What you do there | Read |
|---|---|---|
| **Competitions** | Split the event into several competitions, when each part has its own classes, judges and results. Listed once the event has more than one. | [Competition setup](/manager-guide/competition-setup/) |
| **Floors** | Add floors when you run rounds in parallel. | [Floors](/manager-guide/floors/) |
| **People & access** | Decide who works the competition and which app each of them gets. | [Users, apps and devices](/manager-guide/users-and-stations/) |
| **API keys** | Let Claude or a script work in the event for you. | [Let Claude help with your event](/manager-guide/api-keys/) |
| **Screens & devices** | Connect the TVs, judge tablets, tills and other shared devices, and decide what each screen shows. | [Screens and devices](/manager-guide/screens-and-devices/) |
| **Schedule** | Build the day. Each round is placed on a **schedule item** and, if you use them, a [**floor**](/manager-guide/floors/). That is what gives the public schedule, the speaker and the screens their times. | [Schedule and conflicts](/manager-guide/schedule/) |
| **Classes** | Create classes and their rounds. Classes belong to a competition, not to the event, and each one maps to a **Federation Class** that carries its age and level rules. Rounds live inside a class. | [Competition setup](/manager-guide/competition-setup/) |
| **Registration** | Set up price groups, approve sign-ups and follow the payments. Fees are not set on the event: they belong to the **price group**, which also decides how it is paid (by card through Stripe, outside Vote4Dance, or free), the currency and the price steps. | [Registration and check-in](/manager-guide/registration-checkin/) |
| **Sponsors** | Set up sponsors and sponsor sales. Not in practice events. | [Sponsors](/manager-guide/sponsors/) |
| **Results online** | Decide what the public sees: live placings, the judges' marks, who judges each class, the list of entries and audience voting. | [What the audience sees](/manager-guide/live-operations/#what-the-audience-sees) |

## What you can print

- **Start numbers**: **Print start numbers** on **Participants**.
- **Heat lists, judging sheets, results and diplomas**: the **Print** menu on a round's page. See [Print results and diplomas](/manager-guide/post-event/#print-results-and-diplomas) and [Customizing diplomas](/manager-guide/diploma-customization/).
- **The schedule**: **Print or export** on **Schedule**.
- **Judge schedules**: on **Judges**. See [Judge schedules](/manager-guide/judge-schedules/).
- **Dressing-room lists**: see [Statistics](/manager-guide/statistics/).
- **The registration QR poster** ("Scan to register"): **Print** on **Registration**.

## Verifying your event is set up correctly

1. **The event opens on its overview** from your **My competitions** tab, with the right name, dates, venue and country at the top.
2. **The timezone is correct.** It drives every time shown to everyone, so check it even for a local event.
3. **The event image is uploaded.** Without it the event cannot be published.
4. **The status is what you intend:** **Hidden** while you build, **Published** when it should be public.
5. **Competitions, floors and people are complete.**
6. **The schedule is built**, and it is published only if you mean it to be.
7. **Results online** is set the way you want the public to see the event.
8. **Nothing is left on Problems.** The top bar says when a check fails and opens the list. See [Problems](/manager-guide/validator/).

## Troubleshooting

### "I cannot find Create a competition"

1. Check that you are signed in.
2. On the home page, open the **My competitions** tab. The **Create a competition** link is at the top right of the tab, and only while the tab lists at least one competition.
3. If the tab is empty, open **About** in the menu at the top and press **Create a competition** there.

### "I created the event but cannot find it"

Open the **My competitions** tab on the home page. Your event is listed there, also while it is **Hidden**, and it opens from there.

Do not create it a second time. If the **Setting up your event** window stopped with an error, the event exists: press **Open the event anyway**.

### "I need to change the event name"

1. On the overview, press **Event details**.
2. Change **Event name** under **Basics**.
3. Press **Save changes**.

### "I set the wrong date"

1. On the overview, press **Event details**.
2. Change the date under **Basics**. To go between one day and several, change **When** first.
3. Press **Save changes**.

Changing the date does not move the schedule. The page says "The date changed. The schedule did not move." with **Open schedule**: check the day headings there. **Schedule** also warns when a page is dated outside the event's dates (see [A day outside the event's dates](/manager-guide/schedule/#a-day-outside-the-events-dates)).

### "I cannot publish the event"

The event has no image, or no billing information. The publish window shows which, with **Fix in Event details** next to it. See [Step 2](#step-2-event-status).

### "Can I delete an event?"

Yes. On **Event details**, under **Danger zone**, press **Delete event…**. The window says "This permanently removes the event with its classes, entries, rounds and results." Type the event's name to confirm, and press **Delete event**.

- While the event is split into several competitions, the window says to delete all but one first, names them, and links to **Competitions**. The last one is deleted with the event.
- If the event has one competition, the window says that it is deleted with the event.
- An event or competition with judged rounds, which means a judge's mark is saved in one of them, cannot be deleted. The window says so and **Delete event** is greyed out. **Reset results**, under **Danger zone** on **Registration** → **Import & export**, removes the marks, and then it can be deleted. Reset results only for test data.

  ![The delete window: Saturday has judged rounds, so the event cannot be deleted](/assets/images/delete-event/delete-event-judged.png)

- An event with paid shop orders cannot be deleted: "The event has paid shop orders and cannot be deleted".
- On a closed or archived event the page is read-only, so the button is greyed out.
