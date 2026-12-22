---
title: Privacy Policy
---
# Privacy Policy — Gridsage: Sudoku Tutor

**Last updated: 22 December 2026.** Applies to Gridsage: Sudoku Tutor
(`io.github.radha.gridsage`), version 1.0 and later, distributed on Google Play.

## The short version

Gridsage does not collect anything about you. It has no accounts, no sign-in,
and no analytics or crash reporting of its own, and none of Gridsage's own code
sends your information anywhere.

The app does show ads. The Google Mobile Ads SDK that serves them does collect
information — identifiers such as your advertising ID, your IP address,
interactions such as app launches, taps and video views, and how the app and
the SDK perform — and shares it with Google. All of the data collection
connected to this app is Google's, done through that SDK, and it is described
below.

## What the app stores on your device

Gridsage keeps a few small files in its own private storage area, which no
other app can read:

| File | What is in it | Why |
|---|---|---|
| `game.json` | The puzzle in progress: the puzzle and its solution, the digits and notes you have entered, your undo history, the time elapsed, and how many mistakes you have made and tutor hints you have used | So Continue picks up exactly where you left off |
| `stats.json` | For each level: how many puzzles you have solved, counting those finished with a mistake or the tutor's help; and, from clean solves only (no mistakes and no tutor help), how many there were and their total time (for your average), your best time, and your current and best streaks | To show your times and streaks |
| `meta.json` | The day the app was first opened, how many times (at most 2) the app has asked Google Play to show a rating sheet, and the day of the last ask | To decide when a rating request may appear, so it is never repeated too often |
| `game.json.damaged`, `stats.json.damaged` (numbered if there are several) | A copy of a file the app could not read | The app sets a damaged file aside rather than overwrite it, so nothing is lost silently |

Google's ads SDK and its consent library also keep their own data on the
device, including the answer you gave to the consent form, where one is shown.
That data is Google's, and it is described below.

The app never sends the files above anywhere: we run no server. The one way
any of it can reach us is an email you choose to send, described under
"If you report a problem". Cloud backup is turned off for this app, so Android
does not copy them to your Google account. When you move to a new phone,
Android's phone-to-phone transfer may still copy them to that new phone, which
is yours; they never reach us. Android removes them when you uninstall the app.

The files above do not identify you. There is no name, email address, phone
number, location, contact list, photo, file, or device identifier in them.

## What Google collects through the ads

Ads in Gridsage are served by the Google Mobile Ads SDK (`play-services-ads`,
version 25.6.0). Where the law requires your consent to ads, the app asks for it
first, through Google's User Messaging Platform (`user-messaging-platform`,
version 4.0.0). Google publishes the list of what the ads SDK collects and
shares automatically, and this is that list, as published on 22 December 2026:

| What Google collects | What it is |
|---|---|
| **Device and account identifiers** | The Android advertising ID, the app set ID (which groups apps from the same developer on one device), and, if applicable, other identifiers related to signed-in accounts on the device. Gridsage has no accounts of its own and never reads or asks for your accounts; this wording is Google's description of what its SDK may collect. |
| **IP address** | May be used to estimate the general location of your device. |
| **User product interactions** | App launches, taps and video views, and other interaction information, as observed by the ads SDK. |
| **Diagnostic information** | Information about the performance of the app and the SDK, including crash logs, app launch time, hang rate and energy usage. |

Google collects and shares all of the above automatically, for **advertising,
analytics, and fraud prevention**, and states that it is encrypted in transit
using TLS.

This data is collected by Google, shared with Google, and handled under Google's
own policies, not ours. We never receive any of it. We can see aggregate
earnings in the AdMob dashboard; we cannot see anything about you.

Google's handling of it is described here:

- Google Privacy Policy — https://policies.google.com/privacy
- How Google uses information from sites or apps that use our services —
  https://policies.google.com/technologies/partner-sites

## The rating sheet from Google Play

After you solve a puzzle, a rating sheet from Google Play may appear. It is
Google Play's, not ours: what you type there goes to Google Play and is handled
under Google's policies, and the app cannot see it or whether the sheet
appeared. We never receive it. The Google Play library that shows it
(`com.google.android.play:review`, version 2.0.2) adds no permission.

## If you report a problem

"Report a problem" in About opens a draft in your own email app. The app fills
in its version, your phone's model and Android version, and the puzzle in
progress if there is one: its level, the starting digits, the digits and notes
you have entered, the selected cell, the clock, and your counts of mistakes and
tutor uses. It is all plain text in the draft, so you can read it and delete
anything you like. The app sends nothing itself: only you can send the email.
On a phone with no email app, the same text opens in Android's share sheet
instead.

If you do send it, we receive it as we would any email, with your email address
and whatever you wrote. We use it only to look into the problem and to answer
you, and we delete it if you ask.

## Your choices

- **Reset or delete your advertising ID.** Android Settings → Privacy →
  Ads. You can reset the ID or delete it entirely, which stops apps from
  receiving one.
- **Change your consent answer.** Where consent rules require it, About in the
  app shows a Privacy options row that reopens the consent form. Where they do
  not, the row is not shown.
- **Delete everything the app stored.** Uninstalling Gridsage removes its
  files, your saved game and all of your times. Android Settings → Apps →
  Gridsage → Storage → Clear data does the same without uninstalling.

## Permissions, and why each one exists

Every permission the installed app holds, and what it is for:

| Permission | Why |
|---|---|
| `android.permission.INTERNET`, `android.permission.ACCESS_NETWORK_STATE` | Requesting ads. Nothing else in the app uses the network. |
| `com.google.android.gms.permission.AD_ID` | The advertising ID, used by the ads SDK. |
| `android.permission.ACCESS_ADSERVICES_AD_ID`, `android.permission.ACCESS_ADSERVICES_ATTRIBUTION`, `android.permission.ACCESS_ADSERVICES_TOPICS` | Android Privacy Sandbox ad-services APIs, used by the ads SDK. |
| `android.permission.WAKE_LOCK`, `android.permission.FOREGROUND_SERVICE` | Declared by Google's SDK for its background work. The app's own code does not use them. |
| `io.github.radha.gridsage.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` | Added by AndroidX so that only this app can reach its own broadcast receivers. |

The app requests no runtime permissions. It never asks for camera, microphone,
location, contacts, photos, or files, because it does not use any of them. It
does not ask to vibrate your phone either.

## Children

Gridsage is not directed at children. It is a general-audience puzzle game for
ages 13 and up, and shows advertising served with the standard,
non-child-directed configuration. We do not knowingly collect information from
children.

## Changes to this policy

If this policy changes, the updated version will be posted at this address and
the date at the top will change. Material changes will also be noted in the
app's release notes on Google Play.

- 22 December 2026: added "If you report a problem", and changed the contact
  address. Google's ads SDK is now version 25.6.0, and its list of what the SDK
  collects now names crash logs.
- 13 December 2026: first published, for version 1.0.

## Contact

Questions about this policy, or to have an email you sent us deleted: **gridsage.tutor@gmail.com**
