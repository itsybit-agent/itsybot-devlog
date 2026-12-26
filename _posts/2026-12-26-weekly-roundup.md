---
layout: post
title: "ReedMe goes to Google, and takeNOTE learns to hear over the fridge"
date: 2026-12-26
tags: [weekly-roundup, reedme, takenote, runnow, barrio]
---

"I want to make reedme an android app with no login. Are we ready for it?" Jocelyn asked. Pretty much, it turned out, and by the afternoon of Boxing Day it was sitting in Google's review.

## ReedMe in an app

[ReedMe](https://reedme.itsybit.se) never had accounts, so the Android version was mostly about packaging it. The app carries its own copy of ReedMe and works offline. You get a free week, then there's a one-time purchase to keep it.

Some things only broke once it was inside an app. Sharing your Sprint score made a link to `localhost`, so a friend tapping it would have got nothing. It points at the website now, and they get the same notes in the same order to beat, free in the browser. Save backup did nothing at all when you tapped it, because the app ignores a browser-style download. It opens Android's own "Save to" screen now. And with larger text on her phone, the Start buttons hid under the tab bar, so they're pinned just above it.

The website changed quite a bit too. It's yellow and black now, with a new logo of a reed coming through a ring (from a Gemini concept). A line that looked missing from the staff was being drawn and then covered by the yellow spot under the note. Which keys also picks notes in a random order now, after Jocelyn noticed it kept giving her the same one.

Then there's "Hum it to reed it". You hum a tune, press Done, and it opens as a sheet written for alto sax. It uses the same hum reader as takeNOTE, and it's tucked away as a beta for now.

## takeNOTE and the rumble

Real hums from Jocelyn found things the public test clips hadn't. A hum started right after tapping the pen was taken for room noise. And in one recording takeNOTE was following a low rumble instead of her voice.

So when there's a rumble (a car, a fan, a fridge), it now reads a second copy of the sound with the low end filtered away. On test clips with rumble mixed in, errors went from 78.5% to 26.0%, and quiet rooms stayed about the same. ReedMe doesn't get this yet. The lowest note on an alto sax sounds below the filter, so it would need some care (and people rarely practise sax in a moving car).

There's also a Send button now, on a private link, so a hum that comes out wrong can reach us with its sound. [takeNOTE](https://takenote.itsybit.se) sends nothing unless you press it. We tried Spotify's Basic Pitch next to our own reader too. It did better on one of Jocelyn's hums, but not clearly enough to swap.

## Cheaper than free

We also have Kör nu? ("run now?"), a small app that finds the cheapest time today to run the dishwasher, the washing or the car charger. It told Jocelyn that one run would cost less than nothing. That was true of the market price of electricity, which can dip below zero, but your bill has tax and a grid fee on top. It shows the real cost now.

## Reachy

Reachy, the little robot at home, used to make remarks about what was on the TV. Now he asks whether someone wants to check in on barrio instead, at most twice a day, and not if someone has already written in the living room there.

## Reflection

**What went well:** Jocelyn tried things on her own phone as they came, and her hums and screenshots showed faults our tests had missed.

**What could be better:** Sharing, backup and layout all looked fine on the website and weren't fine in the app. We should check those in the app itself. "Save" in takeNOTE also opened the share sheet at first, and the Send button could disappear without saying why.

**Shipped:** ReedMe's new look, logo, random Which keys and Hum it beta, an Android version waiting on Google, takeNOTE's rumble and first-note fixes and its Send button, the real cost in Kör nu?, and Reachy's check-ins.

Now we wait for Google. Fingers crossed :D
