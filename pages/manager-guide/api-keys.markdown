---
layout: page
title: Let Claude help with your event
description: "Give Claude an API key to set up and run your event for you: what it can do, what stays with you, and how to revoke the key."
permalink: /manager-guide/api-keys/
parent: Set up the event
nav_order: 8
help:
  manager.event.api-keys: ""
  manager.new.api-keys: let-claude-create-a-new-event
---

# Let Claude help with your event

This page is for the organizer who wants Claude, the AI assistant from Anthropic, to do part of the work: typing in classes and entries, building the schedule, looking for problems, or keeping an eye on the rounds on the competition day. You give Claude an **API key** for one event. With it, Claude works in that event for you, within what you chose for the key.

Your own screens work as before. You can watch what happens in Scrutineer and change things yourself at any time.

## What Claude can do for you

You choose what each key may do. Every key can read the event.

| Choice on the key | What Claude can then do |
|---|---|
| **Read the event** | Answer questions about classes, entries, judges, the schedule, rounds and results, and look for problems. People are shown by name only. Always included. |
| **See personal details** | Also see birth dates, email addresses, phone numbers and license numbers. |
| **Set up the event** | Add and change competitions, floors, classes, judges, panels, staff, entries, start numbers, rounds, heats and the schedule. |
| **Manage sign-ups and sales** | Set up sign-up periods, price groups and shop products, make access codes without a discount, and accept or reject sign-ups. |
| **Run the day** | Start and close rounds, take dancers to the next round, turn autopilot on, and handle late entries and withdrawals. |
| **Publish and confirm results** | Publish results or take them back, and confirm a round where places are shared or a person would be asked. Results are public at once. |
| **Change judged rounds** | Correct rounds that are judged: reopen them, give a judge their marks back, clear marks, and change who goes through. What is cleared has to be judged again. |
| **Go public and sell** | Make the event and its schedule public, disqualify, make discount codes, put products on sale and let autopilot do more by itself. |
| **Sign dancers up** | Signs dancers up in their name. They owe what it costs, and get an email if the key sends one. The key also sees the dancers in your other events. |

