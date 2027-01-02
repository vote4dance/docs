---
layout: page
title: Registration rules
description: "Decide who can sign up for your classes on the Rules tab of the Registration page: age, size, country, level, sign-up limits and questions, and see which sign-ups break a rule."
permalink: /manager-guide/registration-rules/
parent: Registration and sales
nav_order: 3.5
help:
  manager.comp.registration.rules: the-rules-tab
  manager.comp.registration.rules.drawer: add-or-change-a-rule
---

# Registration rules

For organizers who want to limit who can sign up for a class, for example to dancers under 16, or to at most 20 sign-ups in a class. The rules, the questions the sign-up form asks and the federation's own rules are all on one tab, so you can see in one place what decides who gets in.

You find them on the **Rules** tab of the **Registration** page, between **Prices & dates** and **Import & export**. The tab shows how many sign-ups break a rule. Price groups and classes are created on [Registration periods](/manager-guide/registration-periods/); this page is about what you can add to them.

A dancer who doesn't fit a rule is stopped when they sign up, and is told why. Staff are not stopped: an entry you add yourself, or one made before you switched a rule on, stays. Nothing is ever removed because of a rule. Sign-ups that break one are counted on the tab, so you can decide what to do with each.

## The Rules tab

![The Rules tab: a rule on a price group, the badge in the tab title and Right now](/assets/images/registration-rules/rules-tab.png)

The tab has five sections:

| Section | What it shows |
|---|---|
| **Your rules, by price group** | The rules you have set, in plain words: which price groups they cover, how many sign-ups break each one, and an **Edit** button. A rule on a price group is followed by every class in it. |
| **Rules for single classes** | Rules of one class only, such as an age limit for one class or a limit on its number of sign-ups. **Add a rule for a class** starts one. Classes without a rule of their own follow their price group. |
| **From the federation** | The rules the federation sets for its classes: one class per category, points, doubling, age and size, membership and license. You can read them here but not change them. |
| **Asked at sign-up** | The questions the sign-up form asks besides who signs up and for which classes, and which price groups ask them. **Add a question** starts a new one. |
| **Right now** | How many sign-ups break a rule, split by kind of rule. A button takes you to those sign-ups on the **Sign-ups** tab. |

If you have no price group yet, the tab says so: add one under **Prices & dates** first, because rules are set on price groups.

## Add or change a rule

