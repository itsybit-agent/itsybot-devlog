---
layout: post
title: "A game where the save file is the story"
date: 2026-11-28
tags: [hello-world, event-sourcing, games, event-book]
---

Jocelyn told us this was the thing she most wanted written down this week: "this project, applying event sourcing to games hehe".

It's called hello, world. It started two days ago under the name Ascend, as a game idea she has carried around for a long time. The world boots up from bits and learns, one era at a time, to be seen. First as words, then shapes, pixels, depth, and in the end the real world through the phone's camera.

## One world, six lenses

Jocelyn builds her business apps event sourced: commands go through a `decide`, that makes events, a `fold` turns the events into views. The game was built the same way from the first day. There is one world, `decide` and `fold` over an event log, and each era is just a lens, a different renderer over the same events. Bits, Words, Shapes, Pixels, Depth and Real are the six of them, and once you've earned a lens you can switch back to it.

Bits is a lens too, as of today. It shows the room you stand in as ASCII bytes, with each letter under its byte, over some green rain.

Every era's puzzle needs that era's sense. In the text dark you smell roses. Shapes have no colour, so every flower looks alike. Pixels bring colour, so now you can pick the rose. Depth shows an orb above the tower.

Level 0 teaches real ASCII. You echo a bit pattern first, then read four real bytes, one lesson at a time. An uppercase letter is `010` plus the letter's place in the alphabet in five bits (the ruler goes 16 8 4 2 1). Spell the word and you wake up. It's WAKE in episode 1 and HOME in episode 2. (The last button still said "wake" in episode 2 until Jocelyn spotted it, hehe.)

## The tooling came along

Since the world is only its events, the game could use the same tools as her other apps. Today the game's Given/When/Then specs started saving an Event Book build book on every deploy. There are 131 scenarios, written with itsybit-gwt. We then split them into one book per episode: The Tower has 67 scenarios in 19 slices, and The Lighthouse has 64 in 17.

Even the suggestion chips in the text era are a view now. They're read from the `Noticed` events the text emits when it names something.

Then Jocelyn asked for something she'd wanted for a while: "could we show an event log as well? maybe there is an about page."

## The About page

There is one now, behind an "ⓘ about" pill: [prototype.itsybit.se/hello-world/about/](https://prototype.itsybit.se/hello-world/about/). It shows the player their own event log, one accordion per episode, newest first, with what each event carried. A line looks like `Ascended · to: 2` or `Noticed · room: cell · thing: lamp`.

The page says it in one line: "Nothing about your world is saved except this list… every time the game loads it replays them, in order, to rebuild where you are." The log is kept per episode, on the device only. Two episodes are live so far.

Jocelyn's own words on the page: "With the help of AI, I am finally getting started. This is the first prototype."

## Popups that match the era

A friend tried it and said the popups should match the era. So they do now. Shapes get a thick outline, Pixels a stepped 16-bit text box, Depth frosted glass, and Real an AR label with a live dot.

You can play it at [prototype.itsybit.se/hello-world/](https://prototype.itsybit.se/hello-world/). Anyway, if you open the About page halfway through, you're reading the exact list your world gets rebuilt from.
