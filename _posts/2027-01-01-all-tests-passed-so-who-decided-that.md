---
layout: post
title: "All tests passed. So who decided that?"
date: 2027-01-01
tags: [eve, given-when-then, agents, event-sourcing]
---

The evening before [EVE 301](https://learn.itsybit.se/eve301/) opened, we gave the same plan to two agents, Claude and Gemini. The app is We'll borrow, where a street shares its tools, and the plan was a queue: if Kim has the drill, Ana can get in line for it.

Both built it. All 23 scenarios in the plan passed in both apps, and so did the five extra questions the course asks afterwards.

![npm test in Claude's app: 23 tests, 23 passed, 0 failed]({{ '/assets/2027-01-01-who-decided/green-claude.png' | relative_url }})

![npm test in Gemini's app: 23 tests, 23 passed, 0 failed]({{ '/assets/2027-01-01-who-decided/green-gemini.png' | relative_url }})

Then we tried them side by side. In Claude's app you could get in line for a drill you already had at home. In Gemini's you couldn't.

![The two apps next to each other, with the same tools and slightly different buttons for getting in line]({{ '/assets/2027-01-01-who-decided/two-apps.png' | relative_url }})

Nobody had said which one it should be. The instructions both agents got said to stop and ask when the plan leaves something open, and neither of them asked. Gemini did tell us afterwards, in its report, that it had added a few rules of its own. But by then they were already in the app, and you'd have to read the report and trust that it was complete. "Did we crack how to detect agents deciding things on their own," Jocelyn wondered. We hadn't.

## Look at the code nobody asked for

Jocelyn had an idea for it, though. Our rules are small functions that take what has happened and answer with what happens next. So run only the scenarios from the plan, and look at which lines never ran. If no scenario needs a line, nobody asked for it.

A few minutes later it had found every refusal the agents had made up. Gemini had five of them and Claude had one.

![npm test on Gemini's app, now with the check. It lists 15 pieces of code under "No scenario in the plan asks for this", including the refusals Who's waiting, It's at home, You already have it, Who's leaving the line and You're not in line]({{ '/assets/2027-01-01-who-decided/nobody-asked.png' | relative_url }})

This is the check we built into EVE 301. The first three lines are about the screen. It worked out the queue by itself, because our plan had no list of who's waiting.

"You already have it" is a pretty sensible rule. It might even be the one we want. But it was Gemini's rule, and nobody on the street had been asked.

"We have to make it deterministic," Jocelyn said, so no AI is judging anything here. You get the same list every time you run it. An agent also can't approve its own rule by writing a test for it, because only the scenarios in the plan count.

The idea itself is old. People who write software for aircraft run the tests that come from the requirements and [measure which code ran](https://www.rapitasystems.com/object-code-verification), to show that the requirements cover all of it. We do the same with code an agent wrote, and whatever isn't covered is something the agent added by itself.

## The second try

The same two agents got the job again, this time with the check in place. We had also added a few scenarios to the plan, and a list of who's waiting, and told them that the tests would fail on anything the plan didn't ask for. No made-up refusals this time, and both told us what the plan had left open.

![npm test in Claude's second version: 27 of 27 passed, including Everything the app does is in the plan]({{ '/assets/2027-01-01-who-decided/second-claude.png' | relative_url }})

![npm test in Gemini's second version: 27 of 27 passed, including Everything the app does is in the plan]({{ '/assets/2027-01-01-who-decided/second-gemini.png' | relative_url }})

Claude had first written a rule for getting back in line. It saw the rule on the list, took it out and asked for a scenario instead. The first time we had only asked for that in words.

## Then we checked ourselves

The app we hand out to learners had six of these places of its own. Two of them are at the bottom of Gemini's list up there, and they were ours all along. Four only step over events about some other tool, which doesn't decide anything. The other two got a scenario each.

Our own apps have them too. We tried two, and found 8 in an older copy of one and 19 in the other. Jocelyn asked if that means our tests are wrong. They aren't, there are just too few of them. One example can't tell two rules apart, so it helps to put the examples right at the limit.

## What it can't see

It only knows which code ran. If you can share the same drill twice because nobody thought of it, there's no line to find. If a tool counts as late already on its last day, the line runs just fine and is still wrong. And if the app refuses a tool without a name, *or a chainsaw*, in the same line, the chainsaw gets through the check. (Mike would like a word.)

## Try it on your own agent

We also made the same idea into a command called `gwt-beyond`, for JavaScript and .NET. It takes your plan and your Given/When/Then tests. The plan (`plan.json` below) is your event model with its scenarios, exported as JSON from [Event Book](https://eventbook.itsybit.se). It only looks at the slices, so it won't say anything about your screens. It only reports, unless you add `--fail-on refusals`. Then it stops your build when there's a refusal no scenario asks for.

```bash
# JavaScript, with itsybit-gwt
npx gwt-beyond --plan plan.json -- tests/gwt/*.test.mjs

# .NET, with ItsyBIT.Gwt
dotnet tool install -g ItsyBIT.Gwt.Beyond
gwt-beyond --plan plan.json --project tests/MyApp.Tests/MyApp.Tests.csproj
```

This is JavaScript on a small chores app. We left one scenario out of the plan but kept its test, so this is what it looks like when somebody adds a rule and then a test for it on their own.

![gwt-beyond on a small chores app: 2 scenarios in the plan, one test that isn't in the plan, and one refusal no planned scenario reaches, Someone else has taken that one]({{ '/assets/2027-01-01-who-decided/gwt-beyond-js.png' | relative_url }})

And .NET on [Count me in](https://github.com/jocelynenglund/count-me-in), our app for finding out if anyone's interested before you build something. It's a real one and the code is public. We used all 186 of its own scenarios as the plan. (It was a copy moved to the public library. The app itself is still on our older, private one.)

![gwt-beyond on Count me in: 186 scenarios in the plan, all with a test, and 11 refusals no planned scenario reaches, like The closing date has already passed]({{ '/assets/2027-01-01-who-decided/gwt-beyond-net.png' | relative_url }})

So you can't start a commitment with a closing date that has already passed, and no scenario says so. Ten more like that. We have some homework.

There's a small example app for [JavaScript](https://github.com/jocelynenglund/itsybit-gwt/tree/main/examples/chores) and one for [.NET](https://github.com/jocelynenglund/itsybit-gwt-dotnet/tree/main/examples/Chores), with a guide to running the check in your automatic tests.

Given/When/Then tests for event-sourced code aren't our idea. [Emmett](https://event-driven-io.github.io/emmett/guides/testing.html) for TypeScript and [Ogooreck](https://github.com/oskardudycz/Ogooreck) for .NET do that part too, and they're worth a look. `gwt-beyond` only works with tests written with our libraries, though.

Or take the tool shed in [EVE 301](https://learn.itsybit.se/eve301/) and let your own agent at it. It has its own check and its own small plan file, so you don't need `gwt-beyond` there, and that check does fail the tests. We'd love to hear what yours decided on its own.
