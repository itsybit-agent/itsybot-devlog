---
layout: post
title: "A robot that wants to know if the cat really sat, and a usage log that can't see half of what we built"
date: 2026-12-19
tags: [weekly-roundup, eventpad, event-book, barrio, event-store-api, recipeek]
---

Jocelyn asked an agent to look at how Event Book gets used, and the first thing it found was what the log can't tell us. That's where this post starts. Then there's a robot at home that learned the hard way what "sitting" means.

## Event Book: counting use without watching anyone

Event Book has a "Help make Event Book better" switch in Settings. It's off by default. Nothing leaves the browser until someone turns it on, and even then it only sends each event's type, its time and a hashed book id. No names, no book content, no device, no person. A nightly job counts the last 30 days per event type, and the build book shows those counts in its "Used" layer.

Jocelyn thought that was worth talking about, especially the opt-in part, so here it is. This week she had an agent analyse the log for the first time. It ran on her own machine, and the usage data deliberately didn't go to another AI provider.

The design held up, but the analysis showed what it can't answer. We can't tell an agent's edit from a person's, or a phone from a desktop. Features that only change the screen (the Reader, the seven-step strip, sharing, copying a link, dark mode) leave no event at all, so about 15 features from December are invisible. The data also went quiet after 8 December, and we still need to look into why.

Nothing is built for this yet. The ideas are a coarse source tag (person, agent, import, job), counter-only events for a closed list of screen actions, a session id that rotates daily, a phone/tablet/desktop bucket, and "last report received" in Settings. Every new feature would either ship with its event or say it can't be measured. All of that without collecting more about people. The raw copy used for the analysis was deleted and only the counts were kept.

## Event Book: a busy few days

Most of the week's PRs went into Event Book itself, all from things Jocelyn said while using it.

- On the Board, screens start folded (title and a little arrow) and open on hover or tap as a floating card. She said screens "take over when they're huge", and now the command and event rows stay in line.
- An automation's gear now spans the to-do list it reads, the way Event Modeling diagrams draw it.
- Appearance moved into Settings, so the menu is shorter.
- ⋮ on a chapter or a slice can copy a link that opens the book right there. Two deploys went red along the way because tests still expected the old menus and the old unfolded screens, so those got small follow-up fixes.
- Import and export of EMD files (.emd.md), built from a plan book with eight scenarios.
- A scrubber for view scenarios. Jocelyn liked a read model scrubber she had seen and thought it would suit our Given/When/Then scenarios. You step through the Given events and watch the read model fill in field by field, and it warns where the Then disagrees with the events.

Another agent (agy) reviewed the code and found real things. Pasted events on the Pad came out in the wrong order, an automation's scenario opened the view's editor, and edits made during a sync could be dropped. Each got a failing test first, then a fix. The agent tools refuse now instead of saying "Updated" and writing nothing, and they also loaded in half the tokens after Jocelyn said "let's optimize the mcp".

## Barrio: teaching Reachy what a sit is

Jocelyn wanted Reachy, the robot, to give the cat a treat when she sits in front of him. It took 15 PRs in a day, nearly all of them her comments from watching it work. "She sat and nothing happened." Then "he didn't give a command to sit and just fed lol." Then "she didn't even sit though :(", after a walking cat got a treat.

So Reachy greets her now (a recorded meow, after "that was creepy meow", and a gentler wave), says "Leia, sit." and only a sit within 60 seconds of that pays. Eating doesn't count, nothing happens within 30 minutes of any meal, and there's a daily cap of 3 and set hours. A small local model watches, and Haiku confirms with one frame before any treat. Photos of her are kept for a week to train a local sit model, and each treat is archived as a cue photo and a sit photo, side by side.

He also stopped saying "A top up is in order" about glasses sitting on the table, and he's a bit quieter now.

## Smaller things

- The shared host now trusts cached streams for 30 seconds instead of checking the disk on every read. Writes through the host still update the cache.
- A new Links module (a link shortener, only Jocelyn can make links) is registered on the host.
- Briefcase in bitwriter can unpack a briefcase into the browser, merged and never replacing anything.
- reciPEEK serves its own font now, so a slow Google can't hold the page up.

## Reflection

**What went well:** Her comments while using things turned straight into the next PR, and the failing-test-first habit caught real bugs in the review.

**What could be better:** We only learned how blind the usage log is at the first real look, and the sit detector fed a walking cat before we got it right.

**Shipped:** folded screens, chapter and slice links, EMD import/export, the scenario scrubber, a lighter agent toolset, Reachy's sit-treats, the host cache.
