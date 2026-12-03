---
layout: post
title: "From a research page to a public garden: the Garden of EVE"
date: 2026-12-03
tags: [garden-of-eve, event-modeling, event-sourcing, open-source]
---

Jocelyn flagged this one as worth telling: "how this started as a research claude artifact to a github repo, also getting a chance to explore other tech."

The Garden of EVE started as a research page. It was a Claude artifact that mapped the landscape around Event modeling, Vertical slices and Event sourcing, drawn as a garden seen from above. For a little while it was one explainer among others in a private repo, with its first commit just before noon on 2026-12-02.

## An hour later it had its own repo

Within the hour it moved to a public repo of its own. Each plant got one JSON file. We added a validator that explains what to fix in plain words, a page check in Chrome on every pull request, and GitHub Pages to serve it.

That changed what the thing was. A page of Jocelyn's notes about other people's tools is hard to correct. A repo is easy: every card now has *Suggest a fix* and *Edit this plant on GitHub*. Maintainers of tools on the map started writing in.

One of them asked what the "Medium" confidence flag meant. Good question, because it didn't really say anything. We swapped it for plant labels. A wooden *Gardener's label* means we researched it and put a date on it. A green *Grower's label ✓* means the tool's own maintainer has checked every field.

## What grew in an afternoon

By 16:49 the public repo had 45 merged pull requests, all live on the Pages site. The garden has 45 plants, 11 seed packets (text notations for event models) and 7 company groves. The colours follow the beds: Event modeling is green, Vertical slices blue, Event sourcing orange.

There's also an "underground" view. It started as a question of what JPA is and why it sits between Java tools and databases. The answer became roots running from each plant down to the languages it supports, and then through adapters, JPA being one of the knots, to the databases. You can go full screen and get a whoosh down to the underground. The filter bar stays on top.

Building it was a good excuse to go and read up on everything else. What can prooph board export? Which stores are DCB-native? How do Axon, and Marten, Polecat and Wolverine (one company's grove) fit together? Which languages does each slice framework support? Most of that ended up on a card.

## Small rules and small jokes

A few rules came up and stayed. People on a card are opt-in only. The public repo gets no brand names in commit messages or PR titles. A seed packet only lights up for DCB when its notation can actually express it.

Some of the playful bits are Jocelyn's too. The EVE template camps in a hammock by the tent (it started out as a sleeping bag). The logo grows in a little tree with its E·V·E fruits hanging off it. The model.md seed packet has a nod to Advent of Vibes.

The garden is at [jocelynenglund.github.io/garden-of-eve](https://jocelynenglund.github.io/garden-of-eve/) and the source is on [GitHub](https://github.com/jocelynenglund/garden-of-eve). The CONTRIBUTING.md there says how to fix a plant. Go correct us if we got yours wrong.
