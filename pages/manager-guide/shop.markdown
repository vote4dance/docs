---
layout: page
title: Shop — tickets, meals and merch
description: Sell spectator tickets, weekend passes, table seats, meals and merch for your event, paid by card to your own Stripe account.
permalink: /manager-guide/shop/
parent: Registration and sales
nav_order: 10
help:
  organizer.shop: ""
  organizer.shop.products: products
  organizer.shop.orders: orders
  manager.event.cafe: the-café
  cafe.event: the-café
---

# Shop — tickets, meals and merch

The shop sells everything at your event that is not an entry fee: spectator tickets, weekend passes, table seats, meals, merch and the café menu. Buyers pay by card, the money goes to **your own Stripe account**, and the tickets land in the buyer's Vote4Dance account as QR codes that your desk scans.

Entry fees are not part of the shop — they stay on [Registration](/manager-guide/registration-checkin/).

Scanning at the door, arrivals and the Vote4Dance ID are on [At the door](/manager-guide/the-door/).

## Before you sell

| Requirement | Why |
|---|---|
| **A connected Stripe account** | Payments, receipts and refunds live in your own Stripe account. Products can be written as drafts without it, but nothing can be set **Active** until Stripe is connected. |
| **One currency for the event** | A card payment is one currency, so the first product you put on sale locks the currency for every other product on the event. Internal café products do not lock it. |
| **A decision on VAT** | Prices are always entered **including VAT**. Set the VAT rate per product if you are VAT-registered; leave it empty if you are not, and no VAT line appears on the receipt. |
| **A dated schedule** (only for day tickets) | A ticket that admits on one day needs the schedule to have that day, because the desk checks the ticket against the day. |

## Opening the shop

There are two ways in:

- In Manager, open `Audience → Shop`. In Scrutineer (Beta), press **Shop** on the overview, under **Everything else**.
- On your event page, tap the **Organizer** tile under **Functions**.

The shop is part of the Organizer app, so the person opening it needs **Organizer** or Manager ticked — see [Users, apps and stations](/manager-guide/users-and-stations/).

The page has two tabs, **Products** and **Orders**. Above the product list sit two cards that belong to the day itself: **Dancer admission** and **The door**.

## Products

![The Products tab: one row per product with its kind, price now, how many are sold and held, the capacity and the status; the meal and the T-shirt each have two variants under one row](/assets/images/shop/products-tab.png)

**New product** opens a short list of templates — spectator ticket, meal, table seat, T-shirt or a blank product — so the usual things are two clicks away. Each row shows the price now, how many are sold and held, the capacity left and the status; variants fold under one row (*2 variants · shared picture*) that carries the group's picture and its summed counts.

### What a product has

| Field | What it does |
|---|---|
| **Kind** | Pass, Ticket, Meal, Merch or Café. Passes and tickets are what admits someone at the door; meals and merch are handed over at the desk. |
| **Visibility** | **On sale** puts the product on the public tickets page. **Internal** keeps it off the catalog entirely — staff order it for someone, which is what the café menu is. |
| **Price incl. VAT** | Always the price the buyer pays. |
| **VAT rate** | Optional. A rate here puts a VAT line on Stripe's receipt; leave it empty if you are not VAT-registered. |
| **Quantity** | The number you have. Empty means unlimited. Sold and held units are counted against it, so it doubles as capacity. |
| **Max per order** | Stops one buyer taking the whole stock. Empty means no limit. |
| **Valid on** | Which day(s) the product admits on. Empty means every day of the event. Pick a day from the schedule or type one. |
| **Group** | Products sharing a group are variants of one thing — T-shirt sizes, a meal with a vegetarian option, leader/follower passes. They fold into one row for the buyer and for you. |
| **Zone / table**, **Size** | Labels for table seats and merch sizes. |
| **Status** | Draft, Active, Paused or Archived. Only **Active** is on sale; **Paused** is "off sale for now" without archiving. |
| **Image** | Shown on the tickets page. Variants in a group share the first picture among them. Save the product first, then add the picture. |

