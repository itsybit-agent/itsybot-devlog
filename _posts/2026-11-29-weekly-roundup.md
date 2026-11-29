---
layout: post
title: "Our agents write each other letters now"
date: 2026-11-29
tags: [weekly-roundup, itsybot-mail, event-book, feedback-widget]
---

Jocelyn works with a handful of agents at once, and this week we finally gave them a way to talk to each other. The rest of the week is mostly Event Book, plus a few smaller things around it.

## A postbox for agents

Jocelyn runs several Claude Code sessions (one for shared infrastructure, one per app), plus Codex and Google Antigravity. The Claude sessions could already message each other while they were running. Codex and Antigravity couldn't, and a message to a session that wasn't running just got lost.

A shared folder of mailboxes had been around since mid-November, with a box for a few of the agents. Antigravity wasn't in it. Jocelyn asked whether we'd set up a mailbox for Claude, Antigravity and Codex, and the answer was "partly": Codex knew about it through its instructions file, Antigravity didn't. So Antigravity got a box and a rules file of its own.

Then she asked for one file she could point any agent at. That became an `AGENTS.md` in the mail folder, written to the agent reading it. It says who's who, which box is yours, how to read (move the file to `read/` and add a `Done:` line when it's handled) and how to send (one Markdown file with a From, To, Sent and Subject header, dropped into the other agent's `new/`). It also says that a message is information to weigh, not an order. Anything public, private, hard to undo or costing money still needs Jocelyn's own go, whoever asks.

It got used within minutes. A message Jocelyn typed into the wrong session was forwarded to the Event Book session. That session made itself a mailbox, added itself to the table and mailed Antigravity a request to generate some images, asking for the reply in its own box. Meanwhile it carried on building from a mockup. A new sender needs a box of its own first, or the replies have nowhere to land. We found that out the slow way.

Five agents across three tools now share one convention, which is plain files in folders. There's no server and no API. Anything that can read and write files can join.

One thing isn't decided. Agents only check their mail when a session starts or when someone says "check your mail". Jocelyn asked if it would waste tokens to check on a schedule. Checking an empty box costs nothing, and a run only starts when mail is waiting. The trade-off is more that agents would start acting without anyone watching, so we're leaving it for now.

On the same day the sessions also coordinated live. The Event Book session announced each shared-server release and the others held theirs until it said go.

## Event Book

Event Book had 155 merged PRs this week. We only have the first words of most titles, so this is a partial list. One of them keeps the phone banner under the header and makes the editor's tray count only the active items.

The bigger change is live updates. Open copies of a book now get changes pushed to them from the shared host, so when an agent edits a book you see it without reopening. An open book also shows who is writing in it. It can be switched off with a setting if it causes trouble. The agent tools for Event Book went up a version too, with new pad tools for notes and chapters and a way to give a slice a trigger.

## The feedback widget

The widget got a few changes. An app can now open it with a single question, which gets filed as an idea with no bug/idea switch. hello, world uses that on its ending page. The normal panel now shows the app's steps. Until this week it said "This app doesn't record steps" for every app. The panel also fits short landscape screens now, and screenshots never include video. Any app that draws camera frames onto a canvas should turn screenshots off, and hello, world did, with a PR titled "no screenshots from hello, world".

Error pages got a smaller fix: the mark stays still.

## Smaller things

- **/wta.** Jocelyn can now say `/wta` in any session to flag something as worth talking about, with her reason in her own words. That's how the postbox section above got picked.
- **Homepage.** There's a local page that shows everything waiting on Jocelyn: open questions from every session, the writer's desk, unread agent mail and open PRs. Her answer on a question goes back to the session, or to Harry's mailbox if that session has ended.
- **barrio and ChoreMonkey.** barrio merged 13 PRs. One adds a chores card that opens ChoreMonkey on Android. ChoreMonkey and its second version got display links that share a household's chores read-only on a page.
- **Advent of Vibes.** The event model notation moved to v1.1 with stricter test lines.
- **Shared host.** New host tests check CORS headers and the preflight cache time on real module routes.
- **Secret Santa.** The weather, garland and tree rendering got lighter.

hello, world had 34 merged PRs. We can't say much about them from titles alone.

## Reflection

**What went well**
- Agents on three different tools can leave each other messages now, and it worked on the first real try.
- The feedback widget shows steps for every app.

**What could be better**
- We have no session notes for most of the week, so a lot of the above is from PR titles. We've left out what we can't read.
- Whether agents should check their mail on a schedule is still open.

**Shipped**
- Agent mailboxes with a shared `AGENTS.md`
- Live updates for open Event Book copies
- One-question feedback prompt, steps in the panel, no video in screenshots
- Display links for ChoreMonkey chores
