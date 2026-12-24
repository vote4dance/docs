---
layout: page
title: Setting up registration for your event
description: Open registration with a price group, test it, approve what comes in and put the approved sign-ups on the start list.
permalink: /organizer/registration-for-event/
parent: Registration and sales
nav_order: 1
---

# Setting up registration for your event

Dancers and clubs register themselves on your event's public page. Your job is to open a
**price group**, approve what comes in, and put the
approved sign-ups on the start list.

For every screen in detail, see [Registration and check-in](/manager-guide/registration-checkin/).

## Where it is

Open your event in Scrutineer, then **Registration** in the **Menu** at the top. You set it up on the **Prices & dates** tab.

Registration is **not** the same as publishing the event. A published event can be seen, but
nobody can register until a price group is open.

## Before you open registration

1. Your classes are final, and each maps to the right **Federation Class** (for a federation
   event). See [Competition setup](/manager-guide/competition-setup/).
2. Prices are decided.
3. If you take online payment, Stripe is connected to the competition. Connecting it needs the
   Manager role.
4. [Problems](/manager-guide/validator/) in Scrutineer shows nothing you have not dealt with.

## Step 1: Create a price group
{: #step-1-create-a-registration-period }

A price group is a set of classes with one price and one pair of dates. You can have several, for
example one for solo dancers and one for couples. On **Prices & dates**, press **Add price group**
and set:

| Setting | Choices |
|---|---|
| **Name** and **Open** | What it is called, and when it opens and closes. |
| **How is it paid?** | **By card, online** with Stripe, **Outside Vote4Dance**, or **Free**. An organization that registers entries pays them with **Pay now** on its registration list, and gets a receipt and an invoice made out to the organization. |
| **The organization signs the entries** | Optional. Dancers' entries wait until their club or organization has signed them, and the organization can pay them together. See [Organizations sign their dancers' entries](/manager-guide/entries-and-participants/#organizations-sign-their-dancers-entries). |
| **How are sign-ups approved?** | **By you**: you approve each sign-up (with card payment, the dancer pays after that). **Directly**: sign-ups are approved without you (with card payment, once paid). |
| **What is the price for?**, **Currency** and **Price** | What dancers pay, with steps for more classes if you like. |

Press **Add price group** again, and its own page opens. There you set the rest:

| Part of the page | What to do |
|---|---|
| **Classes** | Press **Edit** and tick the classes that can be entered. Nobody can sign up until there is a class. |
| **Who can enter** | Press **Edit rules** if only some may sign up. |
| **Asked at sign-up** | Press **Edit** to ask the dancers for more. |
| **Shown to dancers** | Press **Add** to write what dancers must know before they sign up. |

Every part is explained on [Prices and dates](/manager-guide/registration-periods/), also how to make
[early-bird and late prices](/manager-guide/registration-periods/#early-bird-and-late-prices).

## Step 2: Test it yourself

Register once as a dancer, the way your dancers will. Check:

- your class shows up and can be entered
- the price is right
- payment works, if you take it
- the sign-up is on the **Sign-ups** tab with the status you expect
- the email arrives. See [Emails and the check-in QR code](/manager-guide/emails/).

Then cancel the test registration.

## Step 3: Open it and tell people

Registration opens once the event is **published** and the price group's start date has passed. **Copy link** and **Print poster** on the **Overview** tab help you tell dancers and clubs. Link to
the guide for dancers: [Registering for an event](/dancer/registration-for-event/). It explains
registering with a partner and what each status means.

## Step 4: Approve registrations

On the **Sign-ups** tab:

| Status | What it means |
|---|---|
| **To approve** | Registered, not yet accepted. When you approve them yourself, every sign-up starts here. The dancer sees it as preliminary. |
| **Signed** | An optional step for your own bookkeeping, never set automatically. When the organization signs the entries, **Signed** means the organization has signed and the entry waits for payment. |
| **Approved** | Accepted. **Only approved sign-ups go onto the start list.** |
| **Rejected** | Declined by you. |
| **Cancelled** | Withdrawn by the dancer, their club, or you. |

1. Press the chip **To approve** to see only the sign-ups that wait for you. The **Overview** tab has the same number under **Needs you**.
2. Click a sign-up to open it, and choose **Approved** in the **Status** list. Or tick several and press **Change status**.
3. Press **Change and email** to tell the dancers, or **Change only**.

![The Sign-ups tab with its chips, such as To approve, and a row per sign-up](/assets/images/registration/registration-sign-ups.png)

## Step 5: Update the start list
{: #step-5-import-participants }

When registration has closed, open the **Import & export** tab and press **Update the start list…**. It
puts every approved sign-up on the start list, and shows what changed or should be taken out before
you confirm. Run it again after late approvals or cancellations.

Then assign start numbers and add the participants to the first rounds. See
[From registrations to participants](/manager-guide/entries-and-participants/#from-registrations-to-participants).

## Common problems

| Problem | Fix |
|---|---|
| Nobody can register | Check that the event is published **and** that a price group is open today. You need both. |
| A dancer cannot see or enter a class | Check the **Classes** of the price group. Then check the class's Federation Class: the dancer's age, license or dance role may not fit. The class list shows the dancer the reason. |
| A dancer asks to register after closing | Leave the dates as they are and send a link that only lets that dancer in. See [Late entry keys](/manager-guide/registration-periods/#late-entry-keys). |
| Entries stay on **Waiting for the organization** | The organization has not signed them. On the **Payments** tab, press **By organization**, then **Remind** with the number of organizations. Dancers without an organization are not held up. |
| A club says it paid, but the entry is still **Signed** | With manual payment, press **Mark paid…** on the club's row under **Payments**, **By organization**, once the money has arrived. See [Mark an organization as paid](/manager-guide/entries-and-participants/#mark-an-organization-as-paid-manual-payment). |
| A sign-up is stuck on **To approve** | The price group says that sign-ups are approved **By you**. If it is paid outside Vote4Dance, approve it once you have received the payment. |
| An online payment was abandoned | The registration is removed automatically. The dancer starts again. |
| An approved sign-up is not on the start list | Press **Update the start list…** on **Import & export** again. The chip **Not on the start list** on the **Sign-ups** tab shows which ones are missing. |
| A dancer wants a refund after cancelling | Cancelling does not refund. You refund from the **Payments** tab, which suggests an amount: see [Refund a cancelled sign-up](/manager-guide/entries-and-participants/#refund-a-cancelled-sign-up). If the dancer registered again and paid twice, see [Paid twice after cancelling](/manager-guide/entries-and-participants/#paid-twice-after-cancelling). |
