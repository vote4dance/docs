---
layout: page
title: Club admin screens
description: "The club's admin screens one by one: what each one lists, what you can do there and which club role you need."
permalink: /school-club/club-admin/
parent: School/Club
nav_order: 2
help:
  public.organization.admin: permissions
  public.organization.member: members
  public.organization.teams: competitors
  public.organization.teams.without-dancers: results-without-dancers
  public.organization.registrations: registration
  public.organization.registrations-to-pay: paying-entries-your-coaches-sent
  public.organization.federation: federation
  public.organization.licenses: licenses
---

# Club admin screens

The club's admin screens, one by one: what each one lists, what you can do there, and which club role you need to do it.

Open your club from your account, then open **Administration** in the club's sidebar. It holds **Permissions**, **Members**, **Competitors**, **Registration**, **Federation** and **Licenses**. **Administration** is only there for a club's coaches, managers and administrators. A plain member sees only **Home**.

## Roles

A club has four roles, and each one includes everything the role below it can do. You set roles on [Permissions](#permissions).

| Role | What they can do | Give it to |
|---|---|---|
| **Member** | Belongs to the club, with no admin access. Represents the club, and its coaches can put a member on a competitor and enter them. Cannot register on the club's behalf or manage members. | Dancers. A dancer left on **Member** is correct. |
| **Coach** | The day-to-day work: create and update the club's competitors, register them, pay for the club's registrations, and see the member list. | Whoever enters the club's dancers. |
| **Manager** | Everything a coach can do, plus approving and rejecting people who ask to join, applying and paying for the club's licenses, and approving members' license applications where the federation asks clubs to approve them. | Whoever approves members and handles licenses. |
| **Administrator** | Everything a manager can do, plus setting the role of everyone below administrator, applying to a federation and detaching from it, editing the club's details and its website embeds, and deleting the club. | Whoever runs the club. Have at least two. |

A role only counts once the person's membership is approved.

Which screens each role sees in the sidebar:

| Screen | Member | Coach | Manager | Administrator |
|---|---|---|---|---|
| [Permissions](#permissions) | No | No | Yes, read-only | Yes |
| [Members](#members) | No | Yes | Yes | Yes |
| [Competitors](#competitors) | No | Yes | Yes | Yes |
| [Registration](#registration) | No | Yes | Yes | Yes |
| [Federation](#federation) | No | No | Yes | Yes |
| [Licenses](#licenses) | No | No | Yes | Yes |

A dancer under 18 can be made **Coach**, **Manager** or **Administrator** only when a parent or guardian is linked to their account. Without one, the change is refused, with the message that the parent links it under **Family** in their own account, with **My child already has an account** (see [My child already has an account](/dancer/family/#my-child-already-has-an-account)). Take the role away whenever you like: that is never refused. The same goes for a dancer under 18 who creates a club: it needs a linked parent first. A plain **Member** needs none.

Typing the address of a screen your role does not show does not get you further: what your role does not allow is refused. Vote4Dance's own staff can do everything on every screen.

The club's details and its website embeds are not under **Administration**. They are on the club's **Home** page, and only administrators see them: **Get your club ready** lists what is left to do, **Edit organization** opens the **Organization details** form, **Invite dancers** holds a ready-written message to your dancers, and the **Website embeds** card sits below it. See [Your club's public page](/school-club/club-page/), [Creating your club](/school-club/account-creation/) and [Embed widgets](/school-club/embed-widgets/).

## Permissions

`Organization → Administration → Permissions`

This screen lists the club's approved members, each with name, email address and a role selector. Next to the list, the **Guide to permissions** panel describes each role. Some lines in the panel only appear when they apply, for example the license approval line for managers, which only shows when the club's federation asks clubs to approve licenses.

| Action | How | Who |
|---|---|---|
| Change a role | Pick a new role in the person's selector. It saves immediately. | Administrator |
| Remove a person | The delete button on the row, then confirm "Are you sure you want to delete *name*?" | Administrator |

You cannot add people to the club yourself. Dancers, coaches and other staff join by pressing **Join as a dancer** on the club's page; that is also where they agree that the club and its federation can see their details and manage their registrations. If **Member approval** is on, you approve them under **Members**. Give them a role here once they have joined.

Rules the screen follows:

- You cannot change your own role or remove yourself. To leave, use **Leave organization** on **Home**. The last administrator cannot leave ("You are the only administrator. Promote another member to administrator before leaving."). Despite the wording, an administrator cannot make someone else Administrator: [write to Vote4Dance](/getting-help/#writing-to-vote4dance) and ask for a second Administrator first.
- An administrator can change and remove anyone below **Administrator**, up to **Manager**. The **Administrator** role is not offered. Only Vote4Dance can add an Administrator to a club that has one, or change or remove another administrator.
- **A club can end up with no Administrator.** The only administrator cannot leave the club, but deleting their own account is not stopped, and it removes them from the club. The club, its members and its entries stay, and its coaches and managers keep working. Nobody can change roles, edit the club's details, or apply to or detach from a federation until someone is Administrator again. Press **Claim this page** on the club's page and the federation decides (see [Claim your club's page](/school-club/account-creation/#claim-your-clubs-page)). If no federation has approved the club, [write to Vote4Dance](/getting-help/#writing-to-vote4dance) and name the club and the person.
- Making someone a **Coach**, **Manager** or **Administrator** also approves their membership.
- A manager sees this screen, but the selectors and delete buttons are disabled, with the note "Changing roles needs a club Administrator."

### Summary email

The club's managers and administrators get a **Summary email** with what is waiting for the club: entries to sign, entries to pay, license applications and membership requests, across all events. It is only sent when something is waiting. What the email holds is described on [Summary emails](/summary-emails/#the-organizations-summary-email).

At the top of **Permissions**, **Your summary email** shows how often you get it. Under each manager and administrator in the list, **Summary email** shows their choice.

![Your summary email and the Summary email under each manager on Permissions](/assets/images/summary-emails/permissions.png)

| Action | How | Who |
|---|---|---|
| Change how often you get it | Pick **Off**, **Immediately**, **Hourly** or **Daily** under **Your summary email**. It saves at once. | Manager, Administrator |
| Change it for a manager | Pick a choice under **Summary email** in their row. | Administrator |

Managers and administrators start on **Daily**. Coaches and members don't get it; a coach's row says "Managers only". When the club has no manager or administrator, the summary goes once a day to the club's own email address instead, and the line under the list says so. That address changes its choice through the link in the email (see [The organization's own email address](/summary-emails/#the-organizations-own-email-address)).

## Members

`Organization → Administration → Members`

Coaches, managers and administrators see one row per approved member, with what that dancer has this season. Managers and administrators also see a **Requires your action** box above it when people are waiting to join. The number waiting shows as a badge on **Members** in the sidebar.

![The Members screen with the summary cards and one row per dancer](/assets/images/club-admin/members-overview.png)

Four cards at the top count the club's members. Click a card to show only those members:

| Card | Shows |
|---|---|
| **Members** | Everyone (click to clear the filter) |
| **No license this season** | Members without an active or pending license through your club for the current season |
| **License pending** | Members whose license is applied for but not active yet |
| **Not entered this season** | Members with no entry in a competition this season |

Each row shows:

| Column | Shows |
|---|---|
| **Dancer** | The name, the birth year, and the role if it is not **Member** |
| **License this season** | **Active**, **Pending** or **No license with this club** |
| **Competitors this season** | The dancer's competitors this season, such as **Solo**, **Duo with** *name* or a group's name |
| **Entries this season** | How many competitions and entries the dancer has this season, such as **5 competitions · 12 entries**, the **Next** competition they are entered in, and how many entries are unpaid. Click the name to see every entry. |

Click a name to open the dancer on the right: their license, all their competitors (marked **Entered**, **This season** or **Earlier seasons**) and each entry with its status and payment. When the dancer has no license, **Apply for a license** takes you to [Licenses](#licenses).

Use **Search members** to find someone, and **Export CSV** to download the list as it is filtered, for example to tick off dancers in a spreadsheet. The list shows 50 members per page.

The license column only counts licenses issued through your club. A dancer licensed through another club shows **No license with this club**.

People only wait to join when **Member approval** is on in the club's details. With it off, anyone who presses **Join as a dancer** becomes a member straight away.

| Action | How | Who |
|---|---|---|
| See the members and what they have this season | Open the screen | Coach, Manager, Administrator |
| Approve one applicant | **Approve** on their row, then confirm | Manager, Administrator |
| Reject one applicant | **Reject** on their row, then confirm. The application is deleted, and the person can apply again. | Manager, Administrator |
| Approve everyone waiting | **Approve all**, then confirm | Manager, Administrator |

Coaches do not see the **Requires your action** box. To change a role, use [Permissions](#permissions). How people find and join the club is on [How members join](/school-club/applying-for-a-school-club/).

## Competitors

`Organization → Administration → Competitors`

This screen lists the club's competitors:

- **Club-owned competitors**, tagged **Organization team**. These are groups and formations that belong to the club.
- **Independent competitors** (solos and couples) with at least one approved member of the club in them.

A competitor also appears here when a dancer claims their results from earlier competitions. Vote4Dance creates a competitor for each partnership in those results, so the list can hold duos from earlier seasons. They take part in nothing unless someone registers them.

![The Competitors screen opened on This season](/assets/images/club-admin/competitors.png)

The list opens on **This season**. Switch with the buttons above it:

| Filter | Shows |
|---|---|
| **This season** | Competitors entered in a competition that has not ended yet, competitors that competed since the season started, and new competitors that have not competed yet |
| **Entered** | Competitors entered in a competition that has not ended yet |
| **Earlier seasons** | The rest: competitors that last competed before this season and are not entered. These are often old partnerships from claimed results. |
| **Without dancers** | Results where the dancers started for your club, but no account is linked to them. Only there when the club has such results. See [Results without dancers](#results-without-dancers). |

The season starts on the date your club's federation sets. A club without a federation sees the last twelve months as this season.

Each row shows:

| Column | Shows |
|---|---|
| **Name** | The custom name in bold with the dancers below, or the dancers' names. A club-owned competitor is tagged **Organization team**, with a count when it has more than three dancers. |
| **Competitions** | **Entered** with the number of entries, **New this season**, or **Not entered**, and the date the competitor **Last competed** |

The list is sorted by name. Click a column heading to sort by it. Use **Search by name** to find a competitor or a dancer, and **Export CSV** to download the list as it is filtered.

| Action | How | Who |
|---|---|---|
| Create a competitor | **Create competitors** below the list | Coach, Manager, Administrator |
| Edit a competitor | **Edit competitors** on the row | Coach, Manager, Administrator |
| Delete a competitor | **Delete** in the edit window. It is disabled once the competitor has registrations. | Coach, Manager, Administrator |
| Add dancers to results | **Add dancers** on a row under **Without dancers** | Coach, Manager, Administrator |

In the edit window:

| Field | Notes |
|---|---|
| **Search by name or email** | Finds the club's members. If you type an email address that is not a member's, a **Create account for partner** section appears. Fill in first name, last name, country, language and, if you know it, the birth date to create an account for that dancer and add them. |
| **Dance role** | **Leader**, **Follower** or **No role**, per dancer. Shown when the competitor has two or three dancers. |
| **Participant name** | **Use participant name** (the dancers' names) or **Assign custom name**. |
| **Owned by organization** | Only when creating, and only once there are more than two dancers or you choose a custom name. It is ticked by default and makes the club the owner. |

A new competitor made here needs at least two dancers before **Save changes** is enabled. Solo competitors cannot be created on this screen. To enter a member as a single dancer, pick them when you register, see [Entering a member as a single dancer](/school-club/registration-for-event/#entering-a-member-as-a-single-dancer).

Only the owning club's approved coaches, managers and administrators can change a club-owned competitor. Editing the dancers or the name of a competitor that is already registered creates a new version, and the window warns you: "Saving changes will create a new competitor version. Open competition registrations will stay pinned to their current version — review override lists if needed."

Moving a competitor to another club is done by the federation. See [Club transfers](/federation/club-transfers/).

### Results without dancers

Some results from earlier competitions only have the dancers' names, with no Vote4Dance account behind them. The dancers then do not see those results or their ranking on their profiles. If the dancers are members of your club, you can add them yourself.

1. Open **Competitors** and choose **Without dancers** above the list.
2. Look for a row marked **1 member matches** or **2 members match**. Those rows come first.
3. Press **Add dancers** (**Add dancer** for a single dancer).
4. Check each name. The window shows what the results say and which member it found. Is it someone else? Press **Not this person**, and that place stays empty.
5. Press **Add 2 dancers**. The button says how many you are adding.

![The Competitors screen opened on Without dancers, with two rows where members match](/assets/images/club-admin/without-dancers.png)

![The window that asks who the two dancers are, with a matching member for each](/assets/images/club-admin/add-dancers-to-results.png)

The results and the ranking now show on the dancers' profiles. Each dancer gets an e-mail that says who added the results, with a link to [take them off again](/dancer/creating-and-getting-a-ranking/#when-your-club-added-your-results). If the dancer is under 18, a parent linked to them under [Family](/dancer/family/) gets the e-mail too.

Vote4Dance suggests a member only when it is sure enough:

- The member has the same member number as in the results, or
- nobody has that number, or the results have none, and the member has the same name **and** birth year.

| What you see | What it means |
|---|---|
| **Nobody in the club matches** | No approved member fits. Is the dancer in your club? Ask them to join it, and check that their name and birth date in Vote4Dance are right. |
| **1 member matches** on a couple | Only one of the two is a member who fits. Add that one now. The row stays until the other place has its dancer. |
| **Taken off by the dancer** | The dancer took the results off their profile. You cannot add them again; they can add the results themselves. |

Dancers who are not members of your club can add the results themselves in the Vote4Dance app, with **Claim past results** on their **Profile**.

## Registration

`Organization → Administration → Registration`

This screen shows your club's event registrations for the season. It includes registrations for competitors the club owns, and for independent competitors whose dancers' licenses (or, without a license, their club membership) point at your club.

![The Registration screen with the season's events and entries folded per class](/assets/images/club-admin/registrations.png)

At the top, a line counts the season's entries and how many are unpaid. Below it, each event this season has a card with its date, the number of entries and the number unpaid. The next event is selected. Click another card to switch. **Show earlier seasons** adds the events from before this season. **Download list (CSV)** at the top of the selected event downloads its active entries, in a file named after the event.

The selected event opens below the cards. Filter its entries with the buttons above the list:

| Filter | Shows |
|---|---|
| **Active** | Every entry that is not cancelled, rejected or deleted |
| **Approved** | Approved entries |
| **Waiting** | Entries that are **Preliminary**, **Signed** or **Reserved** |
| **To sign** | Entries your members registered that wait for your organization to sign. Shown when the organizer has the organization sign the entries |
| **Signed** | Entries your organization has signed |
| **Unpaid** | Active entries that are not paid |
| **Cancelled** | Cancelled, rejected and deleted entries |

Use **Search dancer or class** to narrow the list, and switch between three views:

- **By class** lists the classes, each with its number of entries and how many are unpaid. Click a class to see its entries. Each entry shows the competitor, **Status** and, when the event takes payment, **Payment**.
- **By dancer** lists one row per dancer with the classes they are entered in, the status of each, and how many entries are unpaid.
- **By day** lists your dancers for each day of the event. See [Dancers per day](#dancers-per-day).

### Signing entries

When the organizer has the organization sign the entries, the selected event starts with a **To sign (n)** card. **Sign**, **Decline** and **Sign all** are there, and, with online payment, **Sign and pay**. After signing, a payment card shows the amount, reference and the organizer's payment instructions. The steps are in [Signing your members' entries](/school-club/registration-for-event/#signing-your-members-entries).

### Paying entries your coaches sent

A coach can register dancers and send the entries to the club to pay, instead of paying with their own card (see [Sending the entries to the club to pay](/school-club/registration-for-event/#sending-the-entries-to-the-club-to-pay)). The entries are registered, but the organizer sees them as unpaid until the club pays. When a coach sends entries, the club's managers and administrators get an e-mail with a **Pay** button, and the club's summary e-mail counts them as entries to pay.

When the club has entries to pay, the selected event starts with a **To pay (n)** card: "Your coaches sent these entries for the club to pay. They are registered; the organizer sees them as unpaid until you pay." The table shows, for each entry, the **Class**, the **Dancers**, **Sent by** (for example "Sofie (coach)"), **Sent** (the date) and the **Price**. On a phone it is a list instead of a table.

![The To pay card with the entries your coaches sent and the Pay button](/assets/images/club-registration/to-pay.png)

**Pay the entries**

1. Open `Organization → Administration → Registration` and the event's card, or press **Pay** in the e-mail.
2. Check the entries under **To pay**. Press the **×** on an entry the club does not want to pay (see below).
3. Press **Pay €** and the total. You pay by card in the next step. A receipt and an invoice are sent to the club.
4. When the payment is done, the entries leave **To pay** and show as paid. The dancers' **My registration** no longer says **Waiting for** the club **to pay**.

**Withdraw an entry.** Press **×** on the entry. This removes it from the event, like cancelling it. The coach and the dancers are not asked first, so talk to the coach before you withdraw.

Good to know:

- The e-mail goes to the club's managers and administrators, but anyone who can open the club's **Registration** page, coaches included, can press **Pay**. A coach can also pay when registering instead of sending.
- An entry that is still unpaid when registration closes stays registered, unpaid. The organizer sees it as unpaid: pay before the closing date.
- A class with a maximum number of entries counts a sent entry only once it is paid.

### Dancers per day

Some events charge a fee per dancer for each day they compete. If your club pays it for everyone and collects it from the dancers afterwards, **By day** shows who dances which day.

![The By day view with the dancers for each day of the event](/assets/images/club-admin/registrations-by-day.png)

1. Open **Administration → Registration** and click the event's card.
2. Click **By day**. Each day of the event has its own list, with the number of dancers next to the date. Each dancer appears once per day, with the classes they dance that day.
3. Click **Export CSV** under the view buttons to download the list, one row per dancer and day, to open in a spreadsheet or print.

The days come from the event's schedule, so the lists appear once the organizer has made the rounds and published the schedule. This is usually after registration has closed. Until then, **By day** says your dancers will be listed once the organizer has put your classes on the published schedule. The lists update by themselves when the organizer publishes the schedule or moves classes to another day. A class with no day on the public schedule yet, for example because its rounds are not placed or sit on a hidden part of the schedule, is listed under **No day on the public schedule yet**.

A dancer in a class that runs over two days, such as a first round on Saturday and a final on Sunday, is listed on both days, even if they might not reach the final. The filter buttons apply here too: with **Active** selected, cancelled entries are left out.

To see when your dancers dance during the day, follow the club in the schedule: see [Find your club's rounds](/spectator/following-the-schedule/#find-your-clubs-rounds).

| Action | How | Who |
|---|---|---|
| Change the lineup | **Edit lineup** on the entry. You can use it while the entry's registration period is open and the entry is **Preliminary**, **Signed** or **Approved**. The new lineup is checked against the federation rules, and a replacement dancer takes over the replaced dancer's dance role. | Coach, Manager, Administrator |
| Cancel an entry | The cancel button on the entry, then confirm, under the same conditions. For a club-owned competitor, only the club's coaches, managers and administrators can cancel. | Coach, Manager, Administrator |
| Move an entry to another class | **Change class**, the swap icon next to **Edit lineup**, while the entry's registration period is open, the entry is not on the start list and has no lineup changes. You can pick another class of the same registration period, at the same price; its rules are checked as for a new registration. See [Moving an entry to another class](/school-club/registration-for-event/#moving-an-entry-to-another-class). | Coach, Manager, Administrator |
| Upload or play an entry's music | **Music** next to the cancel button, on a class that asks for own music. It says **Upload music** while the entry has no file. You can use it while the entry's registration period is open; after that only the organizer can change it. See [When your club registered the entry](/dancer/my-registration/#when-your-club-registered-the-entry). | Coach, Manager, Administrator |
| See the price | **Get cost**, for approved entries not yet paid | Coach, Manager, Administrator |
| Pay online | **Get cost**, then **Pay now** with the amount, when the event takes online payment. The payment is billed to the club, which gets a receipt and an invoice. With manual payment you see the amount and the organizer's payment information instead. When only some of the classes are paid by card, you see both: **Pay now** for those, and **Pay as the organizer describes** for the others. | Coach, Manager, Administrator |

Cancelling does not refund a payment by itself. New registrations are made from the event's own registration page. See [Registering your dancers for an event](/school-club/registration-for-event/).

## Federation

`Organization → Administration → Federation`

This screen lists the federation your club is linked to, tagged **Approved** or **Waiting for approval**. Click the row to open the federation's page.

While the federation has not approved the club, a notice above the list says what is on hold. Another notice, "Your organization is a draft", shows while the club is a draft: it then does not show on its federation's page.

| Action | How | Who |
|---|---|---|
| Apply to a federation | Pick the federation in the selector below the list, then press **Apply**. The link shows **Waiting for approval** until the federation approves it. | Administrator |
| Cancel an application, or detach | The delete button on the row, then confirm "Are you sure you want to cancel *federation*?" | Administrator |

A club belongs to one federation at a time. Applying while any link exists, approved or pending, fails with "The organization already belongs to a federation". Managers see the screen and the **Apply** button, but an application is only accepted from an administrator. The steps are on [Joining a federation](/school-club/joining-a-federation/).

## Licenses

`Organization → Administration → Licenses`

This screen is headed **License Applications**. It shows the licenses your club has applied for or holds, for the federation chosen in **Select federation**. Without a federation link it only says "Connect this organization to a federation first." The **Licenses** item in the sidebar shows a badge with the number of applications that need you.

![The Licenses screen opened on Active, with the summary cards and status tabs](/assets/images/club-admin/licenses.png)

The page has these parts:

| Part | What it is for |
|---|---|
| The application form | Choose a **Member**, a **License item**, the **Season year** (or a **Federation ID** or **Competition ID** when the item needs one) and an optional **Note**, then press **Apply for license**. |
| Season, search and export | Pick the season to show, or **All seasons**. **Search by member name** narrows the list, and **Export CSV** downloads it as shown. |
| Summary cards | **Needs your action**, **Active**, **In progress** and **Members without a license**. The **Needs your action** card and tab only show when your federation asks clubs to approve licenses or something waits for your club. Click a card to open that tab. **Members without a license** opens [Members](#members), where the **No license this season** card lists them. |
| Status tabs | **Needs your action**, **Active**, **In progress**, **Expired or cancelled** and **All**, each with its count |

The list opens on **Needs your action** when something waits for your club, and on **Active** otherwise, so you see straight away who holds a license. **Needs your action** shows applications waiting for your club to approve or pay, from every season, so nothing waiting on you is hidden by the season. The **What's needed** column says **Awaiting your approval** or **Payment due**. The other tabs follow the season you picked. The list is sorted by member and shows 50 licenses per page.

| Action | How | Who |
|---|---|---|
| Apply for a member | The form, then **Apply for license** | Manager, Administrator |
| Approve an application | **Approve** on the row. It only appears when your federation asks clubs to approve licenses. | Manager, Administrator |
| Approve several | On **Needs your action** or **In progress**, tick the applications, then press **Approve** | Manager, Administrator |
| Decline an application | **Decline**, then confirm "Decline license application for *name*?" The license becomes cancelled. | Manager, Administrator |
| Decline several | Tick the applications, press **Decline** and confirm | Manager, Administrator |
| Pay | **Pay now** on an unpaid row. It stays disabled until the license is approved, and when the federation has not connected Stripe. | Manager, Administrator |
| Remove an application | The delete button on a pending or draft row, then confirm "Remove application for *name*?" | Manager, Administrator |

Coaches do not see this screen. The steps, and what the federation checks before a license is active, are on [Licenses for your members](/school-club/getting-a-license/).

## Troubleshooting

### "A downloaded CSV opens with everything in one column"

**Export CSV** and **Download list (CSV)** use the list separator that goes with your browser's language: a semicolon where numbers are written with a decimal comma, as in Belgium, the Netherlands or Sweden, and a comma elsewhere. When your computer's Excel is set up for a different country than your browser, open the file in Excel with **Data → From Text/CSV** and choose the separator there.

### "I cannot find a way to add someone on Permissions"

There is none. People join by pressing **Join as a dancer** on the club's page, and show up here once they have joined. See [Permissions](#permissions).

### "I cannot change someone's role"

If the person is under 18 and you are making them Coach, Manager or Administrator, check that a parent is linked to their account: see [Roles](#roles).

You cannot change your own role, and on this screen nobody can change or remove an administrator. Managers can only look.

### "There is no Approve button on a license"

**Approve** only appears when your federation asks clubs to approve licenses. Without that, an application your club does not have to approve waits under **In progress**: on the federation, or on the dancer's payment. See [Licenses for your members](/school-club/getting-a-license/).

### "Competitors lists old duos"

They come from dancers claiming results from earlier competitions. They are not entered in anything. They sit under **Earlier seasons** once they have not competed this season, and **This season** leaves them out.

### "A dancer shows No license with this club"

**Members** only counts licenses issued through your club. A dancer licensed through another club, or who has not applied yet, shows **No license with this club**. Check **Licenses**, or ask the dancer.

### "I cannot remove a license application"

"Only pending license applications can be deleted." Once a license is active or cancelled, it stays.

### "The competitor has too many dancers"

"Independent competitors can have at most 2 members — groups are created by an organization". Keep **Owned by organization** ticked when you create a group.

## Not in this version

- The **Guide to permissions** mentions moving a club-owned competitor to another club. There is no button for this on the club's screens. The federation does it, see [Club transfers](/federation/club-transfers/).
- There is no bulk license application. Apply for one member at a time. You can approve or decline several applications at once.
- Several licenses cannot be paid in one checkout. Pay them one at a time.
- Members cannot be retired or suspended in the club. They can only be removed.

## Related pages

- [Creating your club](/school-club/account-creation/)
- [How members join](/school-club/applying-for-a-school-club/)
- [Joining a federation](/school-club/joining-a-federation/)
- [Licenses for your members](/school-club/getting-a-license/)
- [Registering your dancers for an event](/school-club/registration-for-event/)
- [Embed widgets](/school-club/embed-widgets/)
- [Club transfers](/federation/club-transfers/)