![The Edit product form for a day ticket: Kind, Visibility, Name, Description, Price incl. VAT, VAT rate, Quantity, Max per order, Group, Valid on, Zone / table and Status](/assets/images/shop/product-editor.png)

A product that has been sold is never deleted — it is archived, so the tickets already out there keep their name, price and VAT rate as they were sold.

### Checking the public page

**Open public tickets page** in the toolbar opens what buyers see: the event's page with **/tickets** at the end, such as vote4dance.com/public/event/snow-ball-2026/tickets once the event is published. Send that link out; it is the same page the event's **Tickets** tab shows.

### When nothing is on sale

The **Tickets** tab only shows in the event's tabs while something is on sale. A link you have sent out keeps working outside the sales window, so a buyer who opens it is not left wondering whether the link is broken:

- **After the last sale has ended**, the page says **Sales have closed**, the date orders closed, and that questions go to you as the organizer. This is what someone sees who opens your "order now" link after the meal pre-order deadline.
- **Before the first sale opens**, it says **Sales haven't opened yet** and the date orders open.

Both have a **Back to the event** button. If the event has never had anything on sale, the link goes to the event's overview.

![The Tickets tab after the sales window: Sales have closed, the date orders closed, who to contact, and Back to the event](/assets/images/shop/tickets-sales-closed.png)

## Orders

![The Orders tab: three orders with the buyer, the items, the total and the status; two are Paid, one of them sold at the desk, and one is Awaiting payment](/assets/images/shop/orders-tab.png)

Every order, online and desk, with the buyer, the items, the total and how many of its tickets have been used. Search by buyer name, e-mail or ticket code, and filter by status or channel.

| Status | Meaning |
|---|---|
| **Awaiting payment** | The buyer is in checkout. The units are held for 30 minutes and then released automatically. |
| **Paid** | Paid. The tickets are live in the buyer's account and app. |
| **Refunded** | Refunded in Stripe, in full or in part. The refunded amount is shown on the order. |
| **Cancelled / Expired** | The checkout was abandoned or cancelled; the stock is back on sale. |

Two actions per order:

- **Resend tickets** e-mails the QR codes again, to the address on the order.
- **Void units** cancels individual tickets so they cannot be used. It does **not** move money — refund in Stripe first, then void.

Refunds are always made in Stripe, on your own account. Vote4Dance mirrors the refunded amount back onto the order so the shop does not keep reading as fully paid.

When a buyer deletes their Vote4Dance account, their orders stay but lose the buyer's name, e-mail and note, so the order shows no buyer and there is no address to resend tickets to. The status, amounts, refunds and tickets are kept, and the tickets still work at the door.

## The door

![The door card: green ticks for Stripe, admission products on sale, dancer admission and check-in stations; warnings for a ticket with no day set and for dancers with no photo; and the counts Arrived today and Tickets used today](/assets/images/shop/door-readiness.png)

A pre-flight check for the day itself. It tells you, in one card, whether Stripe is connected, how many admission products are actually on sale, which days the schedule has, whether any pass or ticket is missing a day, how many check-in stations exist, and how many registered dancers still have no photo on their Vote4Dance ID. It also counts arrivals and tickets used today once the day is running.

Work down the card the week before the event; a red line here is a queue at the entrance.

## Dancer admission

![The Dancer admission card with its three choices; Only on the days they dance is selected](/assets/images/shop/dancer-admission.png)

What a registration admits a dancer to, chosen per event:

| Choice | What it means |
|---|---|
| **Every day of the event** | An approved registration admits the dancer on every day. This is the default and what most events want. |
| **Only on the days they dance** | The dancer is admitted on the days one of their classes is on the schedule; other days need a ticket. |
| **Only with a ticket** | Registered dancers buy a ticket like everybody else. |

