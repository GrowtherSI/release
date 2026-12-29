---
title: Budgets & costs
description: Set spending limits and see exactly where your money goes.
order: 6
---

# Budgets & costs

**Ops** is where you keep an eye on the money. It answers one question: what is this
costing me, and where is it going? The limits themselves live in **Settings › Budget**;
Ops shows what is being spent against them.

## Why budgets matter

Agents use SI models, and most models cost money per use. An agent working on a big job
can make many calls. Without a limit, a runaway task could spend more than you meant to.

Budgets stop that. You set a ceiling, and C5 stops paid work when it is reached.

## Setting a budget

The **Hard Budget Cap** is **on from the start, at $10 a month**, resetting on the 1st. To
change it:

1. Go to **Settings › Budget**.
2. In the **Hard Budget Cap** panel, set the **Spend Limit** in US dollars, then choose the
   period — daily, weekly, monthly or yearly — and the day it starts again. **0** means no
   limit. The switch turns the cap off altogether.
3. Under **At the limit**, choose **Block** (the default), which stops paid work at the cap, or
   **Notify**, which only tells you.
4. Click **Save**.

The panel then shows what has been used since the period began, the limit, and when it
starts again, in the time zone of the machine running C5. The cap is changed by an
administrator, and every change to its amount, period or action is recorded in
the [audit trail](/c5/security/audit-trail) with who made it. If your organisation's policy sets
the cap, the panel is locked and says so.

The Hard Budget Cap counts the whole install, whichever [workspace](/c5/configuration/workspaces)
the spending came from.

### How the cap counts

