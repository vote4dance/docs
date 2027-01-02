---
layout: page
title: Entries and participants
description: "Approve, reject and correct sign-ups while registration is open, follow the payments and the organizations that sign, and put the approved sign-ups on the start list."
permalink: /manager-guide/entries-and-participants/
parent: Registration and sales
nav_order: 4
help:
  manager.comp.registration.signups: entries-coming-in
  manager.comp.registration.signups.class: see-the-sign-ups-class-by-class
  manager.comp.registration.payments: payments
  manager.comp.registration.payments.organization: payments-by-organization
  manager.comp.registration.payments.price-group: payments-by-price-group
  manager.comp.registration.organization-signing: organizations-sign-their-dancers-entries
  manager.comp.registration.organization-signing.mark-paid: mark-an-organization-as-paid-manual-payment
  manager.comp.registration.organization-signing.reminders: send-reminders
  manager.comp.registration.places: approve-up-to-the-class-limit
  manager.comp.registration.paid-twice: paid-twice-after-cancelling
  manager.comp.registration.paid-twice.cancelled: refund-a-cancelled-sign-up
  manager.comp.registration.data: data-transfer
  manager.comp.registration.start-list: when-the-start-list-and-a-registration-differ
  manager.comp.registration.start-list.refused: when-applying-is-refused
---

# Entries and participants

For organizers and their helpers who handle what comes in while registration is open. Here you approve, reject and correct sign-ups, follow the payments and the organizations that sign for their dancers, and put the approved sign-ups on the start list, the **Participants** page.