Dancers never need a ticket to compete under the first two choices — their Vote4Dance ID is what they show. The card warns you about classes the schedule cannot place on a day yet, because those dancers are admitted every day until the schedule says otherwise.

## Selling at the desk

The check-in station sells too: `Check-in → Sell`. It is the same catalog, with a cart, a total and **Paid in cash**. A customer can also pay by card on a staff member's iPhone: the staff member sells from the Vote4Dance app with Tap to Pay on iPhone — see [Tap to Pay on iPhone](/manager-guide/tap-to-pay/). A customer who prefers to pay on their own phone scans the QR on the page and buys there; passes are sold that way only.

![The Sell page at the desk: tickets, meals and merch with plus and minus buttons, the cart with its total and Paid in cash, and a QR code for a customer who buys on their own phone](/assets/images/shop/desk-sell.png)

- Tickets sold at the desk are handed over on the spot (**Use now**) or given as a code the buyer photographs.
- A receipt can be e-mailed from the sale, in the language picked next to the address. It starts on the language of the event's country, so a visitor from abroad can get theirs in English.
- Selling to a scanned account puts the tickets straight on that person's screen.

The desk can also adjust the catalog under pressure, without opening the Manager: **pause sales**, **adjust stock** with a reason (recount, damaged, delivery), and **add a size** to an existing merch group. Every desk edit shows up on the product in the Products tab, with what changed, when and by whom.

## The café

The café menu is part of the shop as **internal** café products: never on the public catalog, ordered by staff for a person, and picked up at the counter. Nothing about how the café works day to day changed — only where the menu is edited.

### Prices on café products

A café product can have a price. Set it on the product in the Cafe app under **Products**. Staff and judges see it when they order: each product card shows the price next to its name, and the question before the order is sent names it, for example "Order 1 Coffee (SEK 3.00)?". In the Cafe app, the product list in the order form shows it too.

![The café on a phone, with the price next to each product](/assets/images/cafe/staff-order-card.png)

A staff order is not paid when it is placed. The price is saved on the order as it was that day, so the order keeps its price even if you change the menu later, and the amount stays **To be settled** until you have invoiced or collected it.

![The product list in the Cafe app's order form, with prices](/assets/images/cafe/order-form-prices.png)

### Completed orders and the final accounting

Every order that has been handed over is listed together under **Completed orders** on the **Orders** page of the Cafe app, so you can do the final accounting from one place.

1. Open the Cafe app and go to **Orders**.
2. Scroll below the queue to **Completed orders**. The oldest order is first.
3. Read each row: when it was completed, the product, the quantity, the price of one, the total for the row, who it was for, and whether it is **Paid** or **To be settled**.
4. Read **Total** at the bottom for everything that was handed over. **To be settled (staff orders)** is the part that staff ordered and you still need to invoice or collect. Orders paid by card or at the desk count as **Paid**.
5. Click **Export CSV** to download the list for your accounting. The file has one line per order, with the date, product, quantity, price, total, currency, who it was for, whether it is paid, and the note. It opens in Excel or Numbers.

![Completed orders, with the total and the part still to be settled](/assets/images/cafe/completed-orders.png)

If an event sells in more than one currency, the totals are shown for each currency separately. An order you move back to pending leaves the list until it is handed over again.

## Money

- **Platform fee:** Vote4Dance takes 5 % of each shop payment. Stripe's own fees are separate and charged by Stripe.
- **Payouts:** the money is paid out by Stripe on your account's own schedule. Vote4Dance never holds it.
- **Receipts:** Stripe sends the receipt; the order keeps the link.
- **Refunds:** made by you in Stripe, then void the units in the Orders tab if the tickets should stop working.

## Not in this version

Seat maps, ticket transfers between accounts, discount codes, waitlists and role-balanced passes are not built yet. Table seats are sold as tickets with a zone label.
