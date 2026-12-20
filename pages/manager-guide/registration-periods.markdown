---
layout: page
title: Prices and dates
description: "Set up the price groups of a competition: when dancers can sign up, what it costs, how it is paid, which classes are included and who can enter. Early and late prices too."
permalink: /manager-guide/registration-periods/
parent: Registration and sales
nav_order: 3
help:
  manager.comp.registration.periods: prices-and-dates
  manager.comp.registration.periods.dates: change-when-registration-is-open
  manager.comp.registration.periods.early-late: early-bird-and-late-prices
  manager.comp.registration.extra-entries: a-lower-price-for-extra-entries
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
| **Who can enter** | The rules for all its classes, and whether it is for extra classes only. Press **Edit rules**. See [Who can enter](#registration-rules-and-requested-information). |
| **Classes** | Which classes it has. Click a class to give it rules or questions of its own. See [Choose the classes](#choose-the-classes). |
| **Price** | What dancers pay. See [Set the price](#set-the-price). |
| **Payment** | How it is paid, whether organizations sign, and how sign-ups are approved. See [Payment and approval](#what-each-choice-means). |
| **Asked at sign-up** | Questions the dancer answers. See [What dancers are asked](#what-dancers-are-asked). |
| **Shown to dancers** | A text dancers read on the registration page, at the classes of this price group. Use it for what they must know first, such as that the fee isn't refunded. If dancers pay you outside Vote4Dance, say here how. |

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
3. On its page, press **Edit rules** beside **Who can enter**.
4. Turn on **Extra classes only** and press **Save**.

   ![Who can enter, with Extra classes only turned on and its explanation](/assets/images/registration/price-group-rules.png)
5. Add the classes that can be danced as an extra class. They can be the same classes as in the ordinary price group.

Turn it on before you add the classes if the price group is already open.

A class in this price group can be entered when one of these is true:

- **The class is a doubled class**, and the same dancer, couple or team has entered their ordinary class in an ordinary price group. Your federation's doubling rule decides which classes go together.
- **Every dancer in the entry also has an entry in the other format** in an ordinary price group: a couple class when the extra entry is a solo, or a solo class when the extra entry is a couple.

Two classes danced in the same format are two ordinary entries. A solo dancer in Latin C and Standard B pays the ordinary price for both.

The ordinary and the extra entry can be in the same cart. An ordinary entry that someone has in an unpaid checkout doesn't count until it is paid.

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

**Card payment needs Stripe.** If the event has no Stripe account connected, the window says so and you cannot save **By card, online**. Connect the account on the **Stripe account** card on the **Prices & dates** tab, then change the payment. A practice event takes no payments, so it has no Stripe card.

**Card payment that you approve yourself.** With **By card, online** and **By you**, the dancer does not pay when signing up. The button is **Register**, the dancer reads "Registration completed - pay later", and the sign-up is **To approve** and unpaid. When you have set it to **Approved**, the dancer's own page for the event has a button to pay, **Pay for your classes** or **Pay** with the amount. Until then that page says "Waiting for the organizer to approve your registration", and a payment is refused with "Registration must be approved before payment".

### When organizations sign

Turn on **The organization signs the entries** to have clubs, schools and other organizations sign for their dancers, and choose under **Who pays?** whether the organization pays for all of them together or each dancer pays. The steps are on [Organizations sign their dancers' entries](/manager-guide/entries-and-participants/#organizations-sign-their-dancers-entries).

Approval then follows the signing and the payment, whatever you chose under **How are sign-ups approved?**:

- **By card, online:** a sign-up is approved when it is paid.
- **Outside Vote4Dance:** a signed sign-up waits until you have registered the payment.
- **Free:** a sign-up is approved when the organization has signed it.

An organization that signs up its dancers itself pays with **Pay now** on its registration list.

### Change something in all price groups

1. On the **Prices & dates** tab, press **Change for all…** on the card **The same in all price groups**. With a single price group, the button is **Change…**.
2. Choose **Change** for what you want to change: **Payment and approval**, **Asked at sign-up** or **Currency**. What you leave on **Keep as it is** is not touched.
3. Make the change and press **Save**.

Where the price groups differ today, saving gives them all the same. Changing the currency does not change the amounts.

## Who can enter
{: #registration-rules-and-requested-information }

A rule limits who can sign up, for example by age or by the number of dancers. You can set rules in two places:

- **For the whole price group:** press **Edit rules** beside **Who can enter** on its page.
- **For one class:** click the class under **Classes**. The window **Rules and questions** opens, with the rules at the top and the questions below. They apply besides those of the price group. Classes with something of their own have a small shield.

To add a rule:

1. Press **+ Registration rules**, or **+ AND** when there is a rule already.
2. Choose a condition, such as **Age**, a comparison, such as **Less Than** or **Equal To**, and a value.
3. Press **Save**.

For a price group for solo dancers, use **Competitor size**, **Equal To** and 1. For couples, use 2. The table then says **Solo** or **Couple** under **For**.

### What each condition checks

A class's own rules are added to the rules of its price group.

| Condition | What is compared with your value |
|---|---|
| **Age** | The age of each dancer on the competition date. Every dancer of the entry has to pass, and a dancer without a date of birth does not. |
| **Birth year** | The year each dancer was born. Every dancer has to pass. |
| **Age span in years** | The difference in age between the oldest and the youngest dancer of the entry. |
| **Registration count** | The number of registrations the class already has, whatever their status. With **Less Than** and 20, the class takes registrations until it has 20. This one is checked on the registration page, when the dancer picks classes. |
| **Competitor size** | The number of dancers in the entry. |
| **Country** | The country on each dancer's profile. Every dancer has to pass, and a dancer without a country does not. |
| **Level** | The level the class is for, written as the federation's own registry writes it. The registration page looks the dancer up in that registry, for example WSDC's, and does not let a dancer enter whose level there requires or allows another level. |
| **Dance role** | With **All have a role**: every dancer of the entry has a dance role. With **Leader and follower**: the entry has both a leader and a follower. With **All have a role**, a dancer whose entry has no role yet sees the button **Set dance role** on the class, to choose **Leader** or **Follower**; this works for a dancer registering on their own too. **Leader and follower** needs two dancers, so a dancer on their own cannot enter. A rule only checks new entries: ask dancers who are already registered for their role. |
| **Organization selection** | With **Required**: each dancer has to choose the organization they represent in the class, among the organizations where they are an approved member. |
| **Places** | Nothing about the entry: it is the number of places the class has, for the check-in desk. It does not close registration. See [Places for the check-in desk](#places-for-the-check-in-desk). |
| **Largest difference between roles** | Nothing about the entry: for a Jack & Jill, it is how many more leaders than followers, or followers than leaders, the check-in desk takes in. The smallest value is 1. It does not close registration. |

An entry has to pass every condition, also the ones you add with **+ OR**. An entry that does not pass is refused, and nothing is saved. The dancer reads why, for example "A dancer in this lineup doesn't meet the class's age requirements. Edit the lineup to skip or replace them.", "This lineup has more dancers than the class allows. Edit the lineup to skip dancers for this competition." or "This team doesn't meet the organizer's requirements for this class."

### Places for the check-in desk

**Places** and **Largest difference between roles** are not requirements on an entry. Nobody is refused because of them, and registration stays open when the places are taken. They tell the check-in desk how many dancers a class has room for, so the desk can see who on the waiting list fits and take them in (see [Places and the waiting list](/manager-guide/the-door/#places-and-the-waiting-list)).

1. Open the rules: press **Edit rules** on the price group's page, or click a class under **Classes**.
2. Press **+ Registration rules** (or **+ AND**), choose **Places**, and type the number of places. The comparison is always **Less Than Or Equal To**.

   ![Who can enter, with Largest difference between roles, Less Than Or Equal To and 1](/assets/images/registration/rules-places.png)
3. For a Jack & Jill, set **Places** on the leader class and on the follower class, and add **Largest difference between roles** on the price group.
4. Press **Save**.

Places on a class replace the places on its price group. A waiting list only forms when entries are not approved at once: choose **By you** under **How are sign-ups approved?** for a price group whose classes have places. The **Sign-ups** tab then shows each class's queue under **By class**, and approves the ones that fit in one go (see [Approve up to the class limit](/manager-guide/entries-and-participants/#approve-up-to-the-class-limit)).

## What dancers are asked

Besides who signs up and for which classes, you can ask for more.

1. Open the price group and press **Edit** beside **Asked at sign-up**. To ask in one class only, click the class under **Classes** and go to **Requested information**.
2. Press **+ Requested information**, or **+ AND** when there is a question already.
3. Choose what kind of answer it is:
   - **Text**, **Textarea**, **Number** or **Checkbox**, with a label you write.
   - **Participants**, with **Participant name**, **Name of show** or one of the two **Organizations** fields (short names or full names).
4. Choose **Required** or **Optional**, and press **Save**.

A competitor is asked once, and the answer is used for its other classes that ask the same. An **Optional** question can be left empty, and can be answered later with **Edit details** in the cart.

## Team names

Dancers can give their team a name of its own. That name is used in group and formation classes, and in classes that ask for one. Solo and couple entries, and entries in classes that are not linked to a federation class, are shown under the dancers' names and not under a nickname.

To collect team names in a class that doesn't use them, for example a crew class at an event without a federation:

1. On the **Prices & dates** tab, open the price group and click the class under **Classes**.
2. Press **+ Requested information** (or **+ AND**), choose **Participants** and pick **Participant name**.

   ![Rules and questions of a class, with Participant name asked for under Requested information](/assets/images/registration/requested-information-participant-name.png)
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
