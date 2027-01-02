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
  organizer.shop.keys: product-keys
  manager.event.cafe: the-café
  cafe.event: the-café
---

# Shop — tickets, meals and merch

The shop sells everything at your event that is not an entry fee: spectator tickets, weekend passes, table seats, meals, merch and the café menu. Buyers pay by card, the money goes to **your own Stripe account**, and the tickets land in the buyer's Vote4Dance account as QR codes that your desk scans.

Entry fees are not part of the shop — they stay on [Registration](/manager-guide/registration-checkin/).

A pass can also give its buyer places in the weekend's classes, parties and dinners, with a waiting line and leaders and followers kept even. That is on [Tracks and places](/manager-guide/tracks/).

Scanning at the door, arrivals and the Vote4Dance ID are on [At the door](/manager-guide/the-door/).

## Before you sell

| Requirement | Why |
|---|---|
| **A connected Stripe account** | Payments, receipts and refunds live in your own Stripe account. Products can be written as drafts without it, but nothing can be set **Active** until Stripe is connected. |
| **One currency for the event** | A card payment is one currency, so the first product you put on sale locks the currency for every other product on the event. Internal café products do not lock it. |
| **A decision on VAT** | Prices are always entered **including VAT**. Set the VAT rate per product if you are VAT-registered; leave it empty if you are not, and no VAT line appears on the receipt. |
| **A dated schedule** (only for day tickets) | A ticket that admits on one day needs the schedule to have that day, because the desk checks the ticket against the day. |

## Opening the shop

The shop is part of the **Sales** app, the same app that runs the café. Only people with **Scrutineer** ticked on **People & access** can open it — see [Users, apps and devices](/manager-guide/users-and-stations/). Someone with only **Sales** ticked runs the café and the till but does not see the shop, and a shared device such as a café till never shows it. A practice event has no shop.

1. Open the shop in one of these ways:
   - In Scrutineer, press **Shop** in the **Menu**, or on the overview under **Everything else**.
   - In the old Scrutineer, go to **Audience** and press **Shop**.
   - On your event page, tap the **Sales** tile under **Functions**, then press **Shop** in the Sales app's menu.
2. The shop opens in the Sales app. Its menu reads **Sell**, **Kitchen**, **Hand over**, **Products** and **Shop**; **Shop** is the page you are on.
3. Pick the tab you need: **Products**, **Tracks**, **Orders** or **Settings**.

