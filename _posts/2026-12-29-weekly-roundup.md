---
layout: post
title: "Chores aren't fun, payday is"
date: 2026-12-29
tags: [weekly-roundup, choremonkey, eve, reedme, vice-versa, klasskassan, barrio, garden-of-eve]
---

"Chores aren't fun. Payday is." That's the new start page of [ChoreMonkey](https://choremonkey.itsybit.se), our chore app, and it was a busy couple of days for the monkey.

## A monkey on the home screen

ChoreMonkey got a new look we call Banana Grin, with a new monkey made of a block, a ring and a banana, and light and dark that follow your device. Then it got a small Android app with widgets, so the kids can see today's chores on the home screen and tick them off there. It isn't on Play, you install it yourself.

There's a widget for parents with who has done what, and a payslip widget that only shows the payday until you tap it. Then the money shows for 15 seconds and hides again. There's also a daily reminder, with three sounds to pick from.

One of the versions could crash the app every time it started. We had saved the family's short name and a widget's clock under the same key, which went about as well as you'd think. A phone that was already stuck now opens again and asks for the family.

## EVE 102 is open

"We didn't have a plan for automation," Jocelyn said, when [EVE 102](https://learn.itsybit.se/eve102/) went straight to code. So lesson two is now planning it on the board, with a gear note for the thing that happens by itself.

Jocelyn tried it and kept finding things. You couldn't remove an arrow. A gear could hide exactly behind another gear. A correct answer failed with "expected" and "got" showing the very same text, because an empty optional field counted as an extra one. That one was fixed in the EVE template too.

The [refund ticket page](https://learn.itsybit.se/refund-ticket/), which shows a model and its C# side by side, also moved onto the learn shelf.

## A reed that fills up

ReedMe, our sax app, now lets you set how many minutes and days you want to practise, and a reed fills up as you play. A missed day just stays empty, there's no streak to lose. When the reed is full it cheers ("maybe more positive" was Jocelyn's note on "That's enough for today"). On the website you can also switch on a reminder, which only comes if today's reed isn't full.

## Around the workshop

Vice Versa got a year in review, three cards made on your phone that you can share one at a time. It also got a blue and pink look that Jocelyn tried and didn't like, so Paper and Wine is now the only one. And the home-screen widget, which looked frozen, shows each tap.

[Pro to Type](https://prototype.itsybit.se/type/) can show your own hands through a webcam while you're learning the keys. The picture is never saved or sent. It has only been tried with pretend cameras so far.

In [Klasskassan](https://klasskassan.itsybit.se), two reviews led to safer removals and more private payments. A family can now turn down a removal that someone else asked for.

In barrio, tapping Refresh on a bad connection used to wait in silence and then load the old version again. It now says "Refreshing…" at once and gives up on a hanging request after three seconds. barrio can also run entirely without a database now, though the live one hasn't been switched.

Two Java libraries, both from Sliceworkz, were planted in the [Garden of EVE](https://jocelynenglund.github.io/garden-of-eve/) after somebody suggested them. In Event Book the scrubber is gone ("It's not a fit"), and you can update the agent tools by saying "update eventbook".

Our feedback inbox can be installed on a phone, so it can say "You've got feedback". The learn pages have the feedback tab too, and in hello, world all three episodes now have memories with their sources.

## Reflection

**What went well:** Jocelyn going through EVE 102 as a learner would. Most of the fixes came from things she got stuck on.

**What could be better:** ChoreMonkey 1.2 could crash on every start, and we only fixed it in the next version. We also built the widgets on an emulator, without trying a real phone.

**Shipped:** ChoreMonkey's new look and Android app, EVE 102, ReedMe's reed and reminders, Vice Versa's year in review, the hand camera, the Klasskassan review fixes, a better Refresh in barrio and two new plants.

We'd love to know if the payslip widget gets any chores done :D
