---
title: Choosing models
description: Match the right SI model to the right job to balance quality, speed, and cost.
order: 4
---

# Choosing models

A **model** is the SI brain an agent thinks with. C5 does not lock you into one. You can
use several, and let different jobs use different ones.

## Why this matters

Models differ in three ways that pull against each other:

- **How capable they are.** Stronger models handle harder problems.
- **How fast they are.** Smaller models answer quicker.
- **What they cost.** Stronger usually costs more per use.

Using the strongest model for everything works, but you pay for power you do not need on
simple jobs. Using the cheapest for everything saves money until it gets something
important wrong.

The answer is to match the model to the job.

## A simple approach

| Kind of work                              | What to use             |
| ----------------------------------------- | ----------------------- |
| Sorting, labeling, simple formatting      | A small, fast model     |
| Everyday writing and summarizing          | A mid-range model       |
| Hard reasoning, tricky analysis, planning  | Your strongest model    |
| Bulk repetitive work                      | A local model, if you can |

C5 sets sensible defaults so this works reasonably well before you touch anything.

## Changing the defaults

C5 sorts each task into one of four kinds of work — **Trivial**, **Simple**, **Standard** and
**Complex** — and you can choose a model for each:

1. Go to **Settings**.
2. Open the **Config** tab of the provider or gateway you want to change. Each one you turn on
   in **Settings › Integrations** adds a tab of its own, marked with its icon. The OpenClaw,
   Hermes and PicoClaw tabs open only for an administrator, and not from a device paired
   through Remote Control.
3. Under **Complexity Routing**, choose a **Primary** model for each kind of work, and a
   **Fallback** if you want one. On a gateway's tab the section is **Complexity → Agent
   Routing**, and you choose an agent instead, which brings its own model.
4. Click **Save**.

Leave a kind of work blank and C5 keeps whatever model it would have used anyway. A blank
is "leave it alone", not a cheaper choice. Local providers also have a **Default Model**,
used wherever nothing else names one. To give particular agents a
model, use **Fleet › Assignment** (see [Giving agents a model](/c5/agents/fleet#giving-agents-a-model)).

These choices apply to task work, not to chats. Hermes Agent and PicoClaw take no task work
by default (see [When a model is unavailable](#when-a-model-is-unavailable)), so the routing
on their tabs comes into play only if an administrator lets them.

Models that do nothing but search the web on the provider's side, such as Perplexity Sonar,
are not used by default: C5 skips them and the next model in line answers. Only an
administrator can change that; see
[Native network tools](/c5/configuration/agent-gateways#native-network-tools).

## Running models on your own machine

You can run models locally instead of paying a service. Local models:

- **Cost nothing per use** once set up
- **Keep everything on your computer** — nothing leaves at all
- **Keep working offline**
- **Are usually less capable** than the best paid models
- **Need a reasonably powerful computer**

A common setup is local models for routine work and a paid model for the hard parts.
See [Model providers](/c5/configuration/model-providers) for how to connect one.

## When a model is unavailable

Providers have outages. When one is down, C5 can fall back to another model rather than
stopping. You choose the order it tries, in **Settings › Integrations › Coordinator
Priority**. It has a column for each kind of work: **Chat Priority** for chats, **Task
Priority** for task steps, reviews and scheduled work, and **System Priority** for C5's own
background work. Every provider and gateway you turn on appears in each column. Only an
administrator can change the order, and not from a device paired through Remote Control;
anyone else sees the columns but cannot move anything, and the card says why.

That order holds among the coordinators that are working. For task steps it is a strong
starting preference, not a fixed rule. C5 keeps score of how well each working coordinator
does each kind of agent's work, and leans toward the one doing best. It also leans toward
the cheaper one, more so for simple work. For a paid provider, "cheaper" is judged from the
price of the model you set it to run. Your first choice keeps a head start.

One that keeps failing is tried last, until it recovers:

- when 3 of its last 5 answers came back as an error or empty, or
- when 3 of its last 5 attempts got a server error (5xx), a refused connection, or a
  gateway that stayed dead.

Being tried last lasts a minute at first, then twice as long each time it fails again once
let back in, up to 15 minutes. A good answer resets that, and so does restarting C5. It is
never dropped from the list: if everything else fails, it is still tried. Its card in
**Settings › Integrations** says which: **Skipped — repeated failed generations** for empty
or broken answers, or **Tried last — repeated gateway errors** for server errors, refused
connections and a dead gateway (see
[When a provider fails](/c5/configuration/model-providers#when-a-provider-fails)).

Cancelling a task is not a failure: C5 stops there and tries no other model.

**Fast Failover**, under **Coordinator Priority**, sets how long C5 keeps retrying one provider or
gateway before it uses the next one in the list: **6m**, **15m** (the default), **1h** or **2h**. It
covers tasks, background work, and chat replies that C5 has to try again. It does not stop a call
that is already running. It is on by default; off, C5 still moves on, but only after every retry
has failed. It needs a second provider or gateway turned on.

**Hermes Agent and PicoClaw are used for chat only.** They run shell, code and web tools of
their own that C5 can neither turn off nor check, so by default C5 sends them nothing but
chat. They still appear in every column, but under **Task Priority** and **System
Priority** C5 passes over them to the next coordinator. When there is no other one, the
administrators get a notification, _C5 did not send work to Hermes Agent_ (or _to PicoClaw_). Keep
a cloud or local model, or OpenClaw, in those two columns: if Hermes Agent and PicoClaw are
the only coordinators there, task steps and background work cannot run; a task step says
why, and the administrators' notification explains it. Some work needs a cloud or local model whatever the order; see
[What needs a cloud or local model](/c5/configuration/model-providers#what-needs-a-cloud-or-local-model).
Only an administrator can let Hermes Agent and PicoClaw take other work again; see
[Hermes Agent and PicoClaw are used for chat only](/c5/configuration/agent-gateways#hermes-agent-and-picoclaw-are-used-for-chat-only).

**Tasks and schedules with data attachments stay on C5-tool-capable coordinators.** When a
task or scheduled run carries non-image data attachments (PDFs, CSVs, Excel spreadsheets,
documents, logs, databases, or archives), C5 prefers coordinators that execute C5's native
attachment tools (`read_attachment`, `read_file`, `query_csv`) — both on initial selection
and during failover retries — passing over `hermes-agent` and `picoclaw` whenever another
enabled coordinator can run those tools.

The order matters for one more thing: how many task steps may run at once. **Cloud
Concurrent Agents** in **Settings › General** only adds running agents while a paid
provider is first under **Task Priority**; see
[Settings](/c5/configuration/settings#general-how-many-agents-run-at-once).

This is worth setting up if you rely on schedules that run while you are not watching.

## Watching the cost

The [Ops](/c5/using-c5/ops) charts break use down by provider, agent and task. If one line dominates,
that is where to look first — often a job is using a stronger model than it needs.

> **Tip**
> Change one thing at a time and check [Analytics](/c5/using-c5/analytics) afterwards.
> If quality holds steady on a cheaper model, keep the saving. If it drops, put it back.
