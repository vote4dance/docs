---
layout: page
title: Divisions and disciplines
description: How a federation's classes are built from divisions, disciplines, categories, age groups and class levels, and where to set each one up.
permalink: /federation/divisions/
parent: Structure and rules
nav_order: 1
help:
  federation.structure: finding-your-way
  federation.division: disciplines
  federation.division.agegroup: age-groups
  federation.division.category: categories
  federation.division.classlevel: class-levels-and-competition-levels
  federation.division.competitionlevel: class-levels-and-competition-levels
  federation.division.ranking: rankings
  federation.division.rules: rules
  federation.division.rules.club-membership: club-membership-required
  federation.division.rules.doubling: doubling-extra-classes
  federation.discipline: classes
  federation.discipline.dances: discipline-sections
  federation.discipline.discipline-rules: rules
---

# Divisions and disciplines

The federation's structure decides which classes exist. Every federation class is built from a **division**, a **discipline**, a **category**, an **age group** and a **class level**, and the rules, rankings and licenses all attach to that structure. You set it up under `Federation → Structure`.

Structure is in the navigation for Administrators and Owners. Every create, edit, delete and reorder on these screens needs **Administrator** or higher on the server; a Viewer or Manager who opens a link can read the structure but not change it. See [Federation staff roles](/federation/staff-roles/).

---

## The building blocks

