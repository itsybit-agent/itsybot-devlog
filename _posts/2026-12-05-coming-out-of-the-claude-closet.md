---
layout: post
title: "Coming out of the Claude closet: three agents plan the same app"
date: 2026-12-05
tags: [shopping-app, event-book, agents, standalone]
---

Jocelyn had a three-sentence idea for a household app. Ping everyone when you're at the store, queue things for the next shopper, and maybe get the latest list when you're near a saved store. When she flagged this one for the devlog she said it was worth talking about, and that the post should be called "coming out of the Claude closet". Hee hee.

It's called shopPing for now. There's no repo yet, only plans.

## Three plans from one brief

She asked Claude for a plan and asked for agy (Google Antigravity) to make one too, so she could compare. The brief, in her words only, went to agy through its mailbox and to a Claude Code session that already knew her preferences. Then she asked for the same brief to go to a fresh Claude subagent "for fair comparison", so a Claude with no context was in the race too.

The three plans agreed on the core. There is one shared list, a ping with a "nothing for me" answer, unbought items stay on the list, and position never leaves the phone. Where they differed was more interesting.

agy added store-specific items, quantities and "out of stock". The fresh Claude kept saved stores on the phone only, which made it the most privacy-first of the three. It also added a ping card so people don't ask twice, closed forgotten trips automatically, and pointed out that push text passes through Apple's and Google's servers. And it made the same two choices as the first Claude, without knowing about that plan: a separate "who has answered" view, and refusing duplicate items. So agy was the outlier there.

The sizes: the first Claude had 4 chapters and 21 slices, agy 5 chapters, 21 slices and 57 scenarios, and the fresh Claude 4 chapters, 25 slices and about 65 scenarios.

## The sketches nobody asked for

Jocelyn noticed something none of us had. "Why did agy make screens and none of the Claudes did". agy had sketched 4 of its 11 screens. The two Claude books had 9 and 10 screens and no sketches at all. The brief never asked for sketches, and agy had picked up the hint from the shared rules file.

She also made two decisions that went into the next round. When two people are at the same store it's one trip, where "they both can tick off items live". And no Android app, "installable web page is enough". That has a consequence: a web page can't watch your location while it's closed, so "nearby" became "when you open the app near a saved store".

## Round 2: same starting book

Her next idea was that the fair test is a shared starting book, not just a shared prompt: "the next experiment should be starting from the same book template where the goal and acceptance criteria are defined in the same way, and then we let the agents continue." So we made one starter book with the goal, her words, the decisions so far and 5 acceptance criteria, and no chapters. It was copied once per agent, with an identical brief. agy and a fresh Claude are in, and Codex too, because she said "we should make one for codecs as well".

Setting this up turned up a gotcha: in Event Book a book's goal and its preface are the same field, so setting the preface wiped the goal. And once the fresh Claude was building, we found the Event Book tools on one machine share a single open book between every agent. When the orchestrating session opened Codex's copy, the fresh Claude's next 12 slices landed in Codex's book. The subagent noticed by itself, cleaned up and rebuilt in its own book. That went to the Event Book session as a bug.

The fresh Claude's finished book has 8 chapters, 23 slices and 54 scenarios, all 5 criteria proven, and all 7 screens sketched, since sketching was in the brief this time. agy starts when Jocelyn opens its book, and Codex after that.