The cap adds up everything spent since the current period began, by this machine's own
calendar: a daily cap starts again at local midnight, a weekly or monthly one on the day you
chose, wherever in the world the machine is. Every day's spending counts, the classifier's
questions to a model your provider bills included, and **Ops › Token Budget** shows the same
days: today's use, the last 7 and 30 days, and the month. So do the spending figures on the
provider cards in **Settings › Integrations** and the token costs in the
[ROI reports](/c5/using-c5/schedules#roi-trackers-system-audits).

Work a run hands to OpenClaw's swarm, the
[recovery team](/c5/agents/how-it-works#the-recovery-team), counts as part of that run, and
what its agents use is filed under the local day too.
The swarm's work also counts as work nobody is watching, and as having read
[untrusted content](/c5/security/permissions#after-work-reads-untrusted-content). C5 never
hands the swarm a run that has already read untrusted content, unless an administrator has
marked the run trusted. Every run with a step sent to an OpenClaw agent counts as having read
some, so in practice the swarm takes over only a run whose steps ran on cloud or local models.
C5 also checks the whole run against your autonomy settings before it goes, and keeps it when they do
not allow it; see
[Handing a run to OpenClaw's swarm](/c5/configuration/agent-gateways#handing-a-run-to-openclaws-swarm).

### Limits for each task

**Per-Task Budget Guards** and **Retry Overage Thresholds**, also on **Settings › Budget**, limit
each task on its own:

| Limit | Default | What counts |
| --- | --- | --- |
| **Max Tokens per Task** | 500,000 | Every token the task uses, over all its runs and retries |
| **Max Duration per Task** | 240 minutes | The working time of all its agents, added up. Time spent waiting does not count |
| **Max Cost per Task** | $5 | What paid models charged for it. Work on local models costs nothing. Work through a gateway counts only as [Model prices](#model-prices) says |
| **Token**, **Duration** and **Cost Retry Overage** | 20% each | How far past those three a task may go once it has been sent back for rework |

Each has its own button. **Block** (the default) stops the task at that limit; **Notify** lets it
carry on and tells you, once for each limit and task. When a task passes several limits, one set
to **Block** decides.

What **Block** does is the **Tool Use Overage** choice on the same tab: **Block Task** (the default)
pauses the task, and **Disable Tools** lets it go on without tools. It applies to the task's own
limits only, not to the Hard Budget Cap.

A paused task moves to **Blocked** and asks for a decision in
[Human review](/c5/using-c5/hitl). Approve, or open the task and click **Allow Overage & Continue**
under **Task Cost**, and it goes on with the same limits again, counted from that moment. For what
rejecting does, see
[What rejecting does](/c5/using-c5/hitl#what-rejecting-does).

If you switch on [Automatic Overage Approval](#automatic-overage-approval), a model may let a task go
on once, with a small extra amount, before you have to.

**To give one task other limits**, open it, click the settings icon beside **Task Cost**, fill in
**Max Tokens**, **Max Duration (min)**, **Max Cost (cents)** or **Retry Overage %**, and click
**Save Override**. A field you leave blank keeps the usual limit. This is for administrators. Anyone
else sees the limits but cannot change them, with the reason.

### A maximum price for one request

**Maximum price for a request**, on **Settings › Budget**, limits what a single request to a model may
cost. There is no limit until you set one. An administrator types the amount in US dollars into **Most
one request may cost** and clicks **Save**; it applies from the next request on. Blank or **0** is no
limit.

Before each call, C5 works out the most it could cost: everything it sends, plus the longest answer the
model may give. If that is more than your amount, C5 does not send it. It tries the next provider in
your list, unless you chose the provider or the model yourself. If none is left, the message names the
model, its price and your limit.

**Models without a known price** says what happens to a model C5 has no price for, while a limit is set:

- **Refuse** (the default): it is not used. Enter its price under [Model prices](#model-prices) to use it.
- **Allow**: it is used, whatever it costs.

What to know:

- An answer that uses tools takes several calls, and each is judged by itself. The whole answer can
  cost more than your amount. If a later call is too expensive, the answer in a chat or a scheduled
  request stops there, with the message.
- Models on this computer cost nothing and are never refused.
- Behind OpenClaw, Hermes Agent and PicoClaw, C5 counts only what it sends itself, so a call can cost
  more. What a provider charges for tools of its own is not counted either.
- C5 has no prices for models that make pictures, and you cannot enter one. They count as models
  without a known price: with **Refuse**, a limit stops paid pictures too.
- If C5 cannot read the amount, it sends nothing to a paid model.

Your organisation's policy can lock the amount; models without a known price are then refused. Each
change is in the [audit trail](/c5/security/audit-trail).

### Model prices

C5 comes with the prices of many models, and reads OpenRouter's from OpenRouter. On the **Model
prices** card of **Settings › Budget** you enter a price where C5 does not know it, or where you pay
another one. **Prices C5 comes with** on the card lists the built-in ones.

This is for administrators, at the machine running C5:

1. Open the provider's own price page.
2. On the card, choose the **Provider** and type the **Model** as the provider writes it. If C5 refused
   a request for want of a price, its message shows the name to enter.
3. Fill in **Input, $ for a million tokens** and **Output, $ for a million tokens**.
4. Click **Add the price**. It is saved at once, without **Save**, and counts from the next call.

**Change** and **Remove** are beside each price you entered. After **Remove**, the built-in price counts
again, if there is one.

The price holds for that model of that provider only, its dated versions included. C5 uses it for the
**Maximum price for a request**, for every spending limit and for the costs you see. **0** and **0** means
that the model costs nothing.

- Costs already booked do not change.
- Models that make pictures cannot have a price here.
- C5 does not check your price, and does not notice when the provider changes it.
- What OpenRouter reports for a request is booked as reported.
- **Work through OpenClaw or Hermes Agent costs $0 here until you enter a price** for the model behind
  it, under the provider it comes from or under the gateway itself. Until then it uses up no limit.
- **PicoClaw does not say how much it used**, so C5 estimates it from the text it sent and got back.
  The estimate counts toward your token limits. Enter a price for the model, and it counts toward your
  cost limits and the **Hard Budget Cap** too. Estimates are marked: _estimate_ on the usage page, `~`
  before the amount on the status card, and a line in **Task Cost**. The real number is higher, because
  PicoClaw also sends its own instructions and earlier messages, which C5 does not see. If a limit
  matters to you, set it lower than what you are ready to spend.
- If your organisation's policy holds a spending limit, a price you enter counts only where it is
  higher than the one C5 knows.

Each change is in the audit trail.

### Automatic Overage Approval

When a task pauses at its **Max Cost per Task**, it waits for a person. **Automatic Overage Approval**,
on **Settings › Budget**, lets a model decide on a small extra amount instead. It is off by default.
Only an administrator at the machine running C5 can switch it on: set **Most it may allow** (it starts
at $1) and click **Save**.

The model reads the task and what it has cost, and may let it go on with an extra amount up to that
maximum, once. When that is used up too, a person decides. You are asked at the same moment, and your
answer counts if it comes first. When the model allows it, the task says so under **Task Cost**, and a
comment gives the reason.

- It never touches the **Hard Budget Cap**, or a task's token and time limits.
- When the answer is unclear, or something fails, the task waits for you, and administrators are told.
- When a review sends work back and nothing is left for the rework, the model is not asked: you choose
  between the work as it is and the rework.
- Where you chose **Notify** or **Disable Tools**, tasks do not pause at their cost limit, so there is
  nothing to approve. The card says so.

### Sparring Mode and its limit

**Sparring Mode** has C5 look for better prompts nobody asked for (see
[A new role prompt is tried first](/c5/agents/how-c5-learns#a-new-role-prompt-is-tried-first)). Every half
hour at most, and only when nothing else runs, it rewrites the prompt of one agent and tries it against
the one in use. That agent then rests for a day.

It is off by default. To use it, turn it on under **System-Level Prompting** on **Settings › Budget**
and click **Save**. Its card has a **Spending limit per calendar month**, $5 at first, and shows **Used
this month**. Only an administrator at the machine running C5 can change the limit.

- The limit covers the writing and both sides of every trial. C5 stops before a call that could pass
  it, so it can stop a little below the figure.
- A call counts at the most it can cost until its answer is in. If C5 is stopped before that, it stays
  counted at that amount.
- A paid model whose price C5 does not know is not used. At **0**, only models on this computer are.
- The **Hard Budget Cap** applies as well.

If administrators got the notification _Sparring Mode was turned off by this update_, check the limit
and turn it on again if you want it.

**If nothing happens**, check that **Auto-Propose Variants** is on in **Settings › Learning**, that the
limit is not used up, and that a model provider without tools of its own does some of the agent's work.

### The voice budget is separate

Speech has its own limit, in the **Voice Spending Limit** panel on **Settings › Budget**,
below the Hard Budget Cap. Speech spending does not count toward the Hard Budget Cap. It is
separate on purpose: voice is charged by the minute of audio and by the character of speech
read aloud, which is a different shape of spending from the work your agents do, and most
people want a much smaller ceiling on it.

It works the same way as the main cap: a switch, an amount, and a choice of daily, weekly,
monthly or yearly, resetting on the day you pick. It is **on from the start at $10 a month**,
and only an administrator at the machine can change it. An optional per-person limit stops one
account using up everyone's allowance. C5 works out what a request will cost *before*
making it, and skips a paid provider rather than going over.

### Voice Spend

The **Voice Spend** section of **Ops › Token Budget**, below the usage and cost cards and just
above **System Automation Budget**, shows what speech has cost. Choose **7 days**, **30 days** or **90 days** at its top right.

- **Spent this period**, against the limit, as a meter that warns from 80% and says when the
  limit is reached. If the limit is switched off, it says so. The limit counts the whole
  install; when your workspace spent less than that, the line under the figure says how much
  was yours.
- **Spend per day**, split into speech-to-text and read-aloud.
- **Where it went**: by provider, by where it came from (dictation, read-aloud, attachments,
  voice notes, agents), and, for an administrator at the machine running C5, by person.
  Spend recorded before this tracking existed shows as **Before tracking**.

Two things never count against it:

- **The built-in on-device engine is free**, so it keeps working even when the voice budget is
  spent. If you want dictation that cannot be interrupted by a limit, put that provider first.
- **Silence is never sent.** A recording with nothing in it is discarded in the browser and
  costs nothing.

See [Voice](/c5/using-c5/voice) for the providers themselves.

## What happens at the limit

At the Hard Budget Cap, set to **Block**, paid work stops and C5 tells you what happened:

- **Tasks in To Do wait there.** Administrators get one notification, **New tasks are waiting: Hard
  Budget Cap reached**, and the tasks start by themselves when the next period begins or you raise
  the cap.
- **A task already at work pauses** after the step it is on, and asks for a decision. That step keeps
  its tools, also with **Disable Tools** chosen. Raise the cap or wait for the next period, then
  approve it, or open the task and click **Continue** under **Task Cost**. Neither lifts the cap:
  while it is reached, the task pauses again after its next step.
- **Chat** answers that it is paused until the period starts again or the cap is raised.
- **Scheduled runs are put off** until then.
- **Background work stops too**: background jobs stay in their queue, and the prompt optimizer and
  the Retrospective Loop do not start.

Nothing is lost. Raise the limit or wait for the next period, and it picks up again.

With **Notify** chosen, nothing stops. You get a notification, such as **Notification Only — Hard
Budget Cap Reached**, and each task's own limits still apply.

> **Tip**
> Set your first budget low — lower than you think you need. It is easy to raise later,
> and a low ceiling teaches you what things actually cost.

## Seeing where money went

The **Token Budget** tab breaks spending down several ways:

- **Cost Accounting** — **Today's Cost**, the **30-Day Average**, **Month-to-Date Cost** and
  **YTD Actual Cost**.
- **Token Usage Heatmap** — use by hour over the past 7 days, so you can see when the busy
  times are.
- **Cost Per Task** — the tokens each recent task used.
- **Coordinator Split** — how much of the use went through each coordinator.
- **Top Agent Consumers** — which agents use the most.
- **System Automation Budget** — what C5's own background work used. **Prompt Trials** is what trying new
  prompts cost.
- **Voice Spend** — what speech cost (see above).

## Whose numbers you see

Ops shows **your own workspace**: the spending and history of the work done there. Where it
lists tasks, as **Cost Per Task** does, a teammate who is not an administrator sees only their
own out of the box, and an administrator sees everyone's in the workspace (see
[Who owns the work](/c5/security/permissions#who-owns-the-work)).

Administrators have an **All workspaces** switch in the page header (the stacked layers icon on
a narrower window). Turn it on to see every workspace on this install combined; the header then
shows **All workspaces · others read-only**. Another workspace's items are there to look at, not
to change: its entries in the **Learning Database**, on the **Memory** tab, have no delete
button, and a node you pick in the memory graph offers no actions while the switch is on. Your
own entries keep their delete button, and a new entry still goes to your own workspace. It
works only at the machine running C5: from a paired phone or tablet, Ops shows your own
workspace, even if the switch is on there and the header says **All workspaces · others read-only**. It is off until you turn it on, and C5 remembers the choice in this browser. The
same switch is on [Labs](/c5/using-c5/labs#whose-results-you-see) and
[Analytics](/c5/using-c5/analytics); see also
[Every workspace at once](/c5/configuration/workspaces#every-workspace-at-once).

## Other things in Ops

| Tab          | What it is for                                                     |
| ------------ | ------------------------------------------------------------------ |
| **Token Budget** | What is being used and spent, and where it went: by day, task, coordinator and agent, plus voice. See [Seeing where money went](#seeing-where-money-went). |
| **Triage**   | Queue health at a glance: pending jobs, background jobs waiting for a gap in real work (and how many expired unrun after 7 days), saga rollbacks, how effective triage briefs are, and a forecast of budget impact. |
| **Memory**   | What C5 has remembered from your past work.                         |
| **Audit**    | A record of what happened and when, including what C5 did about stuck runs. See [Audit trail](/c5/security/audit-trail). |
| **Learning** | Reward signals by agent and gate, so you can see which prompts and routes are improving. |
| **Classifier** | How the [classifier](/c5/tools/local-classifier) is doing: its decisions, its speed, the calls it replaced and the labels waiting. **Whose answers** switches between the built-in model's record and a chosen model's. Only accounts that may view Settings see it. |
| **Errors**   | Problems that came up, grouped so you can spot patterns. **Cluster Merge Candidates** lists groups that look like the same error; merging one into another, or dismissing the pair, needs **Edit** on **Sidebar: HITL Button & Modal** in **Settings › Access**, and anyone else sees the list without those buttons. |

**Background LLM Jobs**, on **Triage**, counts the background improvement work waiting for a
gap in real work — delegation autopsies, skill crystallisation, trials of new prompts — and how
many expired: a job still waiting after 7 days expires without running. It is read when
you open Ops.

## Self-improvement milestones

As your agents get real work done, C5 passes milestones. Most of them unlock an advanced
self-improvement feature, held back until there is enough history to be helpful rather
than guessing early and spending your budget on it. One of them simply marks the point
where something you have been doing has built up enough evidence to be worth reading.

When you reach a milestone, a star badge appears in the bottom left of your sidebar. Each
badge is independent — you will see whichever ones you have earned, in any order.

| Milestone | Unlocks at | Sidebar badge | What it means |
| --- | --- | --- | --- |
| **Recipes In Use** | 25 recipe uses | **Gold star** | Recipes have planned 25 tasks. Each one now carries a measured verdict on whether using it beat planning from scratch. |
| **Retrospective Loop** | More than 50 finished tasks | **Violet star** | C5 switches the loop on: it analyzes failed tasks to suggest new review rules and compare rule similarity. None is used until an administrator approves it in [Human review (HITL)](/c5/using-c5/hitl#rules); one nobody reviews for 30 days expires. |
| **Reward Model Promotion** | More than 100 finished tasks | **Blue star** | C5 switches **Background Analysis** on, which predicts quality scores for a sample of finished steps. You can then turn on **Reward Model Promotion** in **Settings › Budget**: a role starts using its learned scores once people have reviewed at least 50 of its steps, good and bad ones, and the model ranks the good above the bad at least 70% of the time. A role that drifts goes back to the usual scoring by itself. |

Note that the three count different things. The Retrospective Loop and Reward Model
milestones count **tasks your agents finished**, so they arrive in that order as you work. Recipes
In Use counts **times a recipe was applied to a task** — something you start doing only
once you have recipes to apply — so it can arrive before either of the others, or long
after. Once earned, a badge stays earned.

### Tracking your progress

The two task-count milestones show their progress in **Settings › Budget**:

1. Go to **Settings**.
2. Open the **Budget** tab.
3. Look at the **Retrospective Loop** and **Reward Model Promotion** cards. Until a milestone is reached, its card shows how many tasks your agents have finished (e.g. `34/50` or `82/100`).

For **Recipes In Use**, the count you are watching is in **Analytics › Recipes**, under
**Blueprint Invocations** — the total number of times a recipe has been applied to a task.

Clicking a star tells you what it unlocked. The Retrospective Loop and Reward Model stars
take you to **Settings › Budget**, where you can turn either feature on or off to manage
token usage. **Reward Model Promotion** can be turned on only while **Background Analysis** is on.
The Retrospective Loop's switch there needs **Edit** on **Sidebar: HITL Button &
Modal** in **Settings › Access**. The Recipes In Use star takes you to **Labs › Recipes** instead, because it does
not switch anything on — it marks the point where there is finally something to look at.

### Using recipes

Recipes are offered, never imposed. When you create a task — in Chat, or in the task
editor on the board — C5 compares what you have written against the tasks each recipe was
distilled from, and if one clearly fits it appears as a suggestion beside the recipe
picker. Taking it is up to you; ignoring it costs nothing.

Every recipe you apply is then measured. C5 compares the quality of the runs that recipe
planned against what tasks of the same complexity score when planned from scratch, and
shows the result on both **Labs › Recipes** and **Analytics › Recipes** as a figure like
`+12.4 vs from scratch`. A recipe with no measurement yet shows nothing at all rather
than a zero — no reuses means no verdict, which is not the same as a bad one. See
[Labs](/c5/using-c5/labs) for where recipes come from.

## Keeping costs down

A few habits help:

- **Use smaller models for simple work.** Not every task needs the most expensive
  option. See [Model providers](/c5/configuration/model-providers).
- **Be specific.** A clear request takes fewer tries than a vague one.
- **Check your schedules.** A frequent schedule is usually the biggest line on the bill.
- **Run models locally** for routine work, and save paid models for the hard parts.
- **Know what runs in the background.** C5 improves itself in the gaps between real work —
  autopsies of delegated work, skill crystallisation, trials of new prompts, alert triage — and
  that work uses tokens too, on the models in the **System Priority** column of **Settings ›
  Integrations › Coordinator Priority** (by default not on Hermes Agent or PicoClaw; see
  [Agent gateways](/c5/configuration/agent-gateways#hermes-agent-and-picoclaw-are-used-for-chat-only)).
  It waits while chats, tasks or schedules hold the models, and the prompt optimizer waits
  as well. The **System-Level Prompting** switches on **Settings › Budget** turn most of it off,
  one feature at a time, among them **Prompt Optimizer**, **Sparring Mode** and **Metacognitive
  Reviews**; see
  [Settings › Budget](/c5/configuration/settings#budget).
- **Set a maximum price for a request** if an expensive model is in your list. A request that could cost
  more goes to the next provider instead; see [above](#a-maximum-price-for-one-request).
- **Auto-Calibration runs once** at the next start and sends up to 36 short test prompts to your
  main agent's model. A cloud provider bills them. Turn the switch off first if you do not want
  that.

## Where to go next

- [Labs](/c5/using-c5/labs) — recipes, skills, and prompt variants.
- [Analytics](/c5/using-c5/analytics) — track agent performance over time.
- [Settings](/c5/configuration/settings) — full configuration map.

