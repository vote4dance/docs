---
layout: page
title: Prices and dates
description: "Set up the price groups of a competition: when dancers can sign up, what it costs, which classes are included and who can enter. Late entry and discount keys too."
permalink: /manager-guide/registration-periods/
parent: Registration and sales
nav_order: 3
help:
  manager.comp.registration.periods: prices-and-dates
  manager.comp.registration.periods.dates: change-when-registration-is-open
  manager.comp.registration.periods.early-late: early-bird-and-late-prices
  manager.comp.registration.extra-entries: a-lower-price-for-extra-entries
  manager.comp.registration.keys: late-entry-keys
  manager.comp.registration.as-places-allow: as-places-allow
---

# Prices and dates

For organizers who open registration for a competition. Here you decide when dancers can sign up, what it costs, how it is paid and which classes they can enter.

You do this on the **Prices & dates** tab of the **Registration** page. The whole path, from the first price group to the start list, is on [Registration and check-in](/manager-guide/registration-checkin/).

A **price group** is a set of classes with one price and one pair of dates. It also says who can enter, how it is paid and what dancers are asked when they sign up. Most events have several, for example one for solo dancers and one for couples. A few messages that dancers see still call it a registration period.

## The Prices & dates tab

![The Prices & dates tab: the Periods card with its timeline, the table of price groups, and the cards below it](/assets/images/registration/prices-tab.png)

From the top:

