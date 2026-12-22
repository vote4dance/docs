---
layout: page
title: Summary emails
description: The registration email for people who run an event, the summary emails for organizations and federations, and how to choose how often you get them.
permalink: /summary-emails/
parent: Start here
nav_order: 6
help:
  public.account.notification-preferences: choose-how-often
  public.email-digest: the-organizations-own-email-address
  federation.admin.summary-email: the-federations-summary-email
---

# Summary emails

Instead of one email for every entry, Vote4Dance sends a **summary**: one email that collects what happened, or what is waiting, since the last one. A summary is only sent when there is something in it. There are three kinds:

- The **Registration email**, for the people who run an event: new, paid and cancelled entries.
- The **Summary email**, for the people who manage an organization (a club or a dance school): what is waiting for the organization to do.
- The federation's **Summary email**, for the people who work for a federation: what is waiting for the federation to decide.

You choose how often you get each one, see [Choose how often](#choose-how-often).

## The registration email

Who gets it: the people on the event's [People & access](/manager-guide/users-and-stations/#the-registration-email) whose access lets them open the registration list (**Scrutineer** or **Check-in**). Of those, people whose access includes **Scrutineer** get it once a day unless they change it; the others start on **Off** and can turn it on. Judges never get it.

![The registration email on a busy day](/assets/images/summary-emails/registration-email.png)

The email shows:

1. **The counts** since the last email: **New**, **Paid**, **Cancelled**, and **Entries in all** for the whole event.
2. **The entries, class by class**, in the same order as the registration list. Each entry is named the way the registration list names it (the couple's names, a solo dancer's name, or a team by its team name), with its organization, the time it was entered and whether it is paid. A cancelled entry is struck through. Up to 20 entries are listed; the rest are counted under the list ("… and 16 more new entries"), and all of them are in the registration list.
3. **Needs your attention**, only when some of the event's judges have not activated their account. It names the judges who were never invited, those who were invited and still have time to use the link, and those whose link has expired (an invitation link works for 7 days). Send their invitations again from the judge list. Vote4Dance doesn't remind judges by itself. This box never sends an email on its own: it comes along when there is registration news.
4. **Open the registration list** takes you straight to the list in Manager.

An entry that is still waiting for its online payment is left out until the payment is done or the checkout ends.

## The organization's summary email

Who gets it: the organization's approved **Managers** and **Administrators**, across all the events its members take part in. Coaches and members don't get it. When an organization has no manager or administrator, the summary goes once a day to the organization's own email address instead, see [The organization's own email address](#the-organizations-own-email-address).

![The organization's summary email with everything that can be waiting](/assets/images/summary-emails/organization-email.png)

The email has one section for each kind of thing that is waiting, with a button to the page where you handle it:

| Section | What it lists | Button |
|---|---|---|
| **Entries to sign** | Entries from your members waiting for the organization to sign them, per event | **Sign entries** |
| **Entries to pay** | The amount to pay for entries the organization has signed and pays for | **Pay now** |
| **License applications** | Members' license applications waiting for the organization | **Open licenses** |
| **Membership requests** | People who have asked to join the organization | **Open members** |

The summary shows what is waiting now, so what you handle drops off the next email by itself. With **Daily**, the email comes every morning as long as something is waiting. With **Immediately** or **Hourly**, it comes when something new has started waiting.

## The federation's summary email

Who gets it: the federation's **Managers**, **Administrators** and **Owners**, once a day unless they change it. Viewers never get it.

![The federation's summary email with everything that can be waiting](/assets/images/summary-emails/federation-email.png)

The email has one section for each kind of thing that is waiting, with a button to the page where you handle it:

| Section | What it lists | Button |
|---|---|---|
| **Organizations to approve** | Organizations that have applied to join the federation. Their members can't get licenses through them until you approve | **Open organizations** |
| **License applications** | License applications waiting for the federation's approval. If your federation lets the organization approve first, an application is listed when the organization has approved it | **Open licenses** |
| **People asking to join** | People who have asked to join an organization that has no administrator, so the federation decides for it | **Open applications** |
| **Transfers** | Competitors an organization has asked to move to another organization. Only Administrators and Owners see this section, because they decide transfers | **Open transfer** |

Next to each name you see since when it has been waiting. The date is left out when Vote4Dance doesn't know it, which can happen for older applications.

The summary shows what is waiting now, so what you or a colleague handles drops off the next email by itself. No email is sent when nothing is waiting. With **Daily**, the email comes every morning as long as something is waiting. With **Immediately** or **Hourly**, it comes only when what is waiting has changed.

## Choose how often

Each person chooses for themselves, separately for each event, organization and federation:

| Choice | When the email comes |
|---|---|
| **Off** | Never |
| **Immediately** | Soon after a change, at most one email every 15 minutes |
| **Hourly** | At most one email an hour |
| **Daily** | Once a day at 08:00, in the event's time zone or the organization's country. For a federation, the country most of its organizations are in |

To change it:

1. Click **Change how often you get this email** at the bottom of the email. You can also open your account and choose **Notification Preferences**.
2. Under **Email summaries**, find the row for the event, organization or federation. The row you came from is highlighted, with "You came here from this email."
3. Pick **Off**, **Immediately**, **Hourly** or **Daily**. It saves at once.

![Email summaries in Notification Preferences](/assets/images/summary-emails/notification-preferences.png)

There is one row for each event you help run, each organization you manage and each federation you work for.

Others can change it for you too:

- An event manager can change it for anyone on the event's **People & access**, see [The registration email](/manager-guide/users-and-stations/#the-registration-email).
- An organization administrator can change it for the organization's managers on **Permissions**, see [Summary email](/school-club/club-admin/#summary-email).
- A federation Owner can change it for anyone in the federation's staff, and an Administrator for the Managers, on **Roles & access**, see [Choose who gets the summary email](/federation/settings/#choose-who-gets-the-summary-email).

## The organization's own email address

When an organization has no approved manager or administrator, its summary goes to the email address on the organization's details. Nobody signs in to that address, so the link at the bottom of that email opens a small page without signing in. It shows the organization's name and one choice: **Daily** or **Off**.

![The page for the organization's own email address](/assets/images/summary-emails/organization-address.png)

As soon as the organization has a manager or an administrator, the summary goes to them and no longer to the organization's address. To get it to the right people, give someone the **Manager** role on [Permissions](/school-club/club-admin/#permissions).

## Related pages

- [Users, apps and devices](/manager-guide/users-and-stations/)
- [Club admin screens](/school-club/club-admin/)
- [Federation settings](/federation/settings/#roles--access)
- [Emails and the check-in QR code](/manager-guide/emails/)
- [Judges](/manager-guide/judges/)