1. Open **Registration** and the **Rules** tab.
2. Press **Add a rule** to start a new rule, or **Edit** next to a rule you have. For a single class, press **Add a rule for a class**.
3. In the drawer **Who can enter**, choose the price group (or the class) at the top. When a rule covers several price groups, pick which one you are changing under **Price group**.
4. Press **Add a condition**, choose what to check, how to compare it and the value. See [What you can check](#what-you-can-check).
5. Add more conditions if you need them. A competitor can sign up when **all of them** are true.
6. To allow another way in, press **Or when something else is true…** and fill in a second set of conditions. It is enough that one set is true. **Remove this box** takes a set away again.
7. Read the note at the bottom of the drawer. It says how many of today's sign-ups would break the rules, and what a dancer reads on the registration page when they don't fit.
8. Press **Save**.

![The drawer Who can enter: an age condition, a second box for another way in, and the note at the bottom](/assets/images/registration-rules/rule-drawer.png)

A price group with no rules lets in anyone who fits the class. The drawer asks before you leave it with changes that are not saved.

### What you can check

| Condition | What it means |
|---|---|
| **Age** | The age on the day of the event. Choose **Every dancer in the entry**, **At least one dancer** or **The oldest dancer**, then for example **is under** 16. |
| **Birth year** | The year of birth counts, not the age on a certain day. Same choices of who. |
| **Age span in the team** | Years between the oldest and the youngest dancer. Counted today, the day of the sign-up, not on the day of the event. |
| **Number of sign-ups** | A real limit: at most this many sign-ups in each class, cancelled ones not counted. Someone who is in the middle of paying holds the place for up to a day. Staff can still add more after it is full. To stop sign-ups in a class right away, [close the class](/manager-guide/entries-and-participants/#close-sign-up-for-one-class) instead. |
| **Places in the class** | How many the class has room for. It doesn't close registration. Check-in shows the places and who on the waiting list fits, and in a price group approved **As places allow**, sign-ups get these places in turn. See [Places for the check-in desk](/manager-guide/registration-periods/#places-for-the-check-in-desk). |
| **Balance between leaders and followers** | For a Jack & Jill: how many more leaders than followers, or the other way round, are let in. Dancers are let in one at a time, so the smallest value is 1. Check-in keeps to it, and so does a price group approved [**As places allow**](/manager-guide/registration-periods/#as-places-allow). Doesn't close registration. |
| **Balance between leaders and followers, in percent** | Goes with the balance above: one role may be ahead of the other by the number, or by this percent of the other role, whichever is more. A percent alone counts as with the number 1. See [A number, a percent, or both](/manager-guide/leaders-and-followers/#a-number-a-percent-or-both). |
| **Competitor size** | How many dancers the competitor is: solo, couple, or another number. Dancers can [start a group](/dancer/registration-for-event/#registering-in-a-group-or-formation) themselves only in a class where this allows more than 2. |
| **Country** | The country in the dancer's profile. A dancer without one has to fill it in. |
| **Level** | The dancer's level with the federation. Not checked when the event has no federation. |
| **Dance role** | Every dancer has a role, or the competitor has both a leader and a follower. |
| **Organization** | Each dancer says which organization they represent. |

The sign-up limit, the places, the balance and the organization always apply, whichever of the "or" boxes is true.

A balance with both a number and a percent is listed as one rule, for example "Leaders and followers differ by at most 2, or by 10% when that is more":

![The card Your rules, by price group with the rule Leaders and followers differ by at most 2, or by 10% when that is more, applying to Jack & Jill and used at check-in](/assets/images/registration-rules/balance-percent.png)

### Extra classes only

Switch on **Extra classes only** for a price group that gives a lower price on an extra class. The dancer then needs an ordinary entry in another price group. The drawer says whether the switch is on or off here, and which price group is the ordinary one and which the extra one. See [A lower price for extra entries](/manager-guide/registration-periods/#a-lower-price-for-extra-entries).

### Ask a question at sign-up

Under **Asked at sign-up** in the drawer, press **Add a question**, choose what to ask (an organization, the competitor's name, the name of a show, a short or long answer, a number or a box to tick), write the question as dancers should read it, and choose **Required** or **Optional**. Press **Save**.

### Copy the rules to other price groups

When several price groups should follow the same rules, set them once and copy:

1. In the drawer, press **Copy these rules to other price groups…**.
2. Tick the price groups, or **All price groups**. One that already has the same rules says so.
3. Press **Copy to … price groups**.

The rules and the questions of the price group you are editing replace those of the ones you choose. **Extra classes only** is not copied. Changes you have not saved yet are saved with the copy.

## What happens to sign-ups that already exist

Changing a rule never removes a sign-up. When you save, the sign-ups that now break a rule are counted under **Right now** on the Rules tab. To go through them:

1. Open the **Rules** tab and look under **Right now**.
2. Press **Show … in Sign-ups**. The **Sign-ups** tab opens on those sign-ups.
3. Open one to read which rule it breaks, then move it, cancel it or leave it. See [Sign-ups that break a rule](/manager-guide/entries-and-participants/#sign-ups-that-break-a-rule).

A sign-up that breaks two rules is on two lines, so the lines can add up to more than the total.

## Good to know

- **"Or" works.** A second box of conditions, **Or when something else is true…**, now lets a competitor in when either box is true. Before, rules with "or" didn't always do what they said.
- **Number of sign-ups is a limit.** A class with at most 20 sign-ups takes no more once 20 are not cancelled. A dancer who is still paying holds a place for up to a day.
- **Places and balance don't close registration.** They are for the check-in desk only.
- **Early and late prices.** A rule has no dates of its own. For an early and a late price, [make a price group for each](/manager-guide/registration-periods/#create-a-registration-period) and copy the rules between them.
