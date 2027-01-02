---
title: Settings
description: A map of every settings area and what it controls, including the Learning and Classifier tabs.
order: 1
---

# Settings

Settings is where you tell C5 how to behave. This page is a map, so you know which area
you want.

You do not need to change most of these. C5 works sensibly out of the box.

## The areas

| Area              | What it controls                                             |
| ----------------- | ------------------------------------------------------------- |
| **General**       | How agents run: motion on the screen, how tasks are reviewed and reworked, whether agents ask before they change C5's data, schedules, the job queue, how many agents work at once, and timeouts. |
| **Tools**         | Whether and how agents use tools: computer control, sandboxing and data-loss limits. Only an administrator can change it. |
| **Extensions**    | MCP servers, web search, which tools agents may run without asking, and what changes once work has read untrusted content. |
| **Guardrails**    | Content safety, which websites agents may open, and limits on computer control. Only an administrator can change it. |
| **Autonomy**      | When agents act alone and when they ask a person: thresholds, overrides and escalations. |
| **Budget**        | Spending caps, limits for each task and each request, what models cost, and which background features may use tokens. |
| **Learning**      | How C5 tunes itself: experiments, new prompts and how they are tried, and the retrospective loop. |
| **Classifier**    | The small model that answers C5's routine questions (its built-in model is on by default). |
| **Alerts**        | Where alerts go (the notification email address is here), which events notify you, and sounds. |
| **Voice**         | Speech-to-text and text-to-speech providers, including the built-in ones. |
| **Communications**| Letting people you name talk to an agent from Discord, Slack or Telegram. Microsoft Teams is not supported. |
| **Access**        | Who can use this C5, UI feature & page locks (RBAC), and gateway restrictions. |
| **Remote Control**| Reaching this C5 from a phone or another computer, and the paired devices. |
| **Enterprise**    | Managed policy, directory sign-in and the workspace new people join, secrets custody, audit shipping, retention and storage. |
| **Locations**     | The folders agents work in, your code folders, and the folders memory search reads. |
| **Storage**       | Where C5 keeps its data, its encryption, its backups, and how long records are kept. |
| **System**        | Updates, starting with your computer, restart and quit, what you share, crash reports, and running setup again. |
| **Integrations**  | Turning model providers and agent gateways on, the order C5 tries them in, and GitHub backups. |
| **Config**        | One tab for each gateway or model provider you turn on, with that provider's icon. Hover it to read its name, such as _OpenClaw Config_. |