![The Sales app's menu with Sell, Kitchen, Hand over, Products and Shop, above the Shop page and its tabs Products, Tracks, Orders and Settings](/assets/images/shop/sales-menu.png)

**Products** and **Orders** are described on this page. **Tracks** holds the classes, parties and dinners with a number of places, and **Settings** how dancers may wait for a place in them: see [Tracks and places](/manager-guide/tracks/).

Above the product list sit two cards that belong to the day itself: **Dancer admission** and **The door**.

A bookmark or link to an event's shop in the old Organizer app still works: it opens that shop in the Sales app.

## Products

{% include video.html key="manager-shop-product" %}

![The Products tab: one row per product with its kind, price now, how many are sold and held, the capacity and the status; the meal has two variants and the T-shirt three sizes under one row](/assets/images/shop/products-tab.png)

**New product** opens a short list of templates — **Spectator ticket**, **Meal**, **Table seat**, **T-shirt** or **Blank product** — so the usual things are two clicks away. Each row shows the price now, how many are sold and held, the capacity left and the status; variants fold under one row (*2 variants · shared picture*) that carries the group's picture and its summed counts.

### What a product has

| Field | What it does |
|---|---|
| **Kind** | **Pass**, **Ticket**, **Meal**, **Merch** or **Cafe**. Passes and tickets are what admits someone at the door; meals and merch are handed over at the desk. |
| **Visibility** | **On sale** puts the product on the public tickets page. **Internal** keeps it off the catalog entirely — staff order it for someone, which is what the café menu is. |
| **With a key only** | A switch for a product that is **On sale**. It takes the product off the public tickets page and sells it only to people you send a link. See [Product keys](#product-keys). |
| **Price incl. VAT** | Always the price the buyer pays. |
| **VAT rate (%)** | Optional. A rate here puts a VAT line on Stripe's receipt; leave it empty if you are not VAT-registered. |
| **Quantity** | The number you have. Empty means unlimited. Sold and held units are counted against it, so it doubles as capacity. |
| **Max per order** | Stops one buyer taking the whole stock. Empty means no limit. |
| **Valid on** | Which day(s) the product admits on. Empty means every day of the event. Pick a day from the schedule or type one. |
| **Group** | Products sharing a group are variants of one thing — T-shirt sizes, a meal with a vegetarian option, leader/follower passes. They fold into one row for the buyer and for you. |
| **Zone / table**, **Size** | Labels for table seats and merch sizes. |
| **Status** | **Draft**, **Active**, **Paused** or **Archived**. Only **Active** is on sale; **Paused** is "off sale for now" without archiving. |
| **Places in tracks** | Which classes, parties or dinners the product gives a place in, and whether it is sold for one role. The part is in the form once the event has a track. See [Let a product give places](/manager-guide/tracks/#let-a-product-give-places). |
| **Image** | Shown on the tickets page. The buyer sees the whole picture and opens it full size with a click or a tap, so a floor plan or a size chart can be read. Variants in a group share the first picture among them. Save the product first, then add the picture. |

![The Edit product form for a day ticket: Kind, Visibility, Name, Description, Price incl. VAT, VAT rate, Quantity, Max per order, Group, Valid on, Zone / table and Status](/assets/images/shop/product-editor.png)

A product that has been sold is never deleted — it is archived, so the tickets already out there keep their name, price and VAT rate as they were sold.

### Seats at numbered tables

To let buyers choose their table, make one ticket per table:

1. Name each ticket after its table, such as *Table 1*, and set **Quantity** to the number of seats at it.
2. Give the tables the same **Group**. With many tables, a group per side of the floor keeps each list short.
3. Add a floor plan as the **Image** of one table in each group.

The buyer sees the group with its floor plan, opens the plan full size, picks a table and chooses how many seats.

### Checking the public page

**Open public tickets page** in the toolbar opens what buyers see: the event's page with **/tickets** at the end, such as vote4dance.com/public/event/snow-ball-2026/tickets once the event is published. Send that link out; it is the same page the event's **Tickets** tab shows.

### When nothing is on sale

The **Tickets** tab only shows in the event's tabs while something is on sale. A link you have sent out keeps working outside the sales window, so a buyer who opens it is not left wondering whether the link is broken:

- **After the last sale has ended**, the page says **Sales have closed**, the date orders closed, and that questions go to you as the organizer. This is what someone sees who opens your "order now" link after the meal pre-order deadline.
- **Before the first sale opens**, it says **Sales haven't opened yet** and the date orders open.

Both have a **Back to the event** button. If the event has never had anything on sale, the link goes to the event's overview.

![The Tickets tab after the sales window: Sales have closed, when orders closed, who to contact, and Back to the event](/assets/images/shop/tickets-sales-closed.png)

## Product keys

A **key** is a link that you send to someone yourself. It does one or both of two things:

- **It opens a product that nobody else can buy.** Use it for a table that is meant for a sponsor's guests, or tickets for the judges' families.
- **It takes a percentage off a product,** also one that everyone can buy.

![The keys of a product, unfolded under its row: note, what the key gives, how many are used, valid until and who used it](/assets/images/event-keys/shop-product-keys.png)

### Sell a product with a key only

1. In the shop, open the **Products** tab and press **Edit** on the product, or create a new one.
2. Under **Visibility**, choose **On sale**. The switch **With a key only** appears.
3. Turn on **With a key only** and press **Save changes**. For a new product, the button is **Create product**.

The product is no longer on the public tickets page, and its row has the tag **With a key only**. Its **Status** still has to be **Active** to be sold. The check-in desk can still sell it, without a key.

### Create a product key

1. On the **Products** tab, press **Keys** on the row of the product. If it has variants, press **Keys** on the variant, for example one of the tables. The keys unfold under the row.
2. Press **Create key**.

   ![The Create key window for a product, with Number of items, Discount, Valid until and Note](/assets/images/event-keys/shop-create-key.png)
3. Fill in **Number of items**. One item is one ticket or pass. Give someone one key for several.
4. Under **Discount**, fill in a percentage from 1 to 99. For a product that is sold with a key only, you can leave it empty: the buyer then pays the full price.
5. Under **Valid until**, choose the last day and time the key works, at the latest when sales of the product end.
6. Write a **Note** that says who the key is for, for example "Robin Dahl, sponsor guests". Only you see it.
7. Press **Create key**. The window **Key created** shows the **Link**.
8. Press **Copy link**, send the link yourself, and press **Done**.

What the buyer sees is described in [A link from the organizer](/spectator/buying-tickets/#a-link-from-the-organizer).

### Follow and revoke product keys

**Keys** on the product's row shows how many keys it has, for example **Keys (4)**. The list says what each key **Gives**, how many items are **Used**, until when it is valid, and **Used by** whom.

- **To send the link again,** press **Copy link**.
- **To stop a key,** press **Revoke** and confirm. The link stops working and can't be turned on again. What was already bought with it is kept.

### Good to know about product keys

- **A key does not reserve anything.** If the product has a limited **Quantity**, the first to pay gets it. The window tells you how many are left when you create the key.
- **Anyone who has the link can use it.** Send it only to the person it is for.
- **The link works once the event is public.** Before that, the buyer sees **We couldn't find that event.** Publish the event before you send the link.
- **A discount is at most 99 %.** The shop can't sell something for nothing.
- **While someone is paying, their items on the key are held.** If they leave without paying, the key works again.
- **Vote4Dance's fee follows the discount.** The 5 % is taken on what the buyer actually pays.

For a discount on an entry fee, or to let a dancer register after closing, see [Late entry keys](/manager-guide/registration-periods/#late-entry-keys) and [Discount keys](/manager-guide/registration-periods/#discount-keys).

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
- **Void units** cancels individual tickets so they cannot be used. It does **not** move money — refund in Stripe first, then void. A ticket that had a place in a [track](/manager-guide/tracks/) gives it up, and the place goes to the next in line.

Refunds are always made in Stripe, on your own account. Vote4Dance mirrors the refunded amount back onto the order so the shop does not keep reading as fully paid.

A refund can fail after it was made, for example when the buyer's card has been closed. The amount is then taken off the order again, and an order that was refunded in full goes back to **Paid**. Its tickets stay cancelled, so they can't be used at the door. The money is back in your Stripe account: agree with the buyer on another way to pay it back.

When a buyer deletes their Vote4Dance account, their orders stay but lose the buyer's name, e-mail and note, so the order shows no buyer and there is no address to resend tickets to. The status, amounts, refunds and tickets are kept, and the tickets still work at the door.

## The door

![The door card: green ticks for Stripe, admission products on sale, dancer admission and the event days; a warning for dancers with no photo; no check-in station yet; and the counts Arrived today and Tickets used today](/assets/images/shop/door-readiness.png)

A pre-flight check for the day itself. It tells you, in one card, whether Stripe is connected, how many admission products are actually on sale, which days the schedule has, whether any pass or ticket is missing a day, how many check-in stations exist, and how many registered dancers still have no photo on their Vote4Dance ID. It also counts arrivals and tickets used today once the day is running.

Work down the card the week before the event; a red line here is a queue at the entrance.

**Open stations** on the card goes to the check-in stations. What the desk does with the tickets on the day is on [At the door](/manager-guide/the-door/).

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

The check-in desk sells the same products, with a cart, a total and **Paid in cash**, or by card with [Tap to Pay on iPhone](/manager-guide/tap-to-pay/). How the desk sells, hands tickets over and e-mails receipts is on [At the door](/manager-guide/the-door/#selling-at-the-desk).

The desk can also change the catalog under pressure, without opening Scrutineer: **Pause sales**, **Adjust stock** with a reason (**Recount**, **Damaged**, **Delivery**), and **Add a size** to an existing merch group. Every desk edit shows up on the product in the **Products** tab, with what changed, when and by whom.

## The café

The café menu is part of the shop as **internal** café products: never on the public catalog, ordered by staff for a person, and picked up at the counter. Nothing about how the café works day to day changed — only where the menu is edited.

In Scrutineer, **Sales** (in the **Menu**, and on the overview under **Everything else**) is the way in. **Manage orders** opens the café orders in the Sales app. If an active café product has no price, the page says so, for example "2 products have no price yet. Set prices in the sales counter before you sell.", with **Set prices ↗**. **Test a sale** lets you place one order from the page to try it; it creates a real order.

### Prices on café products

A café product can have a price. Set it on the product in the Sales app under **Products**. Staff and judges see it when they order: each product card shows the price next to its name, and the question before the order is sent names it, for example "Order 1 Coffee (SEK 3.00)?". In the Sales app, the product list in the order form shows it too.

![The café on a phone, with the price next to each product](/assets/images/cafe/staff-order-card.png)

A staff order is not paid when it is placed. The price is saved on the order as it was that day, so the order keeps its price even if you change the menu later, and the amount stays **To be settled** until you have invoiced or collected it.

![The product list in the Sales app's order form, with prices](/assets/images/cafe/order-form-prices.png)

### The kitchen

**Kitchen** in the Sales app's menu is the live queue of café orders, from the moment they are placed until they are handed over. It used to be called **Orders**; in the Sales app, **Orders** now means the shop's orders, on the **Shop** page.

![The top of the Kitchen page in the Sales app, with the heading Kitchen and the order form](/assets/images/cafe/kitchen.png)

### Completed orders and the final accounting

Every order that has been handed over is listed together under **Completed orders** on the **Kitchen** page of the Sales app, so you can do the final accounting from one place.

1. Open the Sales app and go to **Kitchen**.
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

Seat maps, ticket transfers between accounts and discount codes that the buyer types in are not built yet. To give someone a discount, send them a [product key](#product-keys). Table seats are sold as tickets with a zone label.

A waiting line, and leaders and followers kept even, are there for products that give places in a track: see [Tracks and places](/manager-guide/tracks/). A sold-out product without tracks has no waiting line.
