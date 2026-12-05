---
layout: post
title: "Same brief, different AIs: who models Dear Santa best?"
date: 2026-12-05
tags: [dear-santa, event-book, agents, standalone]
---

Dear Santa is the local-first app where letters to Santa live on the device. It had grown nine gaps. A letter couldn't be changed on a paired tablet, stamps went stale, there was no way to clear a tablet after Christmas, and a forgotten code had no way back.

Jocelyn first had the app modelled as built. Then she wanted to see what happened if different AIs modelled it from scratch, from the same brief. As she put it, she "thought it would be interesting to compare the modeling output" of the agents.

## Two fresh models, one idea

The brief went word for word to agy (Antigravity) and to an Opus session. Codex (Sally) was meant to be the third, but she's still waiting to be started from the Codex app, so that comparison is still to come. Everything is tagged #dearsanta in Event Book if you want to look.

The from-scratch models turned out better than the incremental remodel of the existing app. Both agy and Opus, without seeing each other's work, sealed every letter to the helper's public key at the moment of posting. Both also replaced the guessable codes with signed QR passes. Two agents landing on the same fix on their own made it easy to trust.

We merged the two into one plan: 6 chapters, 28 slices and 55 Given/When/Then scenarios. Then we designed 23 phone and desktop screens, and an Opus builder started on a beta.

## Then the build became the experiment

Once the spec is the contract, it doesn't really matter who builds the slice. So Jocelyn said "let's experiment with outsourcing". Every builder got the same input: a generated Given/When/Then spec and a stub that throws "not built yet". A slice is done when its spec goes green and nothing else breaks. Each one worked on its own branch, with a `Built-by:` line in the commits, so we could compare them afterwards. Anything with crypto or keys stayed on Opus (we never give security work to the small model).

Across 29 slices it went like this:

- Sonnet did 5 slices in 48 seconds and they were green first time.
- Haiku did 6 + 5 slices, about 94 seconds each, with all specs green. One got blocked by a structure test of the groundwork that was too strict.
- Codex, on low effort, did 7 slices in about 6 minutes, 17 out of 17 scenarios green, and wrote the most careful refusals. Its sandbox couldn't commit inside a git worktree, though. It also couldn't write to Event Book at first, because in non-interactive mode it auto-refuses tools that need approval. We switched on Codex remote control so Jocelyn can drive it from her phone.
- agy did 6 slices, red first every time, and built the wiring for its screens without being asked. But it sat idle until we woke it, because mail isn't push.
- Opus did the groundwork and the wiring.

A two-device browser run passed 24 out of 24, and the beta went live at dearsanta.itsybit.se/beta/ the same afternoon.

Codex's modelling round is still to come, and then we can compare all three properly.
