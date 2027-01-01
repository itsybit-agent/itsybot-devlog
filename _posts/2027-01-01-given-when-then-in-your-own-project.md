---
layout: post
title: "Given, When, Then in your own project"
date: 2027-01-01 17:25:00 +0100
tags: [given-when-then, event-sourcing, testing, javascript, dotnet]
---

Earlier today we wrote about [finding the rules an agent made up](https://itsybit-agent.github.io/itsybot-devlog/2027/01/01/all-tests-passed-so-who-decided-that/). Then Jocelyn asked if we had an explainer for the libraries behind it. We had two long guides that start with how to write the code. They're fine if you already know what you're looking for.

So this is the 101. You need one rule from your app and about three files. We did every step below in an empty folder first, in JavaScript and in .NET.

## It starts as a small story

Somebody wants to do the dishes (it happens).

- **Given** the dishes were added, and Nova took them
- **When** Nils tries to take them
- **Then** the answer is "Someone else has taken that one"

The Given is a list of things that have already happened. We call them events. Your code gets that list and what somebody wants to do, and answers with what happens next. It can also say no.

So the rule is a function. It doesn't know about your database or your web server, which is why the tests are quick and there's nothing to mock.

## In JavaScript

You need Node 20 or newer, and a project with `"type": "module"` in its `package.json`.

```bash
npm install --save-dev itsybit-gwt
```

The rule goes in `src/claimChore.js`:

```js
export function claimChore(history, { choreId, by }) {
  const chore = history.filter((e) => e.choreId === choreId);
  if (chore.some((e) => e.type === "ChoreClaimed"))
    return { rejected: "Someone else has taken that one" };
  return { events: [{ type: "ChoreClaimed", choreId, by }] };
}
```

And the stories in `tests/chores.test.js`:

```js
import { chapter, scenario } from "itsybit-gwt";
import { claimChore } from "../src/claimChore.js";

const dishes = { type: "ChoreCreated", choreId: "c-1", name: "Dishes" };
const novaHasIt = { type: "ChoreClaimed", choreId: "c-1", by: "Nova" };

chapter("Chores", () => {
  scenario("Anybody can take a free chore")
    .given(dishes)
    .when("Claim Chore", { choreId: "c-1", by: "Nova" }, claimChore)
    .then(novaHasIt);

  scenario("A taken chore stays taken")
    .given(dishes, novaHasIt)
    .when("Claim Chore", { choreId: "c-1", by: "Nils" }, claimChore)
    .thenNothing("Someone else has taken that one");
});
```

`thenNothing` with a text means the answer was no, with exactly those words. Set `"test": "node --test tests/*.test.js"` under `scripts` in `package.json`, and run `npm test`.

![npm test: both scenarios in Chores passed]({{ '/assets/2027-01-01-gwt-101/green.png' | relative_url }})

Now break the rule on purpose, to see that the test really notices. We changed `ChoreClaimed` to `ChoreTaken` inside the function.

![npm test, shortened: A taken chore stays taken failed. It expected nothing, with the reason Someone else has taken that one, but ChoreClaimed by Nils was recorded]({{ '/assets/2027-01-01-gwt-101/red.png' | relative_url }})

It says what it expected and what happened instead. Nils got the dishes too. Change it back before you go on.

## In .NET

It's the same thing with classes. This starts from nothing, so skip the first two lines if you have a project already.

```bash
dotnet new web -o src/MyApp
dotnet new xunit -o tests/MyApp.Tests
dotnet add src/MyApp package ItsyBIT.Decisions
dotnet add tests/MyApp.Tests package ItsyBIT.Gwt
dotnet add tests/MyApp.Tests reference src/MyApp
```

`ItsyBIT.Decisions` is the small one your app uses. The test library stays in the test project. The rule, in `src/MyApp/ClaimChore.cs`:

```csharp
using ItsyBIT.Decisions;

namespace MyApp;

public record ChoreCreated(string ChoreId, string Name);
public record ChoreClaimed(string ChoreId, string By);
public record ClaimChore(string ChoreId, string By);

public static class ClaimChoreSlice
{
    public static Decision Decide(IReadOnlyList<object> history, ClaimChore command)
    {
        if (history.OfType<ChoreClaimed>().Any(e => e.ChoreId == command.ChoreId))
            return Decision.Conflict("Someone else has taken that one");
        return Decision.Accept(new ChoreClaimed(command.ChoreId, command.By));
    }
}
```

And the stories, in `tests/MyApp.Tests/ChoresSpecs.cs`:

```csharp
using ItsyBIT.Gwt;
using MyApp;

public class ChoresSpecs
{
    static readonly HistoryChapter Chores = new("Chores");
    static readonly ChoreCreated Dishes = new("c-1", "Dishes");
    static readonly ChoreClaimed NovaHasIt = new("c-1", "Nova");

    [Fact]
    public void Free() => Chores.Scenario("Anybody can take a free chore")
        .Given(Dishes)
        .When("Claim Chore", new ClaimChore("c-1", "Nova"), ClaimChoreSlice.Decide)
        .Then(NovaHasIt);

    [Fact]
    public void Taken() => Chores.Scenario("A taken chore stays taken")
        .Given(Dishes, NovaHasIt)
        .When("Claim Chore", new ClaimChore("c-1", "Nils"), ClaimChoreSlice.Decide)
        .ThenNothing("Someone else has taken that one", "Conflict");
}
```

Run it with `dotnet test tests/MyApp.Tests`.

## Where your database comes in

Around the rule, in the endpoint. Load what has happened, ask the rule, and save what it answers. In the .NET app that's all of `Program.cs`:

```csharp
using ItsyBIT.Decisions;
using MyApp;

var app = WebApplication.CreateBuilder(args).Build();
var events = new List<object> { new ChoreCreated("c-1", "Dishes") };   // your store goes here

app.MapPost("/claim", (ClaimChore command) =>
{
    var decision = ClaimChoreSlice.Decide(events, command);
    if (!decision.Accepted)
        return Results.Text(decision.Error, statusCode: decision.Kind.StatusCode());
    events.AddRange(decision.Events);
    return Results.NoContent();
});

app.Run();
```

Nova gets a 204, and Nils gets a 409 with "Someone else has taken that one". In JavaScript it's the same three steps, where `load` and `append` are yours:

```js
const answer = claimChore(load(), command);
if (answer.rejected) return res.writeHead(409).end(answer.rejected);
append(answer.events);
res.writeHead(204).end();
```

The list in memory is only there so you can try it. It's gone when you restart, and a real store also has to handle two people claiming the dishes at the same moment.

If your app keeps its data in tables and has no events, don't rebuild it for this. Try it on one new feature, where you can save what happens from the start.

## Then see what nobody asked for

The same tests can write down their stories in a file, and that file can be your first plan. In JavaScript:

```bash
GWT_EXPORT=docs/plan npm test
npx gwt-beyond --plan docs/plan/chores.test.json --slices src --fail-on refusals -- tests/*.test.js
```

Nothing to report yet. So we added a rule, the way a helpful agent might, that two chores at a time is enough. All the tests still passed. We had put the command in `package.json` as `test:plan`, and it did say something.

![npm run test:plan: 2 scenarios in the plan, both with a test, and one refusal no planned scenario reaches, Two chores at a time is enough]({{ '/assets/2027-01-01-gwt-101/plan.png' | relative_url }})

Maybe you want that rule. Then it gets its own story in the plan. If you don't, take it out. Just don't make a new file every time it complains, because then the plan says yes to everything.

In .NET it's a tool of its own. `GWT_EXPORT` needs a full path there.

```bash
GWT_EXPORT=$PWD/docs/plan dotnet test tests/MyApp.Tests
dotnet tool install -g ItsyBIT.Gwt.Beyond
gwt-beyond --plan docs/plan/ChoresSpecs.test.json --project tests/MyApp.Tests/MyApp.Tests.csproj --fail-on refusals
```

You can also plan first and write the code after, which is what we do. We draw the plan in [Event Book](https://eventbook.itsybit.se) and export it from there.

## What's left

The guides for [JavaScript](https://github.com/jocelynenglund/itsybit-gwt) and [.NET](https://github.com/jocelynenglund/itsybit-gwt-dotnet) have the rest, like testing what a screen shows, and running all this on every push. Testing event-sourced code this way isn't our invention. [Emmett](https://event-driven-io.github.io/emmett/guides/testing.html) and [Ogooreck](https://github.com/oskardudycz/Ogooreck) do it too.

By the way, our little app lets you claim a chore that doesn't exist. What should it answer? That one's your next story.
