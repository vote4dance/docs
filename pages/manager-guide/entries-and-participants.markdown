---
layout: page
title: Entries and participants
description: "Approve, reject and correct sign-ups while registration is open, follow the clubs that sign and pay, and bring the approved sign-ups into Participants."
permalink: /manager-guide/entries-and-participants/
parent: Registration and sales
nav_order: 4
help:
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

For organizers and their helpers who handle what comes in while registration is open. Here you approve, reject and correct sign-ups, follow the clubs that sign and pay for their dancers, and bring the approved sign-ups into **Participants**, the start list.

You do this on the **Registration** page, mostly on its **Sign-ups** tab; every tab is described on [Registration and check-in](/manager-guide/registration-checkin/#the-registration-page). Opening registration is on [Registration periods](/manager-guide/registration-periods/).

## Entries coming in

Every sign-up shows on the **Sign-ups** tab with a status. Only **Approved** sign-ups go onto the start list.

### Registration statuses

| Status | Meaning | How a sign-up gets there |
|---|---|---|
| **Preliminary** | Registered, not yet accepted. Not on the start list. | Automatic when the dancer or club registers in a period with **Manual** acceptance. |
| **Signed** | An optional step for your own bookkeeping; no email is sent for it. Where the club signs the entries, it means the club has signed and the sign-up waits for payment (see [Organizations sign their dancers' entries](#organizations-sign-their-dancers-entries)). | By you, or when the club signs. |
| **Approved** | Accepted. Only approved sign-ups are brought into Participants. | Automatic when the online payment is completed, when you mark a club's signed entries as paid, when the period uses **Direct** acceptance, or when you or the check-in desk enter the sign-up, paid or not. Otherwise by you. |
| **Rejected** | Declined by the organizer. | By you. |
| **Cancelled** | Withdrawn by the dancer or club, or set by the organizer. The row is kept. | The dancer or club cancels from their account, or by you. |
| **Deleted** | Removed. Unpaid rows disappear; paid rows are kept and marked deleted. | By you. |

Good to know:

- **The list opens on Preliminary and Approved together.** Change the filter in the **Status** column header to see the others. The filter is a viewing aid only.
- **Preliminary sign-ups are counted above the list**, for example "2 registrations are still preliminary". Press **Show only these** to list just those.
- **Names in orange** are not an error. The row shows a **team name or custom name** instead of the dancers' names. Hover the name to see the dancers behind it.
- **Online payments in progress are hidden** until they are paid. A sign-up whose checkout is abandoned is removed automatically.

![The Sign-ups tab with the notice counting preliminary registrations, the Show only these button and the Organization column](/assets/images/registration/registrations-preliminary-notice.png)

### Approve, reject or cancel an entry

1. Open the **Sign-ups** tab and find the sign-up. Use **Filter by name**, the filters in the column headers, or **Show only these** in the notice about preliminary sign-ups.
2. Decide whether the dancers hear about it. With **Email dancers when I change a status** ticked below the list, every change asks whether to email them (see [Emails](/manager-guide/emails/#email-dancers-when-you-change-a-status)). Unticked, no email is sent.
3. Open the list in the **Status** column of the row and choose the new status, for example **Approved**. With the box ticked, press **Change and email** or **Change only**.

To change several sign-ups at once, tick their rows first and then choose the status on one of them. While rows are ticked, the change applies to the ticked rows only.

When the class has [places](/manager-guide/registration-periods/#places-for-the-check-in-desk) and approving would go over them, or others are ahead in the queue, a window asks first (see [Approving by hand over the limit](#approving-by-hand-over-the-limit)).

**With manual payment,** approve a sign-up once you have received the money. To record the payment, press the pen on the row, set **Payment** to **Yes** and press **Ok**. Then set the status to **Approved** if it is still **Preliminary**.

**To add a sign-up yourself,** press **Add registration ↗** below the list. It opens the registration form of the Check-in app in a new tab. A sign-up that you or the check-in desk make is **Approved** straight away, paid or not. See [Adding classes at the door](/manager-guide/the-door/#adding-classes-at-the-door).

**To write to dancers,** tick their rows and press **Email participants** below the list. See [Email participants](/manager-guide/emails/#email-participants).

### See the dancers' ages

To split a class that has grown too big by age, use the **Age** column on the **Sign-ups** tab. It shows each dancer's age in the year of the competition, youngest first, for example `12, 14` for a couple: a dancer born in 2012 is 14 at a competition in 2026.

1. Filter on the class with the filter in the **Class name** heading.
2. Press the **Age** heading to sort. The list is ordered by the oldest dancer in the sign-up, then by the youngest. Press it again to reverse the order. Sign-ups where no dancer has a birth date come last either way.

   ![The Sign-ups tab sorted by Age, with the heading's explanation: each dancer's age in the competition year, sorted by the oldest dancer, then the youngest](/assets/images/registration/registration-age-column.png)

3. Tick the sign-ups that go to the other class, press **Move to class** under the list, choose the class and press **OK**. If a sign-up cannot be moved, or the federation's rules warn about the move, the message names it; the others are still moved, and the refused ones stay ticked. Two kinds are left alone and named in the message:
   - a sign-up that is already in that class (**Already in that class**);
   - a sign-up that is already in **Participants** (**Already in Participants, move them there**). Move the entry on the **Participants** page instead, so the sign-up and the entry stay in the same class.

   ![Move to class with two sign-ups ticked and the class to move them to chosen](/assets/images/registration/registration-move-to-class.png)

Do this before you bring the sign-ups into Participants. The column is there when at least one dancer in the event has a birth date, and it is hidden on narrow screens.

### How many dancers a team has

A small group or formation often signs up its whole squad and then skips the dancers who sit a class out, or replaces one with another dancer. The **Dancers** column on the **Sign-ups** tab says how many dance the class: a skipped dancer is not counted, and a replacement is counted instead of the dancer they replace. It is the same number the payment, the names you see when you hover the team's name, and the **Age** column go by.

![The Sign-ups tab with the Dancers column: 7 for two small groups, and 24 · 2 replaced, 20 · 2 replaced and 24 · 1 replaced for three formations](/assets/images/registration/registration-dancers-column.png)

When dancers were skipped or replaced, the number is followed by how many, for example **24 · 1 skipped**. To see who:

1. Press **+** in front of the team on the **Sign-ups** tab. The line at the top says how many dancers dance this class.
2. The whole team is listed below it. A dancer who sits the class out is crossed out and tagged **Skipped**.

   ![An opened formation: 24 dancers dance this class, and one dancer of the team is crossed out with the tag Skipped](/assets/images/registration/registration-team-skipped-dancer.png)

3. A dancer who was replaced is crossed out and tagged **Replaced by** with the name of the new dancer. The dancers who came in are listed after the team, tagged **Replaces** with the name of the dancer they took over from, or **Added** when they came in on top.

   ![An opened formation with two dancers crossed out and tagged Replaced by, and the two new dancers at the end tagged Replaces](/assets/images/registration/registration-team-replaced-dancers.png)

The column is there when at least one sign-up has three or more dancers; solos and couples show no number. It is hidden on narrow screens.

### Sign-ups that break a rule

Dancers can't register for a class the rules don't let them into. A sign-up can still end up there, for example when it was made before the federation set the rule, when you or the check-in desk added it, or when the dancers' points or licenses have changed since. Such sign-ups get an orange tag next to the name: **Two classes in one category**, a tag about points such as **Points too high**, or **Breaks a rule** for anything else.

1. On the **Sign-ups** tab, click **Breaks a rule** above the list. The number in brackets says how many sign-ups it is. Click **All** to see every sign-up again. When no sign-up breaks a rule, the button isn't there.

   ![The Sign-ups tab filtered on Breaks a rule: a solo dancer and a couple, each in two age groups, with the explanation of the tag](/assets/images/registration/breaks-a-rule.png)

2. Hover the tag to read which rule it is. On a phone, press it.
3. Decide with the dancers what to do. You can move the sign-up to another class, or set it to **Cancelled** (see [Approve, reject or cancel an entry](#approve-reject-or-cancel-an-entry)).

These rules are checked, the same ones as when someone registers:

- **The federation's rules for the class:** age group, number of dancers, class membership, license, club membership and points.
- **One class per category:** one age group and one level for each dancer or team, where the federation has set it (see [One class per category](/federation/registration-for-event/#one-class-per-category)). An extra class the federation allows, such as a Senior A couple also dancing Adult A, gets no tag.
- **Your own rules** for the registration period and the class.
- **A dancer in the same class twice,** with two teams.

Good to know:

- The tag only tells you. Sign-ups stay as they are until someone changes them.
- Licenses kept in another system are not looked up again; the license saved in Vote4Dance counts.
- A competition is checked until its day has passed. Points won at the competition itself don't count against its own sign-ups.
- Participants already on the start list are checked too, on [Problems](/manager-guide/validator/#participants-that-break-a-rule).

### Sign-ups in an extra class (doubling)

When the federation allows doubling, a team can dance an extra class beside its ordinary one, such as a Grand Senior A couple also dancing Senior A. The sign-up in the extra class gets a gray **Doubling** tag next to the name on the **Sign-ups** tab, so you can tell it from two classes entered by mistake.

1. Hover the tag to read which ordinary class it goes with. On a phone, press it.

   ![The Sign-ups tab with a couple in two classes; the extra class has the tag Doubling, which names the ordinary class](/assets/images/registration/doubling-tag.png)

2. Keep the sign-up in the ordinary class for as long as the team dances the extra one. If you cancel or move it, the **Doubling** tag goes away, and the sign-up that is left may get a tag for breaking a rule instead.

Which classes can be doubled is set by the federation (see [Doubling: extra classes](/federation/divisions/#doubling-extra-classes)).

### Approve up to the class limit

When a class has a limit on places and more dancers are waiting than fit, you do not have to approve them one by one and count. The **Sign-ups by entry** tab shows how full each class is and approves the waiting dancers that fit, first come, first served, in one go.

1. On the **Registration** page, open the **Sign-ups by entry** tab. **How it works** at the top right of the table opens this section.
2. Look at the **Places** column of the class. The bar says how many places are taken, for example "11 of 25 · 14 free places", "15 of 15 · Full" or "No limit". The **Approved** column counts the sign-ups that are in the class, and the **Waiting** column counts the sign-ups still waiting for approval.
3. Press the button on the row:
   - **Approve the 14 that fit** approves the waiting sign-ups that fit, in the order they registered. Both the places of the class and the places of the registration period count.
   - **Approve all 10** is shown when the class has no limit.
   - A full class has no button. It says "Full · 8 waiting. Approve one by hand in the list." Approve one by hand on the **Sign-ups** tab if you want to let someone in.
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

A window "Approving in …" shows the progress, such as "Approving 3 of 25", with the name of the dancer. Each sign-up is checked against the latest list just before it is approved: it must still be waiting and still fit. **Stop** ends the run after the sign-up being approved; those already approved stay approved and the rest stay waiting.

When it is done, a message says "25 approved in …", and "The dancers are emailed within a minute." or "No emails sent." if you unticked the box.

If something changes while it runs, for example someone else approves or cancels a sign-up, or a sign-up no longer fits, it stops with **Stopped: the list changed.** and the number approved, and names the dancer concerned. Nothing was changed for that dancer, and the rest stay waiting. Press the button again to continue. **Stopped: the list did not update in time** means the screen was slow to catch up. Try again in a moment.

**Take in** in the Check-in app does not send an email (see [Places and the waiting list](/manager-guide/the-door/#places-and-the-waiting-list)). The button here does, unless you untick the box.

#### Approving by hand over the limit

When you approve one sign-up on the **Sign-ups** tab and it would not fit, a window "Approve …?" says why:

- the sign-up goes over the places of the class,
- others are ahead of it in the queue and fit first, so approving it leaves room for one fewer of them, or
- it would make the difference between leaders and followers larger than allowed.

Press **Approve anyway** if you want to do it regardless, for example for a dancer you have promised a place. When you have ticked several rows, a window "Approve the 3 selected sign-ups?" lists which fit and which do not. Choose **Approve all 3**, or **Approve only the 2 that fit**.

### Refund a cancelled sign-up

Cancelling never refunds anything by itself, whoever cancels: you decide whether the dancer gets money back. When you open the payment of a cancelled sign-up, Scrutineer suggests an amount: **what was paid, less what the remaining classes cost**.

An example, in a registration period where one class costs SEK 250 and two or more cost SEK 375:

| The dancer paid SEK 375 for four classes and | The remaining classes cost | Suggested refund in all |
|---|---|---|
| cancels two of them | SEK 375 | Nothing |
| cancels three of them | SEK 250 | SEK 125 |
| cancels all four | Nothing | SEK 375 |

**To refund it:**

1. On the **Sign-ups** tab, open the filter on the **Status** column, tick **Cancelled** and press **OK**.
2. Click **+** on the sign-up to open it, then **Payment**.
3. Read the suggestion for this class, then press **Refund…**. The suggested amount is filled in. When nothing is suggested, the amount is empty.
4. Change the amount if you have agreed on something else, for example to keep a fee. You can refund up to the amount after **Max**.
5. Press the **Refund** button and confirm.
6. If another class of the same payment was cancelled too, open it through its link in the dialog and refund its part as well.

![The Payment dialog of a cancelled sign-up: one payment of SEK 375 for 4 entries, each with the price it was sold for, and SEK 125 filled in as the refund](/assets/images/registration/refund-cancelled-dialog.png)

Good to know:

- **Each class shows what it was sold for.** With a price for several classes, the classes are priced in the order they were registered: the first at the full price, the next at what it added. In the example they are SEK 250, 125, 0 and 0, so a class can cost SEK 0 without being free of charge. For a couple, the prices of both dancers are added together.
- **Several cancelled classes in one payment.** Each cancelled class gets its own part of the suggestion. In the example, a dancer who cancels all four gets SEK 250, 125, 0 and 0: SEK 375 in all. A line such as "Latin Solo E-klass A was cancelled too: SEK 125 if you refund it." has a link to the other class. You can also refund everything from one class: type the whole sum, up to **Max**.
- **Older payments** are shown as they were recorded: the payment split evenly over its classes, or **Amount not recorded**. The suggestion works for them too.
- **If you have changed the prices** of the registration period since the dancer paid, check the suggestion. It uses the prices the period has now.
- **If a dancer in a couple was replaced** after the payment, check the suggestion too. It counts the classes of the dancers who are in the couple now, and can be too high.

### When a refund doesn't go through

A refund can look done and still fail afterwards, sometimes days later. The usual reason is that the card has been closed. The dancer then gets nothing, and the money goes back to your Stripe account.

Vote4Dance takes the failed refund off the sign-up's payment, so it no longer counts as refunded. If you made other refunds of the same payment, they stay. You don't get a message about it, so look at the sign-up if a dancer says that the money never came.

**To see what happened:**

1. Find the sign-up on the **Sign-ups** tab and click **+** to open it.
2. Look for **refund-failed** in its history, with the date, the amount and, when Stripe gives one, the reason. The amount is in the currency's smallest unit: 12500 is SEK 125. Press **Show more** if the line isn't there.

**To pay the dancer back:**

- If the card has been closed, refunding to it again will fail again. Agree with the dancer on another way, such as a bank transfer. Vote4Dance doesn't know about money you pay outside it, so the payment is still shown as not refunded.
- Otherwise, refund it again from **Payment**, as above.

### Paid twice after cancelling

A dancer who cancels a paid sign-up and registers for the same class again ends up with one sign-up, not two: the cancelled one is reused, so the dancer does not appear under **Cancelled**. If the dancer paid again, both payments belong to that sign-up, and the first one is money you should give back. The amount is worked out as for [any cancelled sign-up](#refund-a-cancelled-sign-up): what was paid in all, less what the classes the dancer still has cost.

**Find the sign-ups paid twice.** On the **Sign-ups** tab, the **Payment** column shows an orange tag such as **Paid twice · SEK 150 to refund** on such a sign-up. Hover the tag to see when the sign-up was cancelled and how much of the first payment is to be refunded.

![Two sign-ups of one dancer on the Sign-ups tab; the Standard one has the orange tag Paid twice · SEK 150 to refund in the Payment column](/assets/images/registration/paid-twice-signups-tag.png)

![The tag's explanation: the sign-up was cancelled after it was paid, then registered and paid again, and how much of the first payment is to be refunded](/assets/images/registration/paid-twice-tooltip.png)

To list only these sign-ups, open the filter on the **Payment** column, tick **Paid twice, to refund** and press **OK**.

![The Payment column's filter with Yes, No and Paid twice, to refund](/assets/images/registration/paid-twice-payment-filter.png)

Once you have refunded it, the tag turns grey and reads, for example, **Paid twice · SEK 150 refunded**. A cancelled sign-up that kept its payment gets a grey tag such as **Cancelled · paid SEK 150**. The amount is what that class was sold for, which can be more than the suggested refund; a class sold for SEK 0 gets no tag. That money is not marked as owed: the cancellation e-mail told the dancer that cancelling does not refund. Refund it only if you decide to (see [Refund a cancelled sign-up](#refund-a-cancelled-sign-up)).

**Refund the first payment:**

1. On the **Sign-ups** tab, click **+** on the sign-up with the tag to open it.
2. Click **Payment**. The dialog is called **Payment · *the dancer's name* · *the class***.
3. The payment to give back comes first, under an orange box such as **SEK 150 to refund**. It is marked **Not refunded** and says what it was for, for example "Was for Standard Solo C-klass J · This entry", and when the sign-up was cancelled and paid again.

   ![The Payment dialog: SEK 150 to refund at the top, then the first payment, Not refunded, for this entry, cancelled and paid again in the payment below](/assets/images/registration/paid-twice-payment-dialog.png)

4. Its refund amount is already filled in with what is owed, and the description says why. Check them and press the button that shows the amount, for example **Refund SEK 150**, then confirm.

The other payments in the dialog are listed below it. Their refund form is folded away behind **Refund…**, so you don't refund the wrong payment by mistake; press **Refund…** only when you mean to refund one of them.

**One payment for several entries.** A dancer who paid for two classes at once has one payment for both. The dialog then says, for example, **One payment for 2 entries** and lists each entry with what it was sold for. When you open the payment from the other entry, a line says that the entry has an earlier payment to refund, with a link such as **Open Standard Solo C-klass J's payment** that takes you straight to it.

![The Payment dialog opened from the Latin entry: one payment of SEK 550 for 2 entries, SEK 175 and SEK 375, and a line that Standard Solo C-klass J also has an earlier payment of SEK 150 to refund, with a link to open it](/assets/images/registration/paid-twice-payment-other-entry.png)

The **Payments** tab also shows the total that was paid twice and not refunded, with **Show in Sign-ups** to list those sign-ups (see [The Registration page](/manager-guide/registration-checkin/#the-registration-page)).

Payments made before this was introduced are not listed under the sign-up. Refund those in Stripe.

### Which club a dancer represents

Each sign-up knows which club every dancer competes for, and a dancer in two clubs can represent each in a different class, so check it per sign-up.

1. On the **Sign-ups** tab, the **Organization** column shows the club each sign-up represents. Press the **+** at the start of a row to see the club of every dancer in it.
2. For more detail, press the pen on the row to open **Edit registration**. Under **Represents** you see every dancer with their club and where that club comes from:
   - **Chosen at registration**: the dancer (or their club) picked it when registering, or a manager picked it. The federation asks for this when a dancer belongs to more than one club.
   - **Owning organization**: the team belongs to a club and always competes for it.
   - **Division license organization** or **License organization (no division match)**: the club on the dancer's federation license.
   - **From the dancer's profile**: the club the dancer is a member of, used when none of the above applies. A dancer who belongs to several clubs is shown with their main club.

To have an entry shown with a different club name, for example on the speaker's screen, type it in the two **Organizations** fields below **Represents** (short names and full names). Leave them empty to keep the club.

The club shown here is the one the entry gets when you bring the sign-ups into Participants. If the sign-up is already there (the **Imported** check), press **Update/import participants** again after a change, so the entry gets the new club.

#### Change the club a dancer represents

A dancer who belongs to more than one club gets a list under **Represents** instead of a line of text. Use it when a dancer or parent picked the wrong club when registering:

1. Open **Edit registration** on the sign-up.
2. Under **Represents**, open the list next to the dancer and choose the club they compete for in this sign-up. Only clubs that have approved the dancer as a member are listed.
3. Press **Ok**.

The change applies to this sign-up only; change the dancer's other sign-ups the same way if needed. To go back to the club Vote4Dance finds on its own (for example the one on the dancer's license), clear the list with the **×** and press **Ok**. A dancer who belongs to only one club, and every dancer in a team owned by a club, is shown as text.

![Represents in Edit registration, with a list to choose the club of a dancer who belongs to two clubs](/assets/images/registration/edit-registration-represents.png)

## Organizations sign their dancers' entries

Some events want the club to vouch for its dancers. When you switch this on for a registration period, a sign-up waits until the dancer's organization (club, school or other organization) has signed it. The organization can also pay all its entries together, in one payment, instead of every dancer paying separately.

Dancers who have no organization are not held up: their sign-ups skip signing, and the dancers pay themselves.

This is about clubs vouching for sign-ups before the event. Confirming on the day who dances is [club check-in](/manager-guide/organization-check-in/).

### Set it up

1. On the **Registration** page, open the **Registration periods** tab.
2. Open the period with **Edit registration period**.
3. Pick the **Payment type**: **Online payment** (marked **Recommended**) or **Manual payment**. Online payment checks payments off automatically.
4. Switch on **The organization signs the entries**. The text under it says: "Dancers' entries wait until their organization signs."
5. Under **Who pays?**, choose:
   - **The organization, together**: the organization pays all its signed entries in one payment, by card when it signs with online payment, or to you with manual payment.
   - **Each dancer**: dancers pay one by one, by card with online payment, or as you describe in **Description** with manual payment.
6. With **Manual payment** and **The organization, together**, fill in **Payment instructions to organizations**, for example an account number, IBAN or Swish number and what to write as the reference. Organizations see the text when they sign, together with the amount and their reference.
7. Press **Save changes**.

**Who pays?** is not shown for a period that is **Free of charge**.

![A registration period with Manual payment, The organization signs the entries switched on, Who pays? set to The organization, together, and payment instructions](/assets/images/organization-signing/1-period-signing.png)

*The organization signs the entries, and pays them together by manual payment.*

The **Set up payment** step of the overview checklist offers the same two ways: **Take payment online (Stripe)** or **Take payment manually**.

### What the organization sees

With online payment the organization presses **Sign and pay** and gets a receipt and an invoice. With manual payment it signs, then sees the amount, a reference (its short name and the event number) and your payment instructions, and pays you outside Vote4Dance. When each dancer pays, the organization only signs. The club's guide is [Signing your members' entries](/school-club/registration-for-event/#signing-your-members-entries); the dancers see **Waiting for the organization** on their entry (see [When your organization signs your entry](/dancer/my-registration/#when-your-organization-signs-your-entry)).

### Follow the entries

On the **Sign-ups** tab, filter by:

| Filter | Shows |
|---|---|
| **Waiting for the organization** | Sign-ups the organization has not signed yet |
| **Signed** | Signed by the organization, not yet paid |
| **Approved** | Accepted. Payment alone approves a signed sign-up, so it is **Approved** once it is paid |
| **Declined** | Sign-ups the organization declined, shown as **Declined by the organization** |

A notice above the list counts the sign-ups waiting for their organization to sign, and the signed ones waiting for payment. The **Approve sign-ups** step of the overview checklist counts them too.

![The Sign-ups tab with the filters All, Waiting for the organization, Signed, Approved and Declined, and an approved entry that is paid](/assets/images/organization-signing/5c-signups.png)

On the **Organizations** tab, each organization has one row with **Dancers**, **Signed**, **Waiting for the organization**, **Outstanding** (only signed entries count), **Paid** and a **Status** such as **Waiting for payment**.

![The Organizations tab with signed, waiting, outstanding and paid per organization, and the Mark paid button](/assets/images/organization-signing/5a-organizations.png)

### Mark an organization as paid (manual payment)

With online payment, a card payment marks the entries paid on its own. With manual payment, mark them yourself when the money has arrived:

1. On the **Organizations** tab, press **Mark paid** on the organization's row.
2. In **Mark as paid?**, check the number of signed entries and the amount. Entries still waiting for the organization are not included, and the dialog says how many.
3. Set **Payment received** to the date the money arrived.
4. Press **Mark paid**.

All the organization's signed entries that are not yet paid are marked paid at once, and become **Approved**.

![Mark as paid with the organization, its signed entries and amount, and the Payment received date](/assets/images/organization-signing/5b-mark-paid.png)

### Send reminders

On the **Organizations** tab, open **Send reminder to all**, or tick organizations and open **Send reminder to selected**. Choose who gets it, check the count in the confirmation and press the send button (for example **Send 3 reminders**). A reminder goes to:

- organizations that still have entries to sign, and organizations that still have to pay,
- dancers who are still waiting for their organization, who are told there is nothing for them to do.

The **Last sent (organization)** column shows when an organization was last reminded.

### If an organization declines

The sign-up is withdrawn. The dancers get an email, and **My registration** shows **Declined by the organization** and tells them to contact their organization. A declined sign-up shows under the **Declined** filter. If it was a mistake, the dancers register again, and the organization signs the new sign-up.

## From registrations to participants

{% include video.html key="manager-import-entries" %}

Sign-ups and the start list are two different lists. A sign-up is what the dancer or club submitted. An entry on the **Participants** page is what rounds, start numbers, heats and results are built on. Nothing moves between them until you bring the sign-ups in.

Approving a sign-up and bringing it in are two steps. Approving says the dancer may compete. Bringing in puts the dancer on the start list. There is no rush for the second step: approved sign-ups are kept on the **Sign-ups** tab, and **Plan rounds…** already counts them when it plans each class's rounds (see [Plan the rounds of many classes at once](/manager-guide/competition-setup/#plan-the-rounds-of-many-classes-at-once)). Bring them in once registration has closed, so they can get start numbers.

### Update/import participants

Bringing sign-ups in always takes **every Approved sign-up in the competition**, whatever filter you have set in the table.

1. On the **Sign-ups** tab, press **Update/import participants** below the list. When approved sign-ups are waiting, a notice above the list says so, for example "3 approved sign-ups aren't in Participants yet", followed by "No rush: they stay under Registration → Sign-ups. Bring them in once registration has closed, so they can get start numbers.", with the button **Bring 3 into Participants…**. The **Bring in sign-ups** step of the overview checklist opens the same window. The button below the list is greyed out while rows are ticked.
2. The **Import registrations** window opens. The line at the top says how many approved sign-ups matched.

   ![The Import registrations window with the count of matched registrations, the Added Participants and Changed Participants groups, and the Import button with the numbers to add and update](/assets/images/registration/import-registrations.png)

3. Read the groups. Click a group to see what is in it:
   - **Added Class**: classes that will be created.
   - **Added Participants**: new entries.
   - **Changed Participants**: entries whose sign-up changed. Click one to see each change with its old and new value, for example "Year of birth (Mia Lund): empty -> 2012".
   - **Registration cancelled: withdraw from the start list**: entries already in a round whose sign-up was cancelled. They are withdrawn as **Registration cancelled**, so their rounds are worked out again as for any withdrawal.
   - **Registered again: back on the start list**: entries withdrawn as **Registration cancelled** whose sign-up is active again. They are put back.
   - **Warning Participants**: entries the import has a remark about.
4. Every group is ticked. Untick a group you do not want applied. If you untick **Added Class**, untick **Added Participants** as well; otherwise nothing is imported, and the message is "Some participants are in a class that isn't in the competition. Tick the new classes in the import, or untick those participants."
5. Entries that no longer have an approved sign-up are in a red box at the bottom, for example **Take out 2 entries that are not in the file**. **Show the 2** lists them. Tick the box only when those entries should go.
6. Press the button at the bottom. It says what will happen, for example **Import: add 3, update 1**. "Registrations imported successfully" confirms it. Close the window.

If no sign-up is approved, nothing opens and the message is "No approved registrations to import yet."

What it does:

- It creates one entry per approved sign-up, with the dancers' names, clubs, years of birth, federation ids and class, and no start number.
- It updates entries whose sign-up changed (a new partner, a new club, a renamed team). Only the fields the sign-up knows about are touched, so start numbers and check-in state survive a new run, and unchanged entries keep their order in the class.
- Taking out never touches an entry that is already in a round, or that dances in a couple or team made by partnering: take it out of its rounds first if it really should go.
- It sends no email.

Run it as often as you like: normally once when the period closes, and again after late approvals or cancellations. The **Imported** check in the list means the sign-up and the start list agree; an approved sign-up without it is the signal to run it again. Once a sign-up is brought in, only a manager can edit it.

Run it on each **competition**, not on the parent event. Do not mix entries from a file and entries from sign-ups in one competition: entries that did not come from a sign-up are offered for taking out.

### Changes from dancers and clubs

Dancers, parents and clubs never change the start list themselves. When they cancel a registration, move it to another class or change its dancers, the entry on the start list stays as it is until the next **Update/import participants**. Nobody disappears from a heat without you knowing.

1. On the **Sign-ups** tab, click **Differs from start list** above the list. A cancelled registration still on the start list shows **Cancelled, still on the start list**; a changed class or changed dancers show under the class or the names.
2. Press **Update/import participants**. A cancelled registration's entry is in the red box to take out when it is in no round yet, or under **Registration cancelled: withdraw from the start list** when it is in a round.
3. Press the import button.

What you, other event staff and the check-in desk change still reaches the start list at once.

![The Sign-ups tab filtered on Differs from start list: two cancelled registrations still on the start list, and one registered again after its entry was withdrawn](/assets/images/registration/changes-wait-sign-ups.png)

![The Import registrations window with the groups Registration cancelled: withdraw from the start list and Registered again: back on the start list](/assets/images/registration/changes-wait-import.png)

### After the import

1. Open **Participants** and check the start list per class. Add or correct entries by hand if needed. See [Step 3: Add participants](/manager-guide/competition-setup/#step-3-add-participants).
2. Assign start numbers **before** the next step. See [Start numbers](/manager-guide/start-numbers/).
3. Put the entries in their first round with **Add participants** on the class's first round. See [Step 3: Add participants](/manager-guide/competition-setup/#step-3-add-participants).
4. Plan the rounds on the [schedule](/manager-guide/schedule/). Entry counts, heat counts and estimated end times fill in once the entries are in rounds.
5. On the day, let the clubs confirm who dances, then run the rounds. See [Organization check-in](/manager-guide/organization-check-in/) and [Live operations](/manager-guide/live-operations/).

### When the start list and a registration differ

After the import, each registration stays linked to its entry. When you move a couple to another class, replace a partner or withdraw a dancer on the **Participants** page, the **Sign-ups** tab shows it on the registration it came from, and you decide which registrations to bring in line. The registration is what dancers see on **My registration** and what invoices are built on; applying the start list to it moves nothing that was paid and changes no price.

| What changed on the start list | What the registration shows |
| --- | --- |
| The entry is withdrawn | A tag after the status with the reason, for example **Withdrawn · Sickness**. Hover over it to see that the registration itself still stands, for example "Withdrawn on the start list. The registration is still approved." The tag is grey when the registration was cancelled too. |
| The dancer, a parent or their club cancelled the registration, and the entry is still on the start list | An orange **Cancelled, still on the start list** tag. The entry stays until you import again (see [Changes from dancers and clubs](#changes-from-dancers-and-clubs)). |
| The entry was withdrawn as **Registration cancelled**, and the registration is active again | The withdrawal tag, with the hint that the next import puts the entry back. |
| The entry is disqualified | A **Disqualified** tag after the status. |
| The entry is in another class | Under the class: **On the start list in** and the class, with **Apply to registration**. |
| The entry has other dancers | Under the names: **Start list has other dancers:** and their names, with **Apply to registration**. |

A withdrawn or disqualified entry does not change the registration: it keeps its status and its payment. If the registration should be cancelled as well, cancel it as usual (see [Approve, reject or cancel an entry](#approve-reject-or-cancel-an-entry)).

![The Sign-ups tab filtered on Differs from start list, with a registration whose entry is in another class and one whose entry has other dancers](/assets/images/registration/differs-from-start-list.png)

![A registration whose entry is withdrawn on the start list, with the tag Withdrawn · Sickness after its status](/assets/images/registration/withdrawn-tag.png)

#### Apply the start list to one registration

1. On the **Sign-ups** tab, click **Differs from start list** next to **All** above the list to see only the registrations that differ. The number in brackets says how many there are.
2. On the registration, click **Apply to registration** under the class or the names.
3. A window asks "Apply the start list to …'s registration?" and says what will change: the class, or which dancers come in and which leave (on their **My registration** too). Payment, price and the entry on the start list stay as they are.
4. Click **Apply**. The registration now shows the start list's class or dancers, and the line under it is gone.

No email is sent to the dancers.

![The window that asks to apply the start list to one registration](/assets/images/registration/apply-confirm.png)

#### Apply the start list to several registrations

1. Tick the registrations you want to bring in line. **Differs from start list** helps you find them.
2. Click **Apply start list to registration** below the list. The number in brackets is how many rows are ticked.
3. A window lists each registration and what will change for it. A ticked row that has nothing to apply, for example because it already matches the start list, is listed as skipped with the reason.
4. Click **Apply to** and the number. A message says how many registrations were applied and lists the skipped ones with their reasons.

![The result after applying the start list to several registrations, with one skipped](/assets/images/registration/apply-bulk-result.png)

#### When applying is refused

The same dancers cannot have two registrations in one class. If they already have one in the class their entry dances in, the registration is not changed, and the row says, for example, "Not applied: Mia Lund already has a registration in Solo Jazz Open." followed by "Cancel the one you don't need, then apply again."

1. Click **Show it** to jump to the other registration.
2. Decide which of the two to keep, and cancel the other (see [Approve, reject or cancel an entry](#approve-reject-or-cancel-an-entry)). Check what was paid on each before you cancel.
3. Go back to the first registration and click **Apply to registration** again.

In a bulk apply, such a registration is listed as skipped with "already registered in" and the class.

![A registration where applying was refused because the dancers already have a registration in that class](/assets/images/registration/apply-refused.png)

## Team image upload

A couple or team can have one image, shown on screens and in match presentations. Upload, replace or remove it in the **Image** field:

- on the **Sign-ups** tab: press the pen on the sign-up to open **Edit registration**;
- on the **Participants** page: open the entry, under **Show — name, choreographer, picture**;
- at the registration desk: on the person's page in the Check-in app.

The file must be a JPG or PNG, smaller than 15 MB. Otherwise the upload is refused with "You can only upload JPG/PNG files!" or "Image must be smaller than 15MB!".

### A photo booth at the registration desk

Set up a booth with steady light, a fixed camera distance and a plain background. On the desk's device, open the couple or team, press **Upload** in the **Image** field and take or choose the photo. A PNG with a transparent background looks best on screens.

## Data transfer

The **Import & export** tab of the Registration page imports entries from a file, downloads the results, and holds the reset and delete tools under **Danger zone — reset results, delete all entries**. Everything on it, and the import file's columns, is on [Data transfer](/manager-guide/competition-setup/#data-transfer).

The import from a file shows the same window as **Update/import participants**. Under **Warning Participants** it can say **Missing class name**, **Duplicate start number** or "Text too long, will be shortened to 128 characters". Use it for events without online registration, not together with sign-ups.

## Troubleshooting

| What you see | What it means | What to do |
|---|---|---|
| "2 registrations are still preliminary" above the list | Sign-ups are not accepted, so they are not brought in. | Approve them; **Show only these** lists them. |
| An approved sign-up has no **Imported** check, or a cancelled one still has an entry | The sign-ups and the start list do not agree. | Press **Update/import participants** again. |
| "Some participants are in a class that isn't in the competition. Tick the new classes in the import, or untick those participants." | You unticked **Added Class** and left **Added Participants** ticked. | Tick both groups, or untick both. |
| The red box offers to take out entries you added by hand or from a file | They have no approved sign-up. | Leave the box unticked. Do not mix the two ways of adding entries in one competition. |
| The pen and **Update/import participants** are greyed out | Rows are ticked in the list. | Untick the rows. |
| A dancer cannot change their sign-up: "This registration has been imported to the competition. Details can only be changed by a scrutineer." | The sign-up is on the start list. | Change it for them with the pen on the row, then press **Update/import participants**. |
| "This entry was paid online, so it cannot be marked unpaid. An online payment can only be refunded, from the payment's details." | You set **Payment** to **No** on a sign-up paid by card. | Open the row, press **Payment** and use **Refund**. |
| Sign-ups stay on **Waiting for the organization** | The organization has not signed them. | Use **Send reminder to all** on the **Organizations** tab. See [Send reminders](#send-reminders). |
| Dancers got no email when you approved them | **Email dancers when I change a status** was unticked, or you chose **Change only**. | See [Email dancers when you change a status](/manager-guide/emails/#email-dancers-when-you-change-a-status). |
