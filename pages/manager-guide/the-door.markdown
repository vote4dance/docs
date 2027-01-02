---
layout: page
title: At the door
description: "How the Check-in app handles the entrance: it scans a dancer's Vote4Dance ID or a spectator's ticket and records who has arrived."
permalink: /manager-guide/the-door/
parent: Registration and sales
nav_order: 11
help:
  checkin.event: ""
  checkin.event.classes: places-and-the-waiting-list
  checkin.redeem: tickets
  checkin.sell: selling-at-the-desk
  checkin.user: the-person-screen
  checkin.user.arrivals: working-through-a-queue
---

# At the door

Everybody who comes to your event shows one of two QR codes: a dancer shows their **Vote4Dance ID**, an audience member shows a **ticket**. The Check-in app reads both, tells the desk in one line whether to let the person in, and records that they arrived.

Selling the tickets is on [Shop](/manager-guide/shop/). The organization check-in, which is a different thing entirely, is on [Organization check-in](/manager-guide/organization-check-in/).

{% include video.html key="checkin-morning" %}

## What the desk needs

- A **check-in desk** device for the event, or a user with the **Check-in** app ticked. Connect the device under [Screens and devices](/manager-guide/screens-and-devices/) before the day — it opens **vote4dance.com/setup**, you approve it with your phone or in Scrutineer, and no password is needed.
- A phone, tablet or laptop with a camera, or a USB barcode scanner (which behaves as a keyboard).
- A dated schedule, if you sell day tickets or admit dancers only on the days they dance.

A connected device stays connected through a new tab, so a QR opened with the phone's camera app lands on the same desk instead of a login screen.

## When someone arrives

{% include video.html key="checkin-scan" %}

For each person who comes to the desk:

1. Ask for their QR code. A dancer shows their **Vote4Dance ID**, an audience member shows a **ticket**.
2. Press **Scan** next to the box and hold the code up to the camera. With a USB scanner, scan the code. If they have no code with them, type their name, e-mail address or ticket code in the box and pick them from the list.
3. Read the band at the top of the screen that opens:
   - **A Vote4Dance ID, green *Admitted*:** press **Arrived** and let them in.
   - **A Vote4Dance ID, amber *Ticket needed*:** the line under it says why. If they have an unused ticket, press **Admit** on it under **Tickets**. If they have none, press **Sell** to sell them one, or let them buy one on their own phone.
   - **A ticket that is valid today:** it is used as soon as it opens, and the band says **Admitted**. Let them in and press **Next person**. Press **Undo** if it was the wrong code.
   - **A ticket with any other band** (**Already used**, **Wrong day**, **Cancelled**, **Not paid yet**): see [Tickets](#tickets).
4. Scan the next person. The camera keeps running, so you do not have to go back first.

## One box for everything

{% include video.html key="checkin-find-by-name" %}

![The event page of the Check-in app: the Scan or search box, the links under it, among them Sell, and the list of dancers](/assets/images/door/event-lookup.png)

The event page in the Check-in app has a single box, **Scan or search**. Scan a Vote4Dance ID or a ticket into it, or type a name, an e-mail address or a ticket code. It opens the right screen for whatever it is given:

| What is scanned or typed | What happens |
|---|---|
| A Vote4Dance ID (or a pasted `/checkin/user/…` link) | Opens that person's screen |
| A ticket QR or ticket code | Opens that ticket |
| A name or an e-mail | Filters the dancer list, and searches paid orders by buyer name and e-mail underneath |

**Scan** next to the box opens the camera in the app itself, so the desk never leaves the page: the camera keeps running while you work through a person and takes the next code straight away. The phone's own camera app still works as a fallback, because every code is a plain URL.

## The person screen

![The person screen of a dancer: a green Admitted band with the Arrived button, then the name and birth date, the registration and the partner](/assets/images/door/person-screen.png)

The screen shows the answer first, then the detail:

1. **The band**: green *Admitted* or amber *Ticket needed*, with the reasons on one line under it — which classes they dance today, whether a ticket is needed and why (not dancing today, no approved registration, or the event admits dancers by ticket only), how many unused tickets are on their own orders, and whether the organization check-in is still pending. The **Arrived** button sits in the band, and turns into the arrival time with **Undo** once pressed.
2. **Photo, name and birth date**, so the desk can see it is the right person. Somebody with no photo shows "No photo on file" — ask them to add one in the app.
3. **Tickets**, when the person has bought anything: one row per ticket with its state and an **Admit** button.
4. **Registrations and partners** for the event, with start numbers and the organization check-in.

A scan box sits at the top of the screen and takes focus back after **Arrived**, so a desk with a scanner never has to touch the screen: the next ID or ticket opens the next person.

![The person screen of an audience member: an amber Ticket needed band, and three unused tickets under it, each with an Admit button](/assets/images/door/person-tickets.png)

*An audience member with no registration: the band asks for a ticket, and the three tickets on their own order are right underneath.*

## Registrations paid at the door

{% include video.html key="checkin-walkup" %}

When a price group is paid outside Vote4Dance (at the door, by Swish or in cash), the person screen tells the desk what to collect:

- Each registration carries a **Payment** tag: red while unpaid, green once paid. Registrations in a free period have no tag.
- Each unpaid class shows its price next to the tag.
- Above the registrations, **To pay at the door** shows the amount still owed for the approved registrations, priced the same way as online checkout (per person or per entry, with any price ladder and what has already been paid taken into account), with the text from **Shown to dancers** on the price group underneath.
- A registration that is still **Preliminary** shows its price with the text **Not in the total until approved**. Press **Take in** to approve it, and it is added to the amount.
- Entries whose online checkout is in progress are left out: the dancer is paying for them by card right now, and collecting cash as well would charge them twice.
- **Payment collected** asks the desk to confirm the amount, then marks the person's approved, unpaid registrations paid. The amount and the prices disappear and the tags turn green.

The amount covers the whole entry, so for a couple or a group it includes the partners' share, and scanning either dancer shows it; one payment settles it. Rejected registrations are not charged. A check-in desk device does everything at this desk that a helper signed in with the **Check-in** app does: it marks an entry paid and undoes it, takes a waiting entry in or sets it to **Rejected**, and changes its class. What a device does is recorded as done by the device.

## Adding classes at the door

A dancer who wants to dance one more class can be entered at the desk. **Add classes** on the person screen (above the registrations, shown when the event has a price group) opens the desk's registration with the dancer already filled in; the desk picks the team and the classes. Classes the desk registers are approved straight away, paid or not.

- **The class list warns but does not block.** A class whose round has started, or whose heats are drawn, says so under its name: *Already started* or *Heats are drawn*, with the note that the organizer adds late entries to the start list by hand. The desk can still register the dancer; tell the organizer so they can place the entry.
- **The review collects everything still owed.** The new classes are priced together with the dancer's approved entries that are still unpaid from before, and the review says how much of the amount is earlier: "Includes … still unpaid from earlier entries". **Payment collected** marks both paid; **Register without payment** registers the new classes and leaves them owed.
- **A missing birth date warns but does not block.** Every dancer needs a birth date to register online. At the desk, the review names any dancer in the entry who has none: "No birthdate for …". You can register them anyway, so a walk-up is not held up. Ask for the birth date and press **Add birthdate** to enter it.
- If the earlier entries cannot be marked paid, the new classes are still registered and paid, and the desk goes back to the dancer with a warning; what is still owed shows on the person screen as before.
- The desk's registration does not reach the start lists by itself. On the person screen an approved entry is tagged **Not imported** once that competition's participants have been imported but this entry has not; the organizer brings it onto the start list in Scrutineer (see [Update the start list](/manager-guide/entries-and-participants/#updateimport-participants)).

## Places and the waiting list

{% include video.html key="checkin-places" %}

When a class has a limited number of places, the desk decides on the day who on the waiting list gets in. **Classes**, next to **People** under the search box, shows every class of the event's price groups with its places, who is waiting in each, and who is in it.

![The Classes view: a table of classes with places, approved, waiting and arrived, and beside it the Balboa Mix & Match Amateur panel with the tabs Queue · 68 and In the class · 80, and one line per waiting dancer with Take in](/assets/images/door/class-places.png)

*Balboa Mix & Match Amateur has 52 places for each role, 40 leaders and 40 followers in, and 68 waiting. The first leader and the first follower fit.*

The places come from the registration rules: the organizer sets **Places** on a price group or on a class (see [What each condition checks](/manager-guide/registration-rules/#what-you-can-check)). A class with no places set shows **No limit**. Places never close registration, so more dancers can be registered than there are places; the ones who are not approved yet are the waiting list.

Who is waiting: entries that are not approved yet, or that an organization has signed but nobody has paid. They wait when you approve the sign-ups yourself (**By you** on the price group) or let Vote4Dance give the places (**As places allow**), while an entry is unpaid, or while it waits for its club to sign. An entry that is paid online, or made in a price group that approves sign-ups **Directly** without card payment, is approved at once, whatever the places.

**To take dancers in:**

1. Open the Check-in app for the event and press **Classes**.
2. Press a class. It opens beside the table, or from the bottom of the screen on a phone, on the **Queue** tab. The queue is in the order the entries were registered; an entry moved here from another class counts from the move. Each entry is one line: its place in the queue (green when it fits), the dancers' names, and **Unpaid** when it is not paid yet.
3. Read the line under the names: **Free place**, or why there is no room yet (**Full**, **Makes the roles uneven**). **Free place · 2 ahead in the queue** means there is room, and two who came earlier have not been taken in yet.
4. Press **Take in** on an entry to approve it. **Take in the first 3** takes in everyone who fits, in queue order, one at a time.
5. To turn an entry down, press **⋮** on its line and choose **No room**. It is set to **Rejected**, and the desk is asked first. Nothing is refunded or e-mailed from here, so tell the dancer.

Taking in someone who does not fit is allowed: the desk is asked first, and told how far over the places the class goes.

After each **Take in** or **No room**, the buttons stay grey until the queue shows the change, so the same dancer is never taken in twice. **Take in the first 3** says how many went in once the queue shows the last of them. If someone else changes the list while you work, the app stops and says how many were taken in. If the queue does not update within a few seconds, the app says so: the change is saved, so wait a moment before the next one.

The address in the browser names the class you opened, so reloading the page, or sending the link to another desk, opens the same class.

### When the places are given automatically

In a price group approved **As places allow**, nobody has to take dancers in: each gets a place in turn as soon as there is one, also during the event, until the class starts or its heats are drawn (see [As places allow](/manager-guide/registration-periods/#as-places-allow)). The panel of such a class says "Places are given out automatically as they come free. You can still take someone in by hand."

![The panel of a Jack & Jill whose places are given automatically: the places per role, 2 more followers than leaders, the largest difference, and five followers in the queue, each marked Makes the roles uneven](/assets/images/door/class-places-automatic.png){: width="360" }

*Five followers wait for a leader. The next leader who registers gets a place at once, and the first follower in the queue with them.*

**Take in** still works, for the one dancer you want to let in past the line. The desk is asked first, and everyone else keeps their turn.

### Who is in a class

**In the class**, the second tab, lists the entries that have a place, by name. Press a name to open that dancer's person screen.

![The In the class tab of a Jack & Jill with Leaders 40 chosen: one line per leader with a grey check mark, Not arrived, Unpaid, and a ⋮ button](/assets/images/door/class-places-in-the-class.png)

- The check mark turns green, and the line says **Arrived**, once all the entry's dancers have checked in today.
- **Unpaid** shows on an entry that has a fee and is not paid yet.
- **⋮** has **Change class**, to move a dancer who has a place to another class (see [Changing class at the desk](#changing-class-at-the-desk)).

On both tabs, **Find a dancer in this class** narrows the list to the names you type. In a long class the list scrolls inside the panel, so the class table stays where it is.

The person screen shows the same thing for one dancer: under a waiting registration, the line reads for example **1 of 3 waiting**, with the tag and a **Take in** button. Scanning a dancer's check-in QR code asks first when the entry does not fit.

### Jack & Jill

A Jack & Jill is one row, with a bar for leaders and one for followers. In its panel, **Leaders** and **Followers** above the list show one role at a time, on both tabs. With **All**, the queue shows **Leaders · Queue** and **Followers · Queue** under each other, as each role is numbered from 1. Besides the places of each role, the organizer can set the **Largest difference between roles**: how many more leaders than followers, or the other way round, the desk takes in.

![The panel of a Jack & Jill: places for leaders and followers, Even between the roles, the button Take in leaders: 12, followers: 12, the Queue tab with All 68, Leaders 12, Followers 56, and the leaders' queue under the heading Leaders · Queue](/assets/images/door/class-places-jack-and-jill.png)

*40 leaders and 40 followers are in, with a largest difference of 1. The first leader fits; the next leaders fit once a follower has been taken in.*

- The line under the bars says how the roles stand, for example **1 more leader than followers**.
- On **In the class** with **All**, the line under each name says **Leader** or **Follower**.
- For a leader who fits only after a follower, the line under the name reads **Fits once a follower has been taken in**.
- **Take in leaders: 2, followers: 2** takes in as many as fit, alternating so the roles stay within the difference.

### Changing class at the desk

A dancer who is late for one class, or cannot get a place, can be moved to another class of the same price group.

1. In the class's panel, press **⋮** on the entry and choose **Change class**. This works on the **Queue** and on **In the class**. On the person screen, press **Change class** on the registration.
2. Choose the class under **Move to**. Each class shows its places and how many are waiting. Only classes of the same kind are listed: a couple moves between couple classes, a leader between leader classes and a follower between follower classes.
3. Read the box under the list, then press **Move**.

![The Change class dialog for a waiting couple: Lindy Hop Open is chosen, and the box says Placed last in the queue: 3 waiting](/assets/images/door/change-class-desk.png)

What happens depends on the entry's status:

- **A waiting entry stays waiting**, and is placed last in the new class's queue.
- **An approved entry stays approved** when the new class has room. When it has none, the desk is asked "Move … although there is no room?" before the entry moves.
- **An entry on the start list** of a class that has started, or whose heats are drawn, is not moved here: the dialog says "Moved in Scrutineer", and the organizer moves it. A class you move *to* that has started or has its heats drawn carries a warning; the organizer adds the entry to its start list by hand.

## Arrivals

{% include video.html key="checkin-already-arrived" %}

**Arrived** is recorded per person and per day, so a two-day event is marked each morning; earlier days are shown as history. Each arrival records who marked it — the staff member by name, or the device.

In Scrutineer, the **Sign-ups** list on the **Registration** page gets the chip **Not arrived** once anybody has arrived: the sign-ups with a dancer who is not here yet. Open a sign-up to see which of its dancers have the tag **Arrived**. That is the list to watch from the office while the desk works.

Arrival is recorded for every dancer, whatever the admission policy says, and it never stops anybody: a dancer who is admitted is admitted whether or not the desk pressed the button.

### Working through a queue

{% include video.html key="checkin-rush" %}

When it's busy, the desk can scan the next dancer as soon as it has pressed **Arrived**. It doesn't have to wait for the screen to turn green.

1. Scan the dancer's Vote4Dance ID.
2. Press **Arrived**.
3. Scan the next dancer straight away. The arrival you just pressed is still saved, and a short message confirms it with the dancer's name, for example *Emma Janssens – arrived*.

If the hall's Wi-Fi drops, keep going. An arrival pressed without a connection waits on the desk: the dancer shows as **Arrived** with *Waiting to send*, and a message under the menu says how many arrivals are waiting. They are sent by themselves, with the time you pressed **Arrived**, as soon as the connection is back. Keep the check-in page open until the message is gone. **Undo** takes back an arrival that is still waiting. While the connection is gone the desk keeps the screen it was on, and a message at the top says it is reconnecting. Looking up a new dancer still needs the connection.

![An arrival waiting to send: the dancer shows as Arrived, and a message says one arrival is waiting](/assets/images/door/arrival-waiting.png)

If an arrival is refused, for example because the dancer is not on this event, a message with the dancer's name stays on screen with **Try again** until you deal with it.

Families who show every child's ID on one phone (**My family's IDs**) work the same way: scan a child, press **Arrived**, then scan the next child.

### A dancer shows "Not on this event"

{% include video.html key="checkin-mixups" %}

If a dancer you know is entered gets **Not on this event** when you scan their ID, type their name in the box instead; their entry will come up. This usually means they made a second Vote4Dance account and are showing that account's ID. Ask them to sign in with the email address they were registered with, so their ID works at the next event.

## Tickets

![A scanned ticket: a green Admitted band with Next person and Undo, and under it the ticket's name, buyer, ticket code, order and when it was used](/assets/images/door/redeem.png)

**Scanning a ticket admits on the spot.** A ticket that is valid today is used the moment its code opens, so the desk reads the answer instead of tapping for it; **Undo** sits next to it on the band for the wrong QR, and **Next person** goes back to the box. Below the band is the detail: what the ticket is, who bought it, the order it belongs to, and when it was used.

A ticket for another day is *not* used automatically — it asks first (see below). Tickets opened from a person's screen have an **Admit** button each, because the desk is choosing which one to use.

| The desk sees | What it means |
|---|---|
| **Valid — let them in** | Unused and valid today. |
| **Already used** | Used, with when and by whom. |
| **Wrong day** | The ticket admits on another day. The desk can still use it, deliberately, after confirming. |
| **Cancelled** | Voided or refunded. |
| **Not paid yet** | The buyer's checkout was never completed. |

One ticket admits one person, once per day it is valid for. Whoever shows the ticket's code gets in on it: a buyer can hand a ticket to a friend who has no account, and the code is what counts.

## Selling at the desk

{% include video.html key="checkin-tickets" %}

The desk sells the same products as the shop. Press **Sell** under the box on the event page of the Check-in app. The desk can hand the ticket over immediately, e-mail a receipt, or put it straight onto a scanned person's account. The receipt e-mail has a language picker that starts on the language of the event's country, so a visitor from abroad can get theirs in English or another app language. Customers pay in cash, or by card on a staff member's iPhone with Tap to Pay on iPhone (see [Tap to Pay on iPhone](/manager-guide/tap-to-pay/)); a customer can also scan the QR on the page and buy on their own phone. See [Shop](/manager-guide/shop/).

![The Sell page at the desk: tickets, meals and merch with plus and minus buttons, the cart with its total and Paid in cash, and a QR code for a customer who buys on their own phone](/assets/images/shop/desk-sell.png)

## Tracks at the desk

When the event gives places in classes, parties or dinners with what it sells (see [Tracks and places](/manager-guide/tracks/)), the desk can see who has a place and who waits, and can sell a ticket past a track's limits when the organizer has said so.

### Who waits for a track

**Waiting**, beside **People** and **Classes** under the search box, lists the event's tracks. It is there when the event has tracks, for those who hold the check-in desk.

1. Open the Check-in app for the event and press **Waiting**.
2. Read each track's places: "Leaders 10 of 24 · Followers 12 of 24", or "47 of 150" for a track that does not count leaders and followers. The tag says **Places left**, or how many wait: "5 waiting". A track can also be marked **Closed** or **By invitation**.
3. Press a track. Its panel shows the places per role, how far apart the roles are ("2 more followers than leaders"), and under **Queue** everyone who waits. **Stands** says where each one stands: "2 among the followers", **Has an offer** for one whose place is kept while they pay, or **In no line** for one who waits for a partner or a payment first. **Why** says what they wait for.

![The Waiting view at the desk: the event's tracks with their places on the left, and the chosen track with its places per role and its queue of five followers](/assets/images/door/tracks-waiting.png)

The view is for reading, so that you can answer a dancer who asks where they stand. Places are given by themselves, and the organizer moves people in the shop (see [Give, move or take away a place yourself](/manager-guide/tracks/#give-move-or-take-away-a-place-yourself)).

### Selling a ticket with a place

Passes are never sold at the desk, as they are kept on the buyer's account. When the event has passes on sale, the **Sell** page has the link "A pass? The customer buys it online": it shows a QR code that opens the event's Tickets page on the customer's phone. Other tickets that give a place in a track are on the **Sell** page like any other product, with two differences:

- **A ticket the buyer has to choose for is marked Sold online.** When the buyer picks classes, or says whether they dance as leader or follower, the desk cannot sell it: "This ticket has choices only the buyer can make: they buy it on their own phone." The buyer opens the event's **Tickets** page and buys it there.
- **A ticket with a fixed place is sold at the desk,** one at a time: a ticket for the Saturday party, or a class ticket sold for one role, such as "Balboa Advanced, follower".

![The tickets on the Sell page: two class tickets sold for one role with plus and minus buttons, and a ticket marked Sold online that cannot be added](/assets/images/door/sold-online.png){: width="520" }

When the track is full, or the sale would make the difference between leaders and followers too large, the desk is asked first: **Sell past the track’s limits?**, with the reason, for example "Balboa Advanced has 6 places for followers and 6 are taken. Selling this ticket goes over the places." Press **Sell anyway** when the organizer has said so, or **Cancel**.

![The window Sell past the track's limits? at the desk: Balboa Advanced has 6 places for followers and 6 are taken, with the buttons Cancel and Sell anyway](/assets/images/door/sell-anyway.png){: width="420" }

**Sell anyway** is for the check-in desk and the organizer. The café counter and its till are refused a full track. The organizer sees it on the track's page, where **How** says "Sold at the desk by …, past the places".

## Check-in on a phone

The check-in screen fits a phone held upright. **Scan** is a camera icon beside the search box, and each person in the list shows their name with the arrived tag and country flag on the same line. When the cookie notice is showing, you can scroll the last card up above it.

![The check-in screen on a phone](/assets/images/helpers/checkin-phone.jpg)

## Before the day

Work through **The door** card on the Shop page: Stripe connected, admission products on sale, the schedule's days, check-in desks connected, and how many registered dancers still have no photo on their ID. Everything the desk needs is on that card.