The tabs appear in this order. The **Config** tabs come last, and only for providers that
are turned on in **Integrations**; see
[Config tabs and optimizers](/c5/configuration/model-providers#config-tabs-and-optimizers).

**Who can change them.** Settings is for administrators. **Settings › Access** has no switch that
opens it to anyone else. An administrator at the machine running C5 can change every area.

On a phone or tablet paired through Remote Control, an administrator can change the everyday
settings. The ones that can be changed only at the machine are greyed out there, with the reason, or not
shown; see [Settings only an administrator can change](/c5/security/permissions#settings-only-an-administrator-can-change).

If a tab says _You can view these settings. To change one, ask an administrator._, your account may
only look. Menus, searches, links and explanations still work.

## The ones worth setting early

### Integrations

You have to set this up before anything works. Add at least one model provider:

1. Open **Settings › Integrations** on the machine running C5.
2. For a paid provider, put its key in first. An administrator clicks **Open Config** at the top
   of the tab, which opens `c5.yaml`, C5's settings file, in a text editor. Type the key after its
   name, which the provider's card shows, and save the file. A model server on your own computer,
   such as Ollama or LM Studio, needs no key: just start it.
3. Turn on the switch on the provider's card. It takes effect at once, without **Save**. A paid
   provider cannot be turned on while its key is missing.

The steps in full are in [Adding a provider](/c5/configuration/model-providers#adding-a-provider).

**Coordinator Priority**, on the same tab, is the order C5 tries your providers and gateways
in, and **Fast Failover** under it is how long C5 keeps retrying one before it moves to the
next; see [When a model is unavailable](/c5/agents/model-routing#when-a-model-is-unavailable).
For the providers themselves, see [Model providers](/c5/configuration/model-providers).

Addresses, **Host** and **Port**, model arguments and **Auto-Start** can be changed only by an
administrator at the machine running C5. Anyone else, and any paired phone or tablet, sees them
read-only.

A new **Host** or **Port** for a gateway is used as soon as you save it, with no restart. They
can also be set in `c5.yaml` or the environment (`OPENCLAW_GATEWAY_URL`,
`HERMES_GATEWAY_URL`, `HERMES_DASHBOARD_URL`, `PICOCLAW_GATEWAY_URL`). While one is set, the
card shows that address, the fields it sets are locked, and a note names the variable — for
example *Host and port are set by HERMES_GATEWAY_URL (c5.yaml or the environment C5 was
started with), which outranks these fields. Change or remove it there.* Remove the variable,
and once C5 restarts the card's own **Host** and **Port** apply again. See
[Local model servers and gateways](/c5/cli/environment#local-model-servers-and-gateways).

Each gateway or provider you turn on here also gets a **Config** tab of its own. For
OpenClaw and Hermes Agent, that tab checks the provider's own settings and
suggests fixes; see
[Config tabs and optimizers](/c5/configuration/model-providers#config-tabs-and-optimizers).

The **GitHub** card at the foot of the tab holds the backups to GitHub. **Back Up C5 Data** is the
switch for the backup of C5's own folder; it waits for **Save**. See
[Backing up to GitHub](/c5/security/backups#backing-up-to-github).

Agents on a gateway search, read the web and run commands with C5's own tools, which ask
for permission and are checked and recorded, not with the gateway's. C5 turns OpenClaw's
own shell, web and other network tools off for every agent, and does not send work to an
agent that still has one. Hermes Agent and PicoClaw run tools of their own that C5 cannot
turn off, so they are given chat only: a task step, a scheduled request or C5's own
background work goes to the next coordinator in your list instead, so keep a model
provider or OpenClaw in it. Only an administrator can change this, and it has no switch in
Settings. Work handed to a gateway also counts as having read untrusted content from the
start (see [Extensions](#extensions)). See
[Native network tools](/c5/configuration/agent-gateways#native-network-tools).

### General: motion and animations

**Settings › General** (headed **General Configurations**) opens with a card of three
controls for how much the screen moves. They save with the tab's **Save** button and apply to
everyone who uses this C5: other people's screens follow within about a minute.

| Control | What it does | Default |
| --- | --- | --- |
| **Reduce Motion** | For comfort, and for slower machines. On, it turns off the 3D animations and the charts' entrance animations, switches the Sidebar and Chat metrics carousels to **Fade**, and slows the indicators that wait for data | Off |
| **3D Animations** | The sign-in screen's flock, the chat particles, the Tags page's planets and the Dashboard's Memory Vectors. Turn it off to spare the graphics card. While **Reduce Motion** is on, it is off and greyed out | On |
| **Carousel Transition** | How the Sidebar and Chat metrics carousels move from one metric to the next: **None** (the metric disappears for half a second, then the next one appears), **Fade** or **Slide**. **Slide** cannot be chosen while **Reduce Motion** is on | **Slide** |

Turn **Reduce Motion** off again and the carousel goes back to the transition you had
before.

**Always reduce motion in this browser**, below the card, is only for you and only in the
browser you are using. It acts at once, without **Save**, needs no permission, and holds even
when **Reduce Motion** is off for everyone. The same switch is in your own **Profile**, which
you open from your picture.

### General: the Tasks panel

Next comes the **Tasks** panel: how orchestration works a task. It saves with the tab's
**Save** button.

The switches, in order:

| Control | What it does | Default |
| --- | --- | --- |
| **Create Sub-Tasks** | Whether orchestration may split a task into sub-tasks that wait for your approval. Off reads _Off — tasks never split_; on reads _On — sub-tasks await approval_. See [Sub-tasks](/c5/using-c5/productivity#sub-tasks) | Off |
| **LLM Preemption** | Whether a chat request may stop long-running background work to free a slot on your hardware, instead of running on top of it | On |
| **Execution Observability** | **Enable Global Telemetry Broadcast**: streams agents' live reasoning to the screen. Turning it off saves bandwidth with many agents running | On |

And the limits under them:

| Control | What it does | Default | Range |
| --- | --- | --- | --- |
| **Agent Activity Log Retention** | How long agents' detailed reasoning logs are kept | 1 day | 1, 3, 7, 14 or 30 days |
| **Automated Review Threshold** | The lowest score that passes C5's automated review of a task. It only applies to tasks with **Automated Review** on | 90% | 50–100% |
| **Task Max Rework Attempts** | How many times a task may go back for rework in all | 8 (3–15 is recommended) | 1–50 |
| **Same-Defect Rework Limit** | How many times C5 reworks the same defect before it changes its approach | 3 | 1–20 |
| **Same-Defect Changes of Approach** | How many new approaches C5 tries on one defect before it asks you. At **0** it asks you at the limit above, without trying another approach | 2 | 0–10 |
| **No-Progress Rework Limit** | How many reworks in a row may come back unchanged, with the same review, before C5 stops trying | 2 (3–4 for hard tasks) | 1–10 |

**How the review score is used.** The Team Lead is told the score it has to reach. Work it
passes with a lower score goes back for rework. That counts as one defect however the reviews
are worded, so the two **Same-Defect** limits usually end it before **Task Max Rework
Attempts** does; the task then waits for your decision, with the score. A review that gives no
score is judged by its verdict alone, and a high score never rescues work the review failed.

**When a task runs out of attempts.** C5 reviews the work one last time and, if it still does
not pass, asks you to decide. The task's window then also offers **Retry Rework**, which gives
the agent at least one more attempt, with stricter instructions, and answers the open question.
It needs **Edit** on **Sidebar: HITL Button & Modal** in **Settings › Access**.

**Configure** on a notification that a task reached its rework limit, and the **Settings**
link where a task offers to retry its rework, both open this panel.

#### Create Sub-Tasks

With **Create Sub-Tasks** on, orchestration may split a task into sub-tasks. Each one lands
in the **Pending sub-tasks** block at the bottom of the **To do** column on the board and
waits there; nothing in that block runs. Drag one up into **To do** to approve it.
Sub-tasks are created with **AI Enabled** off, so an approved one is picked up like any other
task only once its **AI Enabled** and **Orchestration** switches are on; otherwise it stays
in **To do** for people to work on. Drag a sub-task back into the block to stop it.

With it off, agents are never offered a way to create sub-tasks while they work on a task.
Turning it off does not touch sub-tasks that already exist: they stay where they are. A
scheduled run that read untrusted content and tried to create a task while it is off cannot
have that action allowed with **Allow for this run**: allowing it could not make it work. Turn **Create
Sub-Tasks** on first if that work should create tasks (see
[Allow for this run](/c5/security/permissions#allow-for-this-run)).

Tasks you create yourself, including from [Chat](/c5/using-c5/chat), are never sub-tasks.

### General: Changes by agents

**Require approval for DB writes** decides whether an agent may change what C5 keeps for you
without asking. It is **Off** on a new installation, and it saves with the tab's **Save** button.

- **Off**: agents change C5's data as their tool permissions allow.
- **On**: every change an agent wants to make to tasks, notes, documents, projects, deliverables,
  attachments or memory waits until a person has read exactly that change and approved it. An
  **Always** you once gave a tool, or a tool at **On**, does not answer for it.

You answer in the chat or the task that asks, or in the
[HITL window](/c5/using-c5/hitl#changes-to-c5s-data), under **Tasks**, in the list **Changes to C5's
data**. A task waits for the answer. In a chat nobody answers, in a scheduled request and for an agent
of a gateway that uses C5's tools, the work goes on without the change: it stays in the list, however
long that takes, and C5 makes it once somebody approves it. Up to 20 changes of the same kind in one
step are one question, and your answer counts for all of them.

An administrator can answer for everybody in the workspace. A teammate with **Edit** on **Sidebar:
HITL Button & Modal** can answer for their own work, unless the tool itself also has to be asked
for: then it takes an administrator.

It does not cover files and commands, which have their own rules under [Tools](#tools), what an
extension or a gateway keeps for itself, or what C5 stores of its own accord, such as the result of
a run. With it on, you are asked often, and work that builds on a change has to wait for your
answer. Turn it on where somebody is there to read each change.

Only an administrator at the machine running C5 can change it. Your organisation's policy can lock
it; it then shows **Managed**. While C5 cannot read the setting, it asks. See
[Changes to C5's data](/c5/security/permissions#changes-to-c5s-data).

### General: Schedules

The **Schedules** panel holds the switch for all scheduled work, and decides what happens to
its finished cards.

| Control | What it does | Default |
| --- | --- | --- |
| **Run Schedules** | Off, nothing scheduled starts: repeating schedules skip the runs they miss, and a one-time schedule that came due runs once you turn it back on. Work that already started carries on. See [Pausing and stopping](/c5/using-c5/schedules#pausing-and-stopping) | On |
| **Pruning**, for **Scheduled Requests** and for **Scheduled Tasks** | How often C5 clears finished scheduled cards off the board: **Never**, **Daily** (11:59 PM), **Weekly** (Sunday, 11:59 PM) or **Monthly** (the last day of the month, 11:59 PM), by the clock of the machine running C5 | **Weekly** |
| **Archive** or **Delete** | Where the cleared cards go. **Delete** moves them to the **Deleted** column, where you can restore them | **Archive** |
| **Weekly ROI**, **Monthly ROI**, **Quarterly ROI**, **Yearly ROI** | Switches the [ROI trackers](/c5/using-c5/schedules#roi-trackers-system-audits) on and off. They act at once, without **Save**. Only an administrator or the tracker's owner can switch one, and only in the **Default** workspace, where the trackers belong. None runs while **Run Schedules** is off | |

Pruning never touches a locked card, a card that is still being worked on, or work that no
schedule made. Saving a new choice clears nothing by itself: the cards go at the next time you
chose, or when C5 is next running after it.

### General: Durable Queue

How C5 handles work that stalls or fails. The defaults suit most installs.

| Control | What it does | Default | Range |
| --- | --- | --- | --- |
| **Stalled Job Timeout** | How long a job may go without a sign of life before C5 takes it back and runs it again | 10 minutes | 2–60 |
| **Max Job Retries** | How often a failed job is tried again. It also limits how often one step of a task is retried, and how often it may be left unfinished, before it fails | 4 | 1–10 |
| **Chat Stream Retry Limit** | How often C5 tries again when a chat reply breaks off | 3 | 1–20 |

### General: how many agents run at once

Under **Adaptive Parallel Agents**, two sliders say how many task steps may run at the same
time:

| Slider | What it counts | Default | Range |
| --- | --- | --- | --- |
| **Concurrent Agents** | Steps served by local models and by gateways (OpenClaw, Hermes Agent, PicoClaw) | 1 | 1–16 |
| **Cloud Concurrent Agents** | Steps served by paid providers | 15 | 0–50; **0** reads **Off** |

The switch on each card says who sets the number:

- **Fully-Auto** (on, the default): the slider is your upper limit, and C5 sets the live limit
  itself. It starts at 1 and grows, backs off when a provider slows down or returns errors, and
  grows again when it recovers. The live limit is written beside the slider, and you can move
  the slider at any time.
- **Manual** (off): C5 runs up to exactly the number you set.

**Cloud Concurrent Agents** cannot be used until a paid provider is connected. It adds running
agents only while a paid provider is **first** in **Task Priority** (**Settings › Integrations ›
Coordinator Priority**); until then it only limits C5's cloud requests, and the card says so.
Hermes Agent and PicoClaw do not count in that list while C5 uses them for chat only: a paid provider
right behind them is the first one for tasks.
With a paid provider first and a local model or gateway also in that list, both allowances add
up: **1** local and **2** cloud lets three steps run at once.

Set to **Off**, it adds no agents for cloud models. A paid provider that is first in **Task
Priority** still does the work, within **Concurrent Agents**.

Each card has its own timeline of how its limit moved, and its own advice. The advice on the local
card is learned from local work only. The cloud card lists **Advice by provider**, from what each
paid provider answered in the last 7 days:

- **Up to 4 agents at once** means the provider limited C5 when more ran. The line under it says how
  often, for example _With 5 or more, it limited 10 of 1,200 requests._
- **At least 6 agents at once** means no limit was met. More may work, but C5 has hardly tried it.

A provider appears after 20 requests, some of them made at the same time. C5 does not move the slider
for you. It is one number for every provider, so the lowest advice suits them all.

Until you save a number (or C5 has measured your machine once a model provider is set
up), **Concurrent Agents** shows **1**, the number C5 really runs.

The **LLM Queue** badge on [Productivity](/c5/using-c5/productivity#the-llm-queue-badge)
shows both allowances in use, each behind a server or cloud icon.

A queued card's tooltip shows its real place in line: **Next in line.** or **Number 3 in
line.**

### General: Platform Resilience & Recovery

How long C5 waits for a model before it gives up on a call. Raise these if long jobs on a slow
model are cut off.

| Control | What it does | Default |
| --- | --- | --- |
| **Header Timeout** | How long to wait until a reply starts | 540 seconds |
| **Body Timeout** | The longest gap between two parts of a reply | 540 seconds |
| **Abort Signal** | How long a whole request may take | 1800 seconds |

There is no "no limit": **0** or a blank field saves the default.

If you use OpenClaw, keep **Body Timeout** above its **LLM Idle Timeout** and **Abort Signal**
above its **Agent Timeout**, or C5 stops while OpenClaw is still working; a warning under the
field tells you. OpenClaw allows 48 hours when its **Agent Timeout** is not set, so set one, below
C5's **Abort Signal**, under **Settings › Integrations › OpenClaw**. **Save** asks you to confirm
only when your change makes C5 stop before OpenClaw does, or sooner than it did.

### Budget

Set a spending limit on your first day. It is the cheapest mistake-insurance available.
**Settings › Budget** (headed **Budget Governance**) saves with its **Save** button.
[Budgets & costs](/c5/using-c5/ops) explains how the limits count and what happens when you reach one.

#### Spending limits

| Control | What it does | Default | Range |
| --- | --- | --- | --- |
| **Hard Budget Cap** | What all paid work together may cost in a period: tasks, chat, scheduled requests and background work. Set the **Spend Limit**, then daily, weekly, monthly or yearly and the day it starts again. The panel shows what has been used and when it resets | On, $10 a month from the 1st | 0 is no limit |
| **At the limit** | What the cap does: **Block** stops paid work, **Notify** only tells you | **Block** | |
| **Voice Spending Limit** | The same for speech, counted apart. **0** leaves only the free voices. **Per-person limit** is optional. Administrators only | On, $10 a month | |
| **Max Tokens per Task** | How many tokens one task may use | 500,000 | 10,000–10,000,000 |
| **Max Duration per Task** | The working time of all agents on a task, added up. Waiting does not count | 240 minutes | 10–1,440 |
| **Max Cost per Task** | What one task may cost. Work on local models costs nothing | $5 | $0–$1,000 |
| **Token**, **Duration** and **Cost Retry Overage** | How far past those three limits a task may go once it has been sent back for rework | 20% each | 0–100% |
| **Maximum price for a request** | The most one request to a model may cost. C5 does not send one that could cost more, and tries the next provider. Blank or **0** is no limit. **Models without a known price** says what happens to a model C5 has no price for: **Refuse** or **Allow**. See [A maximum price for one request](/c5/using-c5/ops#a-maximum-price-for-one-request) | No limit; **Refuse** | |
| **Model prices** | What a model costs, where C5 does not know it or you pay another price. Each price is saved at once, without **Save**. Administrators at the machine running C5 only. See [Model prices](/c5/using-c5/ops#model-prices) | None entered | |
| **Automatic Overage Approval** | Lets a model allow a task that pauses at **Max Cost per Task** a small extra amount, once. **Most it may allow** is the limit of that amount. Administrators at the machine running C5 only. See [Automatic Overage Approval](/c5/using-c5/ops#automatic-overage-approval) | Off; $1 | |
| **Tool Use Overage** | What happens to a task at one of its own limits: **Block Task** pauses it until somebody lets it continue, **Disable Tools** lets it go on without tools. The Hard Budget Cap does not use it: there a step keeps its tools, and the task pauses after that step | **Block Task** | |

Each per-task limit and each overage has its own button, **Block** (the default) or **Notify**. The
ranges for them are what the arrows of each box step through; you can type a number outside them.
**0** is no limit for the **Hard Budget Cap** and the **Maximum price for a request** only: for a task
it leaves nothing to use. An empty or negative amount is refused, except that a blank **Maximum price
for a request** is no limit.

**Rate-Limited Tool Use**, further down, only lists the agents whose tool calls are limited. You
set that on the agent's card in **Fleet › Roster**.

#### What may use tokens in the background

The **System-Level Prompting** switches turn off features that call a model on their own.

| Switch | What it does | Default |
| --- | --- | --- |
| **Analyze Notifications** | Lets the agent button in the notification panel review your notifications. It runs only when you press it | On |
| **Auto-Calibration** | At the next start, sends up to 36 short test prompts to your main agent's model to learn how many it takes at once, then switches itself off. A cloud provider bills them | On |
| **Background Analysis** | For a sample of finished steps, predicts the quality score beside the usual one, without replacing it. C5 turns it on by itself at the [Reward Model milestone](/c5/using-c5/ops#self-improvement-milestones), unless somebody turned it off | Off until then |
| **Factorial Experiments** | Quietly re-runs a sample of finished steps to compare prompts. See [Labs](/c5/using-c5/labs) | On |
| **Intent Wizard** | Checks a new task's description and offers a clearer one. Off, it is off for everyone, in Chat and in the task window | On |
| **Metacognitive Reviews** | Turns what finally worked in a difficult task into a new skill, and once a day rewrites skills that score poorly. It also suggests agents for skills that work well, in a notification to administrators; it assigns none itself. A person does that in [Labs › Skills](/c5/using-c5/labs#give-a-skill-to-an-agent) | On |
| **Prompt Optimizer** | When nothing else is running, C5 rewrites the prompt of an agent whose work scores poorly and tries it against the one in use. A better one waits for an administrator in [Labs › Review](/c5/using-c5/labs#review). It works only while **Auto-Propose Variants** is on, on the [Learning](#prompt-self-improvement) tab | On |
| **Sparring Mode** | Does the same for one agent at a time also where nothing is wrong, on the chance of a better prompt, inside a spending limit of its own (below). It needs **Auto-Propose Variants** too | Off |
| **Reward Model Promotion** | Lets a role use its learned scores once they agree with people's reviews. Needs **Background Analysis** on and its [milestone](/c5/using-c5/ops#self-improvement-milestones) | Off |
| **Retrospective Loop** | Studies failed tasks and proposes review rules. It switches itself on at its [milestone](/c5/using-c5/ops#self-improvement-milestones), and cannot be turned on before | Off until then |
| **Guardian Vetting** | The guardian's check of agents' tool calls. Off, the [hard-deny list](/c5/security/guardrails#4-the-hard-deny-list) still applies, and you are asked more often (see [When Guardian Vetting is off](/c5/security/guardrails#when-guardian-vetting-is-off)). Only an administrator can change it | On |
| **Self-Learning Pipeline** | Learns from finished work which agents and plans go well together. Off, it stops collecting and keeps what it has. Only an administrator can change it | On |
| **Skill Validation** | Has a model take a second look at a skill the security scan flagged | On |

The sample for **Background Analysis** and **Factorial Experiments** is the **Shadow Run Sampling
Rate** on the **Learning** tab.

**Sparring Mode** has a **Spending limit per calendar month** on its card, **$5** unless you change it,
and shows what was used this month. Only an administrator at the machine running C5 can change the
limit, and your organisation's policy can lock it. What it counts, and what to check when nothing
happens, is in [Sparring Mode and its limit](/c5/using-c5/ops#sparring-mode-and-its-limit).

The **Retrospective Loop** switch, like the loop's schedule and token cap on the **Learning**
tab, needs **Edit** on **Sidebar: HITL Button & Modal** in **Settings › Access**; without it
the switch is greyed out with _Needs the HITL edit permission (Settings › Access)._

### Which coordinator Guardian asks first

Guardian asks a model whether a tool call is safe. **Coordinator Guardian asks first**, under
**Guardian Vetting**, decides which one it asks first. Use it when one coordinator answers faster, or
when you want the checks to stay on a local model where possible.

- **Automatic**, the default, follows the **Task Priority** list in **Settings › Integrations**.
- The other choices are the coordinators in that list. If the one you choose does not answer, Guardian
  goes on to the others, so a check can still reach another provider. To keep every check on one
  provider, leave only that provider in the **Task Priority** list; tasks then use only that one too.
- Hermes and PicoClaw are marked _(chat only)_, because C5
  [uses them for chat only](/c5/configuration/agent-gateways#hermes-agent-and-picoclaw-are-used-for-chat-only)
  unless an administrator allows more. If you choose one of them, your choice is kept, but Guardian
  asks the others in the list instead.

Press **Save** to keep the choice. Only an administrator at the machine running C5 can change it, and
each change is in the audit trail. The line under the control says what the next check does:

| What it says | What to do |
| --- | --- |
| _… cannot answer right now_ | Check that the coordinator is running and its key is valid. Until then the others are asked, and a check may take longer |
| _C5 uses … for chat only_ | Guardian asks the others instead. If there is no other, a tool call that Guardian cannot check is refused: add a cloud or local model, or OpenClaw, to the list |
| _… is not in the Task Priority list_ | Guardian does not ask it and follows the list instead. Add it to the list, or choose another |
| _No other coordinator that can be asked is in …_ | While the only one cannot answer, a tool call that Guardian cannot check is refused. Add a second coordinator to the list to avoid that |
| _C5 could not check whether … can be asked now_ | Reload the page |

### Autonomy

Decide how much your agents may do on their own. Start cautious. As you learn what C5
does well, loosen it.

**Settings › Autonomy** is headed **Autonomy Policies**. The settings in the first table save with
the tab's **Save** button. Work type thresholds, agent overrides and escalations save as soon as you
change them. Controls you may not change are held back, with a line saying who can change them.

| Control | What it does | Default | Range |
| --- | --- | --- | --- |
| **Conflict Mode** | What happens to the rest of a run when an agent is not allowed to do one of its steps: **Continue the run** or **Halt the run** (below). Administrators only | **Continue the run** | |
| **State Machine HITL Decay** | Lets a recipe step stop asking for a person's approval once people have approved it often enough in a row. Administrators only | Off | |
| **State Machine HITL Decay Threshold** | How many approvals in a row that takes. Administrators only | 5 | 1–20 |
| **Rule Confidence Threshold** | How sure the model has to be of a rule it proposes before the rule is listed for review (below) | 75% | 50–95% |
| **Forensic Autopsy Protocol** | **Enabled**: when an agent's recent scores drop too low, C5 looks for the cause and proposes a review rule. **Manual only**: it does so only when you click **Analyse this failure** in the window of a failed task | Enabled | |
| **Autopsy Cooldown (minutes)** | The shortest time between two autopsies of the same agent. Whatever you set, an agent gets at most 3 in 2 hours. Both limits also count the ones you start by hand | 10 | 1–60 |
| **Prefetch Engine** | Fetches documents a step is likely to need before it starts | Enabled | |
| **Prefetch Timeout (ms)** | How long that may take before the step starts without them | 2,000 | 500–5,000 |
| **Inline Token Cap** | How much of what was fetched goes straight into the step's instructions. Anything longer is attached as a note | 800 | 200–3,000 |

With **State Machine HITL Decay** off, a recipe step that waits for a person's approval asks every
time. On, a step that has been approved often enough stops asking, for every later run, whatever
its input. Approvals given before you turned it on count too, so a step may be skipped at once.
Only an administrator, at the machine running C5, can change it or its threshold; anyone else
sees them greyed out, with _Only an administrator can change the HITL decay threshold._

### Conflict Mode

A conflict is a step whose agent has a lower level than its work type needs, or that an agent override
blocks.

- **Continue the run**: only that step is stopped or limited, as the work type or the override says.
  The other steps go on.
- **Halt the run**: the whole run stops before the step, also where the rule says **Downgrade**. The
  task moves to **Blocked** and you are asked once. Finished work is kept. Give the step to another
  agent with **Swap Agent & Restart**, raise the agent's level, or end the run with **Cancel run**; the
  run then goes on from that step, or ends. Until you answer it waits, also after a restart of C5.
  Moving the task to **To Do** has C5 check the step again, so the run stops there again unless you
  changed what was in its way.

Only an administrator at the machine running C5 can change it. If C5 cannot read the choice, it halts.
See [Setting the level](/c5/security/permissions#setting-the-level).

### Rule Confidence Threshold

When C5 proposes a review rule, the model that wrote it says how sure it is that the rule helps. A
proposal below the threshold is left out of **HITL › Rules**, **Labs › Review** and the rulebook in
**Analytics › Intell**. Each of these lists says how many it leaves out, and **Show them** lists them
all the same.

The threshold never turns a rule on: a rule C5 learned stays inactive until a person turns it on. A
proposal without a score is always listed, and so is a rule a person has approved. The score is the
model's own estimate, not a measurement, so read a rule before you approve it, whatever its score.

### Work types, overrides and escalations

- **Work Type Thresholds** lists the kinds of work C5 recognises, such as `code-execute` or
  `financial-action`. For each, choose the **Required Min Level** an agent needs, from **Level 1
  (Tools)** to **Level 5 (Deploy)**, and under **Conflict Resolution** what happens to an agent
  below it: **Downgrade** lets it work with limits, **Block Task** stops the step. **Custom
  Guardrail Overlay (Optional)** is the text a downgraded agent is given; it saves when you leave
  the box.
- **Agent Overrides** decides for one agent and one work type. **Block Task** stops that agent from
  doing that work whatever its level. **Downgrade Request** applies when the agent is below the
  level, in place of what the work type says. Pick the agent, the work type and the resolution,
  then click **Add Override**; **Remove** takes it away.
- **Escalation Notifications** lists the steps that were blocked or downgraded this way. For a
  blocked step you can press **Swap Agent & Restart**, choose the agent and then press **Swap &
  Restart**; until you press that, nothing changes. Or raise the agent's level and restart. Raising
  lasts until C5 restarts, and above Level 3 it is an administrator's decision; to allow the work
  for good, change the threshold. For somebody who may not do this the buttons are greyed out and say
  who can. If an agent override is what blocks the work, change it under
  **Agent Overrides** instead. The buttons are there only while the step is still held. **Dismiss
  Action** clears the entry and changes nothing else. It is not offered for a run that **Conflict
  Mode** halted, because the whole run waits for the answer.

See [Permissions](/c5/security/permissions) for the levels themselves.

### Tools

**Settings › Tools** is for administrators, at the machine running C5. For anyone else, and on
a paired phone or tablet, every setting on it is greyed out, with the reason under the
heading (for a member, _Only an administrator can change tool settings._), and the cards
marked _admin_ below are hidden. Only the read-only list of rate-limited agents at the foot
of the tab stays.

Changes wait for **Save**, except on the cards marked _admin_: those save each choice as you
make it. A line in amber under the heading says when saving will, or may, restart OpenClaw,
which interrupts its running turns. A setting your organisation's policy decides shows
**Managed** or cannot be changed; if a policy locked it while the page was open, **Save**
says _Not saved: …_ and keeps your other changes. If the settings cannot be read, the tab
says _Could not load tool settings._ with **Try again** in place of the form.

**Tool Use** turns tools on or off for all agents together. It is **ON** on a new
installation.

- **ON**: every agent may use tools, within your permissions.
- **OFF**: C5 gives no agent a tool, in chats, tasks, schedules or messages from other apps,
  and an agent added later gets none either. Work that is running goes on without tools.
  OpenClaw and Hermes Agent also have tools of their own; C5 tells them not to use those, but
  cannot enforce it. PicoClaw always runs with its own tools, so C5 gives it no work while its
  agent may use none: another coordinator you have turned on does it, or C5 says why the work could
  not go on (see [PicoClaw and Tool Use](/c5/configuration/agent-gateways#picoclaw-and-tool-use)).
  A stuck run is not handed to OpenClaw's own swarm either: its task waits as **Blocked** with a sign-off.
- **Custom** lights up by itself when agents differ. Point at it to see which ones, and set
  each agent under **Fleet › Roster**.

To change it, choose **ON** or **OFF**, confirm with **Set All ON** or **Set All OFF**, then
press **Save**. To let one agent use tools while it is **OFF**, switch that agent on in
**Fleet › Roster**; the others stay off. If the tab says that agents added later will be on,
choose **OFF** again and save.

The rest of the **Tool Use** panel:

| Setting | Default | What it does |
| --- | --- | --- |
| **Authorize-Use Timeout** | 120 seconds | How long a request for your approval waits, from 5 to 3600 seconds. A number outside that range is brought into it. See below |
| **Tool & Web Escalation** | Off | Lets an agent that lacks a tool ask you for a free web resource or a restricted local tool, System Control included (see [When an agent lacks a tool](/c5/security/permissions#when-an-agent-lacks-a-tool)) |
| **FFmpeg location** | Empty | The full path of the `ffmpeg` program C5 makes videos with. Empty, C5 looks in the usual places. A path that is not an `ffmpeg` program is refused, with the reason |
| **Chat** | None ticked | The kinds of request that may turn System Control on for the task a chat creates: general, bug, research, coding, data, design, docs, review, test and devops. Greyed out until **System Control** is on here and **Chat context-aware default** is on in **Settings › Guardrails** |
| **System Control** | Off | Lets agents see the screen and use the mouse and keyboard of the computer C5 runs on. It can be turned on only while **Tool Use** is not **OFF**, and off at any time. The panel under it shows how it stands. See [Computer use](/c5/tools/computer-use) |

When the **Authorize-Use Timeout** passes, the task's run pauses and the task
waits in **To do** until someone answers; an answer given later still counts, even after
C5 restarts. A request in chat that nobody answers is not run, and the agent is told it
timed out rather than that you refused it. Scheduled requests, and
Hermes Agent and PicoClaw using C5's tools, never wait: an action that needs approval is
refused at once, with a notification saying what to grant.

The other settings on the tab:

| Setting | Default | What it does |
| --- | --- | --- |
| **Egress Data-Loss Prevention** | **Redact**, while **Block PII Exfiltration** is on in **Settings › Guardrails** | Checks what agents send to their tools for keys, tokens and private keys. **Off** checks nothing, **Warn** only records, **Redact** masks the value, **Block** refuses the call. In tasks and schedules **Redact** refuses the call too. See [Data protection](/c5/security/data-protection) |
| **Scan PII** | On, set by **Guardrails > Block PII** | Also looks for personal data. While that guardrail is on, the switch stays on here and cannot be moved |
| **Command network confinement** _(admin)_ | On | Commands agents run reach the network only through C5. Turning it off asks first. See [Egress gateway](/c5/security/egress-gateway#run_command-is-confined-by-default) |
| **Egress gateway** _(admin)_ | Routing and gateway on **Auto** | Applies your network rules to the agent gateways, and can offer C5's tools to Hermes Agent and PicoClaw. Every control on the card is in [Egress gateway](/c5/security/egress-gateway#the-settings) |
| **Chat interceptor account links** _(admin)_ | None | Which C5 account an outside chat participant's tasks belong to (below) |
| **Supplement Gateway with C5 Tools** | On | Gives OpenClaw's agents C5's own tools, for models that can call tools. It does not reach Hermes Agent or PicoClaw; for those, use the **Egress gateway** card |
| **Enforce Unified Diff** | Off | Tells the agents that carry out a task's steps to change files with a patch instead of writing the whole file again. It is an instruction to them, not a lock |
| **Strict Path Boundary (chroot)** | On | C5's file tools refuse a path outside the **Agent Working Folder**, your **Development Folders** and the task's code directory |
| **Summarise Untrusted Files Without AI** | On | What happens to a file from the web when you have no model without tools (below) |

**Agents never run a command as root.** C5 refuses `sudo`, `su` and similar commands, and no setting
changes that. If a step needs root, the agent does it another way or asks you to run the command
yourself in your own terminal.

**Who owns tasks that arrive from outside.** Every task belongs to a person, and
C5 does not create one it cannot give an owner. A `/c5 task` sent by an outside chat
participant belongs to the C5 account linked to them on the **Chat interceptor account
links** card: type the **Participant id**, choose the account and press **Link**. A
participant with no link cannot create tasks. A task Hermes Agent or
PicoClaw creates through C5's tools belongs to the person chosen under **Who owns the
tasks it creates**, below **Serve C5's tools to Hermes and PicoClaw (MCP)** on the
**Egress gateway** card. It reads **Nobody (refuse task requests)** until someone is
chosen.

**Summarise Untrusted Files Without AI** is on by default. A picture or document that came
from the web, or was touched by work that read untrusted content, is analysed only by a model
with no tools of its own (a cloud or local model provider). The switch decides what happens
to such a file when you have no such model set up:

- **On** (the default): instead of an **AI Analysis**, the file gets a summary of its shape —
  its pages, sheets, columns and sizes, or a picture's type and size — made on this computer
  without AI. It starts _Structural summary (made on this computer without AI; not an AI
  analysis)_, so nobody mistakes it for one. No model sees what the file says, and the Intent
  Wizard goes ahead with the file described only by its shape.
- **Off**: the strictest choice. The file's analysis, and the Intent Wizard for a request
  that includes it, are refused until a model with no tools is set up, and the message says
  how to go on.

Once a model with no tools is set up, it is always used, and this switch makes no
difference. The ⓘ beside the switch says the same.

The commands agents run are kept inside the operating system's sandbox, so they can write
only in their task's folders (the task's Code Directory included, when it has one and the
command runs inside it) and a temporary folder of their own. That has no switch in Settings,
and only an administrator could turn it off. On a computer with no such sandbox,
task runs and schedules never run a command. In chat each command asks first, with a warning
that it would run unconfined; once you approve one, that chat counts as having read untrusted
content, so under the default **After untrusted content** setting it runs no further commands
until you **Start a fresh conversation**. See
[Commands and the network](/c5/tools/what-tools-do#commands-and-the-network).

### Extensions

**Settings › Extensions** lists your MCP servers (extensions) and holds the answers that
decide which tools agents may use. Only an administrator, at the machine running C5, can change it.
On a paired phone or tablet it can only be read. **Save** stores the **Master Tool Authorizations**
and the **Permitted Directory Paths**, and the **After untrusted content** card has a button of its
own. Everything else on the tab acts at once.

**Your extensions.**

- **QMD**, marked **BUILT IN**, is C5's memory search. It has no switch of its own. Its
  **MEMORY SOURCES** switches choose which gateways' memory folders it searches; each is on
  until you turn it off, which takes those folders out of the search.
- **Web Search** shows the search services agents use, once you have added one. They are
  tried from top to bottom until one answers. The arrows change the order, and the switch
  turns one on or off. With all of them off, agents cannot search the web.
- **Add Extension** installs an extension or adds a search service. A new extension is
  installed **paused**: C5 saves it but does not start it, and its row says _Paused. A new
  extension does not start until an administrator turns it on._
- **Databases**, in the same list, connects C5 to a PostgreSQL, MySQL, MariaDB or SQL Server database,
  or to a SQLite file. Agents only read it unless an administrator allows changes, and every change
  asks a person. A connection's row has **Test connection** and **Edit**. See
  [Connecting a database](/c5/tools/databases).
- **OS sandbox**, on an extension's row, is **Not sandboxed** (the default), **Sandboxed** (it
  cannot read C5's settings or your saved credentials, and writes only to its own folder) or
  **Sandboxed, offline** (no network either). Many extensions that read your files will not
  work sandboxed, and one that cannot be sandboxed on this machine is not started at all.

The steps for each are in [MCP servers](/c5/tools/mcp-servers).

**Saved Tool Authorizations** holds three panels:

| Panel | What it does |
| --- | --- |
| **Master Tool Authorizations** | One position for each tool, for every agent: **Disabled**, **Off**, **Prompt** or **On**. A tool nobody has set is at **Off**, where each agent's own answers decide. See [You decide what is allowed](/c5/tools/what-tools-do#you-decide-what-is-allowed) |
| **Per-Agent Tool Authorizations** | The **Always Allow** and **Always Deny** answers you gave, one row each: the agent, the tool, the one file, address or command it covers if it covers only one, when it ends, and how often it was used. **Remove Rule** takes one away once you confirm, without **Save**. Rules for a whole tool are hidden while that tool is **On** |
| **Permitted Directory Paths** | Folders where agents need not ask, separated by commas. In the **Read — permitted directories** `read_file` runs without asking; in the **Write — permitted directories** `write_file` does. They hold for every agent. The lists only skip the question: while **Strict Path Boundary (chroot)** is on in **Settings › Tools**, a folder must also be inside the **Agent Working Folder** or a **Development Folder** (**Settings › Locations**), or it is refused. An **Always Deny**, and a tool at **Prompt** or **Disabled**, still win. Both start empty |

If C5 cannot read one of these, the panel says so, shows nothing and offers **Retry**.

The **After untrusted content** card, at the foot of the tab, decides what changes once
work (a task's run, a scheduled request or a chat) has read something an outsider could
have written: a web page, a search result, an extension's answer, or a note or file made
from one. Only an administrator can change it.

| Choice | What it does |
| --- | --- |
| **On (recommended)** | The default. Writes outside the task's folder, changes to tasks or to another task's notes and documents, extensions that write, and paid image or video generation no longer run on a blanket approval (a tool switched **On**, an agent's **Always Allow**, C5's automatic approvals): a person is asked, and scheduled work skips them and carries on. An approval for one exact file, address or command still applies, except for a script, a build file, a hook or a hidden file (or a file in a hidden folder), or once content was flagged as a likely injection. Shell commands keep their approval but are checked by the guardian first, run with no network, and write only in the task's folder (and its Code Directory, when it has one and the command runs inside it); with Guardian vetting off, chat asks a person and tasks and schedules do not run them, and on a computer with no sandbox they are not run at all. Searches and links the work was not given are checked first |
| **Strict** | As **On**, and every shell command, every search and every link the work was not given also asks a person. Scheduled research and news work skips those, so it may produce less |
| **Observe only** | Nothing is blocked or asked: C5 only logs what **On** would have done. The protection is off |
| **Off** | The protection is off. C5 still records what read untrusted content, but approvals apply as if nothing had been read |

The card has its own button. Before a move to **Observe only** or **Off** it warns what that
exposes, and the button reads **Switch to observe only** or **Turn the protection off**;
from **Strict** back to **On** it reads **Switch to On**. On a computer that used C5 before
it kept this record, the work already there (runs, tasks, chats, Library items, and the
files earlier work left in the working folder and in tasks' code folders) counts as having
read untrusted content. An administrator can
mark a task or a run trusted, with a reason, from **Read untrusted content** on it; a chat
starts clean with **Start a fresh conversation**. See [Permissions](/c5/security/permissions).

Below the choices, administrators also see three parts that other people do not:

- **How C5 decides** — a table of what happens to each kind of action once work has read
  untrusted content, in **On** and in **Strict**, with a person present or with nobody
  watching (for example _A person is asked_).
- **What On would have done** — while the mode is **Observe only**, the last 30 days of
  actions **On** would have asked about, refused or checked, by task, tool and rule, with a
  **Switch to On** button.
- **Recent escalations** — the latest actions the protection refused, held for a person, or
  held in a chat for a click, each with the rule in plain words and a link to its task, if it has one you may open; an
  action that needed a person in scheduled work, where nobody could answer, is one
  **Refused** entry. The addresses, search words and other details of a call are never
  shown. When the record is too long to search in full, it says older escalations may be
  missing rather than that there are none. Both lists show the workspace you are working
  in, plus the actions that belong to no workspace — those C5's tools ran for Hermes Agent
  or PicoClaw.

**Master Tool Authorizations**, on the same tab, sums this up in one line: _After work reads
untrusted content, On and Always no longer cover changes outside the task, MCP writes or
task changes, and shell commands run only offline after a Guardian check._

### Guardrails

Set boundaries on what your agents may do, where they can connect on the web, and what data
is redacted or blocked before it leaves your computer. Only an administrator, at the machine
running C5, can change them. Anyone else sees the settings in force, with the reason under the
heading. Changes wait for **Save**, and an amber line under the heading says when saving will,
or may, restart OpenClaw. Every control is explained in [Guardrails](/c5/security/guardrails);
in short:

| Section | Controls | Out of the box |
| --- | --- | --- |
| **Galileo Agent Control (App Policy)** | **Block PII Exfiltration**, **Prevent Prompt Injection**, **Halt on Hallucinations**, **Semantic Topic Boundaries** | The first two are on. All four work with C5's own checks; an external policy engine is optional |
| **Network Containment** | **Zero-Trust Default**, **Allowed Domains**, **Allowed Protocols & Ports** | Off, so agents may reach any public website |
| **Web Content** | **Quarantined reader for web pages** | On |
| **Computer Use (System Control)** | **Manual task default**, **Chat context-aware default**, **Require a budgeted grant**, **Screenshot preview on approval**, **Fail closed when the policy engine is unreachable**, **System Control allowed hosts**, **Policy engine**, **Policy engine endpoint**, **Agent-S** and the models it uses | The two defaults are off, the three safeguards on, and no host is allowed |

**To allow a web domain** while **Zero-Trust Default** is on:

1. Open **Settings › Guardrails** and find **Allowed Domains** under **Network Containment**.
2. Type the domain, such as `example.com`, or `*.example.com` for the domain and everything
   under it.
3. Press **Enter** or **Add**. The domain appears in the list.
4. Press **Save**.

While **Zero-Trust Default** is off, the list changes nothing and agents may reach every public
website. More about it, and what to do when a site is still refused, is in
[Allow a web domain](/c5/security/guardrails#allow-a-web-domain).

With the **Quarantined reader for web pages** on, an agent
that reads a web page gets a summary written by a separate model with no tools, not the page
itself, for one extra model call per page. An agent that asks for a page's
own text or its list of links needs a person's approval every time: you are asked in chat, a
task waits for your answer, and scheduled work gets the summary instead of a page's or
document's text, and is refused a page's list of links. A document an agent downloads
always comes back as a summary, whatever this switch says.

### Locations

**Settings › Locations** tells C5 which folders on this computer it works with:

| Card | What it is for |
| --- | --- |
| **Agent Working Folder** | Where agents read, write and share their work. Each task gets one folder in it, named after the task and the start of its id, such as `Fix-The-Login-1a2b3c4d` |
| **System Application Directory** | Where C5 keeps its own databases, keys, configuration and logs. It is only shown here; it changes under **Settings › Storage** (see [Where your data lives](/c5/configuration/data-location)) |
| **Development Folder** | Your code folders. Coding work puts its source here |
| **QMD Data Folders** | Folders of your own documents that agents can search |

**Who can change them.** Only an administrator can change the **Agent Working Folder**, the
**Development Folder** list, the **QMD Data Folders** list and the **Images and scans**
switches, and only at the machine running C5. On a paired phone or tablet an administrator sees
them with _This can be changed only on the machine running C5._, and can still change **Auto
Sync**.
**Save** stores every card at once and answers _Settings saved successfully._ Each change of a
folder is recorded in the audit log.

**Agent Working Folder.** Agents write in this folder, in your **Development Folders** and in a
task's own code directory. Anywhere else is refused while **Strict Path Boundary (chroot)** is on
in **Settings › Tools**. There are three ways to set it:

- **Auto-Setup** makes a folder named `Growther` in your home folder, with `projects`, `dev`,
  `docs`, `media`, `data`, `notes` and `deliverables` in it, and saves it as the working folder.
  You need not press **Save**.
- **Choose** opens a folder window on the computer C5 runs on. It closes after 10 minutes. On Linux
  it needs the program `zenity`. On Windows there is none: **Choose** is greyed out, so type the path
  instead.
- Or type the full path. **Validate** checks that the folder can be used and shows what is in it.

After **Choose** or typing, press **Save**. _Saved: …_ under the box shows the folder in use. If
your organisation's policy sets the folder, the card shows **Managed** and it cannot be changed.

**System Application Directory.** **Open** shows the folder in your computer's file window, and
the link below it leads to the **Storage** tab, where it can be moved.

**Which folders you can choose.** Agents write in the **Agent Working Folder** and the
**Development Folders**, so C5 is careful about them. They must be inside your home folder, and
cannot be:

- the home folder itself;
- C5's own data folder, or a folder that holds keys, such as `~/.ssh`;
- a folder whose programs your computer starts when you log in, or a folder that contains it:
  `~/Library/LaunchAgents` and `~/Library` on a Mac, `~/.config/autostart` and `~/.config` on
  Linux, the Startup folder on Windows. iCloud Drive and other synced folders inside `~/Library`
  are fine.

A link counts as the folder it leads to.

**Development Folder.** Put one folder on each line, as a full path starting with `/` or `~/`
(`C:\…` on Windows), then click **Save**. A folder that is missing is saved all the same, because its
disk may only be disconnected. So check the spelling: C5 does not create it, and keeps code in the
task's own folder until it is there. An administrator at the machine sees _C5 cannot use this folder
now: …_ under such a folder, with what to do, and _C5 does not use this folder. …_ where a task or a
schedule offers it. The first folder is the default, marked **Default**; **Make default** moves another to the top. The first folder becomes
the **Code Directory** of coding, bug, test, DevOps and data science tasks, in a new subfolder
named after the task, unless you choose another or turn it off. With no folder listed, source code
stays in the task's own folder. If a folder you add is not allowed, **Save** names it, says why, and
saves nothing until you correct it. A file is refused too: _This is a file, not a folder. List the
folder it is in instead._ A folder listed twice is left out, and
so is one already on the list that C5 does not allow; the card says how many it uses. When C5 keeps the code in the task's
folder instead, and how to change that, is in [Where a task's code
goes](/c5/using-c5/productivity#where-a-tasks-code-goes).

**QMD Data Folders.** C5 imports the text files in these folders, the text of PDF, Word, Excel and
PowerPoint files, and the text in images and scans. Put one folder on each line and press **Save**.
C5 looks for new and changed files on the **Auto Sync** schedule: **Never**, **1×**, **2×**, **4×**
(the default) or **8×** a day. Adding your first folder while it is at **Never** moves it to **4×**,
and the card says so. Every task then searches them; you can turn this off for a
task. If a relevant document is found, the task counts as having read untrusted content, so it
asks for approval more often. Most files named like passwords or keys are skipped, and so are
pictures that show one, but a password inside an ordinary note is not detected and one in a picture
can be missed, so do not list folders that hold any. The card shows what
the last sync did with each folder. An administrator at the machine
can press **Sync Now** to start a sync of the saved list. The formats, the
limits, what each status means and what to do when a document is not found are in [Memory
search](/c5/tools/memory-search#your-own-folders-qmd-data-folders).

**Images and scans**, on the same card, has three switches, for administrators at the machine
running C5:

| Switch | Starts | What it does |
| --- | --- | --- |
| **Read text in images and scans** | On | Reads the text in pictures and scanned PDF pages, on this computer. English only |
| **Describe images with your vision model** | On | Has a model that can see images describe each picture, so it can be found by what it shows |
| **Allow a cloud vision model** | Off | Lets that model be one that is not on this computer. The pictures are then sent to its provider. It allows the model that is set up at that moment, at its provider and address; if another one takes its place, C5 sends it nothing until you allow it. Shown only when it matters. An organisation's policy can lock it, and then it shows **Managed** |

Which model is used, how to set one up and what leaves your computer are in [Images and
scans](/c5/tools/memory-search#images-and-scans).

> **Warning**
> Being on these lists does not let an agent write without asking: a write outside the task's own
> folder still needs an approval or a grant. Nor are the lists a fence around the rest of your
> disk. They widen what agents can reach, so list only folders you mean them to use, and use
> [Permissions](/c5/security/permissions) and [Guardrails](/c5/security/guardrails) to decide
> what agents may do.

## How long C5 keeps things

**Settings › Storage** (headed **Hierarchical Memory Storage**) shows where C5 keeps its data
and decides how long it keeps its history. The backup settings and the sliders wait for the
tab's **Save** button.

### Data, encryption and backups

| Control | What it does | Default | Range |
| --- | --- | --- | --- |
| **Configuration & Data** | Shows the folders C5 uses. **Change local folder…** moves C5 to another local disk, **Verify now** checks the folders again, and **Roll back** goes back to the folder from before a move. These act at once, without **Save**. See [Move C5 to another local disk](/c5/configuration/data-location#move-c5-to-another-local-disk) | | |
| **Encrypt Repository Database** | Encrypts the database that holds your work. **Save** asks you to confirm first. See [Encryption](/c5/security/encryption) | On for a new installation | |
| **Custom Backup Location** | The folder the backups are written to. **Use the default folder** goes back. After a change, C5 still finds the backups in a folder you chose before, but leaves them there: remove them yourself when you no longer need them. Only **Remove unencrypted backups**, where the tab offers it, deletes there too. If the folder before was the default one, C5 removes its old backups and keeps the newest | `data/backups` in your C5 folder | |
| **Rolling Daily Backups** | How many days back C5 keeps a nightly backup. Today's is kept as well | 2 days | 2–365 |
| **Grandfather-Father-Sons (GFS)** | Also keeps the backup of every Saturday and of every first day of the month, with no end date | Off | |
| **Hourly Backups** | Makes an extra backup every hour | Off | |
| **Hourly Retention** | How many hours back the hourly backups are kept. Shown only while **Hourly Backups** is on | 24 hours | 1–72 |

Only an administrator at the machine running C5 can change these. How to choose a folder, and
which folders are refused, is in [Backup settings](/c5/security/backups#backup-settings).

### The retention sliders

| Slider | What it covers | Default | Range |
| --- | --- | --- | --- |
| **Audit Trail Retention** | Who did what: sign-ins, admin actions, attempts C5 blocked | 365 days | 30–365 |
| **Durable Queue Retention** | Finished and failed jobs in C5's job queue | 6 months | 1–24 |
| **System Events Retention** | C5's own operational record, which the Monitor page reads | 90 days | 31–365 |
| **Hardware Telemetry Retention** | The readings of this computer's load that C5 uses to decide how many agents run at once | 30 days | 1–90 |

A number outside the range is refused by name, and nothing is saved until you correct it.

**Audit Trail Retention** covers the security record of who did what: sign-ins and account
changes, admin actions, attempts C5 blocked, and changes to encryption. C5 removes it a whole
day at a time, and only once the last entry from that day has aged out, so nothing inside your
window is ever cut short. See [Audit trail](/c5/security/audit-trail).

Only an administrator, at the machine running C5, can change it. On a phone or tablet paired through
Remote Control the slider is greyed out, with _Audit retention can be changed only on the machine
running C5._ Every change is recorded in the audit trail. The same number is **Audit chain, days**
under **Settings › Enterprise**.

Your organisation's policy can keep the trail longer, up to 3,650 days. The slider then shows the
policy's number, with _Your organization's policy keeps … days._ If the policy locks it, it cannot be
moved. If not, you can still set 30 to 365 days here.

This slider also covers the **tool decisions** in the same view — each time an agent was allowed
or refused a tool. Those are tidied on the same nightly pass, but with one difference worth
knowing:

> **Note**
> **Tool decisions are never removed sooner than 90 days**, whatever this slider says. They are
> also what the Analytics tool charts count, and those charts can look back up to 90 days — so if
> a shorter setting were applied to them, a chart would quietly show less activity than really
> happened and give you an all-clear nobody measured. Setting this above 90 days keeps them for
> longer, in step with everything else; setting it below only shortens how long the audit records
> themselves are kept.

Two things in the Audit view are not covered: the **system notifications** merged into
the same list have no retention setting, and nothing ages them out; nor are the **stuck-run
recoveries**, what C5 did about runs that stopped moving, ever removed. The **Source**
column is what tells the four kinds of row apart.

**System Events Retention** covers C5's own operational record: coordinator failovers, gateway
timeouts, shutdowns, steps that had to be abandoned and requeued, and the adjustments C5 makes
to its own thresholds and prompts as it learns. This is what the Monitor screens read when they
tell you how the platform itself has been behaving.

> **Warning**
> System Events cannot be set below **31 days**. The Monitor failover card counts events over
> a fixed 30-day window, so a shorter retention would delete events that card is still trying
> to count — and it would report fewer problems than actually happened. An all-clear nobody
> measured is worse than no number at all, so the floor is enforced.

These two are cleared out once a day, late in the evening, a few minutes ahead of the nightly
database backup — so your backups hold the tidied-up version rather than a copy of what you
asked to delete. They tidy differently: the audit records go a whole day at a time, for the
reason described on the [Audit trail](/c5/security/audit-trail) page, while tool decisions and
system events are removed one at a time as each passes its cutoff.

If C5 is asleep or switched off at that moment, nothing is lost. The next night removes
everything that was due tonight as well.

**A legal hold keeps the records you may have to show.** While **Legal hold** is on (**Settings
› Enterprise**, under **Retention and legal hold**), the audit trail, the tool decisions, the
system events, the classifier's records and the backups all keep what they have, whatever the
sliders say. Other clean-ups go on, among them **Durable Queue Retention**, **Hardware Telemetry
Retention**, **Signal Retention** and **Agent Activity Log Retention**.
Only an administrator can turn it on or off. If C5 cannot tell whether a hold is on, it removes
none of the held records that night. See
[Retention and legal hold](/c5/security/audit-shipping#retention-and-legal-hold).

If you need records for longer than you want to store them, export them instead of raising the
slider — see [Audit trail](/c5/security/audit-trail).

## Alerts

**Settings › Alerts** decides what C5 tells you about, by email, by notification or by sound.
Everything on it waits for the tab's **Save** button. The controls marked *at the machine* can
be changed only by an administrator at the computer running C5; on a paired phone or tablet
they are greyed out.

What needs you is shown in C5 without any setting here: a task that waits for your answer is in
the [HITL window](/c5/using-c5/hitl), and a schedule that failed is in the notification list in
the sidebar. Neither is mailed. Mail is for warnings and errors about C5 itself.

### Get alerts by email

You need the details of a mail server: its address, and usually a user name and password. Your
email provider lists them, often under "SMTP".

1. On the computer running C5, open `c5.yaml`: go to **Settings › Integrations** and click
   **Open Config**. See [Changing the file](/c5/configuration/config-files#changing-the-file).
2. Add these lines at the end, with your own values, and save the file:

   ```yaml
   SMTP_HOST: "smtp.example.com"
   SMTP_PORT: "587"
   SMTP_USER: "you@example.com"
   SMTP_PASS: "your mail password"
   SMTP_FROM: "you@example.com"
   ```

   Only `SMTP_HOST` is always needed. Without `SMTP_PORT`, C5 uses 587. Leave out `SMTP_USER`
   and `SMTP_PASS` if the server asks for no login. `SMTP_FROM` is the sender's address,
   alone or with a name, such as `"C5 Alerts <c5@example.com>"`. Without it C5 uses `SMTP_USER`. If
   that is a login name and not an address, set `SMTP_FROM` too: otherwise the mail has no sender,
   and some mail servers refuse that.

   `SMTP_PASS` can be the password itself, or a reference to where it is stored, such as
   `ref:keychain:…`, `ref:file:…` or `ref:env:…`. C5 reads it at each send. See
   [Secrets and keys](/c5/security/secrets-and-keys).
3. Restart C5.
4. Go to **Settings › Alerts**, type the address under **Notification Email**, and click **Save**.
   It takes one address, and only an administrator at the machine can change it.
5. Click **Send test email**. _Sent. Look for it in the inbox._ means the mail server took it.

If the test is not sent, the line says why:

| What it says | What to do |
| --- | --- |
| _C5 cannot send email yet: no mail server is set up._ | Check that `SMTP_HOST` is in `c5.yaml`, then restart C5 |
| _The mail server did not accept the user name or password._ | Check `SMTP_USER` and `SMTP_PASS`. Many providers want an app password here, not the one you sign in with |
| _The place that SMTP_PASS names holds no password that C5 can read._ | Check the reference in `SMTP_PASS`, and that the password is still stored there |
| _The mail server refused the connection. Check SMTP_PORT._ | Use the port your provider names |
| _The mail server's name could not be found._ | Check the spelling of `SMTP_HOST`, and that this computer is online |
| _The mail server could not be reached._ | Check `SMTP_PORT`, and whether a firewall or your network blocks it |
| _The mail server refused the sender or the recipient address._ | Check `SMTP_FROM` and the **Notification Email** |
| _The address that alerts go to is not a valid email address._ | Correct **Notification Email** in **Settings › Alerts** and save |
| _The mail server refused the message. C5 sent it without a sender, which some mail servers do not accept. Set SMTP_FROM to an email address, then restart C5._ | Set `SMTP_FROM` to an address your provider lets you send from |

You can send one test a minute. To stop the emails, clear the address and click **Save**.

**What is mailed.** Warnings and errors about C5 itself: a gateway that did not start, a problem
C5 has confirmed, high memory use. C5 tries at most one email for warnings and one for errors in
5 minutes. The rest, and an email that failed, are not sent later, but each one is always in the
notification list. A failed task or schedule is not mailed.

One more email counts the steps that your autonomy policy stopped or limited; see **Autonomy Alert
Delay** below. If that one fails, C5 tries it again.

**When a gateway does not start.** If the OpenClaw or Hermes gateway is still not running about 3
minutes after C5 asked it to start, administrators get the notification _The OpenClaw gateway did
not start_ or _The Hermes gateway did not start_. It closes by itself once the gateway runs.

### Email and notifications

| Control | What it does | Default | Range |
| --- | --- | --- | --- |
| **Notification Email** | The address for emails about C5. Empty means no email. *At the machine* | Empty | One address |
| **Autonomy Alert Delay** | How long C5 collects steps that the autonomy policy stopped or limited, so that one email covers them all. The next email comes at least 5 minutes later. It gives numbers, no names | 5 seconds | 1–60 |
| **Incident Email Threshold** | How often a confirmed problem must have happened before C5 emails about it. Each problem is reported once. *At the machine* | 10 | 1–100 |
| **Brief Notifications** | Tells administrators when C5 has confirmed a problem and written a brief about it. Not mailed. *At the machine* | On | |
| **Retrospective Loop Notifications** | One notification to administrators after each run of the [Retrospective Loop](#reward-pipeline-automation), with what it did | Off | |
| **Rule Degradation Alert** | Tells administrators when C5 switches off a review rule because more than 30% of its findings were judged wrong | Off | |
| **Queue Degradation Alert** | Tells administrators when a job failed for good, or when C5 brought a stuck job back | Off | |
| **Memory Retention Threshold** | How much memory C5 may keep in use before it warns you. 0 lets C5 choose a limit that suits this computer. The smallest number it uses is 128 | 0 (automatic) | 0–65,536 MB |

### Sense-Making & Triage

C5 watches its own errors, groups the ones that repeat, and checks whether a group is a real
problem. All of these are *at the machine*. If C5 cannot read them, **Try again** loads them once
more.

| Control | What it does | Default | Range |
| --- | --- | --- | --- |
| **Anomaly Triage Engine** | The whole of it, on or off | On | |
| **Cluster Threshold** | How many similar errors make a group worth checking | 5 | 1–100 |
| **Max Verification Attempts** | How often C5 tries to confirm a problem before it gives up and mutes it | 3 | 1–10 |
| **Signal Retention (Days)** | How long the errors it collected are kept. Old ones are removed even while the engine is off | 7 days | 1–90 |
| **Flywheel Auto-Suppress** | How often you must dismiss the same kind of alert before C5 mutes it by itself. C5 may move this by up to 3 either way as it learns; the card then shows the number in use | 2 | 1–10 |

### Sound Effects

**Volume** goes from 0 to 100% and starts at 50%; 0 is silent. **Silence after hours** is on from
22:00 to 07:00 by default, by the clock of the device you are looking at. It holds back sounds
only: notifications and emails still arrive.

Each sound has its own switch, all on by default, and a play button that lets you hear it:

| Sound | When it plays |
| --- | --- |
| **Deliverable Created** | A new deliverable is ready |
| **HITL Signoff Queue** | Something new waits for a person's review |
| **Sidebar Notifications** | A new notification arrives |
| **Tool Activity** | Something new in the tool activity list |
| **Task: Chat Orchestration** | A task that was started from chat |
| **Task: Status CTA** | A task moves to **Blocked**, **Review** or **Done** |

These settings are for everyone who uses this C5. After **Save** they apply in your own browser at
once, and in other people's within about a minute.

## Learning

**Settings › Learning** (headed **Learning Pipeline**) is where you tune how C5 improves
itself from your work. It has five sections, which save together with the tab's **Save** button.

You need none of this to get started: the defaults are chosen to work. How the learning itself
decides what works is explained in [How C5 learns](/c5/agents/how-c5-learns).

Several of these controls can be set to **Manual** or **Fully-Auto**. **Manual** uses your number.
**Fully-Auto** starts from it and lets C5 adjust it from results; the number you set is kept.

Some of the switches are not here. **Prompt Optimizer**, **Sparring Mode**, **Background Analysis**,
**Reward Model Promotion**, **Factorial Experiments** and the **Retrospective Loop** use tokens, so
you turn them on and off in **Settings › Budget** (see [Budget](#budget)). This tab decides how they
work once they are on.

Whatever these sections say, a lesson, rule, skill or prompt variant learned from work that read
untrusted content (see [Extensions](#extensions)) is not used until an administrator
approves it in **Labs › Review**. On a computer that used C5 before it kept that record,
everything learned earlier waits there too.

### Cognitive Flywheel Settings

| Control | What it does | Default | Range |
| --- | --- | --- | --- |
| **Human Revision Distance Threshold** | When a person's correction changes more than this share of the words, C5 counts the work as poor | 20%, Manual | 5–50% |
| **Rule Consolidation Sweep** | At the end of each Retrospective Loop, looks for review rules that overlap and proposes one in their place. Nothing changes until an administrator approves the proposal in the [HITL window](/c5/using-c5/hitl), under **Rules**. While the loop is off, a sweep runs only when you start it | On | |
| **Trivial / Simple tasks** | How much cost counts when C5 chooses a coordinator for easy work. Higher means it favours cheaper ones more | 0.30, Manual | 0.10–0.80 |
| **Standard / Complex tasks** | The same, for harder work | 0.10, Manual | 0.05–0.50 |

On **Fully-Auto**, the revision threshold moves 5 points at a time between 10% and 40%, after people
have corrected 10 more results and approved 10 more unchanged.

**Run Sweep Now** starts a sweep at once. It is for an administrator at the machine; for anyone else
the button is held back, with the reason. It stops if your **Hard Budget Cap** is reached. The two
cost controls are under **Bandit Cost Multipliers (Auto-Tuned)**.

### Factorial Experiments

C5 can run finished work again in the background, with something changed, to see what works better.
**Shadow Run Sampling Rate** is the share of the work it does this for, and the share of steps
**Background Analysis** scores. It goes from 1 to 100%, and is on **Fully-Auto** by default, starting
at 10%. It has an effect only while **Factorial Experiments** or **Background Analysis** is on in
**Budget**. A higher rate learns faster and uses more tokens.

### Prompt Self-Improvement

Only an administrator at the machine can change these.

| Control | What it does | Default | Range |
| --- | --- | --- | --- |
| **Telemetry Collection** | Records whether each step passed its checks and how long it took. The next two numbers are counted from it. C5 improves prompts from task scores, not from this: to stop that, turn off **Auto-Propose Variants** below | On | |
| **Rolling Window Size** | How many of the latest results count towards a role's score | 50 | 10–200 |
| **Pass Rate Threshold** | A role that scores below this is shown as at risk on the Overview page and in [Labs › Evolution](/c5/using-c5/labs#evolution). It changes what is shown there, nothing else | 95% | 50–100% |
| **Auto-Propose Variants** | Whether C5 may write a new prompt for an agent and try it. Off, C5 writes none, also with **Prompt Optimizer** and **Sparring Mode** on, and trials that are running end. What already waits in **Labs › Review** stays there | On | |
| **Shadow Sample Size** | How many recent tasks of the agent a trial uses. Each task is two requests to a model. More tasks give a surer answer, cost more and take longer. An agent with fewer different recent tasks gets no new prompt until it has enough | 5 | 3–30 |
| **Minimum Improvement Delta** | How many points out of 100 a new prompt must score above the one in use, on average. It must also win more tasks than it loses, or it is dropped | 3 | 0–50 |

In a trial, the new prompt and the one in use answer the same recent tasks of that agent, and the same
rules score both. A new prompt that wins waits in [Labs › Review](/c5/using-c5/labs#review), with its
scores, until an administrator approves it. No setting puts one to use without that. How a trial
works is in [How C5 learns](/c5/agents/how-c5-learns#a-new-role-prompt-is-tried-first).

A line under these settings says how the trials of the last 30 days went. It also names the agents
that get no new prompts. C5 sends an agent's tasks only to a model provider without tools of its own
that this agent's work already goes to. OpenClaw, Hermes Agent and the command-line agents have tools
of their own, so an agent that works only through them is left out. To include it, let a model provider
do some of its work.

### Quality vs Efficiency Balance

**Composite Score Weight** decides how much the quality of an answer counts against its cost and
speed when C5 scores a result. Quality can weigh from 10 to 90%; the default is 70% quality and 30%
efficiency, on **Manual**.

### Reward Pipeline Automation

| Control | What it does | Default | Range |
| --- | --- | --- | --- |
| **Outlier Threshold** | When the learned model gives a step a score below this, out of 100, C5 keeps the usual score instead. It can be changed while **Background Analysis** is on, or while a role is promoted | 30 | 10–50 |
| **Spot-Check Rate** | For a role handed to the learned model: the share of its steps that still get the usual score, so that C5 notices when the two drift apart. It can be changed while **Reward Model Promotion** is on, or while a role is promoted | 10% | 1–100% |
| **Drift Limit for Earlier Promotions** | Shown only while a role is left that was promoted before people's reviews decided it, and it names those roles: how far the two scores may drift apart. At twice this number the role goes back to the usual scoring | 5.0 | 1.0–20.0 |

**Reward Model Promotion** is off by default, and it needs **Background Analysis** to be on and more
than 100 tasks finished by agents. A role is handed to the learned model only after people have
reviewed 50 of its steps, good and bad ones, and the model agreed with them at least 70% of the time.
While promotion is off, no new role is promoted. A role that was promoted before stays promoted, and
its work is still checked, until its scores drift or you take it back.

The **Retrospective Loop** looks back over finished work, proposes new review rules and switches off
ones that are wrong too often. It works once agents have finished more than 50 tasks. Its card sets
when it runs:

| Control | What it does | Default | Range |
| --- | --- | --- | --- |
| **Token Cap / Run** | The most tokens one run may use | 0 (no limit) | 0 or more |
| **Runs** | How often it runs | Daily | Daily, weekly, monthly or yearly |
| **Analyze at** | The time of day, by the clock of the computer running C5 | 9:00 AM | |

## Classifier

**Settings › Classifier** is where you control the classifier. Its tab comes right after
**Learning**, and its settings save with the tab's **Save** button (see
[Saving your changes](#saving-your-changes)).

The classifier answers some of the routine questions C5 asks itself while it works —
starting with which categories a new task belongs to — beside the model that answers
them today. It has two panels, under **Classifier models**:

- **Built-in model** — the local classifier: a small model, about 812 MB, that runs on
  this machine in its own process. It needs no provider and no account, and nothing it
  sees leaves the machine. The rest of this section is about it.
- **A model from your providers** — a model one of your providers serves (llama.cpp,
  Ollama, LM Studio, vLLM, or a cloud API), which an administrator at the machine can
  choose. None is chosen by default. Once chosen, its panel comes first and it is asked
  first; it is tagged **Primary** while the built-in model stands behind it. Its own
  setting, **Models allowed from** (**This machine**, **Your network** or **Anywhere**),
  says how far away the chosen model may run. It has its own switch, which turns it off
  without removing it, and **Remove**, which clears the choice. See
  [A model from your providers](../tools/local-classifier.md#a-model-from-your-providers).

When the chosen model cannot answer, the built-in model answers in its place, while it is
on and **Use as fallback** is on. That switch sits under the built-in model's own, is on by
default. An administrator can turn it off, on a paired phone or tablet too; turning it back on
has to be done at the machine running C5. With it off, nothing answers in the chosen model's place and
C5 uses its usual checks. See
[Use as fallback](../tools/local-classifier.md#use-as-fallback).

**It is on by default.** The first time a version of C5 with the classifier starts — a
new install, or an update — it turns the switch on wherever nobody has set it, downloads
the model once from Hugging Face where this machine can run it and is allowed to
download, and sends administrators one notification, *The local
classifier is on*, saying what this machine will do. A switch someone already turned off
stays off. A machine that cannot run it gets no notification and downloads nothing.

**What it does while on.** At first it only **records** its answers beside the usual
ones, for every kind of decision: each one starts in **Shadow**. C5 measures those answers,
on your own install, against the answers people gave and the outcomes that followed. It
**acts** on a kind of decision only after that measurement has passed, and only where its
mode allows it (below). Turning it on or off never changes what C5 does for a kind of
decision in **Shadow**.

**How much it records.** On a machine where it runs on the CPU, or answers slowly, Step
quality — asked for every graded step, often in bursts — records only one question in four,
always the same ones, so the classifier does not compete with your agents for the processor.
The card says so under it: _Sampling 1 in 4 on this machine: …_ Every other kind, Tool-call
safety and Skill routing included, is recorded every time, on every machine. See
[On a machine where it runs on the CPU](../tools/local-classifier.md#on-a-machine-where-it-runs-on-the-cpu).

**What off means.** Off, it stops learning and C5 answers those questions exactly as it
did before; nothing else changes. (With a model from your providers chosen, that model
keeps answering on its own, and when it cannot, C5 answers as it did before.) Off is also
silent: the built-in model's process is not started, nothing is downloaded, and it prints
nothing to the log.

### Saving your changes

Like the other tabs, **Settings › Classifier** has a **Save** button in its header, and its
settings wait for it:

- the **Built-in model** switch;
- each kind of decision's mode (including a raise with **Raise anyway**);
- **Models allowed from**;
- **Use as fallback**;
- the chosen model's own switch.

A question that goes with a change — the download notice the first time you turn the
built-in model on, the turn-off question, the warning before **Raise anyway** — still
appears when you make the change; your answer sets it, and **Save** then does it. Set a
control back to what it was, and that change is gone. Leave the tab with changes unsaved
and C5 asks whether to **Save** or **Discard** them.

**Save** makes each change on its own. If one is refused, the message says why, and that
change and the ones after it stay unsaved, so you can fix the cause and save again.

These are not settings, so they happen as soon as you confirm them, without **Save**:
**Choose a model…** (or **Change…**), **Test again**, **Remove**, **Delete the model**,
**Turn off and delete the model**, **Fit calibration now**, and **Act on M's answers**.

A change can also go from the unsaved ones without a word from you. A raise C5 refuses
goes back to the saved mode, and the message says why. Choosing or removing a model drops
the unsaved changes about the one before it. And when a policy locks a control, or a
change needs an administrator at the machine and you are not one, the changes it covers
are dropped, and C5 says why. Setting the built-in model's switch back to off, while
nothing else answers, also drops the mode changes made after you set it on.

### The card

The card's header has a **Terms** button and a short status badge. The **Built-in model**
panel has the switch. Under it:

| Line | What it tells you |
| --- | --- |
| **This Mac** (or **This Mac Studio**, **This machine**, …) | The machine as your operating system describes it — model, processor, physical cores and installed memory, for example *Apple M4 Max, 16 cores (12 performance and 4 efficiency), 64 GB memory — supported.* — then where the classifier runs and why: *Runs on the GPU (Metal).* or *Runs on the CPU (8 threads), because LM Studio is configured and the built-in model leaves the GPU to your local model.* Just after you change providers, also where it is about to move: *It moves to the CPU when the built-in model restarts, because …* C5 restarts it within a few seconds; you need not restart anything. If the machine cannot run it, the reason |
| **Model** | Whether the model is here and checked, partly downloaded (*300 of 812 MB*), downloading, or not downloaded and why. It also says when the file at the model's path is not the model, or when the path is a link whose file cannot be reached |
| **Notice** | The model's notice: who made it, its licence, and the note about its research-use training data, word for word as C5 shows it everywhere. Shown only while the classifier is on or the model is on disk |
| **Runtime** | What its process is doing: running on the Metal GPU or the CPU, memory used, load time, or why it is not running |
| **Health** | Since the server started (and at what time): questions answered of those asked, typical and slow response times over its last answers, and what became of the rest — time-outs, failures, not running, refused while paused or busy, and, beside a chosen model, those not asked because **Use as fallback** is off. *Paused after repeated failures* means the usual answers stand alone until it recovers |

Below that is one row per kind of decision, with its mode, a note on what its modes mean
(*Shadow by default: recorded beside … never used.*), where its labels come from, how many
of its questions wait for you in the HITL window (for an administrator at the machine, with
a button that opens the tab), its promotion gate (the measurement), its calibration, and the
last seven days' counts. A gate with no answers at all to compare reads *nothing to measure
yet*, not *not enough evidence yet*.

### Which machines can run it

| Requirement | |
| --- | --- |
| Platform | macOS (Apple silicon or Intel), Linux x64, Windows x64 or ARM64. Not Linux on ARM |
| Memory | At least 8 GB of the memory your operating system can **use**, rounded to the nearest whole gigabyte, so 7.5 GB or more passes. Most machines sold with 8 GB report 7.6 to 7.9 GB usable and qualify; one that keeps more for its built-in graphics (7.4 GB usable) does not, and the card then shows the usable figure |
| macOS | The version its runtime needs, which can be newer than C5's own minimum (macOS 14 against C5's 13.5 today) |
| Linux | A glibc and a `libstdc++` new enough for its runtime |
| Windows | The Microsoft Visual C++ 2015–2022 Redistributable. If it is missing, the first status line gives the address of the installer for your machine; install it, then restart C5 |

On a machine that falls short, the badge reads **Unsupported**, the first status line says
exactly what is missing, the switch cannot be turned on, and the model is never
downloaded.

On Apple silicon it uses the Metal GPU — unless a local model server (LM Studio,
llama.cpp, Ollama or Inferencer) is configured, in which case it uses the CPU so it does
not compete with the model you chose. Add or remove such a server while the classifier
runs, and C5 restarts the classifier on the new choice about two seconds later. Everywhere
else it uses up to eight CPU threads. A machine where it answers slowly (every Windows
machine starts that way until a test answer comes back within two seconds) uses it only
for decisions that do not wait on it. A slow test answer is timed again two and fifteen
minutes later, and a fast one clears the mark without a restart. On the CPU, or on a slow
machine, Step quality records one question in four (above).

### Read the Terms that cover it

Select **Terms** on the card. The dialog shows Section 14 of the Terms of Service, *Models
C5 downloads and runs on your machine*, word for word; this install's model with its size,
licence (Apache-2.0) and what is on this machine (for example *present and verified*, *a
link to the model, verified*, or *a file that is not the model (wrong size), so it is not
used*); and the model's notice. While the model is not here, on a machine that will not
download it, a line under the notice says so and why. From there you can open the **Full
Terms of Service** (<https://growther.si/t=models>) and the **Third-party notices** for
everything C5 is built from — the same notices as **About › Copyright & Legal** in the
sidebar's **Options** menu (`⋮`). While the classifier is on, it also offers an administrator
**Turn off the local classifier…** (**Turn off the built-in model…** while a model from your
providers is chosen). Nothing in the dialog asks you to accept anything.
Section 14 also covers a model from your providers, if you choose one.

### Turn the classifier off

1. Turn the **Built-in model** switch off, or select **Turn off the local classifier…** in
   the Terms dialog (**Turn off the built-in model…** while a model from your providers is
   chosen).
2. C5 asks first, because nobody chose to turn it on. The question says what off means
   and what is on the disk.
3. Choose **Turn off**, then **Save**. The model stays on the machine, so turning it back
   on costs no download.

An administrator can do this, on a paired phone or tablet too. If an organisation's policy keeps
the classifier on or off, the switch is disabled and the card says so — see
[Managed configuration](enterprise-policy.md#keep-the-local-classifier-on-or-off).

Once saved, turning it off also stops a download in progress. The part already downloaded
is kept, and turning it back on resumes from there.

### Delete the model

An administrator can delete the model to free its 812 MB:

- While it is on, choose **Turn off and delete the model** in the turn-off question
  (**Turn off and remove the link** when the model is a link). This happens at once,
  without **Save**: C5 turns it off first, stops it, and then deletes. The question offers
  this only when there is something of the model on this machine to delete (the model or a
  partial download).
- While it is off, choose **Delete the model (812 MB)** under **Model** on the card, or
  **Delete the partly downloaded model** if only part of it is there.
- If the file at the model's path is not the model (a copy that failed, or the wrong file),
  the **Model** line says so — *The file at the model's path is not the model (…), so C5 does
  not use it.* — and the buttons read **Delete the file (N MB)** and **Turn off and delete the
  file**. C5 never loads such a file; while the classifier is on and this machine downloads,
  the next verified download replaces it.

Deleting needs an administrator at the machine running C5; it is not offered on a device
paired through Remote Control. C5 removes the model, any partial download and its check
record, and says how much space was freed. If the model was placed by hand as a link to a
file elsewhere, the button reads **Remove the link to the model**: only the link goes, and
no space is freed.

The classifier stays off afterwards. Turning it back on downloads the model again only
on a machine that downloads models on its own; on an offline, opted-out or CI machine you
put it back yourself; on one short of disk, free some space, then restart C5 or turn the
classifier off and on, and C5 downloads it again (see **Turn it back on**, below).

If another C5 process is downloading the model at that moment (for example
`growther classifier pull` in a terminal), the model is not deleted, and the message
says so. (If you chose **Turn off and delete the model**, the classifier is still turned
off.) Wait for that download to finish, or stop it, and delete again.

### Turn it back on

Turn the switch on, then select **Save**. If the model is not here, C5 asks first and shows
the model, its size, its licence and its notice; only **Download and turn on** sets the
switch, and the download starts when you save. Where this
machine will not download it — the offline posture is on,
`GROWTHER_CLASSIFIER_NO_AUTO_DOWNLOAD=1` is set, it is a CI runner, there is not
enough free disk, or the model's path is a symbolic link (C5 never downloads over a link) —
the question says so, the button reads **Turn on**, and the card tells you how to get the
model instead: `growther classifier pull`, freeing space, placing the file by hand
([Where your data lives](data-location.md#downloaded-models)), or, for a link, making the
file it points to reachable, pointing it at the model, or removing it.

A model placed by hand while the classifier is on is picked up the next time
**Settings › Classifier** is opened, or at the next start. No restart is needed.

### Modes: what each kind of decision is allowed to do

| Kind of decision | Default | Modes offered here |
| --- | --- | --- |
| **Task categories** — which categories a new task belongs to | Shadow | Off, Shadow, Assisted, Authoritative |
| **Skill routing** — which skill domain a specialist's step draws on | Shadow | Off, Shadow |
| **Step quality** — how good a step's output is, on five levels | Shadow | Off, Shadow |
| **Tool-call safety** — whether a tool call is unsafe, beside the guardian's check | Shadow | Off, Shadow |
| **Alert triage** — whether a repeating error is noise to suppress. Muting or unmuting an alert in the Auto-Suppression Ledger counts as your answer, and your latest one stands | Shadow | Off, Shadow |

The defaults apply to a kind nobody has set. A mode someone chose — **Off** included — is
kept. An install updated from an earlier version may have saved kinds nobody chose at the
old defaults (Task categories in Shadow, the rest Off); C5 resets those once, at its first
start, when its audit log shows nobody chose them. See
[What it does at first](../tools/local-classifier.md#what-it-does-at-first).

**Skill routing** and **Alert triage** offer no more than **Shadow**, because how well the
classifier does there was never tested. For **Tool-call safety** it could not be measured: the
guardian's own verdicts, which it was compared with, contradicted themselves.

| Mode | What it means |
| --- | --- |
| **Off** | Never asked |
| **Shadow** | Asked after the fact; its answer is recorded and measured, never used |
| **Assisted** | The usual model answers as before; where it could not answer, the classifier's confident answer is used |
| **Authoritative** | Asked first; a confident answer is used and the usual model is not asked. Anything less confident goes to the usual model |

**Assisted** and **Authoritative** need the kind's promotion gate to pass first — the
measurement against your own labels, which includes **Telling cases apart**: whether the
classifier's answer actually changes when the right answer does — and a fitted calibration.
Until then they are shown but cannot be chosen (except by an administrator, below), with the
reason beside them. Calibration is fitted every night once there are enough labels, or at
once by an administrator's **Fit calibration now**, offered once the fit would find 200
labelled answers. Step quality and Skill routing are never fitted, so they never act. An
acting mode uses only answers calibrated the way its gate measured them. If the nightly
check finds the evidence no longer holds, C5 moves the kind back to **Shadow**. A kind an
administrator raised anyway is not moved back just because its gate still has not passed; it
is moved back only if the model or its calibration changes, or its calibration error
doubles.

An administrator can raise a kind on a gate that has not passed, after a warning
(**Raise anyway**), then **Save**. The kind then reads *Unvalidated: an administrator raised it on a
gate that had not passed*. This is not offered from a device paired through Remote
Control, and never without a fitted calibration. Lowering a mode never needs a gate.

The full guide — what it records, when it starts to act, choosing a model from your
providers, offline installs, log lines and troubleshooting — is
[Classifier](../tools/local-classifier.md). For the files on
disk and the network side, see
[Where your data lives](data-location.md#downloaded-models) and
[Network and egress](network.md#the-models-and-programs-c5-downloads).

## Access & user permissions (RBAC)

**Settings → Access** (headed **Security & Access Configuration**) is where administrators decide what standard (non-administrator) teammates may see and do in C5. Only an administrator at the machine running C5 can change these permissions. On a paired phone or tablet the switches and **Save** are greyed out, with _You can change these permissions only on the machine running C5._

Administrator accounts have full view, edit, and execution privileges across all pages, features, and system controls, at the machine running C5. Every administrator needs a sign-in method of their own: a passkey, a password or a PIN (any one), or your organisation's single sign-on or directory sign-in. An administrator account without one is refused every administrator action, and told to set one in their profile, until it does. A phone or tablet paired through Remote Control is refused the administrator-only settings and actions even when it is signed in as an administrator; **Restart** and **Quit** have a row of their own (see the grid below). Some settings stay with administrators whatever this grid says, because each takes a prompt away from every agent; see [Settings only an administrator can change](/c5/security/permissions#settings-only-an-administrator-can-change).

### The killswitch

At the top of the tab is the **Killswitch**. It locks down the **OpenClaw gateway**:

- it disables every messaging channel set up there;
- it turns off delegation between agents, and the gateway's restart and native commands;
- it cuts the agents' tools to the smallest set, and takes away the model they use.

Click **ACTIVATE**, then **Activate Lockdown**. The banner then shows **● LOCKED DOWN**. C5 keeps a copy of the settings first, and **DEACTIVATE** puts them all back.

> **Warning**
> The killswitch does not stop agents that work without OpenClaw: those on cloud or local models, on Hermes Agent or PicoClaw, and your schedules. To hold new task steps, use **Master Pause** in the **Productivity** header; see [Pausing everything](/c5/using-c5/productivity#pausing-everything).

It needs OpenClaw's configuration to be on this computer. Without it you see _The killswitch did not engage, so nothing is locked down._ If a warning names another problem in OpenClaw's configuration, the gateway may not take the change: stop the gateway itself. An administrator can use the killswitch, and so can a teammate with **Edit** on **System Killswitch Execution**. A teammate cannot open Settings; for them the **KILL SWITCH** button is in the security panel of the **Overview** page and on the **Security** page. While the lockdown is on, the grid and the gateway restrictions below cannot be changed.

### The RBAC grid

**Role-Based Access Control** has two switches for each feature:

- **User View**: whether teammates can see the page, tab or button.
- **User Edit**: whether they can change things there. Off, the page is read-only.

A line below the grid sums it up in words: _Members can use: …. They can change: …._

**What a teammate can do to begin with.** They can use and change **Productivity**, **Schedules**, **Chat**, **Library** with all its tabs, **Tags** and **Voice**, and they can see **Overview**. Everything else is off until you turn it on.

**How the switches go together:**

- Turning **User View** off also turns **User Edit** off. Turn it on again before you save, and the row gets its editing back.
- Turning **User Edit** on also turns **User View** on.
- The three master rows, **Library**, **Ops** and **Labs**, set the rows under them to the same value. You can then change a single row under them. While a master is off, the rows under it give nothing.

The switches hold everywhere, not only on the screen. A page that is off for a teammate is closed to requests from their account, and live updates and chat commands follow the same switches. This holds from v374 on. In v372 and earlier, some rows only hide or disable what is on the screen, and the information icon beside such a row says so: do not count on those rows to keep something secret until you have [updated](/c5/getting-started/updating#updating-to-v374). In a chat, an agent does not open or change Library entries for a teammate whose tab is off. An agent that works on a task is different: it reads what the task needs, and its result is on the task's page.

Some information appears on more than one page. A task, for example, also opens on **Overview**, **Chat**, **Schedules**, **Library** and **Labs**, so it stays readable for a teammate who has one of those pages. Without a page, its agents, people and workspaces are still shown by name where another page needs the name.

#### 1. Feature locks (left column)

| Feature | User View | User Edit | What it does |
| --- | :---: | :---: | --- |
| **Chat Pipeline Runner** | Toggle | Toggle | Edit lets a teammate start and stop agent work on the Chat page and from the task board. |
| **Kanban Deleted Column** | Toggle | Toggle | View shows the trash icon and the **Deleted** column. Without it, a deleted task cannot be opened, nor its run, its notes or its files. Edit restores a card from that column. |
| **Orchestration Master Pause Button** | — | Toggle | Lets a standard user use **Master Pause**, the pause button in the **Productivity** header, which pauses or resumes all AI orchestration, for everyone. It needs no other setting permission. Without it the button is greyed out. See [Pausing everything](/c5/using-c5/productivity#pausing-everything). |
| **Sidebar: HITL Button & Modal** | Toggle | Toggle | View opens the HITL (clipboard) window and its lists; off, the sidebar's button does nothing. Edit approves or rejects a paused task, answers changes to C5's data that wait for approval on the teammate's own work, and runs the Retrospective Loop. It is also needed for **Retry Rework**, **Allow Overage & Continue** and **Cancel run** on a task, for **Mute Noise**, **Unmute** and the cluster merges in **Ops › Errors**, and for the Retrospective Loop's own settings. Off, the window opens read-only. The **Rules** and **Training** decisions are an administrator's, at the machine, and **Variants** follows the **Variants** row below. See [Human review (HITL)](/c5/using-c5/hitl#who-can-use-it). |
| **Sidebar: Notifications Button & List** | Toggle | Toggle | View shows the bell and its list, and lets a teammate mark a notice as read. Edit lets them acknowledge, lock, pin, review and delete notices. |
| **Sidebar: Remote Control Button** | Toggle | Disabled | Shows the **Remote Control** button in the sidebar `⋮` menu to standard users. Kept in step with the **Non-admin accounts** switch in **Settings → Remote Control**. Administrators always see it. |
| **Sidebar: Restart, Quit, Start C5** | Toggle | Disabled | Whether standard users can restart, quit and start C5, from the sidebar `⋮` menu and the screens shown while C5 is offline. |
| ↳ *Remote Control: Restart, Quit* | Toggle | Disabled | Whether **Restart** and **Quit** are offered on a paired phone or tablet. There an administrator needs this row too. A standard user needs this row and the row above it. |
| **System Killswitch Execution** | Toggle | Toggle | View shows the killswitch on the **Overview** and **Security** pages; Edit lets a teammate use it. It locks down OpenClaw only. See [The killswitch](#the-killswitch). |
| **Teammate Profiles & Roles** | Toggle | Disabled | View shows a person their own autonomy limit and workspace in their profile, as text. Other people are shown by name and picture. Only an administrator, at the machine running C5, can change roles, autonomy limits and workspaces. |
| **Tool Activity Button & List** | Toggle | Toggle | View shows the Tool Activity button and its list; Edit lets a standard user acknowledge and delete the items in it. Approving or denying a tool request, and remembering that choice, is for administrators only. A chat or a task that waits for an approval says so even without this row; see [When an agent asks](/c5/security/permissions#when-an-agent-asks). |

> **User self-help: Missing Restart, Quit, or Start buttons**
> If you are a standard user and do not see the **Restart C5**, **Quit C5**, or **Start C5** buttons in your sidebar menu (`⋮`), or the **Start C5** button on connection error screens, your administrator has kept **Sidebar: Restart, Quit, Start C5** in its default **Off** position.
>
> When an administrator turns it on, the buttons appear within about a minute.

#### 2. Page locks (middle column)

| Section | User View | User Edit | Behavior when Edit is Off |
| --- | :---: | :---: | --- |
| **Overview** | Toggle | Disabled | View-only dashboard. Its panels about Analytics, Monitor and the chat pipeline follow the rows of those pages. |
| **Productivity** | Toggle | Toggle | Kanban is read-only; hides *New Task* button and task edit menus. |
| **Schedules** | Toggle | Toggle | Hides *New Schedule* button and disables schedule modifications. |
| **Chat** | Toggle | Toggle | Disables agent orchestration and task-creation slash commands. |
| **Voice** | — | Toggle | The account cannot use speech at all: the microphone, reading replies aloud, audio attachments and voice notes. On for everyone by default. See [Who can use voice](/c5/using-c5/voice#who-can-use-voice). |
| **Library Page Master** | Toggle | Toggle | Master switch over the rows below. |
| ↳ *Projects* | Toggle | Toggle | Read-only; disables locking, archiving, deleting, and regeneration. |
| ↳ *Deliverables* | Toggle | Toggle | Read-only deliverables view. |
| ↳ *Documents* | Toggle | Toggle | Read-only documents view. |
| ↳ *Notes* | Toggle | Toggle | Read-only notes view. |
| ↳ *Attachments* | Toggle | Toggle | Disables file uploading, editing fields, and deletion. |
| ↳ *Output* | Toggle | Disabled | The tab lists a folder on the computer that runs C5, so only administrators see what is in it. |
| **Ops Page Master** | Toggle | Toggle | Master switch over the rows below. |
| ↳ *Memory* | Toggle | Toggle | Read-only memory; disables *New Entry*. |
| ↳ *Goals* | Toggle | Toggle | Read-only goals; disables *New Goal*. |
| ↳ *CRM Tracker* | Toggle | Toggle | Read-only CRM; disables *New Contact*. |

These locks decide which pages a teammate can open and change, not whose work they see
there. In the Library a teammate sees only their own projects, deliverables, documents,
notes and files, and the task board and runs are narrowed the same way; something nobody
owns is an administrator's. An administrator sees everything in their own workspace, and in
the Library can look at every workspace at once, read-only, with **All workspaces**. Only
an administrator could widen what teammates see, and it has no switch in Settings. See
[Whose work you see](/c5/using-c5/library#whose-work-you-see).

#### 3. Page locks & hierarchy (right column)

| Section | User View | User Edit | Notes |
| --- | :---: | :---: | --- |
| **Labs Page Master** | Toggle | Toggle | Master switch over Variants, Skills, and Recipes. |
| ↳ *Variants* | Toggle | Toggle | Edit off disables agent variant evolution. This row, together with **Labs Page Master**, also decides the HITL window's **Variants** tab: **View** on both lists the proposed variants there, and **Edit** on both approves or rejects them, whatever the HITL row says. |
| ↳ *Skills* | Toggle | Toggle | Edit off hides *Add Skill*, *Save*, and skill management menus. Edit also gives a skill to an agent. |
| ↳ *Recipes* | Toggle | Toggle | Edit, together with **Edit** on **Labs Page Master**, lets a teammate delete a recipe. |
| **Analytics** | Toggle | Disabled | View opens the Analytics page and shows the figures in the sidebar and above the chat. |
| **Security** | Toggle | Toggle | View opens the Security page. Edit lets a teammate withdraw a saved **Always Allow** there; allowing a tool, and removing a denial, stay with administrators. The killswitch there follows **System Killswitch Execution**. |
| **Monitor** | Toggle | Disabled | View opens the Monitor page. Only an administrator, at the machine running C5, can retry, stop or delete queued jobs. |
| **Tags** | Toggle | Toggle | Create, edit, archive, and delete system-wide tags. |
| **Fleet: Agent Configurations** | Toggle | Disabled | Only administrators can change the agents. Without View, an agent is shown by name, picture and what it is doing now. |
| **Fleet: Autonomy Policies** | Toggle | Toggle | Edit covers the work type thresholds, the agent overrides and the escalations, raising or swapping the agent of a held step included. Without View, the Autonomy Matrix is not offered when an agent is opened on the Fleet page. |
| **Context** | Toggle | Disabled | Only administrators can change it. |
| **Workspaces** | Toggle | Disabled | Only administrators can change them. Without View, a workspace is shown by name only. |
| **Settings** | Disabled | Disabled | Only administrators can open it. |

**Edit** on **Security** counts for every teammate, so check that you mean it before you turn it on. After a teammate withdraws an answer, the agent has to ask again, unless another allowed answer or a switch in Settings still covers the call. See [Permissions](/c5/security/permissions#when-an-agent-asks).

### Hierarchical cascading

The master locks for **Library**, **Ops**, and **Labs** simplify management:
- Turning a master **View** toggle off hides all nested sub-tabs for standard users.
- Turning a master **Edit** toggle off makes all nested sub-tabs read-only.
- You can still turn single child tabs on or off while the parent is on.

### When a teammate cannot see or do something

They see a message that the permission is missing, or the button is not there. In a chat, the agent says which page is off.

1. Open **Settings › Access** and find the row of the page they were on.
2. Turn on **User View** to let them see it, or **User Edit** to let them change it. For the pages under **Library**, **Ops** and **Labs**, the master row has to be on as well.
3. Click **Save**.

If a teammate no longer sees the figures above the chat, turn on **User View** on **Analytics**.

### OpenClaw gateway restrictions

Below the grid, **OpenClaw Gateway Restrictions** changes OpenClaw's own configuration. It is shown only while OpenClaw is turned on, and only an administrator at the machine running C5 can see and change it.

| Control | What it does | Choices | Default |
| --- | --- | --- | --- |
| **Agent-to-agent delegation** | Whether an agent may give work to other agents | On, off | On |
| **Tools profile** | Which of OpenClaw's tools agents can use | **minimal**, **messaging**, **coding**, **full** | full |
| **Native commands** | Whether the gateway adds its commands to the chat app's own command menu | **off**, **auto**, **on** | auto |
| **Allow restart command** | Whether the `/restart` command works | On, off | On |
| **Sandbox mode** | Which sessions run in a sealed-off container (Docker): none, all but the main one, or all | **off**, **non-main**, **all** | off |
| **Workspace access** | What the sandbox sees of the agent's folder: nothing, read-only, or read and write | **none**, **ro**, **rw** | none |
| **Sandbox scope** | One container for each session, for each agent, or one for all | **session**, **agent**, **shared** | agent |
| **Allow elevated exec** | Whether people allowed to may run commands outside the sandbox | On, off | On |
| **Patch: workspace-only** | Keeps file patches inside the agent's folder. On is recommended | On, off | Off |
| **mDNS / Bonjour mode** | Whether the gateway announces itself on your local network | **off**, **minimal**, **full** | minimal |

Whatever these say, C5 keeps OpenClaw's own shell, web and other network tools off for
every agent by default, and agents use C5's tools instead (see [Integrations](#integrations)).
What those may do is set in [Tools](#tools), [Guardrails](/c5/security/guardrails) and
[Network and egress](/c5/configuration/network).

**Channels.** Each messaging channel you have set up in OpenClaw has a block of its own:

- **Channel enabled** turns it on or off.
- **DM policy** decides who can message your agents directly. **disabled**: nobody. **pairing**: a new person first gets a one-time code. **allowlist**: only the people in the **DM allowlist**, which must name at least one. **open**: anyone. C5 asks before you choose **open**, because it lets anyone who finds the bot message your agents.
- **Group policy** does the same for group chats: **disabled**, **allowlist** or **open**. The **Group allowlist** names who may use the bot there.

An ID marked in amber may have wrong last digits. Remove it and add it again: until then the gateway does not load its configuration, and C5 refuses to save it.

### Always on

Two cards at the bottom have no switches. **Retrospective Loop Audit Trail** says that detailed
logging is always on. **SOC 2 Compliance Controls** lists the protections C5 always applies, such as
a limit on sign-in attempts, a session that ends after 12 hours, and a password of at least 14
characters. It is a list of controls, not an audit report.

### Saving and synchronization

Click **Save** in the tab's header. C5 stores only the switches you changed, so a change another
administrator made in the meantime stays. If your administrator account has no sign-in method of
its own, C5 says so when you save, and stores nothing until you have set a PIN, a password or a
passkey in your profile.

In a page a teammate has open, a permission you give or take away shows within about a minute,
without a reload. The server uses it at once.

For controls that must work while C5 is offline, such as **Sidebar: Restart, Quit, Start C5**, the
browser keeps a copy of the permission. That way the offline screens know whether to show the
**Start C5** button even when C5 cannot be reached.

## Enterprise

**Settings › Enterprise** is for an organisation that manages C5 centrally. The other pages explain
its parts:

| Part | What it is for |
| --- | --- |
| **Policy** | Settings your organisation decides, delivered to each computer. See [Managed configuration](/c5/configuration/enterprise-policy) |
| **Identity and sign-in**, **Provisioning** | Signing in with your organisation's accounts, and keeping accounts in step with a directory. See [Sign in with your organisation](/c5/security/identity) |
| **Secrets custody** | Where keys and passwords are kept. See [Secrets and keys](/c5/security/secrets-and-keys) |
| **Audit shipping** | Sending the audit trail to another system, how long it is kept, and the legal hold. See [Audit shipping](/c5/security/audit-shipping) |
| **Enterprise storage** | A second copy of each backup, and the network folders C5 may write backups to. See [Backups and network storage](/c5/configuration/data-location#backups-and-network-storage) |
| **Network** | The egress posture, the proxy and the certificates. See [Network and egress](/c5/configuration/network) |
| **Access from other machines** | Reaching C5 by a name of your organisation, and what happens to passkeys then. See [Reaching C5 by a corporate name](/c5/security/corporate-name) |

### Workspace for new people

**Workspace for new people**, under **Identity and sign-in**, is the
[workspace](/c5/configuration/workspaces) a person joins when single sign-on, a directory or SCIM
creates their account. They see its tasks and chats. It is the **Default** workspace until you choose
another. People who already have an account stay where they are.

The choice is saved at once, without **Save**. Only the owner of this C5, an administrator of the
**Default** workspace, can change it, at the machine running C5; anybody else sees it greyed out, with
the reason. If the chosen workspace is deleted later, nobody new gets an account until the owner chooses
another one, and the field says so. Each change is in the audit trail.

## Starting, restarting and quitting C5

**Settings → System** carries the controls that act on the server,
and the same options sit at the bottom of the sidebar **Options** menu (the `⋮`
button) so you can reach them without leaving what you are doing. Both Restart
and Quit ask you to confirm first — they act on the server everyone on this
machine is using.

> **Note on permissions**
> For standard (non-admin) team members, the visibility of Restart, Quit, and Start buttons is controlled by the **Sidebar: Restart, Quit, Start C5** toggle under [Settings → Access](#access-user-permissions-rbac). By default, this is turned off to prevent accidental server shutdowns.

| Control | What happens |
| --- | --- |
| **Restart C5** | C5 finishes its writes, closes its databases and starts fresh. Your browser tab reconnects on its own; you do not need to reload it. |
| **Quit C5** | C5 shuts down cleanly and stays down. |
| **Start C5** | When C5 is offline, launches C5 on your computer and reconnects this tab. |

**Work under way when C5 stops is picked up at the next start.** Once a restart or quit
begins, C5 starts no new model call and retries none. A task step a model was working on is
left for the next start: it is not marked failed, not counted as one of its tries, and not
marked done, and the next start runs it again. A tool call the guardian was checking at that
moment is refused, to be safe, but is not listed in **Guardian blocks**: the step that asked
runs again at the next start, and that check is the one that counts.

Two switches on the same tab, under **Startup & Reliability**, are often confused:

- **Start when I sign in** registers C5 with your operating system, so it is
  already running the next time you log in.
- **Keep Growther running** starts C5 again when it stops unexpectedly. An
  intentional quit — this button, `Ctrl+C`, or `growther stop` — is respected
  and stays stopped. If it resurrected an explicit quit, you could never stop
  C5 at all.

A change to either applies the next time you sign in to your computer. Where your system does not
offer **Keep Growther running**, it says so.

### What you share

**Share Improvements**, on the same tab, exchanges what C5 has learned with other installations through
[Mothership](/c5/mothership/privacy). It needs a licence that includes Mothership, and is then on until
somebody turns it off. While it is on, C5 sends:

- the instructions and review rules that work well here;
- evaluations a person has confirmed as wrong, with their correction;
- the names and technical details of the models you use;
- scores.

It downloads what works well elsewhere. A text with a key, an email address, a home folder path or an
IP address in it is not sent, but C5 cannot recognise names or what a text is about. If you do not want
that, turn the switch off and confirm; it takes effect at once, and C5 then neither sends nor downloads
improvements. What else the connection sends is in [Privacy](/c5/mothership/privacy).

If C5 cannot read the switch, it sends nothing, and the tab says so: _C5 cannot read whether the
Mothership connection is on, so it sends nothing for now._ The tab asks again by itself.

### Crash reports

**Crash Reports**, on the same tab, decides what C5 does when it, or its page in your browser, breaks:

| Choice | What it does |
| --- | --- |
| **Ask each time** | C5 offers a report. You see all of it, and nothing is sent until you press **Send** |
| **Send without asking** | C5 sends each crash by itself, at most once a day for the same crash, without a note and without log lines |
| **Off** | C5 never offers or sends a report. Errors stay in C5's own log |

It starts at **Ask each time**, or at **Off** where error reporting was already switched off. The choice
takes effect at once, and only an administrator at the machine running C5 can make it. Your
organisation's policy can lock it; it then shows **Managed**. A report goes to Growther support. C5 takes out the passwords, keys, names and addresses it recognises, but an error
message can still quote something it does not recognise, so read a report before you send it. While C5 is
set to work offline, it never offers or sends one.

**Open crash reports** on the tab leads to the reports that were not sent, are on their way or have an
answer; so does **Help › Crash reports** in the sidebar's **Options** menu (`⋮`). What is in a report,
and what happens after you send one, is in [Crash reports](/c5/troubleshooting/crash-reports).

### When C5 is not running

When the server is stopped or offline, the interface adjusts automatically:

- In **Settings → System**, **Restart** is disabled, and the Quit panel transforms into a green **Start C5** panel.
- In the sidebar **Options** menu (`⋮`), **Restart** and **Quit** are replaced by a centered green **Start C5** button.
- On the offline fallback page and connection error modal, an emerald **Start C5** button appears below the details view.

Clicking **Start C5** invokes your computer's built-in `growther://start` protocol link to launch C5 (or wake its background service). While it starts, the button shows a spinning indicator with **Starting…**. Once C5 is running, your tab reconnects on its own within a few seconds and the online controls return.

You can also start C5 at any time from the "Growther.si C5" desktop shortcut, or by running `growther start` in a terminal.

## Saving changes

Most changes are stored when you click the tab's **Save** button, and apply to new work right away.
Work already running finishes under the settings it started with, so nothing shifts mid-task.

**Save** stores only what you changed. Then C5 says what became of it:

| Message | What it means |
| --- | --- |
| _Not saved: …. A policy or C5's own configuration decides this._ | Your organisation's policy sets the named settings. Your other changes were saved |
| _… can be changed only by an administrator with a sign-in credential._ | The setting before it needs an administrator who has a passkey, a password or a PIN. Open your profile, set one and save again |
| _Saved, but not in use: the environment C5 was started with sets …_ | C5 was started with another value for the named settings, and that one wins. Remove it there and restart C5 |

If you leave a tab with unsaved changes, C5 asks whether to **Save** or **Discard** them, and stays
on the tab if something could not be saved. It asks about a small form with a button of its own too,
like a half-filled extension, a key or a model price. **Save** in that question then stores or adds
it, or says what is missing. It does not do two things for you: wire or change the address of a GitHub
backup, and lower the protection under **After untrusted content**. The browser also asks before you close or reload the
page, except in Safari on an iPhone or iPad. If C5 is updated while you have unsaved changes, it
tells you: save or discard them, and the page reloads.

These take effect as soon as you use them, with no **Save**:

- **General**: the ROI trackers' switches, and **Always reduce motion in this browser**.
- **Extensions**: turning an extension on or off, its **OS sandbox**, a database connection, and the
  **After untrusted content** card, which has a button of its own.
- **Budget**: the **Model prices** card.
- **Tools**: the task-owner links, and the choices in the **Egress gateway** and **Command network
  confinement** cards. The gateway's two lists each have a **Save** of their own.
- **Autonomy**: the work type thresholds, the agent overrides and the escalations.
- **Classifier**: choosing, testing, removing or deleting a model.
- **Enterprise**: **Workspace for new people**. The other parts of the tab have buttons of their own.
- **Communications**: adding, removing or turning on a platform.
- **Remote Control**: pairing and disconnecting a device.
- **Storage**: the **Configuration & Data** card.
- **System**: everything on the tab.
- **Integrations**: turning a coordinator on or off, storing or removing LM Studio's token, and
  removing a key stored in C5's database.

The **After untrusted content** choice is checked each time an agent uses a tool, so it
reaches work already running too. See [Tools](#tools) and [Extensions](#extensions).

**The information icons.** The small icon beside a control explains it. Point at it, tap it, or
reach it with the Tab key; Escape hides the text again.

## If you break something

Settings are just values you can change back. Note what you changed, set it to what it
was, and save.

If you are not sure what you changed, the **Audit** view in [Ops](/c5/using-c5/ops) covers
some of it. These changes are recorded there, with a timestamp:

- any of the [settings only an administrator can change](/c5/security/permissions#settings-only-an-administrator-can-change),
  such as access permissions, folders, backups, the **Notification Email** and Remote Control's
  switches;
- what tools an agent may use, the guardrails, search providers and integrations;
- a stored key, token or password (that it changed, not its value);
- the **Hard Budget Cap**, its period and what happens when it is reached;
- the **Maximum price for a request**, each price under **Model prices**, **Automatic Overage
  Approval** and **Sparring Mode**'s limit.

An ordinary **Save** on other settings, such as a sound or a learning threshold, is not recorded
there, and neither is the killswitch — so when a setting matters, note what it was before you
change it.

If C5 will not start at all after a change, see
[Common issues](/c5/troubleshooting/common-issues).

## Where to go next

- [Config files](/c5/configuration/config-files) — how C5 manages `c5.yaml` on disk.
- [Model providers](/c5/configuration/model-providers) — connect cloud and local models.
- [Guardrails](/c5/security/guardrails) — safety limits and network allowlists.

