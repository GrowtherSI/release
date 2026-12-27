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
| **General**       | Basic behavior and appearance, and how tasks are run.         |
| **Tools**         | Which tools agents may use, and the limits on them. Only an administrator can change it. |
| **Extensions**    | MCP servers, web search, which tools agents may run without asking, and what changes once work has read untrusted content. |
| **Guardrails**    | Hard limits agents cannot cross.                              |
| **Autonomy**      | How much your agents may do without asking you.               |
| **Budget**        | Spending caps and warnings.                                   |
| **Learning**      | How much C5 adapts from your usage.                           |
| **Classifier**    | The small model that answers C5's routine questions (its built-in model is on by default). |
| **Alerts**        | When and how C5 tells you something happened.                 |
| **Voice**         | Speech-to-text and text-to-speech providers, including the built-in ones. |
| **Communications**| How C5 reaches you — email and other channels.                |
| **Access**        | Who can use this C5, UI feature & page locks (RBAC), and gateway restrictions. |
| **Remote Control**| Reaching this C5 from a phone or another computer, and the paired devices. |
| **Enterprise**    | Managed policy, directory sign-in, secrets custody, audit shipping, storage. |
| **Locations**     | The folders agents work in, your code folders, and the folders memory search reads. |
| **Storage**       | Your data, its encryption, and export.                        |
| **System**        | Ports, paths, and how C5 runs on this machine.                |
| **Integrations**  | Model providers, agent gateways and GitHub backups, and their keys. |
| **Config**        | One tab for each gateway or model provider you turn on, with that provider's icon. Hover it to read its name, such as _OpenClaw Config_. |

