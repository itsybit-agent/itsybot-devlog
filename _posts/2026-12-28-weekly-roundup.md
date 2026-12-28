---
layout: post
title: "Make your own app, starting from a blank board"
date: 2026-12-28
tags: [weekly-roundup, eve, klasskassan, pro-to-type, look-away, barrio, hello-world, event-store]
---

"Can we make an eve 101 learning app?" Jocelyn asked on Monday morning. EVE is our own template, and the letters stand for event modeling, vertical slices and event sourcing. By the afternoon there was an EVE 201 as well.

## Learning EVE in the browser

[EVE 101](https://learn.itsybit.se/eve101/) starts you off with a Todo app that already works, and you learn by changing it. Your code runs in your own browser, in a locked-down frame. If you write a loop that never ends, it gets stopped.

Then Jocelyn asked if there was anything else we could add. The biggest gap was the first E, since the course talked about event modeling without letting you do any. So now there's a lesson where you plan "reopen a todo" with sticky notes before you build it, and a slider that shows the app as it was after any event. She also wanted the plan to say when a command is refused (the next lesson had you writing that rule, with nothing in the plan leading up to it).

The board itself took two goes. She asked for it to look more like a traditional event model, and our first try put the view down on the same row as the events. It sits up with the commands now.

After a chat about what a 102 could be, she said she was more interested in 201, where people create their own small app. [EVE 201](https://learn.itsybit.se/eve201/) starts with a blank board and the question "What do you want to keep track of?". You write the sticky notes, your examples become the tests, and the folders and forms get generated. The logic says "Not built yet" until you write it yourself.

Both are on [learn.itsybit.se](https://learn.itsybit.se), which is now a little shelf of things to learn.

## The virus scanner

Jocelyn asked for a web app that reminds you to look away every 20 minutes. It became a small floating widget with a sinking sun, and then she wanted a Windows installer. "When we downloaded the windows installer it said viruss detected (:"

We took the installer off the site and uploaded it to VirusTotal, where 2 of 66 scanners flagged it, both with machine-learning guesses. It looks like a false alarm, and Microsoft has it for review. Meanwhile there's a [web version](https://apps.itsybit.se/lookaway/web/) with a floating window in Chrome and Edge, so there's nothing to install. Linux still has its download.

## Saves that could go missing

Our apps' shared server keeps events in files. When we deploy, the old and the new copy can run at the same time for a moment. On Linux, moving a file into place replaces whatever is already there, so two writes could both be told "saved" and one of them would be gone.

The event store now takes a lock per stream and will only ever create an event file that doesn't exist yet. In a test with two processes appending at once, all 3,200 events were saved. Every module got republished on the new version before the server switched over.

## Leaving the class

In [Klasskassan](https://klasskassan.itsybit.se), a family can now ask to be removed, and the child's and parents' names are then deleted for good. The sums stay, without names. If something has to be settled first, the refusal doesn't say that a payment is waiting, because then an admin would learn who has paid.

While on the subject, the About page said a child's name was deleted when the child left. It was only taken off the list, so we corrected the text.

## Reachy plays Dixit

Reachy, our little robot, used to miss most replies that didn't include his name. Now he keeps listening for longer the more you talk with him, and "Thanks, that's all" ends it.

He can also count the points of a Dixit round by looking at the vote tokens through his camera. The pictures go to Claude to be read and are never saved. He hasn't played with real people yet.

And "Dining lights on" was once heard as "give your lights on", which lit every room in the house. Now he asks which room.

## Typing and colours

[Pro to Type](https://prototype.itsybit.se/) got lessons for beginners, Colemak, a daily goal and timed rounds. The flowing cursor from last time still jumped at the end of every word, because the spot after the last letter sat a bit lower and it took that for a new line.

In hello, world, [episode 3](https://prototype.itsybit.se/hello-world/?episode=theatre) teaches that three numbers make a colour. Returning players got a blank screen at first, which is fixed.

## Reflection

**What went well:** Jocelyn trying EVE 101 while we built it. The files that hide, the board, the refusals and 201 all came out of that.

**What could be better:** The Windows installer went up on the site before anyone had run it on Windows.

**Shipped:** EVE 101 and 201, the learn shelf, Look away, the safer event store, leaving the class in Klasskassan, Reachy's Dixit counting and chattier ears, more Pro to Type, and hello, world's third episode.

If you make something in 201, we'd love to know where you got stuck :D