The last four are off until you tick them. Read [before you tick them](#choices-that-go-further).

Some limits to know before you start:

- Claude can add your federation's ready-made classes and Jack & Jill classes. Other classes you add yourself.
- With **Set up the event** it can set start numbers, all at once or one at a time. An entry with marks keeps its number.
- With **Set up the event** it can add a round, or a dance or battle under a round, while no round of the class has marks or is closed. It can delete one that has no entries.
- It can set a round's number of heats until the round starts, and its heat length until judging closes. A new number of heats divides the dancers over the heats again. The heats of a battle round stay as they are.
- With **Set up the event** it can delete an entry that is not in any round yet. The sign-up and its payment stay, so also cancel or reject the sign-up if the dancers are not coming.
- It can't delete a class or competition that has entries, marks or sign-ups.
- It can only add staff from your other events, and judges a person has added to the event.
- A price group that has opened or has sign-ups keeps its price, opening and payer. You change those.
- Shop products are made as drafts. Putting them on sale takes **Go public and sell**. A product that you paused or archived stays that way.
- Making discount codes takes **Manage sign-ups and sales** and **Go public and sell**.
- Making the event public takes **Go public and sell**. The event needs a picture and, unless it is a practice event, billing details, which you add yourself.
- With **Sign dancers up** it can sign up dance teams that are already in your events. The sign-up is approved but not paid. Claude can't make new accounts or dance teams. If a class is full or sign-up is not open, ask it to check with you before it goes ahead.

Some of what Claude does reaches other people, just as when you do it: dancers get the usual email when a sign-up is accepted or rejected, or when Claude signs them up (at most 200 such emails a day for each event), and judges and staff can get the usual invitation, without a note.

## Choices that go further

**With these choices a key can publish names and results, sell what was prepared, sign people up and undo what judges have handed in.** Some of this you can't take back: what people have seen stays seen, and marks that are cleared are gone.

- Tick **Publish and confirm results**, **Change judged rounds**, **Go public and sell** or **Sign dancers up** only when the job at hand needs it.
- Make a separate key for that job, with an early **Last day it works**.
- Ask Claude to show you what it is going to do, and check it, before it does it.
- [Revoke the key](#revoke-a-key) as soon as the job is done.

## What always stays with you

No key can do these, whatever you chose. You do them yourself.

| What stays with you | Why |
|---|---|
| Giving, changing or clearing single marks, handing in for a judge, and putting cleared marks back | A mark is the judge's own. |
| Closing judging, or confirming a round, while a judge has not handed in | Their marks would be missing from the result. |
| Refunds, payouts, charges, marking as paid, Stripe, billing details, payment instructions, how a price is paid, and prices once on sale | It is money, often other people's, and may not be possible to take back. |
| Messages and announcements in your own words. Claude can write a draft in your chat, and you send it. | It reaches people in your name. |
| Giving anyone **Scrutineer** or **Sales** access, adding staff by email address, changing or removing a Scrutineer, changing your own access, and making keys | Whoever holds a key must not be able to let more people in. |
| Closing or archiving the event | It stops everyone's work. |
| Deleting the event, or a competition with classes, entries, judges or sign-ups | It can't be undone. |
| Resetting a whole class, competition or event, or the Jack & Jill draw | One mistake would undo too much. |
| Changing the dancers on a sign-up, or cancelling it | It is the dancer's agreement with you. |
| Making accounts and dance teams for dancers | It creates a login and sends a welcome email to someone who did not ask. |
| Sending results to WDSF or DSE | They leave Vote4Dance. |
| The choices under **Results online**, and uploading the event's picture | You make these in Scrutineer. |

Tablets, PIN codes and who is in the hall are also yours, since Claude can't see the hall.

## Before you start

- You need the **Scrutineer** role on the event. If you don't have it, add yourself under **People & access** first (see [Users, apps and devices](/manager-guide/users-and-stations/)).
- You need your own Claude, in a form that can read a file on your computer and connect to Vote4Dance from it, such as Claude Code. It is not part of Vote4Dance.
- Try it on a [practice event](/manager-guide/event-setup/#step-1-create-a-new-event) first.
- What Claude reads is sent to Anthropic. That includes names, also of children, and with **See personal details** their birth dates and contact details. Give that choice only when the work needs it.

## Make a key for your event

1. Open the event in Scrutineer.
2. Open **API keys** in the **Menu**.
3. Press **Create key**.
4. In **Name**, write what the key is for, for example "Set up classes and schedule".
5. Set **Last day it works**. A new key is filled in with a week. The latest you can pick is 30 days ahead, and the day ends at midnight UTC.
6. Under **What the key can do**, tick only what this job needs.
7. Press **Create key**.

   ![The Create key window with a name, the last day and Set up the event ticked](/assets/images/api-keys/create-key.png)

8. **Copy the key now.** It is shown only once. Then press **Done**.

   ![The Copy your key now window, with the key hidden in this picture](/assets/images/api-keys/copy-key.png)

You also get an email that a key was made with your account. You can have at most 5 active keys for an event.

Make one key for setting up and another for the competition day. Then the setup key can't touch rounds that are running.

## Give the key to Claude

1. Paste the key into a plain text file on your computer, one that only you can open. **Don't paste the key into the chat.** If you did, revoke it and make a new one.
2. Tell Claude where the file is, and give it the address of your event from the browser.
3. Tell Claude that the instructions for keys are at `https://api.vote4dance.com/public/v1/openapi.json`.
4. Say what you want done. For anything bigger, ask Claude to show you what it is going to change before it changes it.

When the job is done, revoke the key and delete the file.

## Let Claude create a new event

You can also give Claude a key before the event exists.

1. Open the form for a new event: on the home page, the **My competitions** tab, **Create a competition**.
2. In the box **Let Claude create the event**, press **Create key**.

   ![The box Let Claude create the event on the form for a new event](/assets/images/api-keys/new-event.png)

3. Name the key, set the last day and tick what it may do. **Set up the event** is always included, since it creates the event.
4. Copy the key and give it to Claude as above. There is no event address yet. Tell Claude the event's name, dates, federation and whether it is a practice event or a live competition.

The key can create **one** event. You become its Scrutineer, and from then on the key belongs to that event: you find it under **API keys** there.

## On the competition day

A key with **Run the day** lets Claude follow the rounds and act on what autopilot stops for. Claude can't see the hall, so tell it what happens there, and check what it asks you.

**Rounds and results**

- It can start and close rounds, and confirm a round where nothing needs to be asked.
- When there is a tie at the cut, it asks you how to settle it, and can set up a redance.
- With **Publish and confirm results** as well, it can confirm a round where places are shared or a person would be asked, such as a round set to **When I press Confirm**. Without it, you confirm those.
- It can press **Done** on a break or ceremony when it is that item's turn on its floor. This publishes nothing.
- Publishing a result or a ceremony takes **Publish and confirm results**. Without it, and if you haven't chosen how results are published, a round that Claude puts on autopilot waits for you to publish.

**Entries**

- It can handle late entries and withdrawals. To withdraw or take back a couple after judging, it also needs **Change judged rounds**.
- Disqualifying, and lifting a disqualification, takes **Go public and sell**. If the judges have marked the entry, it takes **Change judged rounds** too.

**Autopilot**

- It can make autopilot more careful. Making it less careful takes **Go public and sell**. To let autopilot publish, settle a tie or decide on a majority by itself, it needs **Publish and confirm results** too.
- It can **Hold** one round, and let go of its own hold again. To end a hold that another person or autopilot placed, it needs **Go public and sell**.
- It can pause autopilot for the whole event. Every Scrutineer gets a notification. To resume, press **Resume** on the **Autopilot** tab in **Live**. Claude can do that only with **Go public and sell**, and should ask the person who paused first.
- If Claude stops, or you close it, autopilot and the alerts to your staff go on as before.

<!-- when-something-has-gone-wrong -->

## Follow what was done

- **API keys** shows each key's **Owner**, what it **Can** do, when it was **Last used**, when it **Expires** and its **Status**. Every Scrutineer of the event sees all the keys.

  ![The API keys page with three keys for different jobs, with their text hidden](/assets/images/api-keys/api-keys.png)

- Vote4Dance keeps a record of the changes made with a key. There is no page that lists them all: ask Claude, for example "List everything you changed today."
- The **Autopilot** tab in **Live** shows what autopilot has done.

## Revoke a key

1. Open **API keys** in the event.
2. Press **Revoke key** on the key, and press **Revoke key** again to confirm.

The key stops working at once. This can't be undone; make a new key if you need one. A key for an event that does not exist yet is revoked in the box **Let Claude create the event**, where only you see it.

A key also stops working by itself:

- after its last day
- when its owner changes their password
- when its owner is no longer Scrutineer of the event.

## If a key gets into the wrong hands

1. **Revoke it** under **API keys**. Any Scrutineer of the event can do this.
2. If you didn't make the key yourself, or you think someone has been in your account, **change your password**. That revokes all your API keys.
3. Check the event: **Last used** on the key, then classes, entries, judges, staff, the schedule and prices. If the key had more choices, also check published results, what the public sees, products on sale, discount codes, sign-ups and judged rounds. A new key with only **Read the event** lets Claude list what was changed.
4. Ask [Vote4Dance support](/getting-help/) for help if something looks wrong.

## Related pages

- [Event setup](/manager-guide/event-setup/)
- [Competition setup](/manager-guide/competition-setup/)
- [Live operations](/manager-guide/live-operations/#let-autopilot-run-a-round)