The tabs appear in this order. The **Config** tabs come last, and only for providers that
are turned on in **Integrations**; see
[Config tabs and optimizers](/c5/configuration/model-providers#config-tabs-and-optimizers).

## The ones worth setting early

### Integrations

You have to set this up before anything works. Add at least one model and its key. See
[Model providers](/c5/configuration/model-providers).

A gateway's **Host** and **Port** on the **OpenClaw**, **Hermes Agent** and **PicoClaw**
cards can also be set in `c5.yaml` or the environment (`OPENCLAW_GATEWAY_URL`,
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

**Settings › General** opens with a card of three controls for how much the screen moves.
They save with the tab's **Save** button.

| Control | What it does |
| --- | --- |
| **Reduce Motion** | For comfort, and for slower machines. On, it turns off the 3D animations and the charts' entrance animations, switches the Sidebar and Chat metrics carousels to **Fade**, and slows the indicators that wait for data. **Off** by default |
| **3D Animations** | The sign-in screen's flock, the chat particles, the Tags page's planets and the Dashboard's Memory Vectors. Turn it off to spare the graphics card. While **Reduce Motion** is on, it is off and greyed out |
| **Carousel Transition** | How the Sidebar and Chat metrics carousels move from one metric to the next: **None** (the metric disappears for half a second, then the next one appears), **Fade**, or **Slide**, the default. **Slide** cannot be chosen while **Reduce Motion** is on |

Turn **Reduce Motion** off again and the carousel goes back to the transition you had
before.

### General: the Tasks panel

Under that card, above **Schedules**, is the **Tasks** panel: how orchestration works a
task. It saves with the tab's **Save** button.

The switches, in order:

| Control | What it does |
| --- | --- |
| **Create Sub-Tasks** | Whether orchestration may split a task into sub-tasks that wait for your approval. **Off** by default (_Off — tasks never split_); on, it reads _On — sub-tasks await approval_. See [Sub-tasks](/c5/using-c5/productivity#sub-tasks) |
| **LLM Preemption** | Whether a chat request may stop long-running background work to free a slot on your hardware, instead of running on top of it |
| **Human-in-the-Loop (HITL)** | **Require approval for DB writes**: agents ask a person before they write to the database |
| **Execution Observability** | **Enable Global Telemetry Broadcast**: streams agents' live reasoning to the screen. Turning it off saves bandwidth with many agents running |

And the limits under them:

| Control | What it does |
| --- | --- |
| **Automated Review Threshold** | The lowest score, from 50% to 100%, that passes C5's automated review of a task. Lower scores send the work back for rework. It only applies to tasks with **Automated Review** on |
| **No-Progress Rework Limit** | How many reworks in a row may come back unchanged, with the same review, before C5 stops trying (1–10; 2 is recommended) |
| **Task Max Rework Attempts** | How many rework rounds a task may go through before C5 moves it on (1–50; 3–15 is recommended) |
| **Telemetry Retention** | How long agents' detailed reasoning logs are kept: 1, 3, 7, 14 or 30 days |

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

### General: how many agents run at once

Further down **Settings › General**, under **Adaptive Parallel Agents**, two sliders say
how many task steps may run at the same time:

- **Concurrent Agents** counts steps served by local models and by gateways (OpenClaw,
  Hermes Agent, PicoClaw). This is the allowance every C5 has.
- **Cloud Concurrent Agents** counts steps served by paid providers. It only takes effect
  while a paid provider is **first** in **Task Priority** (**Settings › Integrations ›
  Coordinator Priority**); while a paid provider is merely connected, it limits C5's cloud
  requests but adds no running agents, and the card says so. With a paid provider first,
  both allowances add up: **1** local and **2** cloud lets three steps run at once.

Each slider has a **Manual** switch. Off, C5 raises and lowers the number itself, backing
off when a provider slows down or returns errors and probing up again when it recovers;
the slider then shows the live value. On, your number is the fixed ceiling. Setting the
cloud allowance to zero stops it adding agents, but does not stop C5 using the paid
provider for the steps it is first for.

Until you save a number (or C5 has measured your machine once a model provider is set
up), **Concurrent Agents** shows **1**, the number C5 really runs. Saving another tab does
not write a value you never chose.

The **LLM Queue** badge on [Productivity](/c5/using-c5/productivity#the-llm-queue-badge)
shows both allowances in use, each behind a server or cloud icon.

A queued card's tooltip shows its real place in line: **Next in line.** or **Number 3 in
line.**

### Budget

Set a spending limit on your first day. It is the cheapest mistake-insurance available.
The Budget tab is also where you track progress toward self-improvement milestones like
the Retrospective Loop (50 tasks) and Reward Model Promotion (100 tasks).
See [Budgets & costs](/c5/using-c5/ops).

Its **Retrospective Loop** switch, like the loop's schedule and token cap on the **Learning**
tab, needs **Edit** on **Sidebar: HITL Button & Modal** in **Settings › Access**; without it
the switch is greyed out with _Needs the HITL edit permission (Settings › Access)._

### Autonomy

Decide how much your agents may do on their own. Start cautious. As you learn what C5
does well, loosen it.

Under **Global Rules**, **State Machine HITL Decay** is **Off** by default: a recipe step
that waits for a person's approval asks every time. On, a step that people have approved
as many times in a row as the **State Machine HITL Decay Threshold** (5 by default) stops
asking, for every later run, whatever its input. Only an administrator, at the machine
running C5, can change either; anyone else sees them greyed out, with _Only an
administrator can change the HITL decay threshold._

See [Permissions](/c5/security/permissions).

### Tools

**Settings › Tools** is for administrators. For anyone else every setting on it is greyed out (the read-only list of
rate-limited agents at the foot of the tab is not), with
_Only an administrator can change tool settings._ under the heading, and the
administrator-only cards named below are hidden. Two things on it are worth setting early:

- **Authorize-Use Timeout**, in the **Tool Use** panel: how long, in seconds, a request for
  your approval waits (120 by default). When it passes, the task's run pauses and the task
  waits in **To do** until someone answers; an answer given later still counts, even after
  C5 restarts. A request in chat that nobody answers is not run, and the agent is told it
  timed out rather than that you refused it. Scheduled requests, and
  Hermes Agent and PicoClaw using C5's tools, never wait: an action that needs approval is
  refused at once, with a notification saying what to grant.
- **Who owns tasks that arrive from outside.** Every task belongs to a person, and
  C5 does not create one it cannot give an owner. A `/c5 task` sent by an outside chat
  participant belongs to the C5 account linked to them on the **Chat interceptor account
  links** card; a participant with no link cannot create tasks. A task Hermes Agent or
  PicoClaw creates through C5's tools belongs to the person chosen under **Who owns the
  tasks it creates**, below **Serve C5's tools to Hermes and PicoClaw (MCP)** on the
  **Egress gateway** card. It reads **Nobody (refuse task requests)** until someone is
  chosen. The owner saves as soon as you choose it, and a participant's link as soon as you
  press **Link** (or **Remove**), without **Save**.

Every switch on the tab — the root terminal, the workspace boundary, diff-only edits, the
System Control defaults, tool escalation — shows what C5 actually enforces, including a
setting saved long ago in another form (such as "TRUE" or "yes"), and saving another tool
setting never writes a different value back.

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

**Settings › Extensions** lists your MCP servers (extensions). Only an administrator can add
one, turn one on or off, or remove one. A new extension is installed **paused**: C5 saves it
but does not start it, and its row says _Paused. A new extension does not start until an
administrator turns it on._ Installing one again with a different command, arguments or keys
pauses it again. An administrator can also choose each extension's **OS sandbox**: **Not
sandboxed** (the default), **Sandboxed** (it cannot read C5's settings or your saved
credentials, and writes only to its own folder) or **Sandboxed, offline** (no network
either). Many extensions that read your files will not work sandboxed, and one that cannot
be sandboxed on this machine is not started at all. These controls act at once, without
**Save**. See [MCP servers](/c5/tools/mcp-servers).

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
  held in a chat for a click, each with a link to its task and the rule in plain words; an
  action that needed a person in scheduled work, where nobody could answer, is one
  **Refused** entry. The addresses, search words and other details of a call are never
  shown. When the record is too long to search in full, it says older escalations may be
  missing rather than that there are none. Both lists show the workspace you are working
  in, plus the actions that belong to no workspace — those C5's tools ran for Hermes Agent
  or PicoClaw.

**Master Tool Authorizations**, on the same tab, sums this up in one line: after work reads
untrusted content, **On** and **Always** no longer cover changes outside the task, extension
writes or task changes, and shell commands run only offline after a Guardian check.

### Guardrails

Set boundaries on what your agents may do, where they can connect on the web, and what data
is redacted or blocked before it leaves your computer. Only an administrator can change them.

Under **Web Content**, the **Quarantined reader for web pages** is on by default: an agent
that reads a web page gets a summary written by a separate model with no tools, not the page
itself, for one extra model call per page. While it is on, an agent that asks for a page's
own text or its list of links needs a person's approval every time: you are asked in chat, a
task waits for your answer, and scheduled work gets the summary instead of a page's or
document's text, and is refused a page's list of links. A document an agent downloads
always comes back as a summary, whatever this switch says. If an administrator turns it
off, it stays off.
See [Guardrails](/c5/security/guardrails).

### Locations

**Settings › Locations** tells C5 which folders on this computer it works with:

| Card | What it is for |
| --- | --- |
| **Agent Working Folder** | Where agents read, write and share their work. Each task gets one folder in it, named after the task and the start of its id, such as `Fix-The-Login-1a2b3c4d` |
| **System Application Directory** | Where C5 keeps its own databases, keys, configuration and logs. It is only shown here; it changes under **Settings › Storage** (see [Where your data lives](/c5/configuration/data-location)) |
| **Development Folder** | Your code folders. Coding work puts its source here |
| **QMD Data Folders** | Folders of your own documents that agents can search |

**Who can change them.** Only an administrator can change the **Agent Working Folder**, the
**Development Folder** list and the **QMD Data Folders** list, and only at the machine running
C5. Other people who can open Settings see the folders but cannot edit them (_Only an
administrator can change this: agents can read what is in it._), and a paired phone or tablet is
refused, an administrator's included. The same goes for the **Images and scans** switches. Each
change is recorded in the audit log.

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
folder it is in instead._ A folder listed twice, or one saved earlier that C5 does
not allow, is left out, and the card says how many it uses. When C5 keeps the code in the task's
folder instead, and how to change that, is in [Where a task's code
goes](/c5/using-c5/productivity#where-a-tasks-code-goes).

**QMD Data Folders.** C5 imports the text files in these folders, the text of PDF, Word, Excel and
PowerPoint files, and the text in images and scans, and re-scans them four times a day unless you
choose otherwise under **Auto Sync**. Every task then searches them; you can turn this off for a
task. If a relevant document is found, the task counts as having read untrusted content, so it
asks for approval more often. Most files named like passwords or keys are skipped, and so are
pictures that show one, but a password inside an ordinary note is not detected and one in a picture
can be missed, so do not list folders that hold any. The card shows what
the last sync did with each folder, and an administrator can press **Sync Now**. The formats, the
limits, what each status means and what to do when a document is not found are in [Memory
search](/c5/tools/memory-search#your-own-folders-qmd-data-folders).

**Images and scans**, on the same card, has three switches, for administrators at the machine
running C5:

| Switch | Starts | What it does |
| --- | --- | --- |
| **Read text in images and scans** | On | Reads the text in pictures and scanned PDF pages, on this computer. English only |
| **Describe images with your vision model** | On | Has a model that can see images describe each picture, so it can be found by what it shows |
| **Allow a cloud vision model** | Off | Lets that model be one that is not on this computer. The pictures are then sent to its provider. It allows the model that is set up at that moment, at its provider and address; if another one takes its place, C5 sends it nothing until you allow it. Shown only when it matters |

Which model is used, how to set one up and what leaves your computer are in [Images and
scans](/c5/tools/memory-search#images-and-scans).

> **Warning**
> Being on these lists does not let an agent write without asking: a write outside the task's own
> folder still needs an approval or a grant. Nor are the lists a fence around the rest of your
> disk. They widen what agents can reach, so list only folders you mean them to use, and use
> [Permissions](/c5/security/permissions) and [Guardrails](/c5/security/guardrails) to decide
> what agents may do.

## How long C5 keeps things

**Storage** is where you decide how much history to hold. Two of the sliders there are worth
understanding, because they control records you may need after the fact.

| Slider                      | Range       | Default |
| --------------------------- | ----------- | ------- |
| **Audit Trail Retention**   | 30–365 days | 365 days |
| **System Events Retention** | 31–365 days | 90 days  |

**Audit Trail Retention** covers the security record of who did what: sign-ins and account
changes, admin actions, attempts C5 blocked, and changes to encryption. C5 removes it a whole
day at a time, and only once the last entry from that day has aged out, so nothing inside your
window is ever cut short. See [Audit trail](/c5/security/audit-trail).

Only an administrator, at the machine running C5, can change it. Anyone else sees the slider
greyed out, with _Only an administrator can change audit retention._, and a phone or tablet
paired through Remote Control is refused. Every change is recorded in the audit trail. The
same number is **Audit chain, days** under **Settings › Enterprise**.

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

Two things in the Audit view are still not covered: the **system notifications** merged into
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

Both are cleared out once a day, late in the evening, a few minutes ahead of the nightly
database backup — so your backups hold the tidied-up version rather than a copy of what you
asked to delete. They tidy differently: the audit records go a whole day at a time, for the
reason described on the [Audit trail](/c5/security/audit-trail) page, while tool decisions and
system events are removed one at a time as each passes its cutoff.

If C5 is asleep or switched off at that moment, nothing is lost. The next night removes
everything that was due tonight as well.

**A legal hold stops all of it.** While **Legal hold** is on (**Settings › Enterprise**, under
**Retention and legal hold**), nothing is removed by age, whatever the sliders say: the audit
trail, the tool decisions, the system events and the backup rotation all keep what they have.
Only an administrator can turn it on or off. If C5 cannot tell whether a hold is on, it
removes nothing that night. See
[Retention and legal hold](/c5/security/audit-shipping#retention-and-legal-hold).

If you need records for longer than you want to store them, export them instead of raising the
slider — see [Audit trail](/c5/security/audit-trail).

## Alerts

Alerts tell you when something needs you. Worth turning on:

- A task is blocked and waiting for your answer
- A schedule failed
- You are close to a spending limit
- Something was blocked for security reasons

Without alerts you will find out when you next open C5, which might be tomorrow.

## Learning

**Settings › Learning** (headed **Learning Pipeline**) is where you tune how C5 improves
itself from your work. It has five sections:

| Section | What it controls |
| --- | --- |
| **Cognitive Flywheel Settings** | The human revision distance threshold, and the cost weights for simple and complex tasks |
| **Factorial Experiments** | The shadow run sampling rate for C5's experiments on its own settings |
| **Prompt Self-Improvement** | Prompt telemetry, and whether better prompt variants are promoted automatically |
| **Quality vs Efficiency Balance** | How much C5 weighs answer quality against cost |
| **Reward Pipeline Automation** | Which roles use the learned reward model, and the retrospective loop's frequency and token limits (shown only with **Edit** on **Sidebar: HITL Button & Modal**) |

How the learning itself decides what works (counting real results, giving new ideas a fair
trial, suggesting rather than assigning skills) is explained in
[How C5 learns](/c5/agents/how-c5-learns).

They save together with the tab's **Save** button. The classifier used to be a section of
this tab; it now has a tab of its own, right after this one — see [Classifier](#classifier).

Whatever these sections say, a lesson, rule, skill or prompt variant learned from work that read
untrusted content (see [Extensions](#extensions)) is not used until an administrator
approves it in **Labs › Review**. On a computer that used C5 before it kept that record,
everything learned earlier waits there too.

## Classifier

**Settings › Classifier** is where you control the classifier. (It used to be a section of
the **Learning** tab, called **Local Classifier** before C5 could use a model from your
providers.) Its tab comes right after **Learning**, and its settings save with the tab's
**Save** button (see [Saving your changes](#saving-your-changes)).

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
default, and anyone who may change settings can turn it off; turning it back on needs an
administrator at the machine. With it off, nothing answers in the chosen model's place and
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
sidebar's **Options** menu (`⋮`). If you may change settings and the classifier is on, it
also offers **Turn off the local classifier…** (**Turn off the built-in model…** while a
model from your providers is chosen). Nothing in the dialog asks you to accept anything.
Section 14 also covers a model from your providers, if you choose one.

### Turn the classifier off

1. Turn the **Built-in model** switch off, or select **Turn off the local classifier…** in
   the Terms dialog (**Turn off the built-in model…** while a model from your providers is
   chosen).
2. C5 asks first, because nobody chose to turn it on. The question says what off means
   and what is on the disk.
3. Choose **Turn off**, then **Save**. The model stays on the machine, so turning it back
   on costs no download.

Anyone with permission to edit settings can do this. If an organisation's policy keeps
the classifier on or off, the switch is disabled and the card says so — see
[Managed configuration](enterprise-policy.md#keep-the-local-classifier-on-or-off).

Once saved, turning it off also stops a download in progress. The part already downloaded
is kept, and turning it back on resumes from there.

### Delete the model

An administrator can delete the model to free its 812 MB:

- While it is on, choose **Turn off and delete the model** in the turn-off question
  (**Turn off and remove the link** when the model is a link). This happens at once,
  without **Save**: C5 turns it off first, stops it, and then deletes. The question offers
  this only when there is something of the model on this machine to delete (the model or a partial download).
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

**Settings → Access** (labeled **Security & Access Configuration**) is where administrators configure what standard (non-administrator) teammates are permitted to see and do throughout C5.

Administrator accounts have full view, edit, and execution privileges across all pages, features, and system controls, at the machine running C5. Every administrator needs a sign-in method of their own: a passkey, a password or a PIN (any one), or your organisation's single sign-on or directory sign-in. An administrator account without one is refused every administrator action, and told to set one in their profile, until it does. A phone or tablet paired through Remote Control is refused the administrator-only settings and actions even when it is signed in as an administrator; **Restart** and **Quit** are the exception (see the grid below). Some settings stay with administrators whatever this grid says, because each takes a prompt away from every agent; see [Settings only an administrator can change](/c5/security/permissions#settings-only-an-administrator-can-change). For standard teammates, administrators can fine-tune access using two levels of control on every feature:

- **User View**: Controls whether standard users can see a feature, page, or action button. When turned off, the navigation tab, sidebar link, or button is hidden from their interface.
- **User Edit**: Controls whether standard users can modify records, trigger active pipelines, or perform actions. When edit is turned off, the interface switches to read-only (disabling save buttons, edit forms, creation modals, and action menus).

An **Edit** grant also opens what it covers: a row with **User Edit** on and **User View** off counts as both, so a teammate allowed to change a page can always open it.

At the top of the page, a global **Killswitch** banner allows an administrator to immediately halt all autonomous agent execution across the entire platform. When active, background processes pause and the controls dim.

### The RBAC grid

The permissions grid organizes controls into three columns:

#### 1. Feature locks (left column)

Granular controls over specific high-impact capabilities:

| Feature | User View | User Edit | Description |
| --- | :---: | :---: | --- |
| **Chat Pipeline Runner** | Toggle | Toggle | Authorize starting/stopping unprompted, looped orchestration pipelines on the Chat page. |
| **Kanban Deleted Column** | Toggle | Toggle | View reveals the trash icon to see deleted tasks; Edit unlocks the *Undelete → Todo* action, and shows the deleted tasks too. |
| **Orchestration Master Pause Button** | — | Toggle | Lets a standard user use **Master Pause**, the pause button in the **Productivity** header, which pauses or resumes all AI orchestration, for everyone. It needs no other setting permission. Without it the button is greyed out. See [Pausing everything](/c5/using-c5/productivity#pausing-everything). |
| **Sidebar: HITL Button & Modal** | Toggle | Toggle | View opens the HITL (clipboard) window and its lists; off, the sidebar's button does nothing. Edit approves or rejects a paused task, runs the Retrospective Loop, and covers **Mute Noise**, **Unmute** and the cluster merges in **Ops › Errors**, and the Retrospective Loop's own settings; off, the window opens read-only. The **Rules** and **Training** decisions are an administrator's, at the machine, and **Variants** follows the **Variants** row below. See [Human review (HITL)](/c5/using-c5/hitl#who-can-use-it). |
| **Sidebar: Notifications Button & List** | Toggle | Toggle | View shows notifications; Edit permits acknowledging or deleting individual notifications. |
| **Sidebar: Remote Control Button** | Toggle | Disabled | Shows the **Remote Control** button in the sidebar `⋮` menu to standard users. Kept in step with **Enable Remote Control for non-admin accounts** in **Settings → Remote Control**. Defaults to **Off**. Administrators always see it. |
| **Sidebar: Restart, Quit, Start C5** | Toggle | Disabled | Controls whether standard users can see and trigger server lifecycle controls in the sidebar `⋮` menu, offline recovery screen, and connection error boundary. Defaults to **Off**. |
| ↳ *Remote Control: Restart, Quit* | Toggle | Disabled | Whether Restart and Quit, and the Remote Control launcher, are offered over Remote Control. A standard user needs this row and the row above it. Administrators always have it. |
| **System Killswitch Execution** | Toggle | Toggle | Grants access to the global Killswitch banner on Settings and Dashboard. |
| **Teammate Profiles & Roles** | Toggle | Toggle | Permits editing team member permissions and autonomy bounds via Profile modal. |
| **Voice** | — | Toggle | Whether the account may use speech at all: the microphone, reading replies aloud, audio attachments and voice notes. **On** for everyone by default. See [Who can use voice](/c5/using-c5/voice#who-can-use-voice). |
| **Tool Activity Button & List** | Toggle | Toggle | View shows the Tool Activity button and its list; Edit lets a standard user acknowledge and delete the items in it. Approving or denying a tool request, and remembering that choice, is for administrators only; see [When an agent asks](/c5/security/permissions#when-an-agent-asks). |

> **User self-help: Missing Restart, Quit, or Start buttons**
> If you are a standard user and do not see the **Restart C5**, **Quit C5**, or **Start C5** buttons in your sidebar menu (`⋮`), or the **Start C5** button on connection error screens, your administrator has kept **Sidebar: Restart, Quit, Start C5** in its default **Off** position.
>
> When an administrator enables this toggle, your browser picks up the permission the next time you sign in, and the server lifecycle controls appear.

#### 2. Page locks (middle column)

Visibility and edit capabilities for primary application sections:

| Section | User View | User Edit | Behavior when Edit is Off |
| --- | :---: | :---: | --- |
| **Overview** | Toggle | Disabled | View-only dashboard. |
| **Productivity** | Toggle | Toggle | Kanban is read-only; hides *New Task* button and task edit menus. |
| **Schedules** | Toggle | Toggle | Hides *New Schedule* button and disables schedule modifications. |
| **Chat** | Toggle | Toggle | Disables agent orchestration and task-creation slash commands. |
| **Library Page Master** | Toggle | Toggle | Master switch. Toggling off automatically cascades to all nested child tabs. |
| ↳ *Projects* | Toggle | Toggle | Read-only; disables locking, archiving, deleting, and regeneration. |
| ↳ *Deliverables* | Toggle | Toggle | Read-only deliverables view. |
| ↳ *Documents* | Toggle | Toggle | Read-only documents view. |
| ↳ *Notes* | Toggle | Toggle | Read-only notes view. |
| ↳ *Attachments* | Toggle | Toggle | Disables file uploading, editing fields, and deletion. |
| ↳ *Output* | Toggle | Disabled | Generated outputs view. |
| **Ops Page Master** | Toggle | Toggle | Master switch. Cascades to all operational tabs. |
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

Advanced workspaces, agent fleets, and system configuration:

| Section | User View | User Edit | Notes |
| --- | :---: | :---: | --- |
| **Labs Page Master** | Toggle | Toggle | Master switch over Variants, Skills, and Recipes. |
| ↳ *Variants* | Toggle | Toggle | Edit off disables agent variant evolution. This row, together with **Labs Page Master**, also decides the HITL window's **Variants** tab: **View** on both lists the proposed variants there, and **Edit** on both approves or rejects them, whatever the HITL row says. |
| ↳ *Skills* | Toggle | Toggle | Edit off hides *Add Skill*, *Save*, and skill management menus. |
| ↳ *Recipes* | Toggle | Disabled | Curated workflows and recipes. |
| **Analytics** | Toggle | Disabled | Internal grading loops, quality scores, and reward metrics. |
| **Security** | Toggle | Toggle | View security posture; Edit controls security toggles. |
| **Monitor** | Toggle | Toggle | System health, database, security, and queue telemetry. |
| **Tags** | Toggle | Toggle | Create, edit, archive, and delete system-wide tags. |
| **Fleet: Agent Configurations** | Toggle | Disabled | Agent fleet definitions are strictly administrator-managed. |
| **Fleet: Autonomy Policies** | Toggle | Toggle | Edit off prevents modifying autonomy thresholds and escalation alerts. |
| **Context** | Toggle | Disabled | Context memory routing is administrator-managed. |
| **Workspaces** | Toggle | Disabled | Workspace paths and boundaries are administrator-managed. |
| **Settings** | Disabled | Disabled | Full application settings are strictly administrator-managed. |

### Hierarchical cascading

The master locks for **Library**, **Ops**, and **Labs** simplify management:
- Turning a master **View** toggle off immediately hides all nested sub-tabs for standard users.
- Turning a master **Edit** toggle off locks all nested sub-tabs into read-only mode.
- You can still selectively enable or disable individual child tabs while keeping the parent active.

### OpenClaw gateway restrictions

Below the RBAC grid, the Access tab provides direct configuration for the OpenClaw gateway security boundary:

- **Agent Capabilities**: Enable or disable agent-to-agent delegation, shell execution, browser automation, sub-agent spawning, and MCP tool access.
- **Filesystem Boundaries**: Confine agent read/write operations strictly to designated workspace paths.
- **Network Allowlist**: Enforce explicit host allowlists for outbound network traffic.

Whatever these say, C5 keeps OpenClaw's own shell, web and other network tools off for
every agent by default, and agents use C5's tools instead (see [Integrations](#integrations)).

### Saving and synchronization

When an administrator clicks **Save** on the Access tab:
1. Permissions update immediately in the central configuration database.
2. Active user sessions update in real time.
3. For controls that must work while C5 is offline (like the **Sidebar: Restart, Quit, Start C5** toggle), your browser keeps a copy of the permission when you sign in. That way the offline screens know whether to show the **Start C5** button even when C5 cannot be reached.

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

Two settings sit beside them and are often confused:

- **Start when I sign in** registers C5 with your operating system, so it is
  already running the next time you log in.
- **Restart automatically if it stops unexpectedly** covers crashes only. An
  intentional quit — this button, `Ctrl+C`, or `growther stop` — is respected
  and stays stopped. If it resurrected an explicit quit, you could never stop
  C5 at all.

### When C5 is not running

When the server is stopped or offline, the interface adjusts automatically:

- In **Settings → System**, **Restart** is disabled, and the Quit panel transforms into a green **Start C5** panel.
- In the sidebar **Options** menu (`⋮`), **Restart** and **Quit** are replaced by a centered green **Start C5** button.
- On the offline fallback page and connection error modal, an emerald **Start C5** button appears below the details view.

Clicking **Start C5** invokes your computer's built-in `growther://start` protocol link to launch C5 (or wake its background service). While it starts, the button shows a spinning indicator with **Starting…**. Once C5 is running, your tab reconnects on its own within a few seconds and the online controls return.

You can also start C5 at any time from the "Growther.si C5" desktop shortcut, or by running `growther start` in a terminal.

## Saving changes

Changes save when you click **Save** and apply to new work right away. Work already
running finishes under the settings it started with, so nothing shifts mid-task.

A few controls take effect as soon as you use them, with no **Save**: turning an extension
on or off and its **OS sandbox**, the **After untrusted content** card's own button, and the
task-owner links on **Settings › Tools** (see [Tools](#tools) and [Extensions](#extensions)).
The **After untrusted content** choice is checked each time an agent uses a tool, so it
reaches work already running too.

## If you break something

Settings are just values you can change back. Note what you changed, set it to what it
was, and save.

If you are not sure what you changed, the **Audit** view in [Ops](/c5/using-c5/ops) covers
some of it: changes to what tools an agent may use, and to search providers and integrations,
are recorded there with a timestamp, and so is an administrator's change to any of the
[settings only an administrator can change](/c5/security/permissions#settings-only-an-administrator-can-change).
An ordinary **Save** on the other settings areas is not recorded there — so when a setting
matters, note what it was before you change it.

If C5 will not start at all after a change, see
[Common issues](/c5/troubleshooting/common-issues).

## Where to go next

- [Config files](/c5/configuration/config-files) — how C5 manages `c5.yaml` on disk.
- [Model providers](/c5/configuration/model-providers) — connect cloud and local models.
- [Guardrails](/c5/security/guardrails) — safety limits and network allowlists.

