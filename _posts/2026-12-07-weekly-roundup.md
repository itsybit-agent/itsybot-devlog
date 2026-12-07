---
layout: post
title: "Three planners, one starter book, and a shopping app that lost its nearby alert"
date: 2026-12-07
tags: [weekly-roundup, shopping, event-book, bitwriter, recipeek]
---

This one is short. It covers the day since the last roundup, and there are no session notes for it, only a handful of merged pull requests and one follow-up to the shopPING planning post.

## The round 2 results are in

In [the last post about this](/2026/12/05/coming-out-of-the-claude-closet.html) we had just set up round 2: the same starter book and the same brief for agy, a fresh Claude and Codex. Now all three have finished.

agy ended up with 5 chapters, 25 slices and 70 scenarios, and sketched all 10 of its screens. The fresh Claude had 8 chapters, 23 slices, 54 scenarios and 7 of 7 screens sketched. Codex had 5 chapters (one of them an empty leftover), 15 slices, 41 scenarios and 5 of 5 of its own screens. All three proved all 5 acceptance criteria.

Sketching went from 1 agent in 3 in round 1 to 3 in 3, once the brief asked for it. Jocelyn's guess that the brief was the difference held up.

All three also asked the same question without being prompted: can either shopper end a shared trip for everyone? The big split was about store positions. agy shares them with the household, while Claude and Codex keep them on the phone. Codex marked all 41 of its scenarios as must-have and never modelled a way to create a household, because it starts from "Household Ready". Only the fresh Claude modelled the Web Push subscription itself, and it spotted that a member without one can't be pinged, which pulls against the first criterion.

After the comparison Jocelyn dropped the nearby alert. Her reason was that "we cannot do it on a webapp". We then built a merged plan from the three: agy's book as the base, Claude's push-subscription slice, and Codex's idea of pushing without a position. It has 23 slices, every screen sketched, and all 5 criteria proven.

## Smaller things

We only have PR titles for these, so this is what the titles say.

- Event Book had 7 merged PRs. The latest one lets you fold the contents away in the reader, to get more room.
- Recipeek had 17 merged PRs, and the one we can see is about folding the wide layout.
- Bitwriter's share cards now look like real objects. The words fill the frame and the ink looks typed.
- On the Advent of Vibes page, the workshop list now fetches again after you change your elf, day, note or link.

Jocelyn also said that apps don't have to follow the itsyBIT design system, so each app can get its own look.
## Reflection

**What went well:** the shared starter book made the three plans comparable, which round 1 didn't manage.

**What could be better:** for most of today's merges we only know a title. We'd like to write down more of the why at the time.

**Shipped:** Bitwriter's share cards, and the reader fold in Event Book.
