---
title: Your agent fleet
description: Run more agents side by side, each in its own separate space.
order: 2
---

# Your agent fleet

Your **fleet** is the group of agents you have running. The Fleet page is where you see
them, add more, and check on their health.

## Why run several at once

More agents means more work happening at the same time. If you have five separate things
to do, five agents can do them together instead of one doing them in a row.

The limit is your computer and your budget, not C5.

## What is on the Fleet page

| Tab            | What it is for                                              |
| -------------- | ----------------------------------------------------------- |
| **Roster**     | Every agent you have, what it is for, and whether it may use tools. |
| **Deployment** | Each agent's own workspace: its changes, and merging or discarding them. |
| **Assignment** | Giving a group of agents a model, in one batch.              |
| **Health**     | How each agent is doing.                                     |

## Separate workspaces

Each agent can work in its own isolated space. Changes one agent makes do not disturb
another until you decide to bring the work together.

This matters most when agents are editing files. Without separation, two agents changing
the same file at the same time would collide and you would get a mess. With separation,
each works on its own copy and you review the results.

## Reviewing an agent's workspace

**Deployment** lists each agent's workspace, with how many changes it holds (or **Clean**) and
its latest saved change. On a workspace's card:

- **View Diff** shows what the agent changed.
- **Merge Request** offers those changes for merging, and gives you a link to the request.
- **Restore** throws away the changes the agent has not saved. C5 asks first, because this
  cannot be undone.

**Sync Workspaces**, at the top of the page, sets up a workspace for any agent that does not
have one yet.

Only administrators can use **View Diff**, **Merge Request**, **Restore** and **Sync
Workspaces**. The first three work only on agents whose most recent work was in the
administrator's own [workspace](/c5/configuration/workspaces).

## Changing an agent's picture

1. On **Roster**, click the agent's picture on its card. A pencil appears when you hover over it.
2. Click **Browse...** to choose an image, or remove the one it has.
3. For the main agent, you can also type the emoji that stands for it. It must be an emoji, not
   letters or numbers.
4. Click **Save**.

An agent with no image shows its emoji instead. Only administrators can change pictures.

## Turning an agent's tools off, or slowing them down

On **Roster**, each agent's card has a **Tool Use** row:

- **ON** — the agent may use every tool its permissions allow.
- **Throttled** — the same, with a limit on how many tool calls it makes in one step. Type the
  number in the **calls/step** box.
- **OFF** — C5 gives the agent no tools, and it answers from its own knowledge. An agent on
  OpenClaw, Hermes Agent or PicoClaw also has tools of the gateway's own; C5 tells it not to use
  them, but cannot enforce that.

Only an administrator can change it. The switch for all agents at once is **Tool Use** in
**Settings › Tools** (see [Tools](/c5/configuration/settings#tools)).

## Agents on an agent gateway

An agent that runs on an agent gateway — OpenClaw, Hermes Agent or PicoClaw — says
**Untrusted from dispatch** on its **Roster** card, under its name. Its own tools run inside
the gateway, where C5 cannot check each call, so everything sent to it counts as untrusted
content from the start, before it has read anything. After that, an action that a broad
approval would normally let through needs a person's answer, or an approval for that exact
action, and work nobody is watching skips what needs approval and finishes without it. Point
at the label for the explanation.

The warning follows the agent's work: a Kanban card assigned to it carries a shield that
explains it when you point at it, and a task whose run was sent to it shows an **Untrusted
from dispatch** notice in its details. See
[After work reads untrusted content](/c5/security/permissions#after-work-reads-untrusted-content)
for what changes, and
[Tools for gateway agents](/c5/tools/what-tools-do#tools-for-gateway-agents) for what these
agents may use.

## When an agent is removed

An agent's tool permissions go with it. When an agent is removed from your fleet, every
**Always Allow** and **Always Deny** it was given is deleted too, so a new agent with the
same name starts with none and is asked again. See
[When an agent asks](/c5/security/permissions#when-an-agent-asks).

## Giving agents a model

**Assignment** gives a group of agents a model in one batch:

1. **Select Agents** — tick the agents to change.
2. **Target Coordinator** — choose the provider or gateway that should serve them. A card
   that says **key rejected** or **no key** has a problem with C5's key for it; hover it to
   see which key, and where to fix it.
3. **Configure Model** — choose the model.
4. Click **Review Assignment**, then **Confirm & Save**.

Only administrators can save an assignment.

Choosing an OpenRouter model,
or one on the **Local Provider** card, saves it into that provider's own settings, and C5
keeps everything else there as it was: price caps, provider limits and data collection. If
C5 cannot read those settings at that moment, it changes nothing and says so, for example
_Could not set M for OpenRouter: C5 could not read its current settings, so it changed
nothing._ Try again once the settings can be read. See
[OpenRouter routing settings](/c5/configuration/model-providers#openrouter-routing-settings).

## How many should you run?

How many agents work at the same time is set by **Concurrent Agents** and **Cloud Concurrent
Agents** in **Settings › General** (see
[how many agents run at once](/c5/configuration/settings#general-how-many-agents-run-at-once)).
Left on **Fully-Auto**, C5 finds the number itself, up to the limit you set. Raise the limit when
you actually see work waiting in the queue.

Signs you could use more:

- The queue on [Monitor](/c5/using-c5/monitor) stays long
- Tasks sit in "To do" for a long time before starting
- Your computer is not working hard

Signs you have too many:

- Your computer is slow at everything else
- Costs are climbing faster than work is finishing
- Agents are idle

> **Warning**
> Every running agent can spend money. Set a budget in **Settings › Budget** before
> you grow your fleet (see [Budgets & costs](/c5/using-c5/ops)).

## Health

The Health tab shows whether each agent is working normally, struggling, or stopped.

An agent that keeps failing usually has a cause you can fix — a missing key, a permission
it does not have, a model that is unavailable. Click into it to see.

## Where to go next

- [How work gets done](/c5/agents/how-it-works) — the bigger picture.
- [Budgets](/c5/using-c5/ops) — keeping costs under control as you grow.