- **Periods** shows on a timeline when registration is open, today's date and the event. **Change dates…** moves the dates (see [Change when registration is open](#change-when-registration-is-open)).
- **The table** has a row per price group: who it is for, whether it takes ordinary entries or **Extra classes only**, how many classes it has, its price and its sign-ups. Click a name to [open the price group](#change-reorder-or-delete-a-period).
- **The same in all price groups**, with the number of groups in the title, shows payment, approval, what is asked at sign-up and the currency. When the groups are not alike, the card says **Differs** and how many have each. See [Change something in all price groups](#change-something-in-all-price-groups).
- **Stripe account** is where you connect the account that card payments go to.
- **Checks** points out what may be wrong (see [What the checks say](#what-the-checks-say)).

Dancers see the price groups in the order of the table. Drag a row by its handle to move it.

If your price groups have different dates, the timeline has a bar for each pair of dates, and the table has a price column for each. **not sold** in a column means that the price group is closed then.

**A price group is open by its dates alone.** The event does not have to be **Published**. On a **Hidden** event, anyone who has the link to the registration page, or the QR code, can sign up while the price group is open. A hidden event is not in the public lists of events, so publish it when dancers should find it by themselves.

## Add a price group
{: #create-a-registration-period }

1. Open **Registration** (from the **Menu**, under **Competition**) and the **Prices & dates** tab.
2. Press **Add price group**.
3. Type a **Name** that dancers understand, for example "Solo" or "Couples".
4. Under **Open**, choose the same dates as your other price groups, or **Other dates** and fill in **Opens** and **Closes**. For the first price group you fill in the dates directly.
5. Under **How is it paid?**, choose **By card, online**, **Outside Vote4Dance** or **Free**. See [Payment and approval](#what-each-choice-means).
6. Under **How are sign-ups approved?**, choose **Directly** or **By you**.
7. Fill in the price. See [Set the price](#set-the-price). A free price group has none.
8. Press **Add price group**. Its own page opens.
9. Add the classes: press **Edit** beside **Classes**. Nobody can sign up in a price group without classes. See [Choose the classes](#choose-the-classes).

A new price group starts with the payment and approval that most of your others have. It also asks the same at sign-up, when the others all ask the same.

If the dates mean that it is open now, dancers see its classes as you add them.

## Change a price group
{: #change-reorder-or-delete-a-period }

Click the name of a price group in the table. Everything about it is on one page, and each part has its own button.

![The page of a price group, with its dates, who can enter, classes, price, payment, what is asked at sign-up and the text shown to dancers](/assets/images/registration/price-group-page.png)

| Part | What you change there |
|---|---|
| **Open** | When it opens and closes, with **Change dates…**. See [Change when registration is open](#change-when-registration-is-open). |
| **Who can enter** | The rules for all its classes, and whether it is for extra classes only. Press **Edit rules** to open the drawer **Who can enter**. See [Who can enter](#registration-rules-and-requested-information). |
| **Classes** | Which classes it has. Click a class to give it rules or questions of its own. See [Choose the classes](#choose-the-classes). |
| **Price** | What dancers pay. See [Set the price](#set-the-price). |
| **Payment** | How it is paid, whether organizations sign, and how sign-ups are approved. See [Payment and approval](#what-each-choice-means). |
| **Asked at sign-up** | Questions the dancer answers. See [What dancers are asked](#what-dancers-are-asked). |
| **Shown to dancers** | A text dancers read on the registration page, at the classes of this price group. Use it for what they must know first, such as that the fee isn't refunded. If dancers pay you outside Vote4Dance, say here how. |
| **Keys**, or **Late entry keys** when it has closed | Links that let one dancer or organization register after closing, or give a discount. See [Late entry keys](#late-entry-keys) and [Discount keys](#discount-keys). |

Beside it you see how many sign-ups the price group has, with **Show these sign-ups** to open them in the list. **Goes together with** names other price groups that have the same classes.

- **Rename:** press the pencil beside the name, type the new name and press **Save**.
- **Copy:** press **Duplicate**. See [Early-bird and late prices](#early-bird-and-late-prices).
- **Change the order:** press **Move up** or **Move down** on the **Order** card, or drag the row in the table.
- **Delete:** press **Delete…**. See [Delete a price group](#delete-a-price-group).

## Set the price

1. Open the price group and press **Edit** beside **Price**.

   ![The Price panel, with what the price is for, the currency, the price steps and examples of what dancers pay](/assets/images/registration/price-drawer.png)
2. Under **What is the price for?**, choose:
   - **Dancer, by number of classes**: each dancer pays for the classes they enter.
   - **Dancer, once**: one price per dancer for the whole competition, however many classes they enter in this price group.
   - **Entry**: one price per sign-up, whether it is a solo, a couple or a team.
3. Choose the **Currency**: **SEK**, **EUR**, **USD** or **NOK**.
4. Type the **Price**. Write 0 if it costs nothing.
5. To charge another total for more classes, press **Add a step for 2 or more** and type the total.
6. Read the examples under **What dancers pay**, and press **Save**.

**Each step is the total, not the price of one more class.** With 250 for one class and 375 for **2 or more**, a dancer in two classes pays 375 in all, not 625. The last step also covers every higher number, so a third class costs nothing more. With a single price and no steps, two classes cost twice as much as one.

The steps count the classes in this price group only. Classes in another price group are paid at that group's price.

**A new price applies to new sign-ups, and to those not paid yet.** Sign-ups that are already paid are not changed.

### Change the price of several at once

1. In the table, tick the price groups that should have the same price.

   ![Two price groups ticked in the table, with the buttons Change prices and Duplicate below it](/assets/images/registration/prices-selected.png)
2. Press **Change prices…** below the table.
3. Fill in the price and press **Save**.

All the ticked price groups get the price you fill in. If they have different prices today, the panel says so.

## Change when registration is open

You can change the dates of all price groups in one go, or only some of them.

1. On the **Prices & dates** tab, press **Change dates…** on the **Periods** card.

   ![The Change dates window: when registration opens and closes, which price groups the dates are for, and what dancers will see](/assets/images/registration/prices-change-dates.png)
2. If your price groups have different dates, choose under **Period** which dates to change.
3. Under **Opens**, leave **Keep**, or choose **Change** and fill in a new date and time.
4. Under **Closes**, fill in the date and time when registration closes.
5. Under **Applies to**, choose all of them, or **Only some of them** and tick the price groups.
6. Read the box at the bottom. It says what happens when you save, for example that registration opens again at once, and what dancers will see on the registration page.
7. Press **Change dates**.

Prices, rules and sign-ups are not changed. To close registration early, set a closing time that has passed. The button **Change closing date…** on the **Overview** tab opens the same window.

**Only one dancer or organization is late?** Leave the dates as they are and send them a [late entry key](#late-entry-keys). A later closing date opens registration for everyone.

## Early-bird and late prices

To charge one price early and another price later, duplicate the price group. The copy has the same classes, rules and price. You give it its own dates, and then its own price.

In this example, "Solo" costs 250 until 30 November and 350 from 1 December:

1. On the **Prices & dates** tab, tick the price group "Solo". Tick more if several should get a late price.
2. Press **Duplicate** below the table.

   ![The Duplicate window, with the name of the copy and when it opens and closes](/assets/images/registration/prices-duplicate.png)
3. Type a name for the copy that says what it is, for example "Solo, late".
4. Under **Opens**, fill in when the late price starts: 1 December 00:00. Under **Closes**, fill in when registration ends.
5. Press **Duplicate**. With one copy, its page opens. Several copies are in the table, each below its original.
6. Change the price of the copy: press **Edit** beside **Price**, type 350 and press **Save**. For several copies that should cost the same, tick them in the table and press **Change prices…**.
7. Make sure the original closes before the copy opens. Go back to the **Prices & dates** tab, press **Change dates…**, choose the dates of the original under **Period**, and set **Closes** to 30 November 23:59. If other price groups should stay open longer, choose **Only some of them** and tick the ones to change.

An early-bird price works the same way. The original becomes the early one: close it when the early price ends, and give it the lower price. The copy opens after that and keeps the ordinary price.

**Only one price at a time.** The original and the copy have the same classes. If both are open at the same time, dancers can choose between the two prices. **Duplicate** tells you when the copy is "open at the same time as the original", and **Checks** warns about classes with two prices.

- **Start the copy in the future, if you can.** A copy that is open at once is seen by dancers right away, with the old price until you change it.
- **Duplicate the price group for extra classes too,** if you have one and it should also cost more later.
- **Price steps are counted in each price group.** A dancer who enters one class at the early price and one at the late price pays the first step in both.
- **Made a copy by mistake?** You can delete it as long as nobody has signed up in it. See [Delete a price group](#delete-a-price-group).

## Late entry keys

For the dancer who asks to be let in after registration has closed. A **late entry key** is a link that you send to one dancer, or to one organization. With it they register and pay the usual way. The price group keeps its dates, and registration stays closed for everyone else.

The keys belong to a price group. You find them on its page, on a card below the price group's own settings. When the price group is closed the card is called **Late entry keys**. Before that it is called **Keys**, and there a key can also give a discount (see [Discount keys](#discount-keys)).

![The Late entry keys card of a closed price group: each key with its note, entries used, valid until and what it was used for](/assets/images/event-keys/manager-late-entry-keys.png)

### Create a late entry key

1. Open **Registration** and the **Prices & dates** tab, and click the price group that has the dancer's class.
2. On the **Late entry keys** card, press **Create late entry key**.

   ![The Create late entry key window, with Number of entries, Valid until and Note](/assets/images/event-keys/manager-create-late-entry-key.png)
3. Fill in **Number of entries**. One entry is one dancer, duo or group in one class. A dancer who wants to enter two classes needs a key for 2. Give an organization one key for all its late entries.
4. Under **Valid until**, choose the last day and time the key works, at the latest when the event starts.
5. Write a **Note** that says who the key is for, for example "Alex Berg, solo". Only you see it, and it tells the keys apart in the list.
6. Read the box at the bottom. It says which classes have a limit on entries, and how full they are.
7. Press **Create key**. The window now shows the key's **Link**.

   ![The window Late entry key created, with the link and Copy link](/assets/images/event-keys/manager-key-link.png)
8. Press **Copy link**, and send the link to the dancer or their coach yourself, for example by e-mail. Vote4Dance does not send it for you.
9. Press **Done**.

What the dancer sees is described in [Late entry and discount links](/dancer/registration-for-event/#late-entry-and-discount-links).

**To let someone in while registration is still open,** make the key in advance. The button is then **Create key**: tick **Also lets them register after closing**. The late entry starts when registration closes.

### Follow and revoke your keys

The list on the card shows:

| Column | What it says |
|---|---|
| **Note** | Your note. |
| **Gives** | **Late entry**, the discount, or both. The column is there when a key can have a discount. |
| **Entries used** | How many entries the key has been used for, for example **1 of 3**, and how many are left. **Used** means that none are left. |
| **Valid until** | When the key stops working. |
| **Used for** | Who was entered in which class, and when. **Not used yet** if nobody has used it. |

- **To send the link again,** press **Copy link** on the key's row.
- **To stop a key,** press **Revoke** on its row, and **Revoke** again to confirm. The link stops working. Entries already made with it stay.

### Late entries in Sign-ups

A sign-up made with a late entry key has the tag **Late entry** on the **Sign-ups** tab. Hold the pointer over the tag to read the key's note. Everything else works as for other sign-ups: remember to [put them on the start list](/manager-guide/entries-and-participants/#updateimport-participants).

![Sign-ups with the tag Late entry on the Sign-ups tab](/assets/images/event-keys/manager-sign-ups-late-entry.png)

### What a late entry key does and doesn't do

- **Anyone who has the link can use it.** The note says who it is for, but nobody is stopped from passing it on. Send it only to the person it is for.
- **It opens every class in its price group,** at the price group's own prices and with its own rules. It doesn't open other price groups.
- **It does not open a class that has started or has heats drawn.** The dancer is told to contact you. Add the entry yourself with [**Add sign-up**](/manager-guide/entries-and-participants/#approve-reject-or-cancel-an-entry).
- **It does not open a full class.** If the class has reached its [limit on sign-ups](/manager-guide/registration-rules/#what-you-can-check), the dancer is told to contact you. You can still add the entry yourself.
- **A cancelled entry does not give the use back.** Entering the same class again costs another entry on the key. Make a new key if the dancer needs one.
- **While someone is paying, their entries on the key are held.** If they leave without paying, the key works again within about an hour.
- **Music can be uploaded late too.** In a class where dancers bring their own music, the late entry can upload it until the key's **Valid until**.

### Charge a late fee

A key has no price of its own. To charge more for late entries, make a price group for them that is never open to everyone, and create the keys there:

1. On the **Prices & dates** tab, tick the price group that late dancers want to enter, and press **Duplicate** below the table. The copy has the same classes and rules.
2. Name the copy "Late entry".
3. Under **Opens** and **Closes**, fill in dates that have **already passed**, for example one hour on a day before your ordinary registration opened. The copy is then closed from the start.
4. Press **Duplicate**.
5. Open the copy, press **Edit** beside **Price**, fill in the late price and press **Save**.
6. Create the keys on the copy's **Late entry keys** card, not on the ordinary price group.

If you change the dates of your price groups later, leave this one out. With a closing date in the future it opens to everyone.

## Discount keys

A key can also take a percentage off the price of an entry, for example for a volunteer or for an organization that you have an agreement with. You send it as a link, just like a late entry key. The discount works at once, also while registration is open.

![The Keys card of an open price group: keys with a discount, with late entry, and with both](/assets/images/event-keys/manager-keys-open-period.png)

1. On the **Prices & dates** tab, click the price group. It must not have closed yet: the discount is chosen when the key is made, and a closed price group only offers late entry.
2. On the **Keys** card, press **Create key**.

   ![The Create key window, with Also lets them register after closing, Number of entries, Discount, Valid until and Note](/assets/images/event-keys/manager-create-key-discount.png)
3. Tick **Also lets them register after closing** if the key should work as a late entry key too. Leave it empty if the key should only give a discount.
4. Fill in **Number of entries**. Each entry made with the key uses one of them.
5. Under **Discount**, fill in a percentage from 1 to 100. It is taken off each entry's price.
6. Choose **Valid until**, write a **Note** and press **Create key**.
7. Press **Copy link**, send the link yourself, and press **Done**.

The list, **Copy link** and **Revoke** work as for [late entry keys](#follow-and-revoke-your-keys).

Good to know:

- **100 % means that there is nothing to pay.** The dancer is registered at once, without a payment page.
- **The discount is not given on entries that an organization pays for.** The dancer or coach is told so, and can register those entries without the key.
- **An organization that pays later pays the full price.** If a dancer registers with the discount and their organization then pays for the entry, the discount is dropped.
- **A discount can leave too little to pay by card.** A card payment has a smallest amount (3 kr, or €0.50). If the discount leaves less than that but more than nothing, the dancer is told **This leaves too little to pay by card. Contact the organizer.** and cannot register that entry, also not with **Pay later** or in a price group that you approve by hand. Give 100 % instead, or a smaller discount. A price group that is paid by hand is not affected.
- **The whole cart has to fit the key.** If someone adds more entries than the key has left, they are asked to remove some before they can pay.
- **Vote4Dance's fee follows the discount.** The 5% is taken on what is actually paid.
- **Entries made before are not changed.** The discount is only for entries made with the key.

## Choose the classes

1. Open the price group and press **Edit** beside **Classes**.

   ![The classes of a price group, with a search field and a box to tick for each class](/assets/images/registration/price-group-classes.png)
2. Tick the classes dancers can enter. Type in **Search classes** to find them. **Select all** ticks them all, or **Select all found** the ones you searched for.
3. Read the line at the bottom, which says how many classes are added and taken out.
4. Press **Save**.

A class can be in several price groups. The list says **Also in** with their names. A dancer who tries a class that is not in the price group is told "This class isn't open for registration in the chosen registration period."

**Taking a class out.** Untick it, or click the class on the price group's page and press **Take out of the price group**. The class stays in the event, but rules and questions you gave it in this price group are deleted. You can take a class out when both of these are true:

- Nobody has signed up for it through this price group. Cancelled sign-ups count too.
- Another price group still has the class, or the class has no sign-ups at all.

Otherwise the class is locked, and the list says how many sign-ups keep it.

### The same class in two price groups

When a class is in more than one open price group, the dancer is asked **Which price applies?** and sees the name and the price of each. If the lower price is for an extra class, turn on **Extra classes only** (see [A lower price for extra classes](#a-lower-price-for-extra-entries)). Otherwise Vote4Dance cannot tell which one is right, so give the price groups names that say who they are for.

## A lower price for extra classes
{: #a-lower-price-for-extra-entries }

You can sell an extra class, such as doubling, at a lower price than an ordinary one. Put the lower price in a price group of its own and turn on **Extra classes only**, so that nobody enters their ordinary class at the extra price.

1. Create the ordinary price group with its price and classes, or use the one you have.
2. Add another price group with the lower price. Give it a name that says it is the extra price, for example "Solo A/B, doubling".
3. On its page, press **Edit rules** beside **Who can enter**. The drawer **Who can enter** opens.
4. Turn on **Extra classes only** and press **Save**.
5. Add the classes that can be danced as an extra class. They can be the same classes as in the ordinary price group.

Turn it on before you add the classes if the price group is already open.

A class in this price group can be entered when one of these is true:

- **The class is a doubled class**, and the same dancer, couple or team has entered their ordinary class in an ordinary price group. Your federation's doubling rule decides which classes go together.
- **Every dancer in the entry also has an entry in the other format** in an ordinary price group: a couple class when the extra entry is a solo, or a solo class when the extra entry is a couple.

Two classes danced in the same format are two ordinary entries. A solo dancer in Latin C and Standard B pays the ordinary price for both.

The ordinary and the extra entry can be in the same cart. If only the ordinary one is paid by card, the extra one is cancelled when the dancer doesn't pay (see [Payment and approval](#what-each-choice-means)). An ordinary entry that someone has in an unpaid checkout doesn't count until it is paid.

- **You and the check-in desk can make exceptions.** You see the same warning, but can add the entry anyway.
- **Entries made before you turned it on stay.** An extra entry without an ordinary one, also when the ordinary entry is withdrawn later, gets the tag **Breaks a rule** on the **Sign-ups** tab. Nothing is withdrawn and no price is changed. See [Sign-ups that break a rule](/manager-guide/entries-and-participants/#sign-ups-that-break-a-rule).
- **A dancer with two accounts** can be stopped, because the ordinary entry is on the other account. Add that entry yourself.

## Payment and approval
{: #what-each-choice-means }

Open the price group and press **Edit** beside **Payment**.

**How is it paid?**

| Choice | What it means |
|---|---|
| **By card, online** | Dancers pay by card when they sign up, and payments are checked off automatically. This is the recommended way. It costs 5%, plus Stripe's own fee. |
| **Outside Vote4Dance** | You take the payment yourself and mark sign-ups as paid. Write how to pay under **Shown to dancers**. The text is also shown in the cart. |
| **Free** | Nobody pays. |

**How are sign-ups approved?**

| Choice | What it means |
|---|---|
| **Directly** | With card payment, a sign-up is approved when it is paid. Otherwise it is approved as soon as it is made. |
| **By you** | A sign-up starts as **To approve**, and you approve it. The dancer sees it as preliminary. |
| **As places allow** | Dancers sign up without paying, and each gets a place in turn, as soon as there is one. They pay once they have the place. See [As places allow](#as-places-allow). |

**Card payment needs Stripe.** If the event has no Stripe account connected, the window says so and you cannot save **By card, online**. Connect the account on the **Stripe account** card on the **Prices & dates** tab, then change the payment. A practice event takes no payments, so it has no Stripe card.

**Card payment that you approve yourself.** With **By card, online** and **By you**, the dancer does not pay when signing up. The button is **Register**, the dancer reads "Registration completed - pay later", and the sign-up is **To approve** and unpaid. When you have set it to **Approved**, the dancer's own page for the event has a button to pay, **Pay for your classes** or **Pay** with the amount. Until then that page says "Waiting for the organizer to approve your registration", and a payment is refused with "Registration must be approved before payment".

**When a dancer signs up for both kinds at once.** One cart can hold classes from several price groups. If some are approved **Directly** and others **By you**, the dancer pays only for the first ones. The others are signed up at the same time, but are **To approve** and unpaid, so a payment never approves a sign-up that you want to decide on. Dancers see it before they pay: the cart shows one amount as **Pay now** and the other as **Pay after approval**. They pay the rest when you have approved them.

![Two sign-ups by the same dancer: the one approved directly is Approved and paid, the other is To approve and not paid](/assets/images/registration/sign-ups-one-to-approve.png)

If you don't need to decide who gets into a class, choose **Directly** for its price group. Then it is paid at once, together with the rest of the cart.

**When only some of the classes are paid by card.** A cart can also hold classes from price groups paid **By card, online** and price groups paid **Outside Vote4Dance**. The dancer then pays by card only for the first ones. The others are signed up as soon as the dancer presses **Pay**, also when the dancer leaves the payment page without paying. With **Directly** they are **Approved** at once, just as when they are signed up on their own, and they stay unpaid until you have the money and [mark them as paid](/manager-guide/entries-and-participants/#when-the-money-is-paid-to-you-outside-vote4dance).

The cart marks these classes **Not paid by card** and shows their amount as **Pay as the organizer describes**, followed by what you wrote under **Shown to dancers**. The confirmation e-mail has the same text, so write there how you want to be paid.

**When an extra class needs the one paid by card.** An entry in a price group for [extra classes only](#a-lower-price-for-extra-entries), or in a [doubled class](/federation/divisions/#doubling-extra-classes), is only allowed beside the dancer's ordinary class. When the ordinary class is paid **By card, online** and the extra one is paid **Outside Vote4Dance**, approved **By you** or signed by an organization first, the extra one is signed up as soon as the dancer presses **Pay**, and depends on that payment:

- **The dancer pays:** both sign-ups stay.
- **The dancer doesn't pay:** the extra sign-up becomes **Cancelled**, also if you have approved it meanwhile. It happens at once when the dancer goes back from the payment page, and otherwise within about an hour. A sign-up you have marked as paid stays.
- **The dancer has another ordinary class at the event that is enough:** the extra sign-up stays either way.

Dancers see it before they pay: the cart marks the class **Depends on the card payment**. While the dancer is paying, the extra sign-up can have the tag **Breaks a rule**, because the ordinary class isn't there yet. You don't need to do anything about it.

### As places allow

Choose **As places allow** when a class has fewer places than dancers who want them, or when leaders and followers should stay even, and you do not want to approve the sign-ups one by one. Vote4Dance then gives the places itself, in the order the dancers signed up:

- Dancers sign up without paying. The sign-up is **Waiting for a place**, and the dancer sees where they stand in line.
- As soon as there is a place for the first in line, the sign-up becomes **Approved** and the dancer gets the approval e-mail. With **By card, online**, the dancer pays from then on, on their own page for the event.
- A place is given within the places of the class, and with leaders and followers kept within the largest difference you set. How that is counted, with an example, is on [Leaders and followers](/manager-guide/leaders-and-followers/#how-places-are-given).

The choice is there when **The organization signs the entries** is off.

**To turn it on:**

1. Open the price group and press **Edit** beside **Payment**.
2. Under **How are sign-ups approved?**, choose **As places allow**.
3. If classes of the price group have no places and no largest difference yet, the window asks **How many places are there?** and names them. Fill in **Places per role, in each class**, **Largest difference between leaders and followers**, or both. With **or percent**, one role may be ahead of the other by the number, or by this percent of the other role, whichever is more.
4. Read what happens to the sign-ups that already wait (below), and press **Save**.

![The Payment window with As places allow chosen, and the box How many places are there? with places per role, the largest difference and the percent filled in](/assets/images/registration/as-places-allow-choice.png){: width="520" }

The numbers are saved as the price group's rules **Places in the class** and **Balance between leaders and followers**, and **Balance between leaders and followers, in percent** when you fill in a percent. Change them later under [Who can enter](#registration-rules-and-requested-information). A class with a rule of its own keeps it. Without any of these numbers, everyone who signs up gets a place at once; the price group's page then warns that the classes "have no places and no largest difference set".

**When sign-ups already wait.** If dancers have signed up before you turn it on, the window shows what saving does, class by class: how many **Wait now**, how many **Get a place** and how many **Go on waiting**. The button then reads **Save and give 39 places**, with the number.

![The check before saving: 39 sign-ups get a place when you save, and a table with the leaders and followers who wait now, get a place and go on waiting in each class](/assets/images/registration/as-places-allow-check.png){: width="520" }

Each of those who get a place gets the approval e-mail, and can pay from then on. A place that is given is not taken back if you change the numbers later. A class that has started, or has its heats drawn, gets no places this way: the table says "Has started, or has its heats drawn: no places are given here."

**When places are given.** Right after anything that can change who fits: a dancer signs up, cancels or changes class, you reject or cancel a sign-up, or you change the places or the largest difference. A dancer who signs up while there is a place has it within moments. Every ten minutes, every event is checked once more. It goes on day and night, until the class starts or its heats are drawn.

**What it never does:**

- It never takes a place away. If you lower the places, the class is over its number until enough dancers have left.
- It does not touch a sign-up that you have set to another status yourself.
- It does not approve an [extra class that depends on a card payment](#what-each-choice-means) until that payment is done.
- It does not stop you: you can approve a sign-up yourself at any time, also past the limits. See [Approving by hand over the limit](/manager-guide/entries-and-participants/#approving-by-hand-over-the-limit).

Follow the line on the **Sign-ups** tab, under **By class**: see [When the places are given automatically](/manager-guide/entries-and-participants/#when-the-places-are-given-automatically). The event's **Leaders and followers** page shows every Jack & Jill at once: see [The Leaders and followers page](/manager-guide/leaders-and-followers/#the-leaders-and-followers-page). What the dancer sees is on [When places are given in turn](/dancer/registration-for-event/#when-places-are-given-in-turn).

### When organizations sign

Turn on **The organization signs the entries** to have clubs, schools and other organizations sign for their dancers, and choose under **Who pays?** whether the organization pays for all of them together or each dancer pays. The steps are on [Organizations sign their dancers' entries](/manager-guide/entries-and-participants/#organizations-sign-their-dancers-entries).

Approval then follows the signing and the payment, whatever you chose under **How are sign-ups approved?**:

- **By card, online:** a sign-up is approved when it is paid.
- **Outside Vote4Dance:** a signed sign-up waits until you have registered the payment.
- **Free:** a sign-up is approved when the organization has signed it.

A dancer without an organization has nobody who signs. Their sign-up follows what you chose under **How are sign-ups approved?**

An organization that signs up its dancers itself pays with **Pay now** on its registration list. That payment takes only what is paid by card. For classes paid **Outside Vote4Dance** the list shows the amount and what you wrote under **Shown to dancers**.

### Change something in all price groups

1. On the **Prices & dates** tab, press **Change for all…** on the card **The same in all price groups**. With a single price group, the button is **Change…**.
2. Choose **Change** for what you want to change: **Payment and approval**, **Asked at sign-up** or **Currency**. What you leave on **Keep as it is** is not touched.
3. Make the change and press **Save**.

Where the price groups differ today, saving gives them all the same. Changing the currency does not change the amounts.

## Who can enter
{: #registration-rules-and-requested-information }

A rule limits who can sign up, for example by age or by the number of dancers. Press **Edit rules** beside **Who can enter** on the price group's page, or click a class under **Classes** to give that class rules of its own. Both open the drawer **Who can enter**, the same one the **Rules** tab opens. It is described once, on [Registration rules](/manager-guide/registration-rules/): [add or change a rule](/manager-guide/registration-rules/#add-or-change-a-rule), [what you can check](/manager-guide/registration-rules/#what-you-can-check), and [copy the rules to other price groups](/manager-guide/registration-rules/#copy-the-rules-to-other-price-groups). A class's own rules are added to those of its price group.

### Places for the check-in desk
{: #places-for-the-check-in-desk }

**Places** and **Largest difference between roles** say how many dancers a class has room for. Nobody is refused because of them, and registration stays open when the places are taken. They tell the desk who on the waiting list fits (see [Places and the waiting list](/manager-guide/the-door/#places-and-the-waiting-list)), and in a price group approved [**As places allow**](#as-places-allow) they are the places that Vote4Dance gives out in turn. Set them in the drawer, as described under [what you can check](/manager-guide/registration-rules/#what-you-can-check). For a Jack & Jill, set **Places** on the leader class and on the follower class, and the balance on the price group.

Places on a class replace the places on its price group. A waiting list only forms when entries are not approved at once: choose **By you** or **As places allow** under **How are sign-ups approved?** for a price group whose classes have places. With **By you**, the **Sign-ups** tab shows each class's queue under **By class**, and approves the ones that fit in one go (see [Approve up to the class limit](/manager-guide/entries-and-participants/#approve-up-to-the-class-limit)). With **As places allow**, the places are given without you.

## What dancers are asked

Besides who signs up and for which classes, you can ask for more: press **Edit** beside **Asked at sign-up** on the price group's page, or click a class under **Classes** to ask in that class only. The drawer opens, and the questions are described on [Registration rules](/manager-guide/registration-rules/#ask-a-question-at-sign-up). A competitor is asked once, and the answer is used for its other classes that ask the same. An **Optional** question can be left empty, and can be answered later with **Edit details** in the cart.

## Team names

Dancers can give their team a name of its own. That name is used in group and formation classes, and in classes that ask for one. Solo and couple entries, and entries in classes that are not linked to a federation class, are shown under the dancers' names and not under a nickname.

To collect team names in a class that doesn't use them, for example a crew class at an event without a federation:

1. On the **Prices & dates** tab, open the price group and click the class under **Classes**.
2. In the drawer, under **Asked at sign-up**, press **Add a question** and choose the competitor's name. See [Ask a question at sign-up](/manager-guide/registration-rules/#ask-a-question-at-sign-up).
3. Press **Save**. Dancers registering for the class are now asked for the name, and it shows on the **Sign-ups** tab and on the start list once you have updated the start list.

A name you type on a sign-up yourself always shows and goes onto the start list. If the start list shows a team under its dancers while the **Sign-ups** tab shows its name, [update the start list](/manager-guide/entries-and-participants/#updateimport-participants) again: it updates the entries already on the start list. Asking for **Name of show** collects a show title and doesn't turn team names on. A federation can switch team names on or off for its categories; where it switches them off, the start list always shows the dancers.

The **Sign-ups** tab shows the dancers who dance the entry, with lineup changes applied, not the team's whole roster.

## Delete a price group

A price group can be deleted when it has no classes and nobody has signed up in it.

1. Open the price group.
2. If it has classes, press **Edit** beside **Classes**, press **Select all** until no class is ticked, and press **Save**.
3. Press **Delete…**, and then **Delete**. This can't be undone.

A price group that has been used is kept, also when its sign-ups are cancelled. To stop new sign-ups in it, [change its dates](#change-when-registration-is-open).

## What the checks say

The **Checks** card on the **Prices & dates** tab reads all your price groups. Press **Show the classes** or **Show them** to see which ones it means.

| What it says | What to do |
|---|---|
| **classes are in no price group** | Nobody can sign up for them. [Add them to a price group](#choose-the-classes), unless you fill them another way. |
| **the same dancer, couple or team has two prices** | The classes are in two ordinary price groups that are open at the same time. [Change the dates](#change-when-registration-is-open) so that only one is open at a time, take the classes out of one, or make one of them [for extra classes only](#a-lower-price-for-extra-entries). |
| **has no price, though it is not set as free** | Sign-ups cost nothing until you [fill in a price](#set-the-price). |
| **has no classes** | Nobody can sign up in it. [Add classes](#choose-the-classes). |
| **classes are sold in two price groups: an ordinary one and one for extra classes** | Nothing, if you meant it. This is how a lower price for an extra class looks. |
| **has no sign-ups yet** | Nothing, or check that its dates, classes and rules are right. |

## Troubleshooting

| What you see | What it means | What to do |
|---|---|---|
| "The event has no Stripe account connected", and **Save** is greyed out | **By card, online** needs the event's Stripe account. | Connect it on the **Stripe account** card on the **Prices & dates** tab, or choose another payment. |
| A class can't be unticked under **Classes** | It has sign-ups in this price group, or it has sign-ups and is in no other price group. | If its sign-ups came through this price group, the class stays: to stop new ones, change the dates. Otherwise add the class to another price group first, and then take it out here. |
| "can't be deleted" when you press **Delete…** | The price group has classes or sign-ups. | Take out the classes. If it has sign-ups, keep it and change its dates. |
| Dancers are asked **Which price applies?** | The class is in two price groups that are open now. | See [The same class in two price groups](#the-same-class-in-two-price-groups). |
| A dancer is told "This class isn't open for registration in the chosen registration period." | The class is not in the price group. | Add it. See [Choose the classes](#choose-the-classes). |
