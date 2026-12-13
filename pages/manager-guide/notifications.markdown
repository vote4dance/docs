---
layout: page
title: Notifications
description: Post short updates about your event and send them as push notifications to people who follow it in the Vote4Dance app.
permalink: /manager-guide/notifications/
parent: Registration and sales
nav_order: 9
help:
  manager.event.notifications: ""
---

# Notifications

On the **Notifications** page of Scrutineer you post short updates about the event, such as a schedule change or a reminder, and send them as a push notification to people who follow the event in the Vote4Dance app. **Notifications** is in the **Menu**, and on the overview under **Everything else**, in the **Event** list.

There is one Notifications page per event, not per competition. You can also write a notification on the day without leaving the run sheet: **Announce…** at the bottom of the run sheet opens the same **New notification** window, see [The run sheet](/manager-guide/live-operations/#the-run-sheet).

Emails are separate. What Vote4Dance emails to dancers, and how to email the participants of a competition, is on [Emails and the check-in QR code](/manager-guide/emails/).

## What it sends

A notification is one piece of text. It reaches people in two ways:

| Where | When | What it shows |
|---|---|---|
| **The event page**: the **Notifications** section on the public event page, and the **Updates** card in the app | As soon as you post it, whether you send it or not | The date and your text. The three newest are shown first; the rest are one tap away (**Show more** on the web page). |
| **A push notification** on phones | Only when you send it | The event name as the title and your text as the message. Tapping it opens the event in the app. |

No email is sent, and nothing appears on the screens in the hall.

**Anyone can read a posted notification**, including people who are not signed in. Do not post a draft you don't want the public to see yet.

## Who gets the push

The push goes to the event's **followers**: people who follow the event in the Vote4Dance app. When you send, you can also pick rounds under **Also tell the dancers in these rounds**: the dancers entered in those rounds get the push too, whether they follow the event or not.

A person gets the push only if:

- they are signed in to the Vote4Dance app on a phone, and have allowed notifications there;
- they have not turned off **Competition updates** ("Updates for competitions you follow.") in their notification settings. It is on by default. See [Building blocks](/building-blocks/#notifications).

At the top of the page, the number of followers is shown, for example "24 followers". Hover over it to see the first eight names. With no followers, the page says "Nobody follows this event yet. People follow it from the event page or the app." Some followers may not get the push, for the reasons above, so the push can reach fewer people than this number.

Apart from the rounds you pick, you cannot choose recipients. Every follower gets every notification you send. Clubs and judges who don't follow the event get nothing.

## Writing a notification

You need **Runs the event** on the event, see [Users, apps and devices](/manager-guide/users-and-stations/). The page is read-only once the event is **Closed** or **Archived**.

1. Press **New notification**. The **New notification** window opens.
2. If one fits, choose a text under **Start from a template**, for example **Running late**, **Start moved** or **Judge replaced**. The template fills in **Message**, and the parts it needs, such as **Minutes late** or **Round**, appear as boxes under the message. Fill them in. Typing in the message itself leaves the template behind.
3. Write or finish the text under **Message**.
4. Under **Who gets it**, check how many people it goes to, for example "Goes to 24 followers.", and pick rounds under **Also tell the dancers in these rounds** if their dancers should get it too.
5. Under **Type**, choose **Schedule update** or **Event update**. The type is a label in the list; it does not change who gets the push or what the push looks like.
6. Choose how to finish:
   - **Post without sending** puts the notification on the event page and notifies nobody. You see "Posted on the event page. Nobody was notified; send it from the notifications page if you want to." It is listed under **Posted, not sent**.
   - **Send to … people** (or **Send now** when you picked rounds) posts it and sends the push. See [Sending](#sending).

   ![The New notification window: the Running late template with Minutes late filled in, one round picked, Schedule update, and Post without sending or Send now](/assets/images/notifications/new-notification.png)

A message that still has a part to fill in cannot be sent: the window says "Fill in every placeholder in the message before you send it."

A web address in the text, starting with `https://` or `www.`, becomes a link people can click. It is a link on the event page, on the **Notifications** page in Scrutineer, in the run sheet's announcements list, and in the event's overview in the Vote4Dance app. The push notification on the phone stays plain text; tapping it opens the app, where the link can be tapped.

![A notification on the event page with its web address shown as a link](/assets/images/notifications/link-in-update.png)

Your text cannot contain the characters `<`, `>` or `\`. If it does, saving fails with "Malformed Request".

## Sending

From the **New notification** window, press **Send to … people** and confirm the question, for example "Send to 24 people now?". It can't be recalled.

A notification you posted without sending is under **Posted, not sent**. Press the phone button on its row (**Send now…**), pick rounds under **Also tell the dancers in these rounds** if you want, and confirm.

The push goes out at once. The notification moves to **Sent**, and its row shows "Sent" with the date and time, in the event's time zone. A sent notification has no send button any more, so each notification is sent only once.

A notification is marked as sent even when nobody can receive a push. In that case no push goes out, but the notification stays on the event page as before. When nobody at all would get it, no followers and no rounds picked, the window says "Nobody will get this message." and only **Post without sending** works.

If you send it again from an old window, or press twice, you see "This update has already been sent, or is being sent right now." Nothing is sent a second time.

If sending fails:

- When nobody has received it yet, you see "The update could not be sent. It is still unsent; press Send notifications to try again." The notification stays under **Posted, not sent**, so send it again from there.
- When it reached only some people, you see "The update reached only some followers before sending failed. It is marked as sent, so the others may not have been notified." The followers who already have it don't get it twice. If that matters, write a new notification with the same text and send it.

## Scheduling

There is no scheduling. A notification is sent when you send it, and the date shown with it is the date you created it. To send an update at a given time, write it in advance with **Post without sending**, and press **Send now…** at that time. It is public from the moment you post it.

## History

The page lists the event's notifications in two lists: **Posted, not sent** and **Sent**. Each row shows the date it was created, the type, the text, and for a sent one "Sent" with the time.

![The Notifications page: 4 followers, New notification, one notification posted but not sent with Send now, and two sent](/assets/images/notifications/notifications-page.png)

- On a notification that is not sent, **⋯** has **Edit** and **Delete**. **Edit** opens the row: change the type or the text and press **Save changes**.
- On a sent notification, **⋯** has **Edit text** and **Delete**. The change shows on the event page at once. A push that has already gone out is not changed or sent again, and after **Delete** people who already got it keep the push notification.

## Limits

- Push only, to followers of the event and to the dancers of rounds you pick, in the Vote4Dance app. No email, SMS or in-hall display.
- One send per notification. To send the same news again, write a new notification.
- No scheduled sending.
- No choice of recipients by competition, class, club or role.
- The push title is always the event name. There is no separate title field.
- Plain text only, without `<`, `>` or `\`.
- No count of how many phones the push reached.

## Related pages

- [Emails and the check-in QR code](/manager-guide/emails/): the emails Vote4Dance sends, and **Email participants**
- [Live operations](/manager-guide/live-operations/): using notifications on the day
- [Building blocks](/building-blocks/#notifications): how followers control what they receive
- [Screens, projectors and venue technology](/manager-guide/screens/): messages for the people in the hall