You do this on the **Registration** page, mostly on its **Sign-ups** and **Payments** tabs; every tab is described on [Registration and check-in](/manager-guide/registration-checkin/#the-registration-page). Opening registration is on [Prices and dates](/manager-guide/registration-periods/).

Some words on this page:

- A **sign-up** is one entry in one class, made by a dancer or an organization. The **start list** is who actually dances.
- A **price group** says which classes can be signed up for, when and at what price. A few messages that dancers see call it a registration period.
- An **organization** is the club, school or other group that the dancers represent.

## Entries coming in

Every sign-up is on the **Sign-ups** tab with a status. Only **Approved** sign-ups go onto the start list.

![The Sign-ups tab: the List and By class switch, the search and filters, the chips with their counts, and a row per sign-up with class, age, price group, date, status and what was paid](/assets/images/registration/registration-sign-ups.png)

### Find a sign-up

1. Open the **Sign-ups** tab and keep the switch on **List**.
2. Type in **Name, class or organization**. You can type several words in any order, such as a last name and a class, and leave out accents: only sign-ups with all the words are shown. Or choose in **All classes**, **All price groups** or **All organizations**.
3. Press one of the chips above the list to see only those sign-ups. Each chip says how many it holds. One chip works at a time; press **All** to see everything again.
4. Press a column heading, such as **Competitor** or **Signed up**, to sort. On a phone there are no headings: choose under **Sort**, above the list, instead. Without sorting, the newest sign-up is first.

   ![The Sign-ups tab on a phone: the search and filters, the chips, Sort, and each sign-up with its class, price group, status and what was paid](/assets/images/registration/registration-sign-ups-phone.png)

5. Below the list, choose how many sign-ups a page shows: **12**, **50**, **100**, **500** or **1000 / page**. Choose 1000 to see a whole class, or a whole event, on one page. Your browser remembers the choice. The numbers next to it go to another page.

![Below the list: 1–12 of 706, newest first, the page numbers and 12 / page](/assets/images/registration/registration-sign-ups-pages.png)
5. Click a sign-up to open it beside the list. On a narrow screen it opens over the list.

These chips are always there: **All**, **Approved**, **To approve** and **Cancelled**. After **Only:** come the ones your event has any of:

| Chip | Shows |
|---|---|
| **Breaks a rule** | [Sign-ups that break a rule](#sign-ups-that-break-a-rule) |
| **Extra class** | [Sign-ups in an extra class](#sign-ups-in-an-extra-class-doubling) |
| **Not on the start list** | Approved sign-ups that you have not [put on the start list](#updateimport-participants) yet |
| **Cancelled, not refunded** | [Cancelled or rejected sign-ups](#refund-a-cancelled-sign-up) that were paid by card and have not been refunded in full |
| **Waiting for the organization**, **Signed by the organization**, **Declined by the organization** | Where each sign-up stands when [organizations sign](#organizations-sign-their-dancers-entries) |
| **Differs from the start list** | Sign-ups whose entry [says something else](#when-the-start-list-and-a-registration-differ) |
| **Paid twice** | Sign-ups with a [payment to refund](#paid-twice-after-cancelling) because they were paid twice |
| **Not paid** | Sign-ups with something to pay that are not marked paid |
| **Not arrived** | On the day: sign-ups with a dancer who has not been marked arrived [at the door](/manager-guide/the-door/) |
| **Deleted** | Deleted sign-ups that are kept because they were paid. They are not under **All**. |

**Export** saves the sign-ups you see, with the chip and filters you have set, as a file that opens in Excel.

### What an open sign-up shows

- **Class** and **Price group**.
- **Status**, where you change it.
- **Late entry**, a tag, when the sign-up was made with a [late entry key](/manager-guide/registration-periods/#late-entries-in-sign-ups) after registration closed.
- **Paid**: the amount and the day, with **Receipt** and **Refund…** when it was paid by card.
- **Start list**: whether it is on the start list, and its start number.
- **Other entries**: the dancers' other classes. Press one to open it.
- **Dancers**: each dancer's age, birth date, country, organization and [dance role](#see-a-dancers-dance-role), if they have one.
- **Answers**: what they answered to your questions, if you asked any.
- **History**: when it was made, paid, changed and emailed about. Press **Show more** (with the number) to see all of it.

At the bottom are **Open competitor** (the entry on the start list), **Edit…** and **Cancel sign-up…**.

### Registration statuses

| Status | Meaning | How a sign-up gets there |
|---|---|---|
| **To approve** | Registered, not yet accepted. Not on the start list. The dancer sees it as preliminary. | Automatic when the dancer or organization signs up in a price group where sign-ups are approved **By you**. |
| **Waiting for a place** | Registered in a price group approved **As places allow**, and not in yet. Not on the start list. The dancer sees where they stand in line. | Automatic when the dancer signs up there. It becomes **Approved** by itself when there is a place. See [When the places are given automatically](#when-the-places-are-given-automatically). |
| **Waiting for the organization** | The dancer's organization has not signed it yet. | Automatic where [organizations sign](#organizations-sign-their-dancers-entries). |
| **Signed** | Where organizations sign: the organization has signed and the sign-up waits for payment. Elsewhere it is an optional step for your own bookkeeping; no email is sent for it. | When the organization signs, or by you. |
| **Approved** | Accepted. Only approved sign-ups go onto the start list. | Automatic when the card payment is completed, when you mark an organization's signed sign-ups as paid, when the price group approves sign-ups **Directly** and nothing is paid by card, when there is a place in a price group approved **As places allow**, or when you or the check-in desk make the sign-up, paid or not. Otherwise by you. |
| **Rejected** | Declined by the organizer. | By you. |
| **Cancelled** | Withdrawn by the dancer or organization, or set by the organizer. The row is kept. | The dancer or organization cancels from their account, or by you. |
| **Deleted** | Removed. Unpaid rows disappear; paid rows are kept under the **Deleted** chip. | By you. |

A sign-up someone is paying for right now is not in the list until it is paid. If they stop, it never gets there; **Payments** counts them under **Not finished**.

### Approve, reject or cancel an entry

1. On the **Sign-ups** tab, press the **To approve** chip, or find the sign-up as above.
2. Click the sign-up to open it.
3. Choose the new status in the **Status** list, for example **Approved**. To cancel, you can also press **Cancel sign-up…** at the bottom.
4. A window asks, for example, "Email Mia Lund that the sign-up is approved?". Press **Change and email** to tell the dancers, or **Change only** to change it without an email (see [Emails](/manager-guide/emails/#email-dancers-when-you-change-a-status)).

**To change several at once:**

1. Tick the sign-ups. The bar below the list shows what you can do with them, and stays at the bottom of the screen on a long page. **Select all** (with the number) in that bar ticks every sign-up that the chip and filters show, also on the other pages; you can press it without ticking anything first.
2. Press **Change status** and choose the status.
3. Press **Change and email** or **Change only**.

![Two sign-ups ticked, with the bar below the list: Change status, Move to class, Email and the box Email dancers when I change a status](/assets/images/registration/sign-ups-selected.png)

Good to know:

- When the class has [places](/manager-guide/registration-periods/#places-for-the-check-in-desk) and approving would go over them, or others are ahead in the queue, a window asks first (see [Approving by hand over the limit](#approving-by-hand-over-the-limit)).
- When the dancers' organization has not signed yet, the window says so. Approving takes the sign-up in without the signature.

**When dancers pay you outside Vote4Dance,** approve a sign-up once you have received the money. To record the payment, open the sign-up, press **Edit…**, set **Payment** to **Yes** and press **Ok**. Then set the status to **Approved** if it is still **To approve**.

**To add a sign-up yourself,** press **Add sign-up** at the top of the page. It opens the registration form of the Check-in app in a new tab. A sign-up that you or the check-in desk make is **Approved** straight away, paid or not. See [Adding classes at the door](/manager-guide/the-door/#adding-classes-at-the-door).

**To write to dancers,** tick their sign-ups and press **Email…**. See [Email participants](/manager-guide/emails/#email-participants).

### See the sign-ups class by class

Switch from **List** to **By class** to see which classes are big, which are small and where someone waits.

1. On the **Sign-ups** tab, press **By class**.
2. Choose the order: **Most sign-ups**, **Name** or **Class order**. **Class order** is the order of the classes on the **Classes** page, where you can drag a class to another place; that changes the order everywhere, also in results and for the speaker. Your choice is remembered in this browser. Press the chip **Fewer than 3 sign-ups** to find the classes you may have to merge or cancel.
3. Read the row of the class:
   - **Approved sign-ups**: how many are in. A couple or a team counts as one; a Jack & Jill shows leaders and followers.
   - **Places**: how many of the places are taken, how many are still to approve, or **No limit**. "Never open for sign-up" means that the class is in no price group, so nobody can sign up for it.
   - **Rules**: how many of the sign-ups break a rule.
   - **Sign-up**: whether the class is **Closed**, with the button that closes it or opens it again. See [Close sign-up for one class](#close-sign-up-for-one-class).
4. Click a class to see its sign-ups. **All classes** takes you back.

![The sign-ups by class, with approved sign-ups, places, how many to approve and how many break a rule](/assets/images/registration/registration-by-class.png)

Classes without sign-ups are folded at the bottom of the table. A dancer in several classes counts in each.

### Close sign-up for one class

When a class has enough dancers, or you don't want more sign-ups in it, you can close that class and leave the others open.

1. On the **Sign-ups** tab, press **By class**.
2. Press **Close sign-up** in the row of the class. The button is also at the top of the class when you have opened it.
3. Read what happens and press **Close sign-up**.

![The question before a class is closed, saying that the sign-ups already made stay and that you can open the class again](/assets/images/registration/close-class-ask.png)

The class now says **Closed**. To let dancers in again, press **Open again**. The class gets back the rules it had, a limit on the number of sign-ups too.

![Two classes in the list, one closed with the button Open again and one open with the button Close sign-up](/assets/images/registration/close-class-list.png)

- **Dancers** still see the class on the registration page. It is locked and says "This class is closed for sign-up."
- **The sign-ups already made stay**, and you can still approve those that wait. A dancer who is in the middle of paying can finish.
- **You and your staff** can still add entries to the class, also at the check-in desk. The class says that it is closed, and **Add** works anyway.
- **A Jack & Jill or Mix & Match** closes for leaders and followers at the same time. A class in several price groups closes in all of them.
- **Closed for leaders**, **Closed for followers** or **Closed in some price groups** means that a rule closes only that part. **Close sign-up** closes the rest.
- **No Open again button?** Then a rule of the price group, or another rule of the class, closes it. Press **See the rules** and change it on the [Rules tab](/manager-guide/registration-rules/).

### See the dancers' ages

To split a class that has grown too big by age, use the **Age** column on the **Sign-ups** tab. It shows each dancer's age in the year of the competition, youngest first, for example `12, 14` for a couple: a dancer born in 2012 is 14 at a competition in 2026.

1. Choose the class in **All classes**.
2. Press the **Age** heading to sort. The list is ordered by the oldest dancer in the sign-up, then by the youngest. Press it again to reverse the order. Sign-ups where no dancer has a birth date come last either way.

   ![The Sign-ups list sorted by Age: each dancer's age in the competition year](/assets/images/registration/registration-age-column.png)

3. Tick the sign-ups that go to the other class, press **Move to class…**, choose the class and press **OK**. If a sign-up cannot be moved, or the federation's rules warn about the move, the message names it; the others are still moved, and the refused ones stay ticked. Two kinds are left alone and named in the message:
   - a sign-up that is already in that class (**Already in that class**);
   - a sign-up that is already on the start list (**Already on the start list, move them there too**). Move the entry on the **Participants** page instead, so the sign-up and the entry stay in the same class.

   ![Move to class with two sign-ups ticked and the class to move them to chosen](/assets/images/registration/registration-move-to-class.png)

Do this before you put the sign-ups on the start list. The column is there when at least one dancer in the event has a birth date, and it is hidden on narrow screens.

### How many dancers a team has

A small group or formation often signs up its whole squad and then skips the dancers who sit a class out, or replaces one with another dancer. Open the sign-up to see who dances: **Dancers** says, for example, "24 dancers dance this class". A skipped dancer is not counted, and a replacement is counted instead of the dancer they replace. It is the same number that the payment and the **Age** column go by.

In the list of dancers:

- **Skipped** is a dancer who sits the class out.
- **Replaced by**, with a name, is a dancer who was replaced. The new dancer is tagged **Replaces** with the name of the dancer they took over from.
- **Added** is a dancer who came in on top of the team.

### When a team has changed after signing up

A sign-up keeps the dancers the team had when it signed up. If the team has since replaced a dancer or changed its name, you can let the sign-up use the team as it is now:

1. Click the sign-up on the **Sign-ups** tab and press **Edit…**.
2. Go to **Changed since sign-up** at the bottom of the form. It shows who joined, who left and everyone in the new lineup.
3. Tick **Use the new lineup** and press **Ok**.

If the dancers are the same and only the team's name is new, the choice is called **Use the team as it is now**. With the tick, the sign-up gets the team's new name. If someone has written or cleared a name for this sign-up, that stays as it is, and you change it under **Participant name** in the same form.

Some federations require a group of more than 2 dancers to belong to an organization. There you
can't use a new lineup with new dancers unless the team belongs to one. A lineup that only takes
dancers out is always allowed.

**Changed since sign-up** is only there when there is something to choose. You don't see it when the team is unchanged, or when the team as it is now already has its own sign-up in the class.

Good to know before you tick it:

- If the sign-up is already on the start list, the entry there gets the new dancers too. A team name on the start list stays as it is.
- If the entry is already in heats, the start list and the heats keep the dancers and the name they have. The form says so under the choice.
- Dancers who were skipped, replaced or added for this class only (see [How many dancers a team has](#how-many-dancers-a-team-has)) go back to how the team is now. A skipped dancer who is still in the team is listed under **Joined** and dances again once you save.
- It is always the same team. A different team, or a dancer who now competes with a new partner, needs a new sign-up.

### Sign-ups that break a rule

Dancers can't register for a class the rules don't let them into. A sign-up can still end up there, for example when it was made before the federation set the rule, when you or the check-in desk added it, or when the dancers' points or licenses have changed since. Such sign-ups get an orange tag under the class: **Breaks a rule**, **Two classes in one category**, or a tag about points such as **Points too high**.

1. On the **Sign-ups** tab, press the chip **Breaks a rule**. When no sign-up breaks a rule, the chip isn't there. The **Overview** tab has the same number under **Needs you**.
2. Click a sign-up to open it. The orange box says which rule it is.

   ![The list filtered on Breaks a rule, with one sign-up open beside it: the orange box says which rule it breaks, with the buttons Move to class and Email](/assets/images/registration/breaks-a-rule.png)

3. Decide with the dancers what to do. The box has **Email** (with the dancer's name, or **Email the dancers**) to write to them, and **Move to class…** to move the sign-up. Or cancel it (see [Approve, reject or cancel an entry](#approve-reject-or-cancel-an-entry)).

These rules are checked, the same ones as when someone registers:

- **The federation's rules for the class:** age group, number of dancers, class membership, license, club membership and points.
- **One class per category:** one age group and one level for each dancer or team, where the federation has set it (see [One class per category](/federation/registration-for-event/#one-class-per-category)). An extra class the federation allows, such as a Senior A couple also dancing Adult A, gets no tag.
- **Your own rules** for the price group and the class.
- **A dancer in the same class twice,** with two teams.

Good to know:

- The tag only tells you. Sign-ups stay as they are until someone changes them.
- An extra class can have the tag while the dancer is paying for the ordinary one by card. When the payment is made the tag goes away, and when it isn't the sign-up is cancelled (see [Payment and approval](/manager-guide/registration-periods/#what-each-choice-means)).
- Licenses kept in another system are not looked up again; the license saved in Vote4Dance counts.
- A competition is checked until its day has passed. Points won at the competition itself don't count against its own sign-ups.
- Entries already on the start list are checked too, on [Problems](/manager-guide/validator/#participants-that-break-a-rule).

### Sign-ups in an extra class (doubling)

A team can dance an extra class beside its ordinary one, such as a Grand Senior A couple also dancing Senior A. The sign-up in the extra class gets a gray **Extra class** tag under the class, so you can tell it from two classes entered by mistake. A sign-up gets the tag when the federation's rules allow it as a doubled class, or when its price group is for [extra classes only](/manager-guide/registration-periods/#a-lower-price-for-extra-entries).

1. On the **Sign-ups** tab, press the chip **Extra class** to see only these.

   ![The list filtered on Extra class: each sign-up has the Extra class tag under its class](/assets/images/registration/doubling-tag.png)

2. Click a sign-up to open it. For a doubled class, **Ordinary class** under **Class** names the class it goes with.
3. To get them as a list, press **Export** with the chip on. In the file, the **Ordinary class** column beside **Class** names the class each doubled sign-up goes with, so you see both classes on one line. It is empty for a sign-up that has the tag only because of its price group. The column is in the file when at least one sign-up in the event is doubled.
4. Keep the sign-up in the ordinary class for as long as the team dances the extra one. If you cancel or move it, the sign-up that is left may get a tag for breaking a rule.

Which classes can be doubled is set by the federation (see [Doubling: extra classes](/federation/divisions/#doubling-extra-classes)).

### Approve up to the class limit

When a class has a limit on places and more dancers are waiting than fit, you do not have to approve them one by one and count. Open the class to see how full it is, and approve the ones that fit in one go, first come, first served.

1. On the **Sign-ups** tab, press **By class** and click the class. The **Places** column shows which classes have someone to approve.
2. Read how full the class is: "3 of 5 places taken", how many are approved and how many are to approve. The box below says how many fit, for example **2 fit:**. Both the places of the class and the places of the price group count.

   ![A class with five places: three taken, four to approve, the button Approve the 2 that fit, and the queue in the order they came](/assets/images/registration/places-class.png)

3. Look at **To approve, in the order they came**. Each row says **Fits** or **Does not fit** and why, for example **No places left**. A long queue is shortened; **Show all** (with the number) opens it.
4. Press **Approve the 2 that fit**. When the class has no limit, the button is **Approve all** with the number.
5. A window asks "Approve the 2 that fit in …?". It lists the dancers, when they registered and their status, and says who stays waiting because there is no room.
6. The box **Email the dancers that their sign-up is approved** is ticked every time the window opens. Untick it to approve without sending any email. A dancer who is approved in several classes gets one email.
7. Press **Approve 2**.

   ![The window that asks to approve the sign-ups that fit](/assets/images/registration/approve-confirm.png)

When the class is full, the box says "Nobody fits: there are no places left. You can still approve one by hand." Press **Approve…** on the row of the dancer you want to let in.

**Where this is set** beside the queue says which rule gives the places and links to it. **How it works** opens this section.

#### Jack & Jill and Mix & Match

A class danced in pairs of roles is one class with two sets of places, **Leaders** and **Followers**, and one queue with both roles in the order they signed up. Leaders and followers are approved one at a time, so the difference between them never goes over the largest difference between roles that the class allows.

The box says what happens, for example "4 fit: 2 leaders and 2 followers, in the order they came." A dancer who doesn't fit is marked **Does not fit** with the reason:

| Reason | Meaning |
|---|---|
| **No places left for leaders** (or followers) | The places for this role are taken. |
| **Leaders would outnumber followers by more than 1** (or the other way round) | Approving this dancer would make the difference between the roles larger than allowed. |

![A Jack & Jill class opened, with the places for leaders and for followers and one queue with both roles](/assets/images/registration/places-pair.png)

#### While it approves

A window "Approving in …" shows the progress, such as "Approving 3 of 25", with the name of the dancer. Each sign-up is checked against the latest list just before it is approved: it must still be waiting and still fit. **Stop** ends the run after the sign-up being approved; those already approved stay approved and the rest stay waiting.

When it is done, a message says "25 approved in …", and "The dancers are emailed within a minute." or "No emails sent." if you unticked the box.

If something changes while it runs, for example someone else approves or cancels a sign-up, or a sign-up no longer fits, it stops with **Stopped: the list changed.** and the number approved, and names the dancer concerned. Nothing was changed for that dancer, and the rest stay waiting. Press the button again to continue. **Stopped: the list did not update in time** means the screen was slow to catch up. Try again in a moment.

**Take in** in the Check-in app does not send an email (see [Places and the waiting list](/manager-guide/the-door/#places-and-the-waiting-list)). The button here does, unless you untick the box.

#### Approving by hand over the limit

When you approve one sign-up yourself and it would not fit, a window "Approve …?" says why:

- the sign-up goes over the places of the class,
- others are ahead of it in the queue and fit first, so approving it leaves room for one fewer of them, or
- it would make the difference between leaders and followers larger than allowed.

Press **Approve anyway** if you want to do it regardless, for example for a dancer you have promised a place. When you have ticked several sign-ups, a window "Approve the 3 selected sign-ups?" lists which fit and which do not. Choose **Approve all 3**, or **Approve only the 2 that fit**.

#### When the places are given automatically

In a price group approved **As places allow**, there is nothing to press: Vote4Dance approves the sign-ups in turn, as soon as there is a place (see [As places allow](/manager-guide/registration-periods/#as-places-allow)). Open the class under **By class** to follow the line. The class has the tag **Approval: as places allow**.

![A Jack & Jill whose places are given automatically: 8 of 30 leaders and 10 of 30 followers have a place, five followers wait, and each row says why](/assets/images/registration/as-places-allow-class.png)

- **The bars** show, for leaders and for followers, how many are **Approved** and how many are **Waiting for a place**. The line under them says what the next one needs: "The next leader gets one at once.", "The next in line gets one when one more leader has signed up." or "The next in line gets one when a place comes free."
- **The box** says "Places are given out automatically." and by which limits, for example "The next in line gets one when there is room and leaders and followers stay within 2 of each other, or 10% when that is more."
- **Waiting for a place, in the order they came** is the line. **Why they wait** says what stops each one, for example **Followers would outnumber leaders by more than 2** or **No places left for leaders**.
- **Where this is set** names the rules that give the places, and links to them.

To let one dancer in yourself, press **Approve…** on their row. It works past the limits too, and the window tells you how far past first (see [Approving by hand over the limit](#approving-by-hand-over-the-limit)). Everyone else keeps their turn.

A sign-up that got its place this way says "Approved automatically: there was a place" under **History** when you open it, with the time. The dancer gets the approval e-mail, as when you approve by hand.

When the class has started, or has its heats drawn, the box says "No more places are given out automatically: the class has started, or has its heats drawn." Whoever still waits is yours to decide: approve them here, or take them in at the check-in desk.

Where sign-ups are counted, on the **Sign-ups** tab, in the menu and on the event's overview, **Waiting for a place** is counted apart from **To approve**: the first takes care of itself, the second waits for you.

## Payments

The **Payments** tab shows the money: what was paid by card, what was refunded and what is still to pay. Switch between three ways to see it: **Payments**, **By organization** and **By price group**. **Export** saves the view you have open as a file that opens in Excel.

### Card payments

The **Payments** view has one row per card payment, newest first. A dancer who paid for three classes at once has one payment.

![The Payments tab: the cards Paid by card, Refunded, Left after refunds and Not paid, the chips, and a row per payment](/assets/images/registration/registration-payments.png)

The cards at the top:

- **Paid by card**: everything dancers and organizations have paid by card.
- **Refunded**: what you have given back.
- **Left after refunds**: the difference, before the card fee.
- **Not paid**: what is still to pay. This one is an estimate from your price list.

"At least" in front of an amount means that one or more older payments have no recorded amount.

1. Type in **Name or organization** to find a payment, with the words in any order, or press a chip: **Cancelled, not refunded**, **Paid twice** or **Refunded**.
2. Press the name under **Paid by** to see what the payment was for, or **Receipt** to open the receipt. Payments with something to give back also have **Refund…** (see [Refund a cancelled sign-up](#refund-a-cancelled-sign-up)).

**Not finished** below the list counts the sign-ups that someone started but never paid. Nothing was charged for them.

### Payments by organization

**By organization** shows what each organization's dancers have signed up for and paid.

1. On the **Payments** tab, press **By organization**.
2. Choose the order, for example **Most paid** or **Name**.
3. Press the arrow in front of an organization to see its dancers.
4. While there are sign-ups that are not paid, **Remind** with the number of organizations at the top sends them a [reminder](#send-reminders).

![Payments by organization: dancers and couples, sign-ups, cancelled, paid by card and refunded for each organization, with a total](/assets/images/registration/payments-by-organization.png)

The organization is what the dancer typed at sign-up. Names that differ only in capitals, accents, spaces, or "DK" instead of "Dansklubben" are counted together, and **Also written** shows the other spellings; a name spelled in another way has a row of its own. Sign-ups without one are under **No organization**.

When organizations sign their dancers' sign-ups, this view looks different: see [Follow the entries](#follow-the-entries). There the organization is the one Vote4Dance has for the dancers, not what they typed.

#### When the money is paid to you, outside Vote4Dance

At an event where dancers pay you themselves, the rows also have **To pay**, **Paid**, **Status** and **Last reminder**. **To pay** is an estimate from your price list.

![Payments by organization at an event paid outside Vote4Dance, with To pay, Last reminder and the Remind button on each row](/assets/images/registration/payments-to-pay.png)

To remind those who have not paid:

1. Press **Remind…** on an organization, or open it and press **Remind…** on one of its dancers. To remind several, tick them and press **Remind** with the number at the top.
2. Choose who gets the email under **Send to**, and read what each is asked to do.
3. Press the send button, for example **Send 3 emails**. See [Send reminders](#send-reminders) for what the emails say.

When you have received the money for a sign-up, mark it paid: open it on the **Sign-ups** tab, press **Edit…** and set **Payment** to **Yes**.

#### When an organization has more dancers than it paid for

A box at the top, for example **1 organization has more dancers than it paid for**, means that dancers were added after the organization paid, usually by you or your staff. It names the dancers and what is owed. Press **Mark paid…** when you have the money, or to let it go.

### Payments by price group

**By price group** shows, for each price group, how many of the sign-ups are paid, what you can expect in all, what is paid and what is not. The figures are estimates from each price group's price list and the sign-ups there are now. For what you have actually received by card, use the **Payments** view.

![Payments by price group: sign-ups paid, expected, paid and not paid for each price group](/assets/images/registration/payments-by-price-group.png)

### Refund a cancelled sign-up

Cancelling or rejecting a sign-up never refunds anything by itself: you decide whether the dancer gets money back. A paid sign-up that you rejected is under the chip **Cancelled, not refunded** too, marked **Rejected, not refunded**, and you refund it in the same way. When you open the payment of a cancelled sign-up, Scrutineer suggests an amount: **what was paid, less what the remaining classes cost**.

An example, in a price group where one class costs SEK 250 and two or more cost SEK 375:

| The dancer paid SEK 375 for four classes and | The remaining classes cost | Suggested refund in all |
|---|---|---|
| cancels two of them | SEK 375 | Nothing |
| cancels three of them | SEK 250 | SEK 125 |
| cancels all four | Nothing | SEK 375 |

**To refund it:**

1. On the **Payments** tab, press the chip **Cancelled, not refunded**, find the payment and press **Refund…**. Or open the sign-up on the **Sign-ups** tab (the chip has the same name there) and press **Refund…** under **Paid**.
2. The **Payment** dialog opens. When one payment holds several classes, each class has its own part.
3. Read the suggestion for this class. The suggested amount is filled in. When nothing is suggested, the amount is empty.
4. Change the amount if you have agreed on something else, for example to keep a fee. You can refund up to the amount after **Max**.
5. Press the **Refund** button and confirm.
6. If another class of the same payment was cancelled too, open it through its link in the dialog and refund its part as well.

![The Payment dialog of a cancelled sign-up: one payment of SEK 375 for 4 entries, each with the price it was sold for, and SEK 125 filled in as the refund](/assets/images/registration/refund-cancelled-dialog.png)

Good to know:

- **Each class shows what it was sold for.** With a price for several classes, the classes are priced in the order they were registered: the first at the full price, the next at what it added. In the example they are SEK 250, 125, 0 and 0, so a class can cost SEK 0 without being free of charge. For a couple, the prices of both dancers are added together.
- **Several cancelled classes in one payment.** Each cancelled class gets its own part of the suggestion. In the example, a dancer who cancels all four gets SEK 250, 125, 0 and 0: SEK 375 in all. A line such as "Latin Solo E-klass A was cancelled too: SEK 125 if you refund it." has a link to the other class. You can also refund everything from one class: type the whole sum, up to **Max**.
- **Older payments** are shown as they were recorded: the payment split evenly over its classes, or **Amount not recorded**. The suggestion works for them too. When some of a payment without a recorded amount has been refunded, the list shows only **Refunded** with the sum, because it cannot tell whether that was all of it. Press the name under **Paid by** to see what was paid, and to refund more.
- **If you have changed the prices** of the price group since the dancer paid, check the suggestion. It uses the prices it has now.
- **If a dancer in a couple was replaced** after the payment, check the suggestion too. It counts the classes of the dancers who are in the couple now, and can be too high.

### When a refund doesn't go through

A refund can look done and still fail afterwards, sometimes days later. The usual reason is that the card has been closed. The dancer then gets nothing, and the money goes back to your Stripe account.

Vote4Dance takes the failed refund off the sign-up's payment, so it no longer counts as refunded. If you made other refunds of the same payment, they stay. You don't get a message about it, so look at the sign-up if a dancer says that the money never came.

**To see what happened:**

1. Find the sign-up on the **Sign-ups** tab and click it to open it.
2. Look in its **History** for the failed refund, with the date. **Details** shows the amount and, when Stripe gives one, the reason. The amount is in the currency's smallest unit: 12500 is SEK 125. Press **Show more** (with the number) if the line isn't there.

**To pay the dancer back:**

- If the card has been closed, refunding to it again will fail again. Agree with the dancer on another way, such as a bank transfer. Vote4Dance doesn't know about money you pay outside it, so the payment is still shown as not refunded.
- Otherwise, refund it again with **Refund…**, as above.

### Paid twice after cancelling

A dancer who cancels a paid sign-up and registers for the same class again ends up with one sign-up, not two: the cancelled one is reused, so the dancer does not appear under **Cancelled**. If the dancer paid again, both payments belong to that sign-up, and the first one is money you should give back. The amount is worked out as for [any cancelled sign-up](#refund-a-cancelled-sign-up): what was paid in all, less what the classes the dancer still has cost.

**Paid twice without cancelling.** Now and then a dancer pays the same sign-up on two payment pages, for example in two browser tabs, or pays online after you have marked the sign-up as paid. The sign-up is marked **Paid twice** here too. The payment that came in first counts as the sign-up's payment, and the second one is the one to give back; when you marked it paid yourself, it is the online payment. The payment dialog lists both and says which one to refund.

**Find the sign-ups paid twice.** The **Overview** tab counts them under **Needs you**. On the **Sign-ups** tab, press the chip **Paid twice**; on the **Payments** tab, the chip has the same name and shows the payments. The chip isn't there when there are none.

Open the sign-up: next to **Paid** is an orange tag such as **Paid twice · SEK 150 to refund**. Hover the tag to see when the sign-up was cancelled and how much of the first payment is to be refunded.

![The list filtered on Paid twice, with the sign-up open beside it: the orange tag under Paid says how much to refund](/assets/images/registration/paid-twice-sign-up.png)

Once you have refunded it, the tag turns grey and reads, for example, **Paid twice · SEK 150 refunded**. A cancelled sign-up that kept its payment gets a grey tag such as **Cancelled · paid SEK 150**. The amount is what that class was sold for, which can be more than the suggested refund; a class sold for SEK 0 gets no tag. That money is not marked as owed: the cancellation e-mail told the dancer that cancelling does not refund. Refund it only if you decide to (see [Refund a cancelled sign-up](#refund-a-cancelled-sign-up)).

**Refund the payment to give back:**

1. On the **Sign-ups** tab, click the sign-up to open it.
2. Press **Refund…** under **Paid**. The dialog is called **Payment · *the dancer's name* · *the class***.
3. The payment to give back comes first, under an orange box such as **SEK 150 to refund**. It is marked **Not refunded** and says what it was for, for example "Was for Standard Solo C-klass J · This entry", and when the sign-up was cancelled and paid again.

   ![The Payment dialog: SEK 150 to refund at the top, then the first payment, Not refunded, for this entry, cancelled and paid again in the payment below](/assets/images/registration/paid-twice-payment-dialog.png)

4. Its refund amount is already filled in with what is owed, and the description says why. Check them and press the button that shows the amount, for example **Refund SEK 150**, then confirm.

The other payments in the dialog are listed below it. Their refund form is folded away behind **Refund…**, so you don't refund the wrong payment by mistake; press **Refund…** only when you mean to refund one of them.

**One payment for several entries.** A dancer who paid for two classes at once has one payment for both. The dialog then says, for example, **One payment for 2 entries** and lists each entry with what it was sold for. When you open the payment from the other entry, a line says that the entry has an earlier payment to refund, with a link such as **Open Standard Solo C-klass J's payment** that takes you straight to it.

![The Payment dialog opened from the Latin entry: one payment of SEK 550 for 2 entries, SEK 175 and SEK 375, and a line that Standard Solo C-klass J also has an earlier payment of SEK 150 to refund, with a link to open it](/assets/images/registration/paid-twice-payment-other-entry.png)

Payments made before this was introduced are not listed under the sign-up. Refund those in Stripe.

### Which club a dancer represents

Each sign-up knows which club every dancer competes for, and a dancer in two clubs can represent each in a different class, so check it per sign-up.

1. On the **Sign-ups** tab, the organization is under the competitor's name. Choose one in **All organizations** to see only its sign-ups. Click a sign-up to open it; **Dancers** shows the club of every dancer in it.
2. For more detail, press **Edit…** to open **Edit registration**. Under **Represents** you see every dancer with their club and where that club comes from:
   - **Chosen at registration**: the dancer (or their club) picked it when registering, or a manager picked it. The federation asks for this when a dancer belongs to more than one club.
   - **Owning organization**: the team belongs to a club and always competes for it.
   - **Division license organization** or **License organization (no division match)**: the club on the dancer's federation license.
   - **From the dancer's profile**: the club the dancer is a member of, used when none of the above applies. A dancer who belongs to several clubs is shown with their main club.

To have an entry shown with a different club name, for example on the speaker's screen, type it in the two **Organizations** fields below **Represents** (short names and full names). Leave them empty to keep the club.

The club shown here is the one the entry gets on the start list. If the sign-up is already there, [update the start list](#updateimport-participants) again after a change, so the entry gets the new club.

#### Change the club a dancer represents

A dancer who belongs to more than one club gets a list under **Represents** instead of a line of text. Use it when a dancer or parent picked the wrong club when registering:

1. Click the sign-up on the **Sign-ups** tab and press **Edit…**.
2. Under **Represents**, open the list next to the dancer and choose the club they compete for in this sign-up. Only clubs that have approved the dancer as a member are listed.
3. Press **Ok**.

The change applies to this sign-up only; change the dancer's other sign-ups the same way if needed. To go back to the club Vote4Dance finds on its own (for example the one on the dancer's license), clear the list with the **×** and press **Ok**. A dancer who belongs to only one club, and every dancer in a team owned by a club, is shown as text.

![Represents in Edit registration, with a list to choose the club of a dancer who belongs to two clubs](/assets/images/registration/edit-registration-represents.png)

### See a dancer's dance role

Some classes only accept dancers who have said whether they dance as leader or follower. To see what a dancer has chosen:

1. Click the sign-up on the **Sign-ups** tab and press **Edit…**.
2. **Dance role** says **Leader**, **Follower** or **No role**. In a team of three or more, each dancer has a line of their own.

If you have replaced a dancer in this class, you see the new dancer, with the role of the one they replace.

You can't change the role of a dancer who dances alone, or of the dancers in a team, here. It belongs to the competitor and is the same in every class they have entered. For a couple you can [choose who leads](#choose-who-leads-a-couple).

![Edit registration for one dancer: Dance role says Follower](/assets/images/registration/edit-registration-dance-role.png)

### Choose who leads a couple

A couple is named with the leader first: in the list of sign-ups, on the start list, on the screens and in the results. When neither dancer has a dance role, or the wrong dancer leads, the two names come in the wrong order.

Don't swap the names on the start list to put this right. The next time you update the start list from the sign-ups, the names go back to the order of the sign-up. Choose the leader instead:

1. Click the couple's sign-up on the **Sign-ups** tab and press **Edit…**.
2. Under **Leader**, choose the dancer who leads. The other dancer becomes the follower.
3. Press **Ok**. The sign-up now names the leader first, and its **History** says who leads, who follows and who chose it.
4. If the couple is already on the start list, [update the start list from the sign-ups](#updateimport-participants). The couple is listed as changed, with the two names changing places. When you have pressed **Update the start list**, the **Participants** page shows the new order without being reloaded.

![Edit registration for a couple: under Leader, one of the two dancers is chosen](/assets/images/registration/edit-registration-couple-leader.png)

Good to know:

- **The roles belong to the couple**, not to this sign-up. They also apply in the couple's other classes and at the other events the couple enters.
- **You can change a choice that is already made**, also one the dancers made themselves. Nothing is chosen for you: if only one of the two has a role, **Leader** opens with no dancer chosen.
- **A dancer with no role is named last.** A couple where only one dancer has a role is named with that dancer first, and a couple with no roles in the order the dancers' accounts were made.
- **Leader is a choice only for a couple whose two dancers both dance the class.** If you have replaced or taken out a dancer in this class, the roles are shown as text, as for a team.
- **You need to be able to manage the competition** to choose the leader. A helper who only works at the registration desk gets a message instead, and nothing is saved.

## Organizations sign their dancers' entries

Some events want the club to vouch for its dancers. When you switch this on for a price group, a sign-up waits until the dancer's organization (club, school or other organization) has signed it. The organization can also pay all its sign-ups together, in one payment, instead of every dancer paying separately.

Dancers who have no organization are not held up: their sign-ups skip signing, and the dancers pay themselves.

This is about clubs vouching for sign-ups before the event. Confirming on the day who dances is [club check-in](/manager-guide/organization-check-in/).

### Set it up

1. On the **Registration** page, open the **Prices & dates** tab.
2. Click the price group, and press **Edit** beside **Payment**. To set it for all price groups at once, press **Change for all…** on **The same in all price groups** instead, and choose **Change** beside **Payment and approval**.
3. Under **How is it paid?**, choose **By card, online** (marked **Recommended**) or **Outside Vote4Dance**. Card payments are checked off automatically.
4. Switch on **The organization signs the entries**. The text under it says: "Dancers' entries wait until their organization signs."
5. Under **Who pays?**, choose:
   - **The organization, together**: the organization pays all its signed sign-ups in one payment, by card when it signs, or to you outside Vote4Dance.
   - **Each dancer**: dancers pay one by one, by card, or as you describe under **Shown to dancers** on the price group's page.
6. With **Outside Vote4Dance** and **The organization, together**, fill in **Payment instructions to organizations**, for example an account number, IBAN or Swish number and what to write as the reference. Organizations see the text when they sign, together with the amount and their reference.
7. Press **Save**.

**Who pays?** is not shown for a price group that is **Free**.

A sign-up is then approved by the signing and the payment, whatever you chose under **How are sign-ups approved?**: when it is paid by card, when you have registered the payment, or, if it is free, when the organization has signed.

The **Set up payment** step of the overview checklist offers the same two ways: **Take payment online (Stripe)** or **Take payment manually**.

### What the organization sees

With online payment the organization presses **Sign and pay** and gets a receipt and an invoice. With manual payment it signs, then sees the amount, a reference (its short name and the event number) and your payment instructions, and pays you outside Vote4Dance. When each dancer pays, the organization only signs. The club's guide is [Signing your members' entries](/school-club/registration-for-event/#signing-your-members-entries); the dancers see **Waiting for the organization** on their entry (see [When your organization signs your entry](/dancer/my-registration/#when-your-organization-signs-your-entry)).

### Follow the entries

1. On the **Payments** tab, press **By organization**. There is one row per organization, over all price groups.
2. Read where each one stands:
   - **Signed**: how many of its sign-ups it has signed, for example "3 of 5".
   - **To pay**: what it owes. Only signed sign-ups count.
   - **Paid**: what it has paid.
   - **Status**: what is left, such as **2 not signed** or **Not paid**. **Done** means signed and paid.
   - **Last reminder**: when it was last reminded.
3. Press a chip to see only some of them: **Not signed**, **Not paid** or **Done**.
4. Press the arrow in front of an organization to see each price group, and **Sign-ups** on a row to open those sign-ups in the list.

![Payments by organization where organizations sign: the cards Not signed yet, Signed, not paid, Paid and Organizations, and a row per organization with what it has signed, what it has to pay and the buttons Mark paid and Remind](/assets/images/organization-signing/5a-organizations.png)

Dancers without an organization are on the row **No organization**. A couple from two organizations is counted with the one that signs.

On the **Sign-ups** tab, the chips **Waiting for the organization**, **Signed by the organization** and **Declined by the organization** show the sign-ups themselves. A signed sign-up becomes **Approved** when it is paid.

![The Sign-ups list at an event where organizations sign, with the chips Waiting for the organization and Signed by the organization](/assets/images/organization-signing/5c-signups.png)

### Mark an organization as paid (manual payment)

With online payment, a card payment marks the sign-ups paid on its own. When organizations pay you outside Vote4Dance, mark them yourself when the money has arrived:

1. On the **Payments** tab, press **By organization**, then **Mark paid…** on the organization's row.
2. Check the sign-ups and the amount. They are listed per price group, and the organization is marked paid for all of them at once. Sign-ups it has not signed yet are never included.
3. Set **Day the money arrived**.
4. Press the button with the amount, for example **Mark 1,800 SEK paid**.

The sign-ups are marked paid and become **Approved**. If the organization signed more while the window was open, nothing is marked: check the new amount and press the button again.

![The window that marks an organization paid: its signed sign-ups per price group, the amount and the day the money arrived](/assets/images/organization-signing/5b-mark-paid.png)

### Send reminders

1. On the **Payments** tab, press **By organization**, then **Remind** with the number of organizations at the top. To remind only some, tick them first, or press **Remind…** on one row.
2. Under **Send to**, choose **The organization**, **The dancers** or **Both**.
3. Read **What each is asked to do**: how much each organization has to sign and pay. A warning names organizations without an email address; contact those another way.
4. Press the send button, for example **Send 3 emails**.

![The reminder window: who to send to, and what each organization is asked to sign and pay](/assets/images/organization-signing/remind-organizations.png)

- **An organization gets one email,** with everything it has to sign and pay over all price groups. Organizations that are done get nothing.
- **A dancer gets one email,** and only when they have something to pay or wait for. It says what that dancer can pay. What the organization pays is left out, and sign-ups that wait for the organization are named, so the dancer knows that there is nothing to do about them.

### If an organization declines

The sign-up is withdrawn. The dancers get an email, and **My registration** shows **Declined by the organization** and tells them to contact their organization. On the **Sign-ups** tab, the chip **Declined by the organization** shows it. If it was a mistake, the dancers register again, and the organization signs the new sign-up.

## From registrations to participants

{% include video.html key="manager-import-entries" %}

Sign-ups and the start list are two different lists. A sign-up is what the dancer or organization submitted. An entry on the start list, the **Participants** page, is what rounds, start numbers, heats and results are built on. Nothing moves between them until you update the start list.

Approving a sign-up and putting it on the start list are two steps. Approving says the dancer may compete. There is no rush for the second step: approved sign-ups are kept on the **Sign-ups** tab, and **Plan rounds…** already counts them when it plans each class's rounds (see [Plan the rounds of many classes at once](/manager-guide/competition-setup/#plan-the-rounds-of-many-classes-at-once)). Put them on the start list once registration has closed, or at an event of several days, one day at a time.

### Update the start list
{: #updateimport-participants }

You choose which classes to update, one day at a time if you like. **Only the classes you tick are updated.** In every other class nobody is added, changed or withdrawn, so you can bring in today's classes and leave tomorrow's sign-ups open for changes.

1. Open the window **Update the start list from the sign-ups** from any of these places:
   - **Registration → Sign-ups**: press the chip **Not on the start list** or **Differs from the start list**, then **Update the start list…** in the bar below the list.
   - **Registration → Import & export**: press **Update the start list…**. It is always there once there are sign-ups.
   - **Registration → Overview**: under **Needs you**, press **Add … to the start list…** (with the number). It is there when approved sign-ups are not on the start list yet.
   - The **Bring in sign-ups** step of the checklist on the event overview.
2. Choose the day. The window opens on today's classes, or on the next day's when nothing is danced today. A class belongs to the day of its first round on the [schedule](/manager-guide/schedule/). **All classes** also shows the classes that have no round yet.

   ![The window with today's four classes: the first round, how many approved sign-ups there are to add and how many are not decided yet, the checkbox Only add sign-ups that have paid, and the button Add 226 to the start list](/assets/images/registration/start-list-today.png)

3. Untick the classes you want to leave as they are. Leaders and followers of a Jack & Jill or Mix & Match are one class here. A class with nothing to bring in can't be ticked.
4. Look at **Not decided yet**. These sign-ups are not added until you approve them. Press **Decide them first** to go to them on the **Sign-ups** tab, and open the window again when you are done.
5. To leave out those who have not paid, tick **Only add sign-ups that have paid** (see [Add only those who have paid](#start-list-paid-only)).
6. Press **Add … to the start list**. The button says how many are added.

Nothing is saved until you press the button in step 6. The update sends no email.

#### Add only those who have paid
{: #start-list-paid-only }

An approved sign-up goes onto the start list whether it is paid or not. If you want only paid dancers in the rounds, let the window leave the others out.

1. In the window, look for **Only add sign-ups that have paid**. It is there when a class you have ticked has a sign-up to add that is not paid, and it says how many there are. Press **Show them** to see who.
2. Tick it. Each class now says how many are left out, and the numbers of leaders and followers count only those who are added.

   ![Only add sign-ups that have paid is ticked: each class says how many are not paid and left out, and the button says Add 121 to the start list](/assets/images/registration/start-list-paid-only.png)

3. Press **Add … to the start list**.

Those left out stay approved. When they have paid, update the start list again and they are added.

- The box is unticked each time you open the window, so tick it every time. If you take payment at the door, leave it unticked.
- Sign-ups in a price group that is free are always added.
- It only decides who is added. A dancer who is on the start list already stays there, paid or not.
- A sign-up that was cancelled and is approved again is under **… to put back**, also when it is not paid. Untick that group if you don't want it.

#### When sign-ups have changed since last time
{: #start-list-changes }

If a class you tick is on the start list already and its sign-ups have changed, the window shows what will happen, in groups:

![The next day: 6 to add, 2 to change and 1 to withdraw, each with a tick, and a box saying that Sunday's classes are left alone](/assets/images/registration/start-list-changes.png)

- **… to add**: sign-ups you have approved since last time.
- **… to change**: the sign-up has, for example, a new name or club.
- **… to withdraw**: the sign-up was cancelled. If the entry is in a round already, it stays there as withdrawn and the round is worked out again, as for any withdrawal. If not, it is taken off the start list.
- **… to put back**: the sign-up was cancelled, and is approved again.

1. Press **Show them** to see who is in a group. For a change you see the old and the new value, for example "Year of birth (Mia Lund): empty -> 2012".
2. Untick a group you do not want.
3. To choose other classes, press **Change** after the names of the classes.
4. Press **Update the start list**. The button says what it will do, for example "6 added, 2 changed, 1 withdrawn".

**Classes that have danced are left alone.** They are not ticked, and a box says how many of their sign-ups have changed since. Press **See the … sign-ups** to see which. Their places and results stay as they are. If you do want to update such a class, choose its day and tick it.

#### Give start numbers straight away
{: #start-list-numbers }

When entries have been added, the window says how many already have the start number from their sign-up and how many have none.

![After adding: 122 have a number and 103 have none, the first free number is 201, and 37 numbers are kept for later days](/assets/images/registration/start-list-numbers.png)

1. Check **First number**. It is filled in with a number from which there is a free number for everyone.
2. Press **Give … start numbers**, or **Not now** to do it later on the **Participants** page (see [Start numbers](/manager-guide/start-numbers/)).

Everyone who has a number keeps it, and a dancer gets the same number in all their classes. Numbers on approved sign-ups that are not on the start list yet are kept for those dancers, so nobody else gets them.

#### Good to know

- An entry gets the dancers' names, clubs, years of birth, federation ids and class from the sign-up.
- For a change, only what the sign-up knows about is touched: who has checked in stays, and so does the start number unless the sign-up has one of its own.
- Entries that you added by hand or from a file are not touched. To take one out, do it on the **Participants** page.
- Run it as often as you like: once a day at an event of several days, and again after late approvals or cancellations. The chips **Not on the start list** and **Differs from the start list** show what is left. Once a sign-up is on the start list, only event staff can change it.
- Run it on each **competition**, not on the parent event.

### Changes from dancers and clubs

Dancers, parents and clubs never change the start list themselves. When they cancel a registration, move it to another class or change its dancers, the entry on the start list stays as it is until you update the start list. Nobody disappears from a heat without you knowing.

1. On the **Sign-ups** tab, press the chip **Differs from the start list**. A cancelled registration still on the start list has the tag **Cancelled, still on the start list**; others have **Differs from the start list**. Open one to see what differs.
2. Press **Update the start list…** in the bar below the list and tick the class. A cancelled registration is under **… to withdraw** (see [When sign-ups have changed since last time](#start-list-changes)).
3. Press **Update the start list**.

What you, other event staff and the check-in desk change still reaches the start list at once.

### After the import

1. Open **Participants** and check the start list per class. Add or correct entries by hand if needed. See [Step 3: Add participants](/manager-guide/competition-setup/#step-3-add-participants).
2. Assign start numbers **before** the next step, if you didn't [give them straight away](#start-list-numbers). See [Start numbers](/manager-guide/start-numbers/).
3. Put the entries in their first round with **Add participants** on the class's first round. See [Step 3: Add participants](/manager-guide/competition-setup/#step-3-add-participants).
4. Plan the rounds on the [schedule](/manager-guide/schedule/). Entry counts, heat counts and estimated end times fill in once the entries are in rounds.
5. On the day, let the clubs confirm who dances, then run the rounds. See [Organization check-in](/manager-guide/organization-check-in/) and [Live operations](/manager-guide/live-operations/).

### When the start list and a registration differ

Each sign-up stays linked to its entry on the start list. When you move a couple to another class, replace a partner or withdraw a dancer on the **Participants** page, the **Sign-ups** tab shows it on the registration it came from, and you decide which registrations to bring in line. Click the registration to open it; **Start list** says what differs. The registration is what dancers see on **My registration** and what invoices are built on; applying the start list to it moves nothing that was paid and changes no price.

| What changed on the start list | What the registration shows |
| --- | --- |
| The entry is withdrawn | A tag with the reason, for example **Withdrawn · Sickness**. Hover over it to see that the registration itself still stands, for example "Withdrawn on the start list. The registration is still approved." The tag is grey when the registration was cancelled too. |
| The dancer, a parent or their club cancelled the registration, and the entry is still on the start list | An orange **Cancelled, still on the start list** tag. The entry stays until you update the start list again (see [Changes from dancers and clubs](#changes-from-dancers-and-clubs)). |
| The entry was withdrawn as **Registration cancelled**, and the registration is active again | The withdrawal tag, with the hint that the next update of the start list puts the entry back. |
| The entry is disqualified | A **Disqualified** tag. |
| The entry is in another class | **On the start list in** and the class, with **Apply to registration**. |
| The entry has other dancers | **Start list has other dancers:** and their names, with **Apply to registration**. |

A withdrawn or disqualified entry does not change the registration: it keeps its status and its payment. If the registration should be cancelled as well, cancel it as usual (see [Approve, reject or cancel an entry](#approve-reject-or-cancel-an-entry)).

![The list filtered on Differs from the start list, with a registration open beside it: Start list says which class the entry is in, with Apply to registration](/assets/images/registration/differs-from-start-list.png)

#### Apply the start list to one registration

1. On the **Sign-ups** tab, press the chip **Differs from the start list** to see only the registrations that differ.
2. Click the registration to open it, and press **Apply to registration** under **Start list**.
3. A window asks "Apply the start list to …'s registration?" and says what will change: the class, or which dancers come in and which leave (on their **My registration** too). Payment, price and the entry on the start list stay as they are.
4. Click **Apply**. The registration now shows the start list's class or dancers, and the line is gone.

No email is sent to the dancers.

![The window that asks to apply the start list to one registration](/assets/images/registration/apply-confirm.png)

#### Apply the start list to several registrations

1. Press the chip **Differs from the start list** and tick the registrations you want to bring in line.
2. Press **Apply the start list to** with the number, in the bar below the list.
3. A window lists each registration and what will change for it. A ticked row that has nothing to apply, for example because it already matches the start list, is listed as skipped with the reason.
4. Click **Apply to** and the number. A message says how many registrations were applied and lists the skipped ones with their reasons.

![The result after applying the start list to several registrations, with one skipped](/assets/images/registration/apply-bulk-result.png)

#### When applying is refused

The same dancers cannot have two registrations in one class. If they already have one in the class their entry dances in, the registration is not changed, and it says, for example, "Not applied: Mia Lund already has a registration in Solo Jazz Open." followed by "Cancel the one you don't need, then apply again."

1. Click **Show it** to jump to the other registration.
2. Decide which of the two to keep, and cancel the other (see [Approve, reject or cancel an entry](#approve-reject-or-cancel-an-entry)). Check what was paid on each before you cancel.
3. Go back to the first registration and click **Apply to registration** again.

In a bulk apply, such a registration is listed as skipped with "already registered in" and the class.

## Team image upload

A couple or team can have one image, shown on screens and in match presentations. Upload, replace or remove it in the **Image** field:

- on the **Sign-ups** tab: click the sign-up and press **Edit…**;
- on the **Participants** page: open the entry, under **Show — name, choreographer, picture**;
- at the registration desk: on the person's page in the Check-in app.

The file must be a JPG or PNG, smaller than 15 MB. Otherwise the upload is refused with "You can only upload JPG/PNG files!" or "Image must be smaller than 15MB!".

### A photo booth at the registration desk

Set up a booth with steady light, a fixed camera distance and a plain background. On the desk's device, open the couple or team, press **Upload** in the **Image** field and take or choose the photo. A PNG with a transparent background looks best on screens.

## Data transfer

The **Import & export** tab of the Registration page [updates the start list from the sign-ups](#updateimport-participants), imports entries from a file, downloads the results, and holds the reset and delete tools under **Danger zone — reset results, delete all entries**. Everything on it, and the import file's columns, is on [Data transfer](/manager-guide/competition-setup/#data-transfer).

At an event with sign-ups, the import from a file is folded away under **Import from a CSV file instead**. Use it for events without online registration, not together with sign-ups. Its window has the same kind of groups as the one for sign-ups. Under **Warning Participants** it can say **Missing class name**, **Duplicate start number** or "Text too long, will be shortened to 128 characters".

## Troubleshooting

| What you see | What it means | What to do |
|---|---|---|
| The chip **To approve** has a number | Sign-ups are not accepted, so they don't go onto the start list. | Press the chip and approve them. |
| The chips **Not on the start list** or **Differs from the start list** are there | The sign-ups and the start list do not agree. | [Update the start list](#updateimport-participants). |
| A class is not in the **Update the start list** window | The window shows one day, and the class has its first round on another day or no round yet. | Choose the other day, or **All classes**. |
| An approved sign-up is still not on the start list after an update | **Only add sign-ups that have paid** was ticked, and the sign-up is not paid. | Update again when it is paid, or without the tick. See [Add only those who have paid](#start-list-paid-only). |
| You can't find the box **Email dancers when I change a status** | It is in the bar below the list of sign-ups, on the right. The bar is not shown while the list is empty. | Clear the search, or press another chip, so the list shows sign-ups. The box applies to every status change on the page. |
| A dancer cannot change their sign-up: "This registration has been imported to the competition. Details can only be changed by a scrutineer." | The sign-up is on the start list. | Change it for them: open it and press **Edit…**, then [update the start list](#updateimport-participants). |
| "This entry was paid online, so it cannot be marked unpaid. An online payment can only be refunded, from the payment's details." | You set **Payment** to **No** on a sign-up paid by card. | Open the sign-up and press **Refund…**. |
| Sign-ups stay on **Waiting for the organization** | The organization has not signed them. | Remind it from **Payments**, **By organization**. See [Send reminders](#send-reminders). |
| Dancers got no email when you approved them | You chose **Change only**, or **Email dancers when I change a status** was unticked. | See [Email dancers when you change a status](/manager-guide/emails/#email-dancers-when-you-change-a-status). |
