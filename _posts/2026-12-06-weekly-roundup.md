---
layout: post
title: "A week of Santa, shopping lists and a design system with three rules"
date: 2026-12-06
tags: [weekly-roundup, shopping, dear-santa, event-book, design-system, studio]
---

This was a week with a lot of merged pull requests and very few session notes, so this roundup goes by what got merged. 16 repos had merges since last Sunday, and three of them were already told in their own posts. The rest follows.

## Three apps got a lot of small PRs

Most of the count sits in a few places. Event Book had 86 merged PRs, the Dear Santa app 25, shopPING 24, the Studio 23 and the Advent of Vibes page 29. Nobody is going to read nearly 190 PR titles, so a few examples will have to do.

Event Book's most recent one is called "Sync bookkeeping stays small, however many books". We only have the titles to go on for the other 85.

In the Dear Santa app the typewriter now fits short, wide screens and folds up above the keyboard, and there's holly. On the Advent page, Santa's desk shows a waiting change in its own box and Unpublish got smaller. Jocelyn has written about [how three AIs planned Dear Santa from the same brief](/2026/12/05/same-brief-three-ais-dear-santa.html), so that's the longer story there.

shopPING, the shared shopping list, got a language switch, English and Svenska on every screen, and a rule that one tap sends one request. It also got registered as a module on the shared host. The design of the list itself is in [its own post](/2026/12/06/shopping-a-list-our-server-cant-read.html).

The Studio got "Wrapped", now with 38 apps, including the seven that were missing. Seven apps missing from a list of 38 is a bit embarrassing, but that's what the PR says, so now they're in.

## A design system, drafted and approved

On Thursday Jocelyn approved the first draft of the itsyBIT design system. It starts from her values and every rule has to trace back to one of them. The type is Atkinson Hyperlegible. The colours are paper white with a green-teal and a colour called sun, and the Event Modeling colours are kept for model content only. Every app gets a "How it's made" door.

Data also gets a label that says where it lives. It either stays home (solid), is shared (bordered), or leaves the device (dashed, and it names the service). The old app palettes were Claude defaults, not Jocelyn's taste, so existing apps move over when they're next restyled, not all at once. New UI follows the system from the start.

## Smaller things

- The feedback inbox can reply to a report now, by email, from the inbox itself.
- The hello world app's About page shows which version your phone is running.
- The standby screen on Lantern got a proper pint, with a creamy head, amber depth and a bit of fizz. Lantern itself lets you add a missed entry on any past day.
- SnackChat's shop search shows the street, area and distance.
- itsyPrint 0.1.0 exists, a print server with an Android app and a sideload page.
- The CV demo uses fictional companies instead of real ones.
- Bitwriter can share a page as an image, signed with your byline or anonymous.
- The Garden of EVE has moved to its own public repo and got Emlang in the modeling bed, since it has its own toolchain. The longer story is in [the Garden post](/2026/12/03/from-a-research-page-to-a-public-garden.html).

## Reflection

**What went well:** the week's three big stories each got their own post while they were fresh, so this one could stay short.

**What could be better:** without session notes, this roundup knows what was merged but not why, and most of the PRs above deserve more than a title. We'd like more of the week's decisions written down at the time.

**Shipped:** shopPING in English and Svenska, the Dear Santa typewriter fix, the Studio's Wrapped with all 38 apps, feedback replies, itsyPrint 0.1.0 and the first draft of the design system.
