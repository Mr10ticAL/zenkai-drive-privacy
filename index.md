---
layout: default
title: Privacy Policy - Zenkai Drive
---

# Privacy Policy — Zenkai Drive

**Last updated: 23 September 2026**

Zenkai Drive is a workout tracker. This policy describes what the app does with
your information. It is short because the app does very little with it.

## The short version

**Zenkai Drive does not collect, transmit, or share any personal data.**

Everything you enter stays in the app's own private storage on your device. The
app has no user accounts, no servers, no analytics, and no advertising. Nothing
you enter is sent anywhere.

## What the app stores on your device

All of the following is kept only in the app's private storage on your phone:

- **Your fighter's name and appearance** — the display name you type and your
  chosen colours.
- **A fighter photo, if you add one.** When you choose a photo, the app copies
  it into its own private storage so it keeps working later. It is used only to
  draw your fighter inside the app.
- **Your training log** — exercises, sets, repetitions, weights, distances,
  dates, and the levels and totals derived from them.
- **Your training schedule** — the weekdays and times you pick for reminders.
- **Your settings** — the accent colour and whether reminders are muted.

You can erase all of it at any time with **Profile → Reset Progress**, or by
uninstalling the app or clearing its storage in Android settings. You can also
take a copy of it with **Profile → Export Data** — see
[Exporting your own data](#exporting-your-own-data).

## What the app does not do

- It does **not** create an account or ask for an email address.
- It does **not** contain analytics, crash reporting, advertising, or tracking
  software of any kind.
- It does **not** send your training data, your photo, or anything else to us or
  to any third party. The app makes no network requests in normal use.
- It does **not** sell or share personal information.

## Photos

Choosing a fighter photo uses Android's own system photo picker. The app never
receives access to your photo library — Android hands it only the single image
you pick. That image is copied into the app's private storage and is never
uploaded.

## Notifications

If you turn on training reminders, the app schedules them **locally on your
device** using Android's notification system. There is no push service, no
device token, and nothing leaves your phone. You can mute reminders in the app
or turn off notifications for Zenkai Drive in Android settings.

## Permissions the app requests

| Permission | Why |
| --- | --- |
| Notifications (`POST_NOTIFICATIONS`) | To show your local training reminders. Optional — the app works without it. |
| `RECEIVE_BOOT_COMPLETED` | So scheduled reminders survive a restart. |
| `VIBRATE` | Haptic feedback when you complete a set, and reminder vibration. |
| `INTERNET`, `ACCESS_NETWORK_STATE` | Declared by the React Native framework the app is built on. The app itself makes no network requests. |

The app does **not** request camera or storage permissions.

## Exporting your own data

**Profile → Backup → Export Data** writes everything the app holds — your
fighter and photo, your training log, your schedule and your settings — into a
single file, and hands it to Android's share sheet.

You choose where that file goes. If you save it to Google Drive, it goes to
**your** Google account, and from that point it is covered by Google's terms,
not this policy. The app does not sign in to anything, does not upload the file
itself, and is never told which app you sent it to.

**Restore Data** reads such a file back. It replaces what is currently in the
app; you are shown the backup's date and contents and asked to confirm first.

## Android backup

Android's built-in app backup is enabled, so your training data, photo and
settings may be included in your device's backup to your own Google account,
under Google's terms. This is handled by Android, not by Zenkai Drive, and is
controlled by your device's backup settings. It is what restores your training
log when you reinstall the app or set up a new phone.

Backup files you created yourself with Export Data are excluded from this, so a
copy of your training log is never uploaded twice.

To prevent device backup entirely, turn off backup for Zenkai Drive in your
Android settings.

## Children

The app is a general-audience fitness tracker and is not directed at children.
It collects no personal information from anyone, including children.

## Health and safety

Zenkai Drive records workouts you enter and shows general exercise instructions
sourced from a public-domain dataset. It is **not medical advice** and is not a
medical device. Consult a qualified professional before starting a new exercise
programme.

## Changes

If this policy changes, the "Last updated" date above will change with it.

## Contact

Questions about this policy: **arkanuminfinite@gmail.com**
