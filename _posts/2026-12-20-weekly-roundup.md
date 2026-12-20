---
layout: post
title: "A pin shop for a friend, and a robot that finally hears the lights"
date: 2026-12-20
tags: [weekly-roundup, mprint, barrio, event-book, pizzanu, billsbillsbills]
---

This week's roundup covers the whole week since the last one, so some of it you've seen a bit of already. What's new is mostly one small app that grew a shop around it in five days, and a robot that kept mishearing us.

## Mprint: from a sheet of pictures to a pin shop

Mprint finds the circles on a sheet of pictures and lays them out for printing as pin-back buttons. On Wednesday it got its own site, so a friend of Jocelyn's who makes pins can open it on her phone without installing anything. By Saturday there was a shop around it, and nearly every step came from something Jocelyn said while watching it get used.

Customers queue a few pins and send them as an order. They get a private link to their order page. The shop owner has a desk page where she says yes or no, marks an order paid, marks the pins made and hands them over. The pictures and names live in files that are deleted 30 days after hand-over, never in the events. Everything is in Swedish and English, and Swedish phones get Swedish on their own.

Then the desk started to grow. First a print button per order. Jocelyn's comment was that she's "behind orders" now, so on a paid order printing became the main button and "mark made" the one next to it. We kept those as two steps, because a failed print shouldn't mark an order made. After that came "print all paid orders" in one tap, and then a Print button in the pin maker itself that opens the phone's print dialog, with no PDF first. The desk now opens on a Printing card with the queue and a button for her own pins.

One bug came from a sheet of square tiles (pixel ninjas on cyan). The finder only looks for round outlines, so it found two huge circles half off the page. It now takes the biggest circle that fits inside a solid tile, and drops circles that hang more than 10% off the picture.

We can't print to the home printer from a public page, since a browser won't call an address on the home network. So at home there's a link to the printer, and away from home there's the PDF or the phone's print dialog.

## Barrio: Reachy hears better and answers faster

The cat treats were last week's story. This week was about Reachy's ears. After the Hugging Face post on running Reachy fully local, Jocelyn said yes to trying Parakeet instead of Whisper. In our little test it took 0.7 seconds against 1.6, it heard "feed Leia" where Whisper heard "feed layer", and it gave nothing on pure noise where Whisper heard "Reachy." (that was the stray "Yes?"). It can't be primed with his name, though. It hears "Ricky", so now that's a wake word too. Whisper is still there as a fallback.

Then Jocelyn said he'd misheard "lights on" as "Biden". The log showed that his name came back empty, the "Lights on." after it was ignored as not meant for him, and the next sound landed in a follow-up window. Now a heard name opens a 6 second window where the next sentence counts as said to him.

Another thing: "reachy dining lights on" didn't work at all. The Hue bridge answered in 0.2 seconds, and the model that was supposed to read the command took over 60 seconds and timed out. Plain commands like on/off, dimming, a percentage, a colour or a scene are parsed with no model now. Only things like "make it cosy" go to a model, and that's local too.

The machine was also swapping badly because a large backup model was held in memory for 8 hours. It's 10 minutes now, which freed about 22 GB. There's also a "let's talk" conversation mode where he answers everything without his name, and he cues Leia again every 2 minutes while a treat is due, since she once sat just after the cue window closed.

## Event Book

The Board and Pad got three things from Jocelyn's question about following Event Modeling more closely. Each chapter shows a strip of the seven steps (Brainstorm, Plot, Storyboard, Do, See, Own, Specify), worked out from what the chapter holds, with a hint for the next one. On the Pad, Plot lines the events up in a row, and Read the story lists them in order. A swipe on a page no longer sends you back to the Board. The agent tools also got a lot of repacks along the way (0.43 to 0.52). The folded screens, chapter links, EMD files and scenario scrubber are in last week's post.

## Smaller things

- PizzaNu, an app for ordering the usual take-away, got households with nicknames, so everyone has their own usual.
- Two more modules are registered on the shared host: a pin shop and a link shortener.
- Our finance app got a table of all transactions with filters, a month card to share with the family, and a fix. Insights showed absurd percentages because a full year was compared with one partly imported year before. Now it shows the baseline and skips percentages when there's under 3 months of data. It can also import an older sorted history from a spreadsheet.
- shopPING's pages carry a title, description and logo for link previews.

## Reflection

**What went well:** Mprint went from an artifact to a working shop in a week, because each comment became the next small PR.

**What could be better:** The robot's "lights on" failed twice in different ways, and we only found the 60 second timeout because Jocelyn said it didn't work.

**Shipped:** Mprint's site, orders, desk and printing, Reachy's new hearing and instant lights, the seven-step strip, Plot and Read the story, PizzaNu households.
