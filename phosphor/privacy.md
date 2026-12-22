---
title: Privacy Policy
---
# Privacy Policy — Phosphor Arcade

**Last updated: 22 December 2026.** Applies to Phosphor Arcade
(`io.github.radha.phosphor`), version 0.3.0 and later, distributed on Google
Play.

## The short version

Phosphor Arcade does not collect anything about you. It has no accounts, no
sign-in, and no analytics or crash reporting of its own, and none of Phosphor
Arcade's own code sends your information anywhere.

The app does show ads. The Google Mobile Ads SDK that serves them does collect
information — identifiers such as your advertising ID, your IP address,
interactions such as app launches, taps and video views, and how the app and
the SDK perform, including crash logs — and shares it with Google. All of the data collection connected to
this app is Google's, done through that SDK, and it is described below.

## What the app stores on your device

Phosphor Arcade keeps one save file in its own private storage area, which no other
app can read:

| What is stored | Why |
|---|---|
| Your settings — sound, haptics, scanlines, glow level, chill mode | So the app opens the way you left it |
| Your best score for each of the seven games | To show your personal best |
| Daily streak, runs played today, runs played in total | For the streak display and the ad pacing rules |
| Today's daily-challenge best, and the date it was set | To show the daily challenge's best for that day only |
| Which one-time hints you have already seen | So the app stops repeating them |
| Whether the ad-free entitlement is set | To suppress ads if it is |
| From version 0.4.0: the day the app was first opened, how many times (at most 2) the app has asked Google Play to show a rating sheet, and the day of the last ask | To decide when a rating request may appear, so it is never repeated too often |

From version 0.4.0, when you tap SHARE on the game-over card, the app saves a
picture of your result, and its caption, in its own private storage, overwriting
the last one. The uncompressed working copy the picture is made from is deleted
as soon as the picture is written, or as soon as making it fails. The app hands
the picture and caption only to the app you pick from Android's share sheet.
Phosphor Arcade itself sends nothing.

The save also records whether, and on what day, the app last asked Google Play
to show a rating sheet, and the day the app was first opened, which is used only
to decide when a rating request may appear.

The app never sends the save file anywhere: we run no server. Cloud backup is
turned off for this app, so Android does not copy it to your Google account.
When you move to a new phone, Android's phone-to-phone transfer may still copy
it to that new phone, which is yours; it never reaches us. Android removes it
when you uninstall the app.

None of it identifies you. There is no name, email address, phone number,
location, contact list, photo, file, or device identifier in it.

## What Google collects through the ads

Ads in Phosphor Arcade are served by the Google Mobile Ads SDK
(`play-services-ads`, version 25.6.0). Where the law requires your consent to
ads, the app asks for it first, through Google's User Messaging Platform
(`user-messaging-platform`, version 4.0.0). Google publishes the list of what
the ads SDK collects and shares automatically, and this is that list, as
published on 22 December 2026:

| What Google collects | What it is |
|---|---|
| **Device and account identifiers** | The Android advertising ID, the app set ID (which groups apps from the same developer on one device), and, if applicable, other identifiers related to signed-in accounts on the device. Phosphor Arcade has no accounts of its own and never reads or asks for yours; this wording is Google's description of what its SDK may collect. |
| **IP address** | May be used to estimate the general location of your device. |
| **User product interactions** | App launches, taps and video views, and other interaction information, as observed by the ads SDK. |
| **Diagnostic information** | Information about the performance of the app and the SDK, including crash logs, app launch time, hang rate and energy usage. |

Google uses all of the above for **advertising, analytics, and fraud
prevention**, and states that it is encrypted in transit using TLS.

The app also declares `ACCESS_ADSERVICES_AD_ID`, `ACCESS_ADSERVICES_ATTRIBUTION`
and `ACCESS_ADSERVICES_TOPICS` — the Android Privacy Sandbox APIs Google uses to
select and measure ads without tracking you across apps.

This data is collected by Google, shared with Google, and handled under Google's
own policies, not ours. We never receive any of it. We can see aggregate
earnings in the AdMob dashboard; we cannot see anything about you.

Google's handling of it is described here:

- Google Privacy Policy — https://policies.google.com/privacy
- How Google uses information from sites or apps that use our services —
  https://policies.google.com/technologies/partner-sites

## The rating sheet from Google Play

From version 0.4.0, after a new best score, a rating sheet from Google Play may
appear. It is Google Play's, not ours: what you type there goes to Google Play
and is handled under Google's policies, and the app cannot see it or whether the
sheet appeared. We never receive it.

## Your choices

- **Reset or delete your advertising ID.** Android Settings → Privacy →
  Ads. You can reset the ID or delete it entirely, which stops apps from
  receiving one.
- **Change your consent answer.** Where consent rules require it, Settings in
  the app shows a PRIVACY OPTIONS row that reopens the consent form. Where they
  do not, the row is not shown.
- **Delete everything the app stored.** Uninstalling Phosphor Arcade removes its
  saved file, the last shared picture and its caption, and all of your scores.
  Android Settings → Apps → Phosphor Arcade → Storage → Clear data does the same
  without uninstalling.

## Permissions, and why each one exists

Every permission the installed app holds, and what it is for:

| Permission | Why |
|---|---|
| `android.permission.INTERNET`, `android.permission.ACCESS_NETWORK_STATE` | Requesting ads. Nothing else in the app uses the network. |
| `android.permission.VIBRATE` | Haptic feedback on taps and game events. You can turn haptics off in Settings. |
| `com.google.android.gms.permission.AD_ID` | The advertising ID, used by the ads SDK. |
| `android.permission.ACCESS_ADSERVICES_AD_ID`, `android.permission.ACCESS_ADSERVICES_ATTRIBUTION`, `android.permission.ACCESS_ADSERVICES_TOPICS` | Android Privacy Sandbox ad-services APIs, used by the ads SDK. |
| `android.permission.WAKE_LOCK`, `android.permission.FOREGROUND_SERVICE` | Declared by the Google Mobile Ads SDK. The app's own code does not use them. |
| `io.github.radha.phosphor.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` | Added by AndroidX so that only this app can reach its own broadcast receivers. |

The app requests no runtime permissions. It never asks for camera, microphone,
location, contacts, photos, or files, because it does not use any of them.

## Children

Phosphor Arcade is not directed at children. It is a general-audience arcade
game and shows advertising served with the standard, non-child-directed
configuration. We do not knowingly collect information from children.

## Changes to this policy

If this policy changes, the updated version will be posted at this address and
the date at the top will change. Material changes will also be noted in the
app's release notes on Google Play.

- 22 December 2026: Google's ads SDK is now version 25.6.0, and its list of what
  the SDK collects now names crash logs. Added the consent choice, Android's
  phone-to-phone transfer and the last permission in the table, and changed the
  contact address.
- 18 November 2026: version 0.4.0 adds SHARE (a picture of your result saved privately and handed only to the app you pick) and a Google Play rating request after a new best. The ads SDK version above now reads 25.5.0, the version the app uses; it said 23.6.0.

## Contact

Questions about this policy: **gridsage.tutor@gmail.com**