| Block | What it is | Examples (from the app's hints) | Belongs to |
|---|---|---|---|
| **Division** | A group of disciplines | Breaking, Disco, Standard & Latin | The federation |
| **Discipline** | A specific dance form | Freestyle, Popping, Lindy Hop | A division |
| **Category** | The size of a competitor | Single, duo, groups, formation | A division |
| **Age group** | Ages allowed to compete together | Adult, Youth, Junior | A division |
| **Class level** | A level of the class ladder | A, B, Champion, SuperStar | A division |
| **Competition level** | A tier of competitions, with options for ranking-based competitions | | A division |
| **Class** | One combination of discipline, category, class level and age group that competitors enter | | A discipline |
| **Dance** | A dance style danced in the discipline | Waltz, Tango, Slow, Fast, Jam, Old School | A discipline |

Categories, age groups, class levels and competition levels are shared by every discipline in the division. A class picks one category, one age group and one class level.

A competitor is whoever enters a class together: a couple, a solo dancer, a duo or a group. Some rules and messages say *team* for the same thing.

Each block has a **State**: **Draft**, **Active** or **Retired**. A new block starts as **Active**; choose **Draft** when you create it if it is not ready yet. The lists under Structure show the state as a tag next to each name, the class table shows it in its **State** column, and the division and discipline pages show it in their header. In the menu column, only blocks that are not active are tagged. The public federation pages only show active divisions and active disciplines. The age-up batch skips retired age groups when it looks for the next age group (see [Age moves](/federation/age-moves/)).

---

## Finding your way

`Federation → Structure` opens the first division. The page has a menu column on the left and the selected section on the right.

- The menu lists **Judging** (the federation's own judging setups), for Administrators also **Federation rules** (the rules of the whole federation) and **Round setup findings** (see [Checking the round setup](/federation-rules/round-setup-checks/)), and then every division. The open division shows its sections, and **Disciplines** lists its disciplines. An open discipline shows its own sections.
- **Filter divisions and sections** narrows the menu.
- The header shows the division's name, image, state and description, and, when you have access to statistics, the division's **Active competitors** and **Active classes**.
- **Open this division in Members** opens the class roster limited to this division. See [Members](/federation/members/#competitors).

Each section has its own address, so you can bookmark or share it.

### Division sections

`/federation/<federation>/division/<division>?tab=<section>`

| Section in the menu | `tab` | What it holds |
|---|---|---|
| **Disciplines** | `list` (default) | The division's disciplines |
| **Age Groups** | `agegroup` | Age groups |
| **Categories** | `category` | Categories |
| **Class Levels** | `classlevel` | Class levels |
| **Competition Levels** | `competitionlevel` | Competition levels |
| **Judging** | `judging` | The division's judging setups. Only a system administrator can change them. |
| **Ranking** | `ranking` | The division's rankings. See [Federation Admin](/federation-rankings/federation-admin/). |
| **Progression** | `progression` | How each class promotes, and the **Promotion worklist**. See [Promotion points](/federation/progression/). |
| **Season points** | `points` | Every competitor's points this season, per discipline, category and age group. See [Closing a class at points](/federation/class-point-limits/#season-points). |
| **Federation rules** | `rules` | The division's own rule overrides |

These ten are all the sections a division has.

Age Groups, Categories, Class Levels and Competition Levels each have two tabs, set with `sub`: **List** (`sub=list`, the default) and **Federation rules** (`sub=rules`). The **Federation rules** tab is only there for Administrators, and only once the list has at least one entry. Changing the division section clears `sub`.

### Discipline sections

`/federation/<federation>/division/<division>/discipline/<discipline>?tab=<section>`

| Section in the menu | `tab` | What it holds |
|---|---|---|
| **Classes** | `list` (default) | The discipline's classes |
| **Dances** | `dances` | The dances. Drag rows to reorder |
| **Round setup** | `rules` | Round rules for the classes. See [How the round setup works](/federation-rules/reference/). |
| **Federation rules** | `discipline-rules` | The discipline's own rule overrides. Administrators only. |

---

## Divisions

### Add a division

1. Press **Add division**. It is on any division page, or in the empty page when the federation has no divisions yet.
2. Fill in the **Division details**:

| Field | Required | Notes |
|---|---|---|
| **Name** | Yes | |
| **Description** | No | Shown under the name |
| **State** | Yes | **Draft**, **Active** or **Retired**. New divisions start as **Active**. |
| **Image** | No | Shown in the page header and behind the division's card on the federation's public **Divisions** page. A wide landscape photo works best, about 1600 × 900 pixels or larger; the bottom of the card is darkened behind the name |

3. Press **Save changes**. The new division opens.

### Edit or delete a division

Press **Edit division**, change the fields and press **Save changes**. **Delete** in the same dialog removes the division after you confirm.

A division can only be deleted when it is empty. See [Troubleshooting](#troubleshooting) for what blocks it.

### Order

**Reorder divisions** (shown when there are two or more) opens a list you drag into order. The menu follows that order, and `Federation → Structure` opens the first division.

---

## Disciplines

Open **Disciplines** in a division. Click a discipline's name to open it.

- **Add discipline**: press it under the list, or in the empty page.
- **Edit discipline**: on the discipline's own page, under the header.
- **Order**: drag the disciplines in the list.

| Field | Required | Notes |
|---|---|---|
| **Name** | Yes | |
| **Code** | Yes | Used in class names and codes created with **Add many** |
| **Description** | No | |
| **State** | Yes | **Draft**, **Active** or **Retired**. New ones start as **Active**. |

**Delete** is in the edit dialog. A discipline that has classes, or that competition classes use, cannot be deleted.

---

## Categories

A category describes how many dancers a competitor has and which roles they dance.

Open **Categories** in a division. **Add category** is under the list; **Edit category** is on each row. Drag rows to reorder.

| Field | Required | Notes |
|---|---|---|
| **Name** | Yes | |
| **Code** | Yes | Used in class names and codes created with **Add many** |
| **Description** | No | |
| **Image** | No | |
| **State** | Yes | **Draft**, **Active** or **Retired**. New ones start as **Active**. |

The roster limits (minimum and maximum members, required dance roles) are set on the category's **Federation rules** tab. Registration and class memberships are checked against them. The maximum cannot be below the minimum, and a category cannot require more distinct roles than its maximum number of members.

A category that has classes cannot be deleted.

---

## Age groups

An age group sets the ages that may compete together.

Open **Age Groups** in a division. **Add age group** is under the list; **Edit age group** is on each row. Drag rows to reorder. The age-up batch does not use this order: it finds the next age group from the minimum and maximum ages.

| Field | Required | Notes |
|---|---|---|
| **Name** | Yes | |
| **Code** | Yes | Used in class names and codes created with **Add many** |
| **Minimum Age** | No | |
| **Maximum Age** | No | Leave empty for an open-topped group such as Adults 21+ |
| **Description** | No | |
| **Use Birthday** | Yes | **Enable** to use the participant's birthday instead of the calendar year they were born |
| **State** | Yes | **Draft**, **Active** or **Retired**. New ones start as **Active**. |

How the age of a couple or group is decided, and how to change it, is set on the age group's **Federation rules** tab. See [Age category rules](/federation-rules/age-category-rules/).

An age group that has classes cannot be deleted.

---

## Class levels and competition levels

**Class Levels** and **Competition Levels** work the same way: **Add class level** or **Add competition level** under the list, **Edit class level** or **Edit competition level** on each row, drag to reorder, and a **Federation rules** tab for each level's overrides. Each has a **Name**, a **Code** and a **State**. New ones start as **Active**.

A competition level's **Code** must be unique in the whole federation, not only in its division. Saving a code that another competition level already uses is refused with "Another competition level in this federation already uses this code. Choose a different code."

Class levels are the steps a class ladder promotes through. Competition levels are tiers of competitions; a competition level's rules can, for example, stop a tier from awarding promotion points (see [Promotion points](/federation/progression/)).

### What a team represents

The rule **Team represents** decides what is shown under each competitor's name on the public participants list, in the Vote4Dance app, in the speaker app and on the event's screens. Use it, for example, to leave out the country at national competitions and show it only at international ones.

| Value | Shown under the competitor |
|---|---|
| **Club, city and country** | Club, city and country. This is what every competitor shows when the rule is not set. |
| **Club and city** | Club and city, without the country |
| **Country only** | Only the competitor's country, without the club |

1. Set the value most of your competitions need for the whole federation in **Federation rules**, at the top of the list on the left under `Federation → Structure`, or in a division's or discipline's **Federation rules** section.
2. Open **Competition Levels**, go to the **Federation rules** tab of a level that needs something else (for example your international level) and set **Team represents** there.
3. Save. Pages that are already open update right away for events that have not ended yet. Older events show the change the next time the page is opened.

A competition shows what its competition level says. A competition without a competition level uses the federation, division or discipline value. Event classes that are not linked to one of your federation's classes follow the federation, their division and discipline, and the competition level.

The check-in app and the club registration pages always show the club, city and country, whatever this rule says.

---

## Classes

The discipline's **Classes** section is a table of its classes: **Name**, **Code**, **Category**, **Class Level**, **Age Group**, **Advance By**, **Licenses**, **Federation rules**, **Target Class** and **State**.

- **Add class**: create one class. Pick its **Category**, **Class Level** and **Age Group**, give it a **Name** and **Code**, and set **Advance By**, **Target Class** and **State**. A new class starts as **Active**.
- **Add many**: a grid of categories against class levels. Click the age group codes to select the combinations you want and press **Save changes**. Each class is created active, named from the discipline, category, class level and age group, and coded from their codes.
- **Link Class Levels**: select classes and confirm. Within each category and age group, the selected classes are put in class level order, and each one gets the next one as its **Target Class**.
- Select classes and use the delete button to delete them. A class that competitions use, that dancers are placed in or have results in, or that licences are linked to, can't be deleted: set its **State** to **Retired** instead. A retired class keeps its history but is no longer offered for new events. See [Troubleshooting](#troubleshooting).
- Drag rows to reorder.

Promotion settings on a class (**Advance By**, **Target Class** and the threshold) are explained in [Promotion points](/federation/progression/).

---

## Rules

Federation rules are set in layers that follow the structure: federation, division, discipline, category, age group, class level, class, and competition level for the events of one level. The most specific layer that sets a value wins.

Every layer has the same **Federation rules** editor:

| Layer | Where |
|---|---|
| Federation | **Federation rules**, at the top of the list on the left |
| Division | The division's **Federation rules** section |
| Discipline | The discipline's **Federation rules** section |
| Category | **Categories** → **Federation rules** tab, then pick the category |
| Age group | **Age Groups** → **Federation rules** tab, then pick the age group |
| Class level | **Class Levels** → **Federation rules** tab, then pick the class level |
| Competition level | **Competition Levels** → **Federation rules** tab, then pick the competition level |
| Class | The **Federation rules** button on the class row. With several classes selected, the rules are saved to all of them. |

Only set a rule where it differs from the layer above; the rest is inherited. Each rule says where its value comes from, and the strip at the top of the editor takes you to any other layer. Changes are kept only after you press **Save rules**. How the editor works is described in [Setting federation rules](/federation-rules/editor/); check the result for one class in **Rulebook** → **Rules**.

### On/off rules

Rules that are either on or off have three choices:

- **Inherited** takes the value from a wider layer; the button shows that value, such as **Inherited · No**, and the line below says where it comes from.
- **Yes** and **No** (or **On** and **Off**) set the value on this layer. A few rules use clearer words, such as **Allow** and **Club only**.

On a category or class level that sits under disciplines with different values, an inherited rule says **Varies by class**.

To turn a rule off for most classes and on for a few, for example:

1. Leave the rule inherited, or set **Off** on the discipline.
2. Open **Categories** → **Federation rules** and pick the category that is the exception.
3. Choose **On** and press **Save rules**.

To undo a setting, choose **Inherited** again, or click **Reset**, and save.

**Allow custom competitor names** is off by default. Turn it on where competitors have their own name, such as formations, groups and breaking. Without it, competitors show under their dancers' names, unless the registration form asks for a team name.

### Club membership required

A federation can require that everyone who competes belongs to one of its clubs. Turn this on with **Club membership required**:

1. Open the federation rules of the federation, a division, a discipline, a category or a competition level, wherever the requirement should start (see [Where to find each editor](/federation-rules/editor/#where-to-find-each-editor)).
2. Under **Club membership required**, choose **Required**. **Disabled** is the default and checks nothing.
3. Press **Save rules**.

![Club membership required set to Required in the rule editor](/assets/images/federation-rules/club-membership-required.png)

From then on, every dancer in an entry must be an approved member of a club that the federation has approved. A club that is retired doesn't count. If one dancer in a couple or group isn't, the entry is refused when they register, with the message "Every dancer must be a member of a club that belongs to the federation." The dancer can ask a club to approve them as a member, and the club can apply to the federation if it isn't approved yet (see [Joining a federation](/school-club/joining-a-federation/)).

Entries made before you turned the rule on stay as they are.

**Only at some competitions.** To require a club at your championships but not elsewhere, set the rule on the competition level instead:

1. Open the division and go to **Competition Levels**, then the **Federation rules** tab.
2. Pick the level, for example your national championship.
3. Under **Club membership required**, choose **Required**, and press **Save rules**.

![Club membership required set to Required for a national championship level](/assets/images/federation-rules/club-membership-required-level.png)

What a competition level says goes before the other rules. **Required** asks for a club at every event of that level, also in classes that don't ask for one otherwise. **Disabled** lets dancers without a club enter at that level, even when the federation or the division requires one.

The level only counts for classes in its own division. Check that the organizer has chosen a level from the same division as the classes: an event in one division that uses another division's championship level isn't covered.

### Doubling: extra classes

Some federations let a couple or a solo dancer dance one more class at an event, beside their ordinary one. A Junior couple in A may also dance Youth A, for example. List these extra classes under **Doubling: extra classes**:

1. Open the **Federation rules** of the division, discipline or category it applies to, and choose **Teams & ages**. Set it on the categories when only some of them may double, for example couples and solos but not Pro/Am.
2. Press **Add doubling**.
3. Under **Ordinary class**, choose the class level and the age group the team comes from.
4. Under **Extra class**, choose only what changes. Leave the other one on **Same class level** or **Same age group**. The extra class is always in the same discipline and category.
5. Under **Competition levels**, choose **All**, **Only these** or **All except these**, and pick the levels. The list shows the levels of all your divisions, because an organizer can choose any of them for an event. If your divisions have levels with the same name, pick each one that should count.
6. Add one doubling for each extra class you allow, and press **Save rules**.

Another age group, at every event except the national championships:

![Doubling from Junior A to Youth A, at all competition levels except the national championships](/assets/images/federation-rules/doubling-age-group.png)

A higher class level in the same age group, only at a Grand Prix:

![Doubling from B to A in the same age group, only at Grand Prix](/assets/images/federation-rules/doubling-class-level.png)

What happens when a team registers:

- **The ordinary class comes first.** The extra class opens once the ordinary class on the same day is in the cart or registered. The team can't withdraw from the ordinary class, or move out of it, while it is still in the extra class. The organizer's staff can.
- **The extra class doesn't check age group or class membership.** Licenses and all other rules are checked as usual.
- **One step only.** An extra class never opens another one. To double into another age group, a team starts from its own age group: if Grand Senior may dance Senior, and Senior may dance Adult, a Grand Senior couple gets Senior but not Adult. Changing only the class level has no such check.

Doubling opens extra classes; it doesn't close any. To stop teams from entering several classes without it, also set **One class per category** (see [One class per category](/federation/registration-for-event/#one-class-per-category)). Doubling is the exception to that rule.

A list you set on a category replaces the division's whole list for that category. Entries made before you changed the rule stay as they are. To see what applies to a class, open **Rulebook** → **Rules**.

---

## Rankings

A ranking belongs to one division and counts results from the federation classes you add to it. Create and manage rankings in the division's **Ranking** section:

- **Add** under the list creates a ranking, and **Edit** on a row changes it.
- Click a row to open it. There you choose the ranking's classes and add corrections, and **Open rule review** and **Open enforcement log** take you to the Rulebook and the enforcement log.
- **Import** on a row recalculates the ranking now.

The full workflow is in [Federation Admin](/federation-rankings/federation-admin/).

When a competitor moves to another age group, the rules **Ranking kept when moving up an age group** and **Ranking kept when moving down an age group** decide whether their ranking results follow; see [Age moves](/federation/age-moves/#what-the-move-does).

---

## Licenses

License items can be scoped to a **Division** and a **Discipline** when you create them. A class then lists the license items it accepts:

1. Open the discipline's **Classes**.
2. Press **License rules** in the class's **Licenses** column. The badge shows how many are set.
3. Add the license items and choose whether each is required at registration, at progression, or both.

Only active license items that match the class's division and discipline are offered. The full workflow is in [Federation admin licenses](/federation-licenses/federation-admin/#4-map-license-items-to-classes).

---

## Troubleshooting

| Message | Cause |
|---|---|
| **This division has disciplines** | Delete or move the disciplines first. |
| **This division has age groups** / **This division has categories** / **This division has class levels** / **This division has competition levels** | Delete those first. |
| **This division has judging records** | The division has judging setups. |
| **This division has rankings** / **This division has ranking leagues** | Delete the division's rankings and leagues first. |
| **This division has classes** / **Discipline has classes** | Delete the classes first. |
| **This division is used by competition classes** / **Discipline is used by competition classes** | Competitions have classes in it. It cannot be deleted; set its **State** to **Retired** instead. |
| **Category has classes** / **Age Group has classes** | Delete the classes that use it first. |
| **Competitions use this class. Set it to Retired instead of deleting it.** | Events have classes made from it. Set the class's **State** to **Retired**. |
| **Dancers are placed in this class or have results history in it. Set it to Retired instead of deleting it.** | Dancers' promotion points or results are kept in it. Set the class's **State** to **Retired**. |
| **Licences are linked to this class. Remove the licence links first, or set the class to Retired.** | Remove the class from the licences under **Licenses**, or set its **State** to **Retired**. |

![A class that competitions use can't be deleted](/assets/images/federation-structure/class-delete-refused.png)

---

## Not in this version

- A discipline, category, age group or class level cannot be moved to another division, and nothing in Structure can be copied.

---

## Related pages

- [Members](/federation/members/): the competitors in each class
- [Federation Rules](/federation-rules/) and [How the round setup works](/federation-rules/reference/)
- [Age category rules](/federation-rules/age-category-rules/)
- [Promotion points](/federation/progression/)
- [Age moves](/federation/age-moves/)
- [Federation Rankings](/federation-rankings/)
- [Federation Licenses](/federation-licenses/)
- [Federation staff roles](/federation/staff-roles/)
