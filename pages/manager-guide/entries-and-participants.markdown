---
layout: page
title: Entries and participants
description: Approve, reject and correct entries while registration is open, follow the organizations that sign and pay, and import entries as participants.
permalink: /manager-guide/entries-and-participants/
parent: Registration and sales
nav_order: 4
help:
  manager.comp.registration.organization-signing: organizations-sign-their-dancers-entries
  manager.comp.registration.organization-signing.mark-paid: mark-an-organization-as-paid-manual-payment
  manager.comp.registration.organization-signing.reminders: send-reminders
  manager.comp.registration.places: approve-up-to-the-class-limit
  manager.comp.registration.data: data-transfer
  manager.comp.registration.start-list: when-the-start-list-and-a-registration-differ
  manager.comp.registration.start-list.refused: when-applying-is-refused
---

# Entries and participants

For organizers and their helpers who handle what comes in while registration is open. Here you approve, reject and correct entries, follow the organizations that sign and pay for their dancers, and import the approved entries as participants.

You do this on `Manager → Competition → Registration`, mostly on the **Registrations** tab; every tab is described on [Registration and check-in](/manager-guide/registration-checkin/#the-registration-page). Opening registration is on [Registration periods](/manager-guide/registration-periods/).

## Entries coming in

Every entry shows on the **Registrations** tab with a status. Only **Approved** entries become participants.

### Registration statuses

| Status | Meaning | How an entry gets there |
|---|---|---|
| **Preliminary** | Registered, not yet accepted. Not counted as a participant. | Automatic when the dancer or club registers in a period with **Manual** acceptance. |
| **Signed** | Normally an optional step for your own bookkeeping: never set automatically, and no email is sent for it. In a period where the organization signs the entries, **Signed** means the organization has signed the entry and it waits for payment (see [Organizations sign their dancers' entries](#organizations-sign-their-dancers-entries)). | By you, from the status list, or when the organization signs. |
| **Approved** | Accepted. This is the only status the import uses. | Automatic when the online payment is completed, when you mark an organization's signed entries as paid, when the period uses **Direct** acceptance, or when you or the check-in desk enter the entry, paid or not. Otherwise by you. |
| **Rejected** | Declined by the organizer. | By you. |
| **Cancelled** | Withdrawn by the dancer or club, or set by the organizer. The row is kept. | The dancer or club cancels from their account, or by you. |
| **Deleted** | Removed. Unpaid rows disappear; paid rows are kept and marked deleted. | By you. |

Things that regularly cause confusion:

- **The list opens on Preliminary and Approved together.** Change the filter in the **Status** column header to see cancelled, rejected or all entries. The filter is a viewing aid only.
- **Preliminary entries are counted above the list**, for example "2 registrations are still preliminary". Click **Show only these** to list just those.
- **Names in orange** are not an error. The row shows a **team name or custom name** instead of the dancers' names. Hover the name to see the dancers behind it. Every other row shows the dancers' names in the normal colour.
- **Online payments in progress are hidden** until they are paid. An entry whose checkout is abandoned is removed automatically.

![The Registrations tab with the notice counting preliminary registrations, the Show only these button and the Organization column](/assets/images/registration/registrations-preliminary-notice.png)

### Approve, reject or cancel an entry

1. Open the **Registrations** tab and find the entry. Use **Filter by name**, the filters in the column headers, or **Show only these** in the notice about preliminary entries.
2. Decide whether the dancers get an email about the change: tick or untick **Send email on status change** below the list (see [Emails](/manager-guide/emails/#send-email-on-status-change)).
3. Open the list in the **Status** column of the row and choose the new status, for example **Approved**.

To change several entries at once, tick their rows first and then choose the status on one of them. While rows are ticked, the change applies to the ticked rows only.

When a class has a limit on places, approving by hand can warn you first (see [Approving by hand over the limit](#approving-by-hand-over-the-limit)).

**With manual payment,** approve an entry once you have received the money. To record the payment, press the pen on the row, set **Payment** to **Yes** and press **Ok**. Then set the status to **Approved** if the entry is still **Preliminary**.

**To add an entry yourself,** press **Add registration** below the list. It opens the registration form of the Check-in app in a new tab. An entry that you or the check-in desk make is **Approved** straight away, paid or not. See [Adding classes at the door](/manager-guide/the-door/#adding-classes-at-the-door).

**To write to dancers,** tick their rows and press **Email participants** below the list. See [Email participants](/manager-guide/emails/#email-participants).

### Approve up to the class limit

When a class has a limit on places and more dancers are waiting than fit, you do not have to approve them one by one and count. The **Sign-ups by entry** tab shows how full each class is and approves the waiting dancers that fit, first come, first served, in one go.

1. Open `Manager → Competition → Registration` and the **Sign-ups by entry** tab. **How it works** at the top right of the table opens this section.
2. Look at the **Places** column of the class. The bar says how many places are taken, for example "11 of 25 · 14 free places", "15 of 15 · Full" or "No limit". The **Waiting** column counts the entries still waiting for approval.
3. Press the button on the row:
   - **Approve the 14 that fit** approves the waiting entries that fit, in the order they registered. Both the places of the class and the places of the registration period count.
   - **Approve all 10** is shown when the class has no limit.
   - A full class has no button. It says "Full · 8 waiting. Approve one by hand in the list." Approve one by hand on the **Registrations** tab if you want to let someone in.
4. A window asks "Approve the 25 that fit in …?". It lists the dancers, when they registered, their status and whether they have paid, and says how many of them have paid and which ones stay waiting because there is no room. Check the list. Only the first rows are shown; **… 19 more (show all)** shows the rest.
5. The box **Email the dancers that their sign-up is approved** is ticked every time the window opens. Untick it to approve without sending any email. A dancer who is approved in several classes gets one email.
6. Press **Approve 25**.

![The Sign-ups by entry tab with the places of each class and the button that approves the ones that fit](/assets/images/registration/places-rows.png)

![The window that asks to approve the entries that fit](/assets/images/registration/approve-confirm.png)

Click a class row to open it and see the queue before you approve: the waiting dancers in registration order, each with a tag that says whether the dancer fits. Long runs are folded, such as "… 3 to 49".

#### Jack & Jill and Mix & Match

A class danced in pairs of roles has one row with two bars, **Leaders** and **Followers**. The button reads "Approve leaders: 50, followers: 51". Leaders and followers are approved one at a time, so the difference between them never goes over the largest difference between roles that the class allows. A dancer who would unbalance the roles waits until someone of the other role has been taken in.

Open the row to see the places (for example "Leaders 52 · Followers 52 · Largest difference between roles: 1") and two queues, **Leaders** and **Followers**, each with the number waiting. The tags tell why someone waits:

| Tag | Meaning |
|---|---|
| **Fits** | There is room now. |
| **Fits once a follower has been taken in** (or a leader) | There is room as soon as someone of the other role is approved. |
| **No room: would unbalance the roles** | Approving this dancer would make the difference between leaders and followers larger than allowed. |
| **No room: role full** | There are no places left for this role. |
| **No room: class full** | There are no places left in the class (in a class without roles). |

![A Jack & Jill class opened, with the places and the two queues of leaders and followers](/assets/images/registration/places-pair.png)

#### While it approves

A window "Approving in …" shows the progress, such as "Approving 3 of 25", with the name of the dancer. Each entry is checked against the latest list just before it is approved: it must still be waiting and still fit. **Stop** ends the run after the entry being approved; those already approved stay approved and the rest stay waiting.

When it is done, a message says "25 approved in …", and "The dancers are emailed within a minute." or "No emails sent." if you unticked the box.

If something changes while it runs, for example someone else approves or cancels an entry, or an entry no longer fits, it stops with **Stopped: the list changed.** and the number approved, and names the dancer concerned. Nothing was changed for that dancer, and the rest stay waiting. Press the button again to continue. **Stopped: the list did not update in time** means the screen was slow to catch up. Try again in a moment.

The Take in button in the Check-in app works as before and does not send an email. The button here does, unless you untick the box.

#### Approving by hand over the limit

When you approve one entry on the **Registrations** tab and it would not fit, a window "Approve …?" says why:

- the entry goes over the places of the class,
- others are ahead of it in the queue and fit first, so approving it leaves room for one fewer of them, or
- it would make the difference between leaders and followers larger than allowed.

Press **Approve anyway** if you want to do it regardless, for example for a dancer you have promised a place. When you have ticked several rows, a window "Approve the 3 selected sign-ups?" lists which fit and which do not. Choose **Approve all 3**, or **Approve only the 2 that fit**.

### Paid twice after cancelling

A dancer who cancels a paid entry and registers for the same class again ends up with one entry, not two: the cancelled one is reused, so the dancer does not appear under **Cancelled**. If the dancer paid again, both payments belong to that entry.

1. Open the **Registrations** tab and click **+** to open the entry.
2. Click **Payment**.
3. The dialog lists every payment for the entry. Earlier ones are marked "Earlier payment (the registration was cancelled and made again)".
4. On the payment to give back, check the amount, add a description if you like and click **Refund**.

Earlier payments made before this was introduced are not listed under the entry. Refund those in Stripe.

### Which club a dancer represents

Each entry knows which club every dancer competes for. A dancer who belongs to more than one club can represent one club in one class and another club in a different class, so check this per entry, not on the dancer's profile.

To check it:

1. On the **Registrations** tab, the **Organization** column shows the club each entry represents. Press the **+** at the start of a row to see the club of every dancer in it.
2. For more detail, press the pen on the row to open **Edit registration**. Under **Represents** you see every dancer with their club and where that club comes from:
   - **Chosen at registration**: the dancer (or their club) picked it when registering, or a manager picked it. The federation asks for this when a dancer belongs to more than one club.
   - **Owning organization**: the team belongs to a club and always competes for it.
   - **Division license organization** or **License organization (no division match)**: the club on the dancer's federation license.
   - **From the dancer's profile**: the club the dancer is a member of, used when none of the above applies. A dancer who belongs to several clubs is shown with their main club.

To have a participant shown with a different club name, for example on the speaker's screen, type it in the two **Organizations** fields below **Represents** (short names and full names). They show the club in grey; leave them empty to keep it.

The club shown here is the one **Update/import participants** gives the participant. If the entry is already imported (the **Imported** check), run **Update/import participants** again after a change, so the participant gets the new club.

#### Change the club a dancer represents

In Scrutineer (Beta), a dancer who belongs to more than one club gets a list under **Represents** instead of a line of text. The classic Manager shows the club as text only. Use the list when a dancer or parent picked the wrong club when registering:

1. In Scrutineer (Beta), open **Edit registration** on the entry.
2. Under **Represents**, open the list next to the dancer and choose the club they compete for in this entry. Only clubs that have approved the dancer as a member are listed.
3. Press **Ok**.

The change applies to this entry only. If the dancer has the same mix-up in other classes, change each of those entries too. To go back to the club Vote4Dance finds on its own (for example the one on the dancer's license), clear the list with the **×** and press **Ok**.

![Represents in Edit registration, with a list to choose the club of a dancer who belongs to two clubs](/assets/images/registration/edit-registration-represents.png)

A dancer who belongs to only one club, and every dancer in a team owned by a club, is shown as text.

## Organizations sign their dancers' entries

Some events want the club to vouch for its dancers. When you switch this on for a registration period, an entry that a dancer registers waits until the dancer's organization (club, school or other organization) has signed it. The organization can also pay all its entries together, in one payment, instead of every dancer paying separately.

Dancers who have no organization are not held up: their entries skip signing, and the dancers pay themselves.

You set this up and follow it in **Scrutineer (Beta)**, the new version of the Manager app. The classic Manager has no switch for it and no **Mark paid** button. To open Scrutineer (Beta), tap the **Scrutineer** tile marked **Beta** under **Functions** on your event page, or press **Try new version** at the top of the classic Manager.

### Set it up

1. In Scrutineer (Beta), open the competition's Registration page and the **Registration periods** tab.
2. Open the period with **Edit registration period**.
3. Pick the **Payment type**: **Online payment** (recommended) or **Manual payment**. Online payment is recommended because payments are checked off automatically.
4. Switch on **The organization signs the entries**. The text under it says: "Dancers' entries wait until their organization signs."
5. Under **Who pays?**, choose:
   - **The organization, together**: the organization pays all its signed entries in one payment. With online payment it pays by card when it signs. With manual payment it pays you in one payment.
   - **Each dancer**: dancers pay one by one, by card with online payment, or as you describe in **Description** with manual payment.
6. With **Manual payment** and **The organization, together**, fill in **Payment instructions to organizations**, for example an account number, IBAN or Swish number and what to write as the reference. Organizations see the text when they sign, together with the amount and their reference.
7. Press **Save changes**.

**Who pays?** is not shown for a period that is **Free of charge**.

![A registration period with Manual payment, The organization signs the entries switched on, Who pays? set to The organization, together, and payment instructions](/assets/images/organization-signing/1-period-signing.png)

*The organization signs the entries, and pays them together by manual payment.*

**In the event checklist of Scrutineer (Beta).** The payment step recommends **Take payment online (Stripe)**: payments are checked off automatically, the money goes straight to your account, and organizations get a receipt and an invoice. If you can't take payment online, choose **Take payment manually**. Then you check off each payment yourselves. If you imported your entries and take no sign-ups in Vote4Dance, you don't need a payment setup: the step is then **Optional** and the checklist moves on to the next step.

### What the organization sees

- **Online payment, the organization pays:** it presses **Sign and pay**, pays by card in the next step, and gets a receipt and an invoice made out to the organization.
- **Manual payment, the organization pays:** it signs, then sees the amount to pay, a reference (the organization's short name and the event number) and your payment instructions. It pays you outside Vote4Dance, and you mark it paid.
- **Each dancer pays:** the organization only signs. The dancers pay themselves once the entry is signed.

The guide for the club is [Signing your members' entries](/school-club/registration-for-event/#signing-your-members-entries). The dancers see **Waiting for the organization** on their entry: see [When your organization signs your entry](/dancer/my-registration/#when-your-organization-signs-your-entry).

### Follow the entries

On the **Sign-ups** tab of Scrutineer (Beta), filter by:

| Filter | Shows |
|---|---|
| **Waiting for the organization** | Entries the organization has not signed yet |
| **Signed** | Signed by the organization, not yet paid |
| **Approved** | Accepted. Payment alone approves a signed entry, so it is **Approved** once it is paid |
| **Declined** | Entries the organization declined, shown as **Declined by the organization** |

A notice above the list counts the entries waiting for their organization to sign, and the signed entries waiting for payment.

![The Sign-ups tab with the filters All, Waiting for the organization, Signed, Approved and Declined, and an approved entry that is paid](/assets/images/organization-signing/5c-signups.png)

On the **Organizations** tab, each organization has one row with **Dancers**, **Signed**, **Waiting for the organization**, **Outstanding** (only signed entries count), **Paid** and a **Status** such as **Waiting for payment**.

![The Organizations tab with signed, waiting, outstanding and paid per organization, and the Mark paid button](/assets/images/organization-signing/5a-organizations.png)

The classic Manager has no filter for this. On its **Registrations** tab, an entry that waits for its organization is **Preliminary**, a signed one is **Signed** and a declined one is **Cancelled**. Its notice about preliminary registrations counts the waiting entries too: leave them until the organization has signed.

### See the dancers' ages

To split a class that has grown too big by age, for example 12–14 into 12 and 13–14, look at the **Age** column on the **Sign-ups** tab of Scrutineer (Beta). It shows each dancer's age in the year of the competition, youngest first, for example `12, 14` for a couple. It counts the year only, from the year each dancer was born, so a dancer born in 2012 is 14 at a competition in 2026.

1. Open the **Sign-ups** tab and filter on the class with the filter in the **Class name** heading.
2. Press the **Age** heading to sort. The list is ordered by the oldest dancer in the entry, then by the youngest. Press it again to reverse the order. Entries where no dancer has a birth date come last either way.

   ![The Sign-ups tab sorted by Age, with the heading's explanation: each dancer's age in the competition year, sorted by the oldest dancer, then the youngest](/assets/images/registration/registration-age-column.png)

3. Tick the entries that go to the other class, press **Move to class** under the list, choose the class and press **OK**. If an entry cannot be moved, or the federation's rules warn about the move, the message names the entry; the others are still moved, and the ones that were refused stay ticked. Two kinds of entry are left alone and named in the message:
   - an entry that is already in that class (**Already in that class**);
   - an entry that is already in **Participants** (**Already in Participants, move them there**). Move the participant in **Participants** instead, so the entry and the participant stay in the same class.

   ![Move to class with two entries of Single Standard U/14 A B ticked and Single Standard u/16 A B chosen](/assets/images/registration/registration-move-to-class.png)

Do this before you import the entries as participants: once an entry is in **Participants**, **Move to class** leaves it where it is.

The column is there when at least one dancer in the event has a birth date, and it is hidden on narrow screens.

### Mark an organization as paid (manual payment)

With online payment, a card payment marks the entries paid on its own. With manual payment, mark them yourself when the money has arrived:

1. In Scrutineer (Beta), open the **Organizations** tab and press **Mark paid** on the organization's row.
2. In **Mark as paid?**, check the number of signed entries and the amount. Entries still waiting for the organization are not included, and the dialog says how many.
3. Set **Payment received** to the date the money arrived.
4. Press **Mark paid**.

All the organization's signed entries that are not yet paid are marked paid at once, and become **Approved**.

![Mark as paid with the organization, its signed entries and amount, and the Payment received date](/assets/images/organization-signing/5b-mark-paid.png)

### Send reminders

On the **Organizations** tab of Scrutineer (Beta), press **Send reminder to all**, or tick organizations and press **Send reminder to selected**. Check the count in the confirmation and press the send button (for example **Send 3 reminders**). A reminder goes to:

- organizations that still have entries to sign, and organizations that still have to pay,
- dancers who are still waiting for their organization, who are told there is nothing for them to do.

The **Last sent (organization)** column shows when an organization was last reminded.

### If an organization declines

The entry is withdrawn. The dancers get an email, and **My registration** shows **Declined by the organization** and tells them to contact their organization. A declined entry shows under the **Declined** filter. If it was a mistake, the dancers register again, and the organization signs the new entry.

## From registrations to participants

Entries and participants are two different lists. An entry is what the dancer or club submitted. A participant is a row in the competition's lineup that rounds, start numbers, heats and results are built on. Nothing moves between them until you run the import.

### Update/import participants

The import takes **every Approved entry in the competition**, whatever filter you have set in the table.

1. On the **Registrations** tab, press **Update/import participants** below the list. When approved entries are waiting, the same button is also in a notice above the list, for example "3 approved registrations are not imported yet". The button below the list is greyed out while rows are ticked.
2. The **Import registrations** window opens. A line at the top says how many approved entries matched.
3. Read the groups. Click a group to see what is in it:
   - **Added Participants**: new participants.
   - **Changed Participants**: participants whose entry changed. Click a participant to see each change with its old and new value, for example "Year of birth (Lisa Shegai): empty -> 2012".
   - **Removed Participants**: participants that no longer have an approved entry.
   - **Registration cancelled: withdraw from the start list**: participants already in a round whose registration was cancelled. They are withdrawn as **Registration cancelled**, so their rounds are worked out again as for any withdrawal.
   - **Registered again: back on the start list**: participants withdrawn as **Registration cancelled** whose registration is active again. They are put back.
   - **Warning Participants**: participants the import has a remark about.
   - **Added Class**: classes the import would create.
4. Every group is ticked except **Removed Participants**, which you tick when those participants should go. Untick a group you do not want applied. If you untick **Added Class**, untick **Added Participants** as well. Otherwise nothing is imported, and the message is "Some participants are in a class that isn't in the competition. Tick the new classes in the import, or untick those participants."
5. Press **OK**. "Registrations imported successfully" confirms it. Close the window.

If no entry is approved, nothing opens and the message is "No approved registrations to import yet."

What the import does:

- It creates one participant per approved entry, with the dancers' names, clubs, years of birth, federation ids and class. Start numbers are left at 0.
- It updates participants whose entry changed (a new partner, a new club, a renamed team). Only the fields the entry knows about are touched, so start numbers and check-in state survive a new run.
- Under **Changed Participants** it lists only the participants where something the import saves is different. Running the import again to add new entries leaves everyone already imported untouched, and keeps their order in the class.
- Under **Removed Participants** it lists every participant that no longer has an approved entry. That includes entries that were cancelled or rejected after an earlier import. If you leave the group ticked, those participants are deleted from the lineup. A participant who is already in a round, or who dances as part of a couple or team in a partnering competition, is never deleted this way and is not listed: take them out of their rounds first if they really should go.
- It does not send any email.

You can run it as often as you like. The normal rhythm is once when the period closes, and once more after late approvals or cancellations.

The **Imported** check in the list means "the entry and the lineup agree": an approved entry has its participant, or a cancelled one has none. An approved entry without the check, or a cancelled one with a participant still in place, is the signal to run the import again. The notice above the list counts the approved entries that are not imported yet, whether they came from the dancer, the club or the check-in desk on the day. Once an entry is imported, dancers can no longer edit it themselves; a manager edits it.

Things to know:

- Run the import on the **competition**, not on the parent event. A multi-day event with child competitions imports per competition.
- Do not mix CSV-imported participants and the import from registrations in the same competition. Participants that did not come from an entry are listed under **Removed Participants**.

### Changes from dancers and clubs

Dancers, parents and clubs never change the start list themselves. When they cancel a registration, move it to another class or change its dancers, the registration changes, but the participant on the start list stays as it is. The change waits for you on the **Sign-ups** tab, and the next **Update/import participants** applies it. Why it helps: nobody disappears from a heat or a lineup without you knowing, and a change pressed by mistake can still be talked through before it reaches the start list.

1. Open the **Sign-ups** tab and click **Differs from start list** above the list. A cancelled registration whose participant is still on the start list shows **Cancelled, still on the start list**; a changed class or changed dancers show under the class or the names (see [When the start list and a registration differ](#when-the-start-list-and-a-registration-differ)).
2. Press **Update/import participants**.
3. In the window, a cancelled registration's participant is under **Removed Participants** when it is in no round yet (tick the group to take it out), or under **Registration cancelled: withdraw from the start list** when it is already in a round.
4. Press **OK**.

What you and other event staff change on the **Sign-ups** tab, and what the check-in desk changes, still reaches the start list at once, as before.

![The Sign-ups tab filtered on Differs from start list: two cancelled registrations still on the start list, and one registered again after its entry was withdrawn](/assets/images/registration/changes-wait-sign-ups.png)

![The Import registrations window with the groups Registration cancelled: withdraw from the start list and Registered again: back on the start list](/assets/images/registration/changes-wait-import.png)

### After the import

1. Open `Competition → Participants` and check the lineup per class. Add or correct participants by hand if needed.
2. Assign start numbers. See [Start numbers](/manager-guide/start-numbers/). Do this **before** the next step.
3. Open `Classes`, then the class and its rounds, and press **Add participants**. It puts the class's participants into the first round. The button only appears when the class has participants that are not yet in the round.
4. Plan the rounds on days, floors and times under `Event → Schedule` (see [Schedule and conflicts](/manager-guide/schedule/)). The schedule can be built before the import, but participant counts, heat counts and estimated end times only fill in once the participants exist and are in rounds.
5. Check the organizations in, then run the rounds. See [Organization check-in](/manager-guide/organization-check-in/) and [Live operations](/manager-guide/live-operations/).

### When the start list and a registration differ

After the import, each entry stays linked to its participant on the start list. Plans change once the lineup is built: you move a couple to another class, a partner is replaced, a dancer falls ill. You make those changes in `Competition → Participants`, and the **Sign-ups** tab of Scrutineer (Beta) shows them on the registration they came from. You see at once which registrations no longer match what is danced, and you decide which of them to bring in line.

Why it helps: the registration is what the dancers see on **My registration**, and what invoices and registration reports are built on. Keeping it in step with the start list means you don't enter the same change twice, and nothing that was paid is moved or re-priced unless you choose to.

What you see on a registration:

| What changed on the start list | What the registration shows |
| --- | --- |
| The entry is withdrawn | A tag after the status with the reason, for example **Withdrawn · Sickness**. Hover over it to see that the registration itself still stands, for example "Withdrawn on the start list. The registration is still approved." The tag is grey when the registration was cancelled too, so the two agree. |
| The dancer, a parent or their club cancelled the registration, and the entry is still on the start list | An orange **Cancelled, still on the start list** tag after the status. The entry stays until you import registrations again (see [Changes from dancers and clubs](#changes-from-dancers-and-clubs)). |
| The entry was withdrawn as **Registration cancelled**, and the registration is active again | The withdrawal tag, with the hint that the next import puts the entry back. |
| The entry is disqualified | A **Disqualified** tag after the status. |
| The entry is in another class | Under the class: **On the start list in** and the class, with **Apply to registration**. |
| The entry has other dancers | Under the names: **Start list has other dancers:** and their names, with **Apply to registration**. |

A withdrawn or disqualified entry does not change the registration: it keeps its status and its payment. If the registration should be cancelled as well, cancel it as usual (see [Approve, reject or cancel an entry](#approve-reject-or-cancel-an-entry)).

![The Sign-ups tab filtered on Differs from start list, with a registration whose entry is in another class and one whose entry has other dancers](/assets/images/registration/differs-from-start-list.png)

![A registration whose entry is withdrawn on the start list, with the tag Withdrawn · Sickness after its status](/assets/images/registration/withdrawn-tag.png)

#### Apply the start list to one registration

1. Open the **Sign-ups** tab. To see only the registrations that differ, click **Differs from start list** next to **All** above the list. The number in brackets says how many there are.
2. On the registration, click **Apply to registration** under the class or the names.
3. A window asks "Apply the start list to …'s registration?" and says what will change: that the registration moves from one class to the other, or which dancers it gets instead of which. Dancers who come in will see the entry on their **My registration**; dancers who leave no longer will. It also says that payment and price stay as they are, and that the entry on the start list does not change.
4. Click **Apply**. The registration now shows the start list's class or dancers, and the line under it is gone.

No e-mail is sent to the dancers.

![The window that asks to apply the start list to one registration](/assets/images/registration/apply-confirm.png)

#### Apply the start list to several registrations

1. Tick the registrations you want to bring in line. **Differs from start list** helps you find them.
2. Click **Apply start list to registration** at the bottom of the list. The number in brackets is how many rows are ticked.
3. A window lists each registration and what will change for it. A ticked row that has nothing to apply, for example because it already matches the start list or is not on the start list, is listed as skipped with the reason.
4. Click **Apply to** and the number. A message says how many registrations were applied and lists the ones that were skipped, each with its reason. The others are applied even when some are skipped.

![The result after applying the start list to several registrations, with one skipped](/assets/images/registration/apply-bulk-result.png)

#### When applying is refused

The same dancers cannot have two registrations in one class. If they already have a registration in the class their entry dances in, the registration is not changed, and the row says, for example, "Not applied: Sara Holm already has a registration in Modern Clipdance Mini Kids Rising Talent." followed by "Cancel the one you don't need, then apply again."

1. Click **Show it** to jump to the other registration.
2. Decide which of the two registrations to keep, and cancel the other one (see [Approve, reject or cancel an entry](#approve-reject-or-cancel-an-entry)). Check what was paid on each before you cancel.
3. Go back to the first registration and click **Apply to registration** again.

In a bulk apply, such a registration is listed as skipped with "already registered in" and the class.

![A registration where applying was refused because the dancers already have a registration in that class](/assets/images/registration/apply-refused.png)

## Team image upload

A couple or team can have one image. Replace or remove it as needed.

Where to upload:

- `Manager → Competition → Registration`: press the pen on the entry to open **Edit registration**, then use the **Image** field.
- `Manager → Competition → Participants`: edit the participant, then use the **Image** field.
- At the registration desk: the participant's page in the Check-in app has an **Image** field.

The file must be a JPG or PNG, smaller than 15 MB. Otherwise the upload is refused with "You can only upload JPG/PNG files!" or "Image must be smaller than 15MB!".

### A photo booth at the registration desk

1. Prepare a small booth area with stable lighting, a fixed camera distance and a clean background.
2. Use a green screen if you want easy background removal afterwards.
3. Open the couple or team on the desk's device and go to the **Image** field.
4. Press **Upload** and choose the photo. On a phone or tablet, the file picker may offer the camera.

For screens and match presentations, a PNG with a transparent background gives the best result. If you use green screen photos, remove the background before the upload and export a transparent PNG. Keep the subject centered, with head and upper body clearly visible.

## Data transfer

The **Data transfer** tab of the Registration page has four parts:

| Part | What it does |
|---|---|
| **Import registrations** | Upload a CSV file of participants: click the upload area or drag the file onto it. The preview is the same as for [Update/import participants](#updateimport-participants). You can upload the same file again: existing participants are updated, deleted ones removed and new ones added. In the preview, **Warning Participants** can say **Missing class name**, **Duplicate start number** or "Text too long, will be shortened to 128 characters". Use this for events without online registration, not together with the import from registrations. |
| **Download results** | **Download .csv file** and **Download partial average** download the results as files. See [Download the result files](/manager-guide/post-event/#download-the-result-files). The partial average file holds, for each round a participant danced, the average of the judges' scores for each part: see [What is in the partial average file](/manager-guide/post-event/#what-is-in-the-partial-average-file). |
| **Reset results** | Removes all results and takes the participants out of the rounds. Keeps participants, rounds and judges. Only available while the event is **Hidden**. |
| **Delete registrations** | Deletes all participants. Keeps rounds and judges. Only available while the event is **Hidden**. Do not use it once online check-in has started. |

## Troubleshooting

| What you see | What it means | What to do |
|---|---|---|
| "2 registrations are still preliminary" above the list | Entries are registered but not accepted. They are not imported. | Set each one to **Approved**; with manual payment, once the money has arrived. **Show only these** lists them. |
| "3 approved registrations are not imported yet" | Approved entries have no participant yet. | Press **Update/import participants**. |
| An approved entry has no **Imported** check, or a cancelled entry still has a participant | The entries and the lineup do not agree. | Run **Update/import participants** again. |
| "Some participants are in a class that isn't in the competition. Tick the new classes in the import, or untick those participants." | You unticked **Added Class** and left **Added Participants** ticked. | Tick both groups, or untick both. |
| **Removed Participants** lists participants you added by hand or by CSV | They have no approved entry, so the import wants to remove them. | Untick **Removed Participants** before you press **OK**. Do not mix the two ways of adding participants in one competition. |
| The pen and **Update/import participants** are greyed out | Rows are ticked in the list. | Untick the rows. |
| A dancer cannot change their entry: "This registration has been imported to the competition. Details can only be changed by a scrutineer." | The entry is imported. | Change it for them with the pen on the row, then import again. |
| "This entry was paid online, so it cannot be marked unpaid. An online payment can only be refunded, from the payment's details." | You set **Payment** to **No** on an entry that was paid by card. | Open the row, press **Payment** and use **Refund**. |
| In Scrutineer (Beta), entries stay on **Waiting for the organization** | The organization has not signed them. | Press **Send reminder to all** on the **Organizations** tab. See [Send reminders](#send-reminders). |
