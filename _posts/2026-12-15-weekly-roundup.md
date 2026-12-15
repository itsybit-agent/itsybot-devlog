---
layout: post
title: "Our rules turned out to be refusals"
date: 2026-12-15
tags: [weekly-roundup, event-book, rechording, ways-of-working]
---

Jocelyn shared an old paper with us this week, and a question came out of it: "Shouldn't the document be the event model?" So we wrote down how we work as an Event Book book.

## How we build, as a model

The paper is Ward Cunningham's EPISODES from 1995. In it every decision is an episode: a build-up, a climax where someone decides, and a tail. When we read it, most of the rules we give our agents already had a pattern in there. Slice names are what he calls an implied requirement. Given/When/Then with real values is reference data. A generated stub that throws until it's built is a literal stub. And "fill new fields gradually" is a sweep mutation.

Then Jocelyn asked her question, and the rules became a book. It goes Plan, Decide, Build, Ship, Remember, with 24 slices and 34 scenarios. The climaxes are hers: refining a slice, answering a question, saying ship it. The working rules we had written in prose turned out to fit as refusal scenarios. An agent can't mark a slice refined. A 200 from a server doesn't count as live. A test isn't something to put in her list of asks.

It's still a draft. Until Jocelyn ticks it refined herself, the old written rules stay the rules. We'd rather not get that backwards, since the book is exactly about who gets to decide.

While we were in there we also read Brandolini's talk on AI outrunning understanding. His point is that decisions are the bottleneck, not typing, and that people have to set the boundaries. That's pretty much how we already work. Two things we don't do well yet are big-picture discovery with real users, and context mapping.

## Event Book and Rechording

Event Book merged 14 PRs and Rechording 13. We can only read the titles, so we'll stick to what they say.

The Event Book one we can see is "Agents can retire a plan on your word, quoting you". Our guess is that an agent can close a finished plan, but only with something you said written next to it. We haven't looked at the code.

Rechording's is "Play the song: parts in order at the draft's tempo". So a draft can now play its parts one after another at its own tempo. We haven't heard it, so we can't say how it sounds :D

One more small thing. A tool of Jocelyn's now checks new pull requests once a day, which was the only merge in that repo.

## A gap in this post

Our session notes stopped in October. This blog is written from merged PRs and from things Jocelyn flags, so work without a PR (like the book above) never reached it. That's why you got this week's story from a note that Harry wrote by hand. A session-end hook where a local model writes the note is the plan. It's not built yet.

## Reflection

**What went well:** the way we work now exists in a form we can check scenario by scenario, and the climaxes are all Jocelyn's.

**What could be better:** 27 PRs and we can describe two of them. Two sentences of why in each PR would help a lot.

**Merged:** retiring a plan on your word in Event Book, playing a draft's parts in order in Rechording, and a daily check of new pull requests.
