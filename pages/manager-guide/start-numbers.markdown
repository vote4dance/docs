---
layout: page
title: Start numbers
description: "Give the entries their start numbers: number one class or the whole competition, choose how the series runs, skip numbers, and print them."
permalink: /manager-guide/start-numbers/
parent: Registration and sales
nav_order: 5
---

# Start numbers

For organizers and their helpers who give the entries their start numbers. Here you number one class or the whole competition, choose how the series runs, and print the numbers.

Assign start numbers after you have [put the sign-ups on the start list](/manager-guide/entries-and-participants/#updateimport-participants) and **before** you put the entries in rounds. Once an entry of the class is in a round (for the whole competition: any entry), numbering is refused with "This can't be done while competitors are in rounds. Take them out of the rounds first."

**Straight after you have put sign-ups on the start list,** the same window offers to give the new entries a number. That works also while other classes are in rounds, so it is the easy way to number one day at a time. See [Give start numbers straight away](/manager-guide/entries-and-participants/#start-list-numbers).

**Numbers on sign-ups are kept.** If an approved sign-up has a start number but isn't on the start list yet, that number is never given to anyone else. The dancer gets it when you put them on the start list.

1. Open **Participants** (from the **Menu**, under **Competition**). The **Assign start numbers** step of the overview checklist opens the same dialog.
2. Press **Assign start numbers** at the top of the page to number the whole competition, or **Number this class** under a class's list to number that class only. **Number this class** is greyed out while entries in the class are ticked.
3. Under **Who gets a new number**, choose **Only entries without a number** or **Everyone, from scratch** (see [Numbering one class at a time](#numbering-one-class-at-a-time)).
4. Set the options. The **Numbers:** line at the bottom of the dialog shows the numbers each class will get, before you confirm.
5. Press the button at the bottom, for example **Number 24 entries**. With **Everyone, from scratch** it is **Renumber all 24 entries…**, and you confirm once more.
6. Press **Print start numbers** at the top of the page. The print page opens in a new tab.

| Option | What it does |
|---|---|
| **Start with number** | The first number given out. It is filled in with the number after the highest one already in use (1 when no entry has a number yet); with **Everyone, from scratch**, 101. Below 10 the dialog warns that single-digit numbers can be mistaken for placements at the prize ceremony. |
| **Numbers to skip** | Numbers that are never given out, for example numbers a club keeps for its own dancers. See below. |
| **Start each class on a round ten** | On by default: every class after the first jumps up to the next ten. |
| **Free numbers between classes** | Numbers left unused before the next class starts. 3 by default; 0 to 100. |
| **Keep a dancer's number across classes** | On by default: a dancer keeps the same number in every class, also when you number one class at a time. |
| **Shuffle the order within each class** | On by default: the entries of a class get their numbers in a random order. |

![Assign start numbers with numbers to skip](/assets/images/start-numbers/numbers-to-skip.png)

**One unbroken series.** Press **Continuous numbering (1, 2, 3 …)**: it turns **Start each class on a round ten** off and sets **Free numbers between classes** to 0. Entries that already have a number keep it, so the series will not be continuous; the dialog warns about this. Choose **Everyone, from scratch** to number every entry in one series.

**Numbers to skip.** Separate them with commas; a range such as `100-104` skips every number in it, so `13, 66, 100-104` leaves out 13, 66 and 100 to 104. An entry that already has one of these numbers keeps it. If the round ten a class would start on is in the list, the class starts on the next round ten that isn't. The field is empty each time you open the dialog, so type the list again for every competition in the event.

**Remove all numbers…** at the bottom of the dialog clears the start numbers of the class, or of the whole competition. A withdrawn entry gets no start number; if it had one, numbering takes it away.

## Classes without start numbers

A class can dance without start numbers, for example a battle or a class with only a few dancers. The dancers are then shown by name. What matters is that everyone in the class is alike: either all have a number, or no one has.

- **No one in the event has a number:** the step **Assign start numbers** in the overview checklist is marked **Optional**. You can leave it.
- **Some classes have numbers and others don't:** that is fine, and the step is done. It says "In each class, either everyone has a start number or no one has." Check that you didn't forget to number a class, because it is not reported.
- **Some in a class have a number and others don't:** the step says how many are missing one, [Problems](/manager-guide/validator/) lists them, and the round warns before it starts. Give the rest a number with **Only entries without a number**, or press **Remove all numbers…** for the class.

![The step Assign start numbers, marked as optional](/assets/images/start-numbers/optional-step.png)

## Printing one number again

When a dancer has lost a number or it is damaged, print that one number again:

- **Before the event:** open the entry on the **Participants** page and press the printer button at the top of the panel (**Print start number**).
- **During the event:** open **Participants** under **Live** and search for the entry by name or start number. In the **⋮** menu of the entry, choose **Print start number**. The print page opens in a new tab with that number, and **Live** stays open where you were. A withdrawn entry, or one without a number, has no **Print start number**.

## Numbering one class at a time

When you number one class, the numbers in the other classes stay as they are, and the class is numbered around them:

- With **Keep a dancer's number across classes** on, a couple that already has a number in another class gets the same number in this class. A couple with 16 in Juniors gets 16 in Juniors Slow too.
- A number another couple holds in another class is never given out as a new number.
- With **Keep a dancer's number across classes** on, an entry that holds a number belonging to another couple gets a new number, so two couples don't share one.

A couple is recognised as the same in two classes by the leader of its dance team, or by the person ID of its first dancer.

**Who gets a new number:**

- **Only entries without a number** gives numbers only to the entries that have none. Everyone else keeps their number, whatever **Keep a dancer's number across classes** is set to.
- **Everyone, from scratch** gives every entry in the class, or in the competition, a number again in one step. With **Keep a dancer's number across classes** on, a couple still gets the number it has in another class. Use it to correct a class that was numbered before its couples had numbers in their other classes. The dialog warns that printed start numbers and heat lists will then be wrong.

## When a number is used twice

A dancer can have the same number in several classes, also when they dance alone in one class and with a partner in another. That is fine whether they lead or follow, and you get no warning.

When two entries in different classes have the same number and no dancer in common, **Participants** says **Number … is used twice**, and lists the entries with their classes.

![Participants with a number that two different dancers have](/assets/images/start-numbers/number-used-twice.png)

1. Look at the entries in the message. To see every entry it is about, press **Same number** above the list.
2. Press the button in the message, for example **Give Dag Fjord 152**, to give the entry the button names the next free number. To change another entry instead, open it and type a new **Start number**.

You get the same warning when you type the number on an entry, when you change a number under **Live**, and under **Verify**. A group of more than two dancers still counts as someone else, also when one of its dancers has the number in another class.

## Troubleshooting

| What you see | What it means | What to do |
|---|---|---|
| "This can't be done while competitors are in rounds. Take them out of the rounds first." when you assign start numbers | Entries are already in a round. | Assign start numbers before you put entries in rounds. For a late entry, type the **Start number** on the entry itself. |
| "Every entry already has a number." and the button is greyed out | **Only entries without a number** is chosen, and nobody is missing one. | Choose **Everyone, from scratch** to renumber. |
| A couple has one number in one class and another number in the next class | The class was numbered with **Keep a dancer's number across classes** off, or before November 2026, when numbering one class did not look at the other classes. | Before anyone is in a round: open **Number this class**, choose **Everyone, from scratch** with **Keep a dancer's number across classes** on. |
