---
layout: page
title: Members
description: "The federation's Members screen: which competitors are in which class, the dancers and clubs behind them, class history and the rule-check log."
permalink: /federation/members/
parent: Clubs and people
nav_order: 1
help:
  federation.state: competitors
  federation.state.dancers: dancers
  federation.state.clubs: organizations
  federation.state.history: history
  federation.state.enforcement: enforcement-log
  federation.enforcement: enforcement-log
  federation.organization: organizations
  federation.organization.applications: applications-to-an-organization-without-administrator
  federation.organization.edit: editing-an-organization
---

# Members

**Members** is where federation staff answer "who belongs here": which competitors are in which class, the dancers behind them, the clubs, how classes changed over time, and what the automatic rule checks decided. Open it from `Federation → Members`.

A competitor is whoever enters a class together: a couple, a solo dancer, a duo or a group. A club is called an **Organization** on these screens.

The page has five tabs. Each one has its own address, so you can bookmark or share a tab:

| Tab | Address |
|---|---|
| [Competitors](#competitors) | `/federation/<federation>/state` (the default tab) |
| [Dancers](#dancers) | `/federation/<federation>/state?tab=dancers` |
| [Organizations](#organizations) | `/federation/<federation>/state?tab=clubs` |
| [History](#history) | `/federation/<federation>/state?tab=history` |
| [Enforcement log](#enforcement-log) | `/federation/<federation>/state?tab=enforcement` |

Old links still work: `/dancer?user=…` opens the Dancers tab, `/organization` opens the Organizations tab, and `/enforcement` opens the Enforcement log tab.

---

## Who can do what

**Members** appears in the navigation for Managers, Administrators and Owners. A Viewer does not see it in the menu, but can open a link to it and read every tab. See [Federation staff roles](/federation/staff-roles/).

Every change on this page is checked by the server. Class memberships and club approval are Manager work; recalculating, age moves, removing a club and transfers need **Administrator** or higher. Where a Manager can't use an action, the page says an Administrator is needed.

| Action | Where | Role needed |
|---|---|---|
| Read any tab | All tabs | Viewer |
| Add, edit or remove a class membership | Competitors | Manager |
| **Sync federation progress** | Competitors | Administrator |
| Preview and run the **Age-up batch transition** | Competitors | Administrator |
| Search for a dancer | Dancers | Administrator |
| Approve a club or mark it pending, allow or revoke license issuing | The club's page | Manager |
| Approve or decline applications to a club without administrator | The club's page | Manager |
| Edit a club's details, retire it or make it active again | The club's page | Manager |
| Remove a club from the federation | The club's page | Administrator |
| Assign or change a competitor's club, rename a competitor | The club's page, **Transfers** tab | Administrator |

The History and Enforcement log tabs are read-only for everyone.

---

## Competitors

The **Competitors** tab is the class roster: one row for each competitor's membership in a federation class, with its status and current promotion points.

### Finding a competitor

- **The class column.** The classes are listed beside the roster, each with the number of memberships under the current status filter. The roster opens on the first class. Type in **Filter by class** to narrow the column.
- **Search by class, competitor or member.** Searches the class name, the competitor's name and members, the competitor ID and the membership reason. A search term searches every class, so you do not need to know a competitor's class to find them. The search is kept in the address (`?search=`), so you can share it.
- **Filter by membership status.** Opens on **active**. Clear it to see every status.
- **One division.** `Structure → (division) →` **Open this division in Members** opens the roster limited to that division's classes (`?division=`).
- **One competitor.** A link with `?team=<competitor ID>` shows only that competitor, whatever class or status filter is set. A tag, **Showing \<competitor\>**, says so; close the tag to go back to the full roster.

The list is sorted by points, highest first, then active before other statuses, then by name.

### What a row shows

| Item | Meaning |
|---|---|
| Square badge | Current promotion points in this class (blue when above zero) |
| Name | The competitor's name, or its members if it has no name |
| Class tag | The federation class |
| Status tag | **active**, **inactive**, **retired** or **pending** |
| **locked** | Automatic transitions are locked for this membership (see below) |
| `#1234` | The competitor ID |
| **Effective** | The date the membership applies from |
| **pts** | Points, when a progress row exists |
| Reason | Why the membership exists, for example **Automatic promotion — point threshold reached**, **Manual promotion**, **Age-group transition** or **Auto-enrolled at registration** |

Click a row to expand it. The expanded row shows:

- **Members:** the dancers in the competitor, each a link to their [Dancers](#dancers) summary.
- **Progress:** every progress row for this class, with points, status and when it was **Calculated**.
- **Enforcement log:** the rule decisions recorded for this competitor, newest first.

### Adding a membership

Use this when a competitor should start in a class from a given date.

1. Press **Add** under the roster.
2. Fill in the form:

| Field | What to enter |
|---|---|
| **Competitor** | The competitor ID, the number shown as `#1234` on the roster |
| **Federation class** | The class. Only the classes in the current view are offered. |
| **Status** | **active**, **inactive**, **retired** or **pending** |
| **Effective from** | The date the membership applies from |
| **Reason** | Required. Say what changed, why, and who approved it. |
| **Lock automatic transitions** | On: automatic promotions and the age-up batch leave this membership alone |

3. Press **Save changes**.

The server checks that the competitor fits the class: the number of members and required dance roles for the category, and the ages for the age group. If the competitor already has a membership in that class, that membership is updated instead of a second one being created.

### Editing a membership

Use this for a manual promotion, demotion, correction or class move.

1. Press **Edit** on the row.
2. Change the **Federation class**, **Status**, **Effective from** or **Lock automatic transitions**, and write a new **Reason**.
3. If you change the class, a **Carryover type** control appears. Choose how many promotion points the competitor starts with in the new class:

| Carryover type | Effect |
|---|---|
| **Keep everything** | All current points move with the competitor |
| **Set points manually** | The new class starts on the number you enter. Presets: 0 and 14. The current points are discarded. |
| **Carry over a percentage** | A share of the current points. Presets: 50% and 25%. |

   A **Carryover preview** line shows the points the new class will start with.
4. Press **Save changes**.

If the competitor had an earlier membership in the class you move them to, for example a retired one from an earlier season, that membership becomes the current one with your changes, and the one you edited is retired. If they are still active in that class, you see "This competitor already has an active membership in that class": edit or remove that membership instead.

The change is written to the competitor's class history (see [History](#history)): as an **age move** when the new class is in a different age group, otherwise as **manual**. Promotion points and how they are earned are explained in [Promotion points](/federation/progression/).

### Removing a membership

Press the red delete button on the row and confirm **Remove membership for \<class\>?**. The removal is recorded in the class history with the reason "Membership deleted".

### Sync federation progress

**Sync federation progress** recalculates every competitor's promotion points from their results and applies any promotion that is now due. When it finishes it reports how many progress rows were updated and how many promotions were applied.

### Download CSV

**Download CSV** saves the roster as it is filtered now: **Competitor ID**, **Competitor**, **Class**, **Status**, **Effective from**, **Points**, **Reason** and **Locked**. It is disabled until the roster shows at least one row.

The file uses the list separator that goes with your browser's language: a semicolon where numbers are written with a decimal comma, as in Belgium, the Netherlands or Sweden, and a comma elsewhere. **Points** use the matching decimal mark. If it opens with everything in one column, open it in Excel with **Data → From Text/CSV** and choose the separator there.

### Age-up batch transition

Below the roster is the **Age-up batch transition**: set an **Effective date**, press **Preview**, tick the competitors to move, optionally set a carryover, and press **Run age-up**. It always covers the whole federation, also when the roster is limited to one division. The full workflow is in [Age moves](/federation/age-moves/).

### Organization changes

Do not use the roster to change which club a competitor represents. Use the club's page, reached from the [Organizations](#organizations) tab, so the transfer history stays in one place. See [Club transfers](/federation/club-transfers/).

---

## Dancers

The **Dancers** tab (**Dancer lookup**) shows everything the federation knows about one dancer. It is the first stop when a dancer asks why they cannot register.

1. Type at least three characters of the dancer's name or email in **Search dancers by name or email (min 3 characters)**.
2. Pick the dancer from the suggestions. The summary opens straight away; **Open** does the same.

The dancer is kept in the address (`?tab=dancers&user=<user ID>`). The **Members:** links on the Competitors tab open the same view.

The summary has four parts:

| Part | Shows |
|---|---|
| Header | Name, email, birthdate (or a warning when it is missing) and user ID. **Refresh** reloads the summary. |
| **Licenses** | Every license in this federation: license item, season (or **Lifetime**), license status, payment status, validity dates, invoice reference and note |
| **Competitors and class memberships** | Each competitor the dancer is in, with its class memberships, status, points and a **locked** tag. The competitor name opens the Competitors tab searched for that competitor. |
| **Recent rule decisions** | The latest 50 enforcement log entries for the dancer and their competitors |

This tab only reads. To act on a license, use the license pages; see [Federation admin licenses](/federation-licenses/federation-admin/).

### When a dancer deletes their account

A dancer can delete their own account ([Delete your account](/signing-in/#delete-your-account)). The federation's own records stay as they are:

| What | After the account is deleted |
|---|---|
| The account | It can no longer be signed in to. Its email address and ID photo are removed; the name stays. The dancer no longer comes up in the search on this tab, and their summary no longer opens. Their public dancer page is gone. |
| Licenses | Unchanged. They stay in `Federation → Licenses` with the dancer's name and the status they had, so an **active** license stays **active** until you change it. |
| Club memberships | Removed: the dancer is taken off every club's member list. |
| Competitors and class memberships | Unchanged. The couples and teams the dancer was in keep the dancer as a member, and keep their class memberships, points and history. |
| Results and rankings | Unchanged. |

A deleted account cannot be brought back. If the dancer later makes a new account, it starts without the old one's licenses and competitors.

---

## Organizations

The **Organizations** tab (`?tab=clubs`) lists the clubs linked to the federation, sorted by tag and then name. Each row shows the club's tag, its name, **approved** or **pending**, and **issuer** when the club may issue licenses. A row can also show:

- **no administrator**: the federation approved the club, but nobody in it is an approved Administrator, so nobody can approve the people who apply to it
- **1 application waiting** (or more): someone applied to a club without administrator, and you decide. **Review** opens the club
- the club's tag with **×2** (or more): another club in the federation has the same short letters. A line under the name says which one, and **Open** goes to it. This is often a duplicate

The filters above the list narrow it: **All**, **Waiting for approval**, **No administrator**, **Applications waiting**, **Same short letters** and **Retired**. The filter you pick is kept in the address, so you can share it. **Search by tag, name, city, email, or license role** filters the list further.

When applications are waiting, a banner above the list says so, and **Show** picks the **Applications waiting** filter. The federation's **Overview** lists them under **Needs attention** too.

![The Organizations tab with one application waiting](/assets/images/federation-organizations/list-applications.png)


Retired clubs leave the list. Choose **Retired** to see them.

Click a club to open its page. There:

- a Manager can **Approve organization** or **Mark pending**, and **Allow license issuing** or
  **Revoke license issuing**
- a Manager can handle the club's applications while it has no administrator, **Edit organization** once the federation has approved it, and **Retire…** a club that is a duplicate or has closed
- an Administrator can also **Remove from federation**, and on the **Transfers** tab use
  **Assign organization**, **Change organization** and **Rename competitor**

What these do to licenses, competitors and representation is covered in [Club transfers](/federation/club-transfers/) and [Federation admin licenses](/federation-licenses/federation-admin/).

### Applications to an organization without administrator

People join a club by applying on its page, with **Join as a dancer**, or with **Claim this page** when they run it. Normally the club's own administrators approve them. A club the federation has approved but that has no approved Administrator has nobody to do that, so its applications come to you instead. This is how a club gets its first administrator.

1. Open the club. Its page says **This organization has no administrator**, and the **Membership applications** card lists who is waiting.
2. Check the person. If they already run another club in the federation, the row says **Also Administrator of …**.
3. Click **Approve…** and pick a role: **Member**, **Coach**, **Manager** or **Administrator**. Nothing is picked for you. Pick **Administrator** only for the person who runs the club.


   ![Picking a role for the person who applied](/assets/images/federation-organizations/approve-role.png)

4. Click **Approve as …**. The person gets an e-mail, and the card says who approved them.

**Decline** turns an application down. The person gets an email that says so.

When someone claims the club, your managers, administrators and owners also get an email. It says who it is, how to reach them and what they say they do in the club. If it says that the email address is not confirmed, check who they are in another way before you decide. The list of applications does not show what they do in the club, so keep the email until you have answered.

#### When the person is already a member

A member cannot apply again, so the same card lets you pick them:

1. Under **Does one of the members run it?**, choose the person.
2. Click **Make administrator**, then confirm. They get an email, and the club handles its own applications from then on.

![Picking a member who runs the club, with Make administrator](/assets/images/club-pages/make-administrator.png)

This is only there while the club has no administrator.

As soon as the club has an approved Administrator, it approves the people who apply to it itself, and the card says so. If it loses its last administrator, its applications come back to you. When two staff members handle the same application, the first one counts; the other is told it was already handled.

While a club approved by the federation has no administrator, an application to it waits for you even when the club does not ask to approve its members.

### Editing an organization

Once the federation has approved a club, a Manager can correct its details, for example when it was created with a placeholder city.

1. Open the club and click **Edit organization**.
2. Change **Short letters**, **Organization name**, **Country**, **City**, **Address**, **Email**, **Phone**, **Website** or **About**. Under **Short letters** you see if another club in the federation has the same letters; under **City**, what it was.


   ![The Edit organization drawer](/assets/images/federation-organizations/edit-drawer.png)

3. Set **State**: **Draft**, **Active** or **Retired**. An active club shows in lists and pickers, and people can apply to it.
4. Click **Save**.

The club's administrators get an e-mail listing what you changed. Member approval, the logo and the cover picture are the club's own settings, and you cannot change them here.

### Retiring an organization

Retire a club that is a duplicate or has closed. A club still waiting for the federation's approval can be retired too, as long as no other federation approved it.

1. Open the club and click **Retire…**.
2. Read what happens. If the club's administrators already run the club it duplicates, the dialog says so, and nobody is left without a club.


   ![The Retire dialog for a duplicate club](/assets/images/federation-organizations/retire-dialog.png)

3. Optionally write a **Reason**. It is kept in the log.
4. Click **Retire**.

A retired club:

- disappears from the organization list, search and every organization picker, and nobody can apply to it
- keeps its members. They can still open its page, which says **Retired by** your federation
- keeps its name on entries, licenses and results

Its administrators get an e-mail saying it was retired, with a link to the club they already run when there is one.

![A retired club with Make active again](/assets/images/federation-organizations/retired-organization.png)


To undo it, open the club (choose the **Retired** filter) and click **Make active again**, or set **State** back to **Active** with **Edit organization**.

---

## History

The **History** tab lists every class change in the federation, newest first: placements, promotions, demotions, age moves and manual changes.

Each entry shows the class, the change type, the date, **From:** and **To:** classes, the competitor (a link to the competitor's page), the reason and any extra data.

| Change type | Written when |
|---|---|
| **initial** | A membership is created |
| **placement** | A membership is created with **Lock automatic transitions** on |
| **promotion** / **demotion** | A competitor moves up or down the class ladder |
| **age move** | A competitor moves to another age group: by the age-up batch, or by staff editing a membership into a class in a different age group |
| **manual** | Staff edit or remove a membership in any other way |

Filter with **Search by competitor, class, or reason**, **Filter by class** and **Filter by change type**. The change type filter only offers types that occur in the list.

---

## Enforcement log

The **Enforcement log** records why the system allowed or refused something that the federation rules control. Nothing is enforced from this tab: the checks run where the action happens, and this tab shows what they decided. It is read-only.

### What is logged

Each entry has an **enforcement point** (where the check ran) and an **action** (what it decided).

| Enforcement point | Written by |
|---|---|
| `registration` | Registration for a competition: whether the competitor passed the federation checks, was blocked, or was auto-enrolled into a class |
| `progression` | Promotion points being awarded or carried over |
| `promotion` | Promotions: applied, or earned but not applied |
| `ranking` | The ranking update, when a competitor is left out of a ranking, for example because a member lacks a valid ranking license |

| Action | Meaning |
|---|---|
| `allowed` | The check passed |
| `blocked` | The action was refused |
| `excluded` | The competitor was left out, for example of a ranking |
| `promoted` | A promotion was applied, or a competitor was auto-enrolled into a class at registration |
| `skipped` | The check did not apply, or nothing was done |

Each entry shows the reason, the enforcement point, the action, the time, and the **Competitor:**, **User:**, **Class:**, **Competition:**, **Ranking:**, **Season:** and **Created by:** it concerns, plus any extra data.

### Finding an entry

- **Search by reason, competitor, user, ranking, or event**, **Filter by enforcement point**, **Filter by action** and **Filter by class**. The point, action and class filters only offer values that appear in the loaded entries.
- The tab loads the 500 most recent entries. Search and filters apply to the loaded entries only. Press **Load older entries** to load the next 500; **Full history loaded.** shows when there are no more.

The same log, limited to one competitor, is shown when you expand a row on the [Competitors](#competitors) tab, and the latest 50 entries for a dancer are on the [Dancers](#dancers) tab.

---

## Troubleshooting

| Message | Cause |
|---|---|
| **Competitor not found** | The **Competitor** field on a new membership does not hold an existing competitor ID. |
| **The lineup does not meet the required number of members for this class** | The competitor has too few or too many members for the class's category. |
| **The lineup is missing a required dance role for this class** | The category requires a role, such as leader or follower, that no member has. |
| **Does not meet the minimum age requirement for this class** / **Exceeds the maximum age for this class** | A member's age does not fit the class's age group on the **Effective from** date. See [Age category rules](/federation-rules/age-category-rules/). |
| **A birthdate is required for every team member in this age group.** | A member has no birthdate on their account. |
| A save fails with a permission error | Your role is too low for that action. See [Who can do what](#who-can-do-what). |

---

## Not in this version

- The **Competitor** field on a new membership takes a competitor ID. There is no search by name.
- Enforcement log entries cannot be annotated, resolved or exported.
- The Organizations tab has no filter for **issuer**; use the search box.
- Application rows do not show when someone applied.
- A club approved by another federation as well cannot be retired here. Contact Vote4Dance support.

---

## Related pages

- [Club transfers](/federation/club-transfers/): moving dancers and competitors between clubs
- [Federation Licenses](/federation-licenses/): issuing and managing licenses
- [Promotion points](/federation/progression/): how points are earned and how promotion works
- [Age moves](/federation/age-moves/): the age-up batch transition in detail
- [Divisions and disciplines](/federation/divisions/): the classes the roster is built on
- [Federation staff roles](/federation/staff-roles/)
