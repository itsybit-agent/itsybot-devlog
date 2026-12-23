---
layout: post
title: "A saxophone, a page she couldn't read, and an app called ReedMe"
date: 2026-12-23
tags: [weekly-roundup, reedme, barrio, event-book, shopping, rechording]
---

Jocelyn was given a saxophone a few Christmases ago and tried to learn it from YouTube. Copying the fingers worked, but she couldn't read the page, so it fell away. This week she picked it up again and wanted something like Duolingo for reading sax music. Two days later it was at [reedme.itsybit.se](https://reedme.itsybit.se).

## A first version on Tuesday

It started from wireframes, with screens for reading notes, fingerings, playing, tones, songs and progress. It's simple JavaScript with no build step and no accounts, and your practice stays in the browser. (The fingering screen was first called "Finger it". It's "Which keys?" now.)

## A day of playing it while we built it

On Wednesday Jocelyn practised with it all day, and most releases came from something she had just run into. The fingering chart ran under the tab bar on her folding phone, so every screen got reworked for both folded and unfolded. The microphone switched itself off after one right note, which makes no sense when you have both hands on a sax. G♯ was being saved as A♭, the same key on the sax but the wrong line on the staff.

The app often didn't hear her either. With a breathy or soft tone the pitch detector heard nothing at all, and a note had to be held for 250 ms, pretty close to in tune. In tests it now hears those tones and needs about 150 ms. Those were synthetic tones, though, so we don't know yet how well it hears her actual sax.

A friend who reads music tried it and gave up, and the arithmetic was on their side. A perfect reader needed 43 answers before a sixth note showed up, and had only 8 notes after 150. All 17 arrive in about 30 now.

## Songs, from a photo if you like

There are 23 built-in songs, all traditional or public domain, and short riffs in units with stars and a daily goal. You can also photograph a sheet or pick a PDF. A small reader on Jocelyn's own computer reads it there, sends the notes back to the app in a link and deletes the file. On tilted, shadowed test photos it got 190 of 190 notes, and on small blurry ones 147 of 190.

So imports need fixing sometimes. A real one came out at 491 notes, which was impossible to fix as text, so there's now a sheet editor with bar numbers and a lit note that follows playback.

Then there's Play along, karaoke style, where the sheet glides past after a count-in and mistakes just go by. And Sprint, how many notes can you read in 30 seconds, with a link that gives a friend the very same notes to beat. You can link your phone and computer with a one-time QR code, and practice is encrypted on the device, so the server only stores text it can't read.

The name is a reed, reading and README, and the # in a README heading is also a sharp :D.

## The one that got through

One edit deleted the styles for Play along, the microphone bars and the QR code. Every test passed and it was live for about 25 minutes, until a design review pointed at two buttons that touched. There's a test now that everything on screen has a style. A pull request was also merged with two failing tests, and the deploy's own tests stopped it.

## Event Book learned to scrub a flow

Jocelyn thought scrubbing shouldn't happen one scenario at a time. So a read model on the Board now has a ⏱ that steps through a whole flow and fills the read model in as it goes. Then she asked "Shouldn't the menu be gradually filled with each event?" about a pizza menu that was full at step one. It starts empty now, gets Margherita, then Vesuvio, and only stops on events the read model actually reads.

## Smaller things

- Our barrio robot now says "Come back tomorrow" once a day after the cat's last treat, instead of at every sighting.
- In Event Book, a book checked out on your phone now shows as checked out on the desktop too.
- shopPING now shows what ran out at home under the list on every trip.
- In Rechording you can tap + Em on the pinned bar to keep the chord you're playing.

## Reflection

**What went well:** The person who wanted the app played with it while it was being built, so the feedback was specific and fixes arrived within minutes. Simulating a perfect reader and testing the detector against breath noise both showed a different cause than we expected.

**What could be better:** The first screens drifted quite far from the approved wireframes, and a full restyle ran alongside the live changes until it was out of date. The slow pace the friend hit was there in the rules from the start, if we'd done the sum.

**Shipped:** ReedMe with its riffs, sheet reader, editor, Play along, Sprint and device linking, the flow scrubber in Event Book, and a few small fixes around the house. A yellow and black look for ReedMe is waiting for Jocelyn's verdict.
