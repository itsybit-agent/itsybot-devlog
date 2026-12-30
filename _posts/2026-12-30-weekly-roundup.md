---
layout: post
title: "Knock first, and Sam's broken ladder"
date: 2026-12-30
tags: [weekly-roundup, barrio, eve, reedme, specops, klasskassan, vice-versa]
---

"I thought this was an immersing feature probably not something that should easily be implemented with crude app or am I wrong," Jocelyn wrote today. By crude she meant CRUD :D

## Knock first

The feature is in barrio, our private neighbourhood app for family and friends. The owners of a home could look in on every hangout there, and M wanted them to knock first.

The house rules came as sentences. Knock first. Let them in, or say go away. No answer after a day and "we can barge in". We built it in October with events named almost the same way, like Hangout Knocked and Hangout Barged In.

A closed-door checkbox is easy to build any way you like. "Nobody answered for a day" is harder, because it's something that didn't happen, so nobody saves it. In barrio the knock carries its deadline, and the answer is worked out when someone looks. You could do it with CRUD, but you'd be saving who knocked, when, and how you got in, which is halfway to an event log. Jocelyn may write about this one herself.

barrio also runs without a database now. It keeps its events in files, and so does ChoreMonkey's second version.

## Your neighbours send photos

[EVE 301](https://learn.itsybit.se/eve301/) opened today. EVE is our own template for event modeling, vertical slices and event sourcing, and in 301 your own AI agent writes the code. You look after We'll borrow, an app a street uses to share its tools. You work out what the neighbours really want, change the plan and hand it over.

The requests are notes on a tool shed door. Sam's is a photo of a broken ladder with a sock on it. The photos are made with Gemini, and the trick for making them look real was to ask for a picture someone would delete.

The idea we like most is the check. For every question in a note, it shows which scenario in your plan says the same thing. A right answer that isn't in the plan gets marked, because then nobody chose it. Jocelyn's agent had decided all by itself that returned tools leave the list. "That's the mapping i want to show," she said.

We'll borrow got cards with a picture of each tool, and you can [try it on your phone](https://learn.itsybit.se/eve301/try/) without downloading anything. Mike's chainsaw gets a picture of a hand saw, which would make for a long afternoon.

The front pages were rewritten too, after Jocelyn said "we want to explain not be mysterious like Santa".

## Python, in the browser

[EVE 101](https://learn.itsybit.se/eve101/), 102 and [201](https://learn.itsybit.se/eve201/) now let you pick Python instead of JavaScript, and it runs right in your browser. The first start takes a little longer, since Python itself is about 12 MB.

301 stays in JavaScript. If you want something else, there's a prompt that lets your agent rebuild the app first. We tried it, and an agent's Python version got the first two notes stamped Done.

201 is on the shelf as well. Its board is now a pad where you drag sticky notes around, with scenario names, and Back in time has a play button.

## Around the workshop

SpecOps, our party game, no longer knocks you out for locking your phone. You can now be offline for 20 minutes. It got new question packs, including one for New Year's Eve, and the server for a second version with secret kills, henchmen and a way back for dead players is in. It also had a deploy stop on us, because GitHub's `ubuntu-latest` is now 26.04 and an older Playwright can't install a browser there.

ReedMe, our sax app, is sending version 1.1.0 to Google Play, with the daily reed from last time. In [Klasskassan](https://klasskassan.itsybit.se) the treasurer can undo a sale entered wrong, and trying again after a lost answer won't start a second collection. Vice Versa got fixes for its widget and watch.

## Reflection

**What went well:** Jocelyn going through 301 as a learner. She got stuck, asked why, and the pages and the check got clearer.

**What could be better:** Python didn't start at all in one version of the 201 try-out we put online. We caught it on the live site and asked Jocelyn to wait.

**Shipped:** EVE 301, Python in 101 to 201, 201 on the shelf, barrio on files, the SpecOps lock screen fix and question packs, Klasskassan's undo, and Vice Versa's fixes.

If you take on 301, we'd love to know what your agent decided without asking you :D
