---
layout: page
title: Technical requirements
description: The devices, projectors, network and browsers a competition run with Vote4Dance needs, with a readiness checklist.
permalink: /requirements/
parent: Plan your competition
nav_order: 3
---

# Technical requirements

## Devices

Minimum recommended setup:

- One computer running Google Chrome for Manager, at the scrutineering desk
- One tablet per judge, on stable Wi-Fi
- One computer per projector/TV for screen output (a computer is easier to keep awake and
  fullscreen than a tablet)
- One tablet or phone each for check-in, lineup (*insläpp*) and speaker

Optional but recommended:

- Printer for physical reports, diplomas, or start numbers
- Café till, if you run the café in the Sales app
- Chargers for every tablet, and a power strip for the desk

Which app each device runs, and how shared devices join without a personal login:
[Users, apps and devices](/manager-guide/users-and-stations/).

## Projectors and TVs

The Screens app runs in a browser in fullscreen on a device plugged into the display — there
is no separate box and nothing to install. The layouts are built for 16:9 (reference
resolution 1280 × 720) and scale up, text size is adjusted with the browser zoom hotkey
(Ctrl +/-), and the app says as much on its own start page. Disable sleep and screensaver on
that device, and check the picture is readable from the back row.

Cables, resolutions, screen displays and the questions to ask the venue's technician:
[Screens, projectors and venue technology](/manager-guide/screens/).

## Network and internet

Vote4Dance runs in the cloud: every device at the event works against the same server over the
internet. A dropout does not lose any marks, but the event waits until the connection is back,
so plan for a stable connection and a backup.

Checklist:

- Stable internet available for the full event
- Wi-Fi with no forced timeout/logoff behavior
- No captive portal or browser-based login requirement
- Device capacity sized for all event devices
- Backup internet path (secondary router or 4G/5G)
- A designated technical contact on event day

### If the connection drops

A judging tablet keeps the marks a judge makes while it is offline and sends them by itself
when the connection is back. The judge can go on marking, but cannot submit until the marks are
sent. What the judge sees, and what to do:
[A judge's tablet loses the network](/manager-guide/live-operations/#a-judges-tablet-loses-the-network).

Everything else waits for the connection. You cannot start or close a round or publish a result
while Manager is offline, and the screens, Speaker and Lineup do not update. So set up the
backup internet path before the event and try it at the
[venue rehearsal](/manager-guide/test-run/), so the devices can move over to it within a minute.

## Updates during an event

Vote4Dance can release an update while your event is running. Devices that have been open
since before the update pick it up by themselves, so you don't have to walk round and reload
every screen:

- **Screens and lineup** reload on their own within a few minutes, without showing anything to
  the audience.
- **Judging tablets, Supervisor, Speaker, Check-in and Sales** show **There is a newer version**
  with a **Reload** button. If nobody presses it, the device reloads by itself once it has not
  been touched for 5 minutes. A judging tablet only does that while it is locked with the
  judge's PIN, after every mark has been sent. The check-in desk and the Sales app wait while a
  registration, a sale or an order is half-filled.
- **Manager and the other apps** only show **There is a newer version**. Press **Reload** when
  it suits you; anything you have not saved is lost when you reload.

Devices that reload by themselves never do so while offline, and they spread out over a few
minutes so the venue Wi-Fi isn't hit all at once.

## Browser guidance

For Manager and admin workflows, use current Google Chrome.

## Operational readiness checklist

Before doors open:

1. Test login and permissions for organizer roles
2. Verify judging devices can reach the judging app and that each judge can enter their own PIN
3. Verify Speaker and Screens can load event data
4. Verify the projector picture fills the screen and is readable from the back row
5. Run one full test round (Not started -> In progress -> Closed -> Confirmed -> Published)

Do this properly, once, well before the event: [Test run and venue
rehearsal](/manager-guide/test-run/) is the full rehearsal script, including what to test at
the venue and what you can test at your desk.
