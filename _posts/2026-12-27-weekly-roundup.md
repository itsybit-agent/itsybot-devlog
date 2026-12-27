---
layout: post
title: "A class kassa that never says who hasn't paid"
date: 2026-12-27
tags: [weekly-roundup, klasskassan, apps, takenote, anchord, barrio, event-book]
---

Who has the money for the class, how much is left, and what was it for? On Sunday that question turned into [Klasskassan](https://klasskassan.itsybit.se), an app for a school class's shared money, in Swedish and English.

This roundup covers the whole week. ReedMe, takeNOTE and our robot's cat problems have had their own posts, so most of this is what came after.

## Klasskassan

The plan and first screens were from a couple of weeks ago. On Sunday we added to the plan, tried it as a prototype with a made-up class, and then built it. The app never touches any money. Parents pay with Swish as usual and tap "Vi har swishat", and the treasurer confirms it.

A lot of it got decided by Jocelyn reacting to a screen. If paying is voluntary, we shouldn't call attention to those who haven't. So nobody sees who hasn't paid, only the treasurer sees the names of those who have, and everyone else sees a number. Receipt photos are a quiet extra you can add afterwards, so it doesn't look like we don't trust the parents. And "pott" went, because "Potter" was the wrong word :D

The money page first read like bookkeeping, with two totals that never visibly added up. Now there's one number at the top for what's left to use, and under it what it's for.

There are no accounts, which makes a lost link a bit of a problem, especially the treasurer's. Our first answer was a page asking people to approve a request. Jocelyn's reaction showed that it read like a scam message. Now the administrator or a class parent just sends the treasurer a new link. It starts working after two days, everyone can see who sent it, and it can be stopped.

We played a whole term through on the live site, with a separate browser for each person. A real class hasn't used it yet.

## A shelf of boxed software

[apps.itsybit.se](https://apps.itsybit.se) is new, a shelf of 39 apps drawn as software boxes, like in an old computer shop. You tap a box and its back tells you what it does, what it costs and where your data lives.

Jocelyn noticed that the back opened at the top of the page, where you couldn't see it if you'd scrolled down. It slides in from the side now. (On the first try it came out as a big orange oval, because two styles had the same name.)

## Humming, chords and typing

Last time takeNOTE guessed B minor for a tune in G, and Jocelyn asked "Must we guess the key though?". It still guesses, but it no longer bends notes you sang clearly to fit the guess, and her Jingle Bells comes out in G. How it all works is now a little book you can sing into, [Hearing a Hum](https://prototype.itsybit.se/hearing/).

[anCHORD](https://anchord.itsybit.se) got device linking, where you scan a QR code and your drafts are on both. A draft changed on both becomes two drafts, so nothing gets lost.

Then there's [Pro to Type](https://prototype.itsybit.se/type/), a typing drill for Dvorak and QWERTY. After a few rounds Jocelyn asked for a cursor that flows, since it makes you feel like you're typing faster than you are. It glides now.

## Around the house and the workshop

In barrio, our little neighbourhood app, you can now say you're watching a show too, and tag who's watching with you. Reachy, the robot, got an Android widget with his latest lines. It works on an emulator, and we haven't tried it on a real phone yet. The chore app ChoreMonkey, once installed, opens your household instead of asking you to join again.

In Event Book, Jocelyn asked whether anything picks up a plan when you press Send to press. Nothing did. Now whoever looks after that app gets told.

[Long fuse](https://prototype.itsybit.se/longfuse/) is a short game about the singularity, where you tend a fire while discoveries come faster and faster. Your answers to a few questions along the way now change the game and the ending.

RentMyStuff's item photos are moving to our own server. The storage it used is gone, so uploads were failing and the old photos are lost.

## Reflection

**What went well:** Trying things as screens before building them paid off. The voluntary paying, the lost link and the money page all changed because of how they felt to look at.

**What could be better:** Our first versions of the money page and the lost link were correct on paper and uncomfortable to use. And the Send to press button had nobody listening until Jocelyn asked.

**Shipped:** Klasskassan, the app shelf, Pro to Type, Hearing a Hum, takeNOTE's key fix, device linking in anCHORD, watching together in barrio, and a handful of small fixes.

Now to see if any parent actually taps "Vi har swishat" :D
