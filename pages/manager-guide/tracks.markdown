---
layout: page
title: Tracks and places
description: "Give a pass places in your event's classes, parties and dinners: set the places and the balance between leaders and followers, let dancers wait in line, and see who has a place."
permalink: /manager-guide/tracks/
parent: Registration and sales
nav_order: 10.3
help:
  organizer.shop.tracks: ""
  organizer.shop.settings: waiting-for-a-place
---

# Tracks and places

For organizers of a weekend with classes: a workshop weekend, a camp, a festival. A **track** is a class, a party or a dinner with a number of places. A pass you sell in the shop gives its buyer places in tracks, and Vote4Dance counts them: nobody gets a place in a class that is full, leaders and followers stay even, and those who do not get in wait in line and get the place that comes free.

Tracks belong to the [Shop](/manager-guide/shop/). They are for what you sell with a pass. Places in a competition class, such as a Jack & Jill, are set on its price group instead: see [As places allow](/manager-guide/registration-periods/#as-places-allow). How leaders and followers are kept even is the same in both, and is explained on [Leaders and followers](/manager-guide/leaders-and-followers/).

What the buyer sees is on [Classes with your pass](/dancer/classes-with-your-pass/).

## How tracks and products go together

- **A track holds the places.** "Lindy Hop Intermediate" has room for 24 leaders and 24 followers, "Saturday party" for 150 people.
- **A product gives places.** A "Full pass" lets the buyer choose two classes, a "Party pass" includes the Saturday party.
- **The buyer chooses** the classes and whether they dance as leader or follower, before the pass goes in the order. The place is held while they pay and theirs when the payment is done.

A product that gives no places in any track is sold exactly as before.

## Make a track

1. Open the shop: in Scrutineer, press **Shop** in the **Menu** (see [Opening the shop](/manager-guide/shop/#opening-the-shop)).
2. Pick the **Tracks** tab. With no tracks yet it says "No tracks yet. A track is a class, a party or a dinner with a number of places."
3. Press **New track** and fill in the form.
4. Press **Create track**.

![The Tracks tab of the shop: one row per track with its group, how many places are taken, the largest difference, how places are given and the status](/assets/images/tracks/tracks-tab.png)

| Field | What it does |
|---|---|
| **Name** | What buyers see, for example "Lindy Hop Intermediate". |
| **Code** | A short name of lowercase letters, digits and hyphens, such as `lindy-int`. It cannot be changed once the track is saved. |
| **Group** | Tracks with the same group are levels of one dance. Use it to let a buyer take one level per dance. |
| **Description** | Shown to buyers under the name. |
| **Places** | How many there is room for. Leave it empty for no limit. |
| **Count leaders and followers apart** | Turn it on for a partner dance class. See [Leaders and followers in a track](#leaders-and-followers-in-a-track). |
| **Places are given** | **As places allow**: a buyer gets a place as long as there is one. **By invitation**: you give the places, and buyers cannot book the track. |
| **Status** | **Draft** is not shown to buyers. **Open** can be booked. **Closed** is shown, and can no longer be booked. |
| **Order** | The track's turn in lists. Lowest first. |

A new track starts as a **Draft**. Set it to **Open** when buyers may book it.

Each row of the tab shows the track's **Group**, **Taken / places** (leaders and followers apart for a track that counts them), the **Largest difference** ("2 or 10%"), how **Places are given** and the **Status**. **People (28)** opens the track's own page, with the number of people in it, and **Edit** opens the form.

![The track form with Name, Code, Group, Places, Count leaders and followers apart, the places per role, the largest difference, how places are given, Status and Order](/assets/images/tracks/track-form.png){: width="420" }

### Leaders and followers in a track

With **Count leaders and followers apart** turned on, every buyer says whether they dance as leader or follower, and the track counts the two apart:

- **Places** is then the number for *each* role: 24 means 24 leaders and 24 followers.
- **Places for leaders** and **Places for followers** give one role a number of its own. Leave them empty to use the number in **Places**.
- **Largest difference between roles** is how many more of one role than of the other can have a place. At least 1. With 1, a second leader gets a place only when a follower has one.
- **or percent** lets the difference grow with the class: one role may be ahead by the number, or by this percent of the other role, whichever is more.

Leave both the largest difference and the percent empty for no limit on the difference. The worked examples are on [Leaders and followers](/manager-guide/leaders-and-followers/#how-places-are-given).

Once people have places in a track, **Count leaders and followers apart** cannot be changed: the form says "People have places in this track, so this cannot be changed now."

### Change, close or delete a track

Press **Edit** on the track's row, change it and press **Save changes**.

- **More places, or a larger difference:** those who wait get the new places at once, in turn.
- **Fewer places:** nobody loses a place. The track is over its number until enough people have left, and no new places are given meanwhile.
- **Closed:** buyers see the track and cannot book it. Those who wait keep their turn, and no places are given while it is closed.
- **Delete track** is at the bottom of the form. A track can only be deleted when nobody has a place in it. Otherwise it says "People have places in this track. Close it, and move or take them out first".

Every change to the places, the difference, how places are given or the status is written in the track's [history](#the-history-of-a-track).

## Let a product give places

A track is booked through a product. Open the **Products** tab, press **Edit** on the pass (or **New product**), and scroll to **Places in tracks**. The part is in the form once the event has a track.

![The part Places in tracks of the product form: the included tracks, a choice of two classes with one per group, and Sold for one role](/assets/images/tracks/product-tracks.png)

| Field | What it does |
|---|---|
| **Included tracks** | Every buyer gets a place in these. Use it for the party in a party pass, or the one class of a single-class ticket. |
| **The buyer chooses from** | The tracks the buyer picks among. **At least** and **At most** say how many: 2 and 2 for "choose two classes". |
| **One per group** | At most one track of each group: one level per dance. |
| **Add a choice** | A second set to choose from, for example one class on Saturday and one on Sunday. **Remove the choice** takes it away. |
| **Sold for one role** | **No**, **Leader** or **Follower**. With a role, every place the product gives is for that role, and the buyer is not asked. Use it for a "Leader pass" and a "Follower pass" with different prices. |

Good to know:

- **One pass is one dancer.** A product that gives places is bought one at a time: "One per person: this gives a place for one dancer".
- **The product's own Quantity still counts.** A pass is sold while the product has passes left *and* the classes have places.
- **A draft, closed or deleted track stops the sale** of a product that includes it, or that cannot be filled without it. The form warns: "Nobody can buy this product while these cannot be booked: …. Open the track, or take it off the product." Buyers see the product as **Cannot be booked right now**.
- **A track given By invitation can be included** in a product. The pass is sold as usual, and you give the place yourself.

## Waiting for a place

When a track is full, or when one role has to catch up with the other first, a buyer can wait in line. A place that comes free goes to the first in line that it fits: the first leader in line when a leader's place is free, and the first in line whose role does not make the difference too large.

You decide how dancers may wait. Open the **Settings** tab of the shop. The card **Waiting for a place** is for every track of the event.

![The card Waiting for a place on the Settings tab: how dancers may wait, and for how many hours an offer is kept](/assets/images/tracks/waiting-settings.png)

| How dancers may wait | What it means |
|---|---|
| **With the ticket bought** | They pay now and have the place the moment there is one. |
| **Without paying** | They get an offer by e-mail when there is a place, and pay then. |
| **Either** | The dancer chooses. This is what a new event has. |

**An offer is kept for** says for how many hours the place waits for a dancer who has not paid: 48 unless you change it, from 1 to 720. When the time is up and the pass is not paid, the place goes to the next in line and the dancer is told by e-mail. Press **Save changes**.

A place comes free when:

- a ticket is cancelled or refunded (see [Orders](/manager-guide/shop/#orders)),
- a payment is not finished, or an offer is not paid in time,
- a dancer changes class or role and gives up the place,
- you take a place away, or
- you raise the places or the largest difference of the track.

A place is given as soon as the change is made. An offer that has run out, or a payment that was never finished, is found within a quarter of an hour, and the place is passed on then. It goes on day and night: nobody has to be at a computer.

**Two who book together.** A leader and a follower can book with a partner's link. They stand in line as a couple and get their places together, when there is one for each of them. A couple changes nothing in the balance, so it is only stopped by a role that is full.

## Who has a place, and who waits

On the **Tracks** tab, press **People** on the track's row (the number on the button is how many there are). The track's own page opens, with the tabs **People** and **History**.

At the top, each role has its count: "12 of 24 places taken", how many have a place, are paying or have an offer, and how many are in line.

![A track's page: the places taken per role, those in line in turn, those in no line right now and those who have a place](/assets/images/tracks/track-people.png)

The page has three lists:

| List | Who is in it |
|---|---|
| **In line, in turn** | Those who wait and get the next places. **Stands** says where: "2 among the leaders", "1 among the couples", or "Number 3" in a track without roles. |
| **In no line right now** | Those who wait for something else first: **Stands** says **In no line**, and **Why** says what they wait for: a payment that is not done, a partner who has not booked, or a pass that is not on sale right now. They keep their turn, shown under **Turn from**. |
| **Have a place** | Everyone with a place, a place held while they pay, or an offer, the newest first. **How** says where the place came from: **Booked it**, **From the line**, "Given by Helen Marsden", "Moved here by Helen Marsden" or **Changed class themselves**. A place given or sold past the limits says so: "Given by Helen Marsden, past the places". |

**Has**, in the list **Have a place**, is one of:

| Has | What it means |
|---|---|
| **Has a place** | The pass is paid and the place is theirs. |
| **Held while paying** | The buyer is paying right now. The place is theirs when the payment is done. |
| **Has an offer** | A place is kept for a dancer who has not paid yet. **How** says until when: "From the line. Kept until 2 Jan 2027, 17:40 CET". |

Two who booked together have "Booked together with …" under their names.

**Why** on a waiting row says what the dancer waits for:

| What it says | What it means |
|---|---|
| **Every place is taken** | The track is full. In a track with roles it names the role: **The leaders’ places are taken**. |
| **The other role has to catch up first** | There are places, but giving one would make the difference too large. |
| **The place is on its way** | There is a place for this dancer, and it is being given. |
| **There is a place: give it by hand** | The track is **By invitation**, so you give the place. |
| **The track is closed: no places are given** | Open the track to let the line move again. |
| **In line as soon as the payment is done** | The dancer is paying to wait. |
| **The partner is not in line right now** | The two get their places together, so this one waits for the partner. |
| **Waiting for a partner to book** | The partner's link has not been used yet. |
| "… is not on sale right now. Keeps the turn" | The pass the dancer would buy is paused or outside its sales dates. |

**Ticket** says what the dancer has: "Full pass, paid", "Full pass, being paid" or "Full pass, not bought", or **No ticket**. A place sold at the desk to someone without an account reads **Sold at the desk, no name**.

## Give, move or take away a place yourself

You can always decide yourself, also past the track's limits. On the track's page, a waiting row has **Give a place**, a row with an offer has **Renew the offer**, and **⋮** on a row opens the rest.

![A waiting dancer's row with its menu open: Put first, Move, Change role and Take away](/assets/images/tracks/track-row-menu.png)

| Button | What it does |
|---|---|
| **Give a place** | Gives the place to one who waits. With a paid pass, the place is theirs at once and they get the e-mail about it. Without a pass, the place is kept for the offer's hours and they get the e-mail with the offer. For one who is paying right now, the place is held until the payment is done, and no e-mail is sent. |
| **Give a place…**, beside **Have a place** | For a paid ticket with no place or turn of its own in this track. Choose the **Ticket** and the **Role**. Use it for a track given **By invitation**, or to add a class to someone's pass. |
| **Renew the offer** | Starts the offer's time again from now, and sends the e-mail again. |
| **Put first** | Gives the dancer the first turn in line, before everyone else who waits. Two who booked together are put first together. |
| **Draw lots…**, beside **In line, in turn** | Gives everyone who waits a new turn, in an order drawn by chance. Two who booked together are drawn as one. Whoever joins after the draw stands behind them. Use it when a track opened to a rush and the order says more about the internet connection than about who came first. |
| **Move…** | Moves the dancer to another track, in a role you choose. One who has a place keeps the place, and the turn. One who waits keeps the turn. |
| **Change role…** | Changes leader to follower or the other way round. The dancer keeps the place, or the turn. |
| **Take away…** | Takes away the place, the offer or the turn. The dancer keeps the ticket: a refund is made from the order. Tick **Tell the dancer by e-mail** to send the e-mail about it. |

When what you do goes past the limits, the window says so under **Past the track’s limits** before you confirm, for example "Lindy Hop Intermediate has 24 places for followers and 24 are taken. Giving Megan Ashcroft a place goes over the places." or "Giving Megan Ashcroft a place makes the difference between leaders and followers 3. The largest allowed is 2."

![The window Give Megan Ashcroft a place? with the warning Past the track's limits: the place makes the difference between leaders and followers 3 and the largest allowed is 2, and the place is kept for 48 hours](/assets/images/tracks/give-past-limits.png){: width="420" }

Good to know:

- **Nothing you do by hand is undone by the line.** A place given past the limits stays. The next place is simply given later, when the track is back within its limits.
- **Giving a place to one who waits for a partner** ends the link: "… is waiting for a partner to book. The partner’s link stops working."
- **Moving or changing the role of one of two who booked together** can end their booking together. The window says so first: "… and … are no longer booked together after this."

## The history of a track

The **History** tab of a track's page lists what has happened, the newest first: who joined the line, who got a place and how, every offer, what you and your helpers did by hand, and every change of the track's places and limits.

![The History tab of a track: when, what happened, the role, whose place and who did it](/assets/images/tracks/track-history.png)

**Done by** names the person, or says **Automatic** for what Vote4Dance did by itself. What was done by hand past the limits says so, for example "Given a place by hand, past the largest difference". The tab shows the 500 newest lines.

Use it to answer "why did they get a place before me?": the line "Got a place, from the line" tells when, and the lines before it tell who left.

## E-mails about places

A dancer is e-mailed when something happens to their place, in the language of their account:

| When | What the e-mail says |
|---|---|
| A place came free for a dancer who has paid, or you gave them one | "You have a place in …": the place is theirs, and there is nothing more to do. |
| A place came free for a dancer who has not paid | "A place is kept for you in …", until when, and the button **Take the place**. If it is not paid by then, the place goes to the next in line. |
| An offer ran out | "Your place in … was passed on": it went to the next in line, and the dancer is welcome to join the line again, last in turn. |
| You took a place away and ticked **Tell the dancer by e-mail** | That you have taken away the place, and that a reply to the e-mail reaches you. |

The ticket itself, with its QR code, is e-mailed when the pass is paid, as for every product.

## At the desk

The check-in desk sees the same lines, read only, and can sell a ticket with a fixed place past a track's limits when you have decided to let someone in. Passes, and tickets whose buyer chooses classes or a role, are bought online. See [Tracks at the desk](/manager-guide/the-door/#tracks-at-the-desk).

## Leaders and followers across the event

**Leaders and followers** in Scrutineer's **Menu** lists every track that counts leaders and followers, and every Jack & Jill of the event, the most uneven first. See [The Leaders and followers page](/manager-guide/leaders-and-followers/#the-leaders-and-followers-page).

## When something is refused

| What it says | What to do |
|---|---|
| "Another track of the event already has that code" | Choose another **Code**. |
| "The code of a track cannot be changed" | The code is fixed once the track is saved. Change the **Name** instead. |
| "People have places in this track, so this cannot be changed now" | **Count leaders and followers apart** is fixed once someone has a place. Make a new track and move them. |
| "People have places in this track. Close it, and move or take them out first" | A track with people in it cannot be deleted. Set it to **Closed** instead, or move everyone first. |
| "The largest difference must be a whole number above zero" | Dancers get places one at a time, so the smallest difference is 1. |
| "No ticket can be given a place here." | Nobody has a paid ticket without a place or a turn in this track. The dancer has to buy the pass first, or already has a row on the page. |
| "This has changed: the row is not there any more." | Someone else, or the dancer, changed it meanwhile. The page shows how it is now. |
