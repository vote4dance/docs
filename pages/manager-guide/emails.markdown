---
layout: page
title: Emails and the check-in QR code
description: "The emails Vote4Dance sends around registration, choosing whether a status change emails the dancers, emailing them yourself, and the check-in QR code."
permalink: /manager-guide/emails/
parent: Registration and sales
nav_order: 8
---

# Emails and the check-in QR code

Vote4Dance sends a small, fixed set of emails around registration. There is no email template editor: every email goes out from `noreply@vote4dance.com`, with the sender name "‹event› via Vote4Dance" on registration emails, in the language the reader has chosen in the app, with the competition name as the heading. That can be any of the app's eight languages (English, Swedish, Spanish, Finnish, Norwegian, Dutch, German or French), and the same goes for push notifications. A payment invitation to a club, which has no account language, goes out in the language of the club's country, or in English when the app has no language for that country.

## Emails a dancer receives automatically

A dancer gets **one registration email per event**, not one per class. Every email lists the dancer's whole registration for the event as it stands — each class with the role or partners and the status — so the latest email is always the complete picture. An update highlights what changed and shows the previous status; a class that was cancelled or deleted stays in the list, crossed out.

| When | Who gets it | What it says |
|---|---|---|
| A registration is created, waiting for approval or **Approved** | Every dancer on the registered team | The registration summary, sent at once. |
| A sign-up is made in a price group approved [**As places allow**](/manager-guide/registration-periods/#as-places-allow) | Every dancer on the registered team | The summary with the status **Waiting for a place** and the line "You are in line for a place in this class. We'll email you as soon as you have one." When Vote4Dance gives the place, the summary is sent again with the class **Approved**. |
| An online payment is completed | Every dancer on the team | The summary, with the classes that were paid as **Approved**. The person who paid also gets the card **receipt** link, and when a club paid, a link to the **invoice** made out to the club. |
| A manager changes the status to Approved, Rejected or Cancelled | Every dancer on the team | The summary with the change highlighted. Sent only when the manager chooses **Change and email** (see [Email dancers when you change a status](#email-dancers-when-you-change-a-status)). Changes are gathered for about a minute, so approving several classes for the same dancer sends one email. |
| A dancer or club coach cancels a class from their registrations | Every dancer on the team | The summary with the class crossed out. If the class was paid, an **About your payment** note says that cancelling does not refund the payment and how to reach the organizer. |
| A manager sends a reminder from **Payments**, **By organization** | The organization, the dancers or both, as the manager chooses | To the organization, one email with everything it has to pay, and to sign when organizations sign. To a dancer, what that dancer can pay. What the organization pays is left out, and entries that wait for the organization to sign are named. A dancer with nothing to pay or wait for gets no email. See [Send reminders](/manager-guide/entries-and-participants/#send-reminders). |

Every registration email also contains:

- the dancer's **personal check-in QR code**, as long as at least one class is still active;
- when and where the event is, with calendar and map links;
- **How to pay**, from the price group's payment note, while a manually paid registration is unpaid;
- a button that opens the dancer's registrations for this event on their account page;
- a **Questions?** box: replies go to the competition's **contact email** when one is set, a link to the event info when the event has a description, and a link to the [registration guide](/dancer/registration-for-event/). Use the event description for an FAQ; it is what the email links to.

Not sent: nothing goes out for **Signed**, nothing is sent when you put sign-ups on the start list, and there is no reminder before the event. A team with no linked user accounts (a name-only entry) gets no email at all. The registration code is not shown in the emails.

**Places with a pass.** A dancer who waits for a place in a class, party or dinner that comes with a pass gets e-mails of their own: when the place is theirs, when one is kept for them to pay, when the time to pay has passed, and when you take a place away. See [E-mails about places](/manager-guide/tracks/#e-mails-about-places).

Stripe no longer sends its own receipt for a registration paid by card, since the receipt link is in the registration email. Your connected Stripe account's own setting for emailing customers about successful payments can still send one.

## Email dancers when you change a status

When you change the status of a sign-up on the **Sign-ups** tab of the **Registration** page, a window asks, for example, "Email Mia Lund that the sign-up is approved?".

- Press **Change and email** to send the email. This is how the dancers get their QR code when you approve them.
- Press **Change only** to change the status without an email.
- **Cancel** changes nothing.

To change many statuses without being asked each time, switch the question off: untick **Email dancers when I change a status** in the bar below the list.

Until you tick it again or leave the page, a status change sends no email. The box starts ticked every time you open the page. You are still asked when the dancers' organization has not signed the sign-up yet.

![Sign-ups ticked, with the box Email dancers when I change a status in the bar below the list](/assets/images/registration/sign-ups-selected.png)

When you approve the queue of a [class with places](/manager-guide/entries-and-participants/#approve-up-to-the-class-limit), the window has its own box: **Email the dancers that their sign-up is approved**.

## Email participants

You can write to the dancers of the sign-ups you choose:

1. On the **Sign-ups** tab, tick the sign-ups. To reach everyone the list shows, narrow it first, for example with a class in **All classes** or the chip **To approve**, then press **Select all** (with the number) in the bar below the list.
2. Press **Email…** in the bar below the list.
3. Write the message and send it.

To write to the dancers of one sign-up that breaks a rule, open it and press **Email** in the orange box.


- You write a **Subject** and a **Message**. The email uses the standard Vote4Dance layout with the competition name as heading.
- Write the message as plain text. Line breaks are kept, and a web address that starts with `https://` becomes a link the dancer can press, for example a link to a guide page.
- Recipients are hidden from each other (BCC). Replies go to the event's **Contact email** (see [Event details](/manager-guide/event-setup/#step-3-event-details-page)). Without one, replies are not delivered anywhere, so put a contact address in the message if you want answers.
- The QR code is **not** attached to this email. Use it for practical information; use the status email for the QR code.
- Each send is logged on the registration.

## The check-in QR code

Every dancer with a user account has one personal QR code: their **[Vote4Dance ID](/dancer/vote4dance-id/)**. It is the same for every competition and never expires, so a dancer who has kept an older approval email can still use it.

How it reaches the dancer:

- It is embedded in every registration email while the dancer has an active class. A couple receives two emails, each with that dancer's own code.
- The dancer also has it without the email: in the app under **Profile → Vote4Dance ID**, and on the website on their account page. Tell dancers to use that rather than digging out an old email.

What happens when it is scanned:

- The code is meant to be scanned by **door staff**, using the camera of a device that is signed in to the Check-in app (as a person with check-in access, or as a connected check-in desk, see [Users, apps and devices](/manager-guide/users-and-stations/)).
- The desk sees the dancer's photo and name, whether their registration admits them today, their club's check-in, any tickets on their account, and their registrations for the event with status and payment; start numbers are assigned and printed from there, and the person is marked **Arrived**. See [At the door](/manager-guide/the-door/).
- A dancer scanning their own code lands on a login page. The code identifies the dancer to the desk; it is not a ticket.

Scanning the QR code is arrival at the door. It does not replace [club check-in](/manager-guide/organization-check-in/), where the club confirms which of its entries dance: the QR code only speeds up the desk.

Do not confuse it with the two other QR codes in the product: the **registration poster** QR on the **Overview** tab of the Registration page (it opens the public registration form), and the **setup** code on **vote4dance.com/setup** that connects a shared device.

## If an email does not arrive

- Check that the dancer's account has an email address. A team with no linked user accounts gets no email.
- Ask the dancer to look in their spam folder. Emails come from `noreply@vote4dance.com`.
- Wait a minute or two. A status change is sent about a minute after the last change to that dancer.
- Check that you pressed **Change and email** when you changed the status. With **Change only**, or with **Email dancers when I change a status** unticked, no email was sent.

The dancer does not need the email to check in: their QR code is also in the app under **Profile → Vote4Dance ID**, and on their account page on the website.
