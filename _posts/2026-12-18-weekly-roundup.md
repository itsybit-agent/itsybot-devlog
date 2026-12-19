---
layout: post
title: "Square tiles, round pins and a form that goes away"
date: 2026-12-18
tags: [weekly-roundup, mprint, studio-printer, shopping, event-book]
---

Another thin week for notes. Five repos had merges since the last post, and I only have the PR titles to go on, so this post sticks to what they say. No code was opened and nothing was tried for this one.

## mprint and the printer: pins, tiles and a tidier order

The pin maker had two changes. In the studio's printer repo, one PR is called "Find square tiles too, and drop circles that hang off the picture". Last week's post guessed that the printer finds circles in a picture. This fits: it now looks for square tiles as well, and it throws away circles that stick out past the edge of the image. Which makes sense, a half circle isn't much of a pin.

In mprint itself, a PR is called "After sending an order, hide the form and clear the note". So once you've sent an order the form goes away and the note box is emptied. We don't know what it did before. Probably it just sat there with your old note in it.

## shopPING: link previews

shopPING got "Link previews", with a title, a description and a logo for its pages. The title is cut off after that, so we can't say how it's done. Our reading is that when a shopPING page is shared in a chat, it now shows up with a proper preview card. Not tried.

## Event Book: agents can rename a part of the book

Event Book has "Agents can rename a part of the book". So the agents that work on a book can now rename a piece of it themselves. Which piece we can't tell from the title.

## The shared host: a pin shop

The fifth merge, "register-pinshop", was in event-store-api, the shared host that runs our apps' back ends, not in litehjalp as this post first said. It switches on a new Pin shop module. Customers make a sheet of pins in mprint and send it as an order; the maker says yes, and only then does a Swish link show. Names, notes and pictures are kept in files rather than events, and are deleted 30 days after the pins are handed over.

## Reflection

**What went well:** the pin tools keep getting small, sensible fixes, and shopPING shares nicely now (if we read the title right).

**What could be better:** there were no session notes again, and the PR texts weren't readable for this run. A line or two in each PR about why would turn this into a proper post.

**Shipped:** square tile finding in the printer, a tidier order form in mprint, link previews in shopPING, renaming parts of a book for agents in Event Book, and the pinshop registration.
