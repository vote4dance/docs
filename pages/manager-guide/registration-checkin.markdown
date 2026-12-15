---
layout: page
title: Registration and check-in
description: "A map for organizers of registration and check-in: the path from sign-up to the floor, and the six tabs of the Registration page."
permalink: /manager-guide/registration-checkin/
parent: Registration and sales
nav_order: 2
help:
  manager.comp.registration: the-registration-page
---

# Registration and check-in

For organizers and their helpers: the people who open registration, approve what comes in, bring it onto the start list, hand out start numbers and have the clubs confirm who dances. This page is the map; each step has its own page.

The path from an online sign-up to a dancer on the floor:

1. [Open a registration period](/manager-guide/registration-periods/): its dates, the payment, the prices and the classes.
2. [Sign-ups come in](/manager-guide/entries-and-participants/#entries-coming-in) on the **Sign-ups** tab. Approve the ones that should dance.
3. [Bring the approved sign-ups into Participants](/manager-guide/entries-and-participants/#updateimport-participants) once registration has closed. Each one becomes an entry on the start list. You can [plan the rounds](/manager-guide/competition-setup/#plan-the-rounds-of-many-classes-at-once) before this: the plan counts approved sign-ups too.
4. [Assign and print start numbers](/manager-guide/start-numbers/), before the entries go into rounds.
5. [Put the entries in their first rounds and plan the schedule](/manager-guide/entries-and-participants/#after-the-import).
6. [Let the clubs confirm who dances](/manager-guide/organization-check-in/) on the day, and apply their answers before the first round.

The checklist on the event overview follows the same path: it has the steps **Approve sign-ups**, **Bring in sign-ups** and **Assign start numbers**, each with a button that takes you to the right place.

A **sign-up** (or registration) is what a dancer or club submits. An **entry** on the **Participants** page is what rounds, start numbers, heats and results are built on. Nothing moves from one to the other until you bring the sign-ups in.

**Two kinds of check-in.** "Check-in" means two different things in Vote4Dance:

- **Club check-in**, on the **Check-in** page in Scrutineer: before the first round, each club confirms which of its entries dance and signs. This is what withdraws entries. See [Organization check-in](/manager-guide/organization-check-in/).
- **Arrival at the door**, in the Check-in app: the desk scans a dancer's Vote4Dance ID and marks them arrived. It withdraws nobody. See [At the door](/manager-guide/the-door/).

| Page | What is on it |
|---|---|
| **Registration and check-in** (this page) | The whole path, and the Registration page with its six tabs. |
| [Registration periods](/manager-guide/registration-periods/) | Creating a period, payment and prices, choosing the classes, registration rules, places, team names, and changing or deleting a period. |
| [Entries and participants](/manager-guide/entries-and-participants/) | Approving sign-ups, which club a dancer represents, clubs that sign and pay for their dancers, bringing sign-ups into Participants, and keeping sign-ups and the start list in step. |
| [Start numbers](/manager-guide/start-numbers/) | Numbering one class or the whole competition, the options, and printing. |
| [Emails and the check-in QR code](/manager-guide/emails/) | The emails Vote4Dance sends, emailing dancers yourself, and the dancer's QR code. |
| [Music from the dancers](/manager-guide/music/) | Following up the dancers' own music and handing it to the DJ. |
| [Organization check-in](/manager-guide/organization-check-in/) | Club check-in: the check-in window, signing for a club, applying the signed clubs and undoing it. |
| [At the door](/manager-guide/the-door/) | Arrival at the door: scanning, tickets and selling at the desk. |

What to prepare and test before you open registration is on [Setting up registration for your event](/organizer/registration-for-event/).

## The Registration page

Open **Registration** from the **Menu** at the top of Scrutineer (under **Competition**), or from **Everything else** on the event overview. It opens on the **Sign-ups** tab and has six tabs:

| Tab | What it is for |
|---|---|
| **Sign-ups** | Every sign-up in the competition, with its status, payment and the **Imported** check. Here you approve, reject, email and bring sign-ups into Participants. |
| **Sign-ups by entry** | The number of approved and waiting sign-ups in each class, the balance of leaders and followers in a Jack & Jill, and the queue of classes that have places. It is **not** the start list: that is the **Participants** page. |
| **Organizations** | The sign-ups grouped by who pays them, with what is still owed and the reminders. |
| **Payments** | Expected, paid and refunded totals per currency and period, and who still owes what. |
| **Registration periods** | The registration windows: dates, payment, acceptance, prices, rules, form and classes. |
| **Import & export** | Importing entries from a file, downloading results, and resetting or deleting. See [Data transfer](/manager-guide/competition-setup/#data-transfer). |

![The top of the Registration page with its six tabs: Sign-ups, Sign-ups by entry, Organizations, Payments, Registration periods and Import & export](/assets/images/registration/registration-tabs.png)

**On the Sign-ups tab:**

- Click a column header such as **Participant name** to sort. The name column sorts by the team name, or by the dancers' names when the sign-up has no team name.
- Type in **Filter by name** above the table to find a sign-up by its team name or any dancer's name. It combines with the class, status and payment filters in the column headers.
- When the sign-ups carry clubs, the **Organization** column shows the club each one represents (see [Which club a dancer represents](/manager-guide/entries-and-participants/#which-club-a-dancer-represents)). Sort on it, or filter it to list one club's sign-ups. Hover a long class or club name to read it in full.
- Click a row, or the **+** at its start, to open it. You see the dancers, the answers they gave, the history of the sign-up and, when it has a payment, the **Payment** button.
- The pen at the end of a row opens **Edit registration**.

**On the Sign-ups by entry tab,** each class shows how many sign-ups are **Approved** and how many are **Waiting** for approval, whether or not the class has a limit. A couple or a team counts as one sign-up. A Jack & Jill also shows its **Leaders** and **Followers** under each number. A **Total** line at the top sums all listed classes per status: **Approved**, **Signed** (only when the event uses it) and **Preliminary**; signed and preliminary sign-ups are the ones waiting. Counts are per class, so a dancer in several classes counts in each. Open a class to list its sign-ups. A class with [places](/manager-guide/registration-periods/#places-for-the-check-in-desk) also shows the queue in registration order and a button that approves the ones that fit, for example **Approve the 3 that fit** (see [Approve up to the class limit](/manager-guide/entries-and-participants/#approve-up-to-the-class-limit)).

**On the Organizations tab,** each payer has one row per registration period: an organization, or **Self-pay** for dancers who pay for themselves. The row shows **Dancers**, **Entries**, a **Status** such as **Paid** or **Partially paid**, and what is **Outstanding**.

- To remind payers of what they still owe, open **Send reminder to all**, or tick rows and open **Send reminder to selected**. Choose **Email the organization**, **Email each dancer** or **Email both**, check the count and confirm. A message says how many were sent and how many were skipped. Payers pay with **Pay now** on their registration list. **Last sent (organization)** and **Last sent (dancer)** show when a row was last reminded.
- A red tag such as **1 cancelled (paid 300 SEK)** means sign-ups were cancelled after they had been paid, which you may need to refund. Hover it to see which ones.
- The dancer counts here are per payer. For the number of different dancers per organization, see [Dressing rooms](/manager-guide/statistics/#dressing-rooms) in Statistics.

**On the Payments tab,** the totals are **Expected total**, **Marked paid** and **Refunded**, followed by a table per registration period and one **By payer**. The tab says "These figures are estimates": the amounts are worked out from each period's price list and the sign-ups registered now. Only the refunded amount is exact.

When sign-ups were cancelled after payment, then registered and paid again, an orange box below that notice says how much was paid twice and not refunded, for example **SEK 150 paid twice, not refunded**. Press **Show in Sign-ups** to open the **Sign-ups** tab with only those sign-ups, and refund the first payment of each (see [Paid twice after cancelling](/manager-guide/entries-and-participants/#paid-twice-after-cancelling)).

![The Payments tab with the notice These figures are estimates and, below it, the orange box SEK 150 paid twice, not refunded with Show in Sign-ups](/assets/images/registration/paid-twice-payments-alert.png)
