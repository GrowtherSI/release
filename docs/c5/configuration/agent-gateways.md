---
title: OpenClaw and Hermes
description: How C5 works with agent gateways (OpenClaw, Hermes Agent and PicoClaw), which tools their agents use, why work sent to them counts as untrusted, the suggestions on their Config tabs, restarts, and what C5 does when a gateway goes down.
order: 11
---

# OpenClaw and Hermes

OpenClaw, Hermes Agent and PicoClaw are **gateways**: separate programs that run agents with
their own tools, and that C5 hands work to. You turn each one on in **Settings ›
Integrations**, where its card shows whether it is connected; the OpenClaw and Hermes cards
also have a **Restart** button.
Each gateway you turn on also adds a **Config** tab with its icon (hover it to read its name,
such as _OpenClaw Config_ or _Hermes Config_) for its own settings file; how its optimizers
work is in [Config tabs and optimizers](/c5/configuration/model-providers#config-tabs-and-optimizers).

## Connecting a gateway

1. Install the gateway and set it up with its own instructions, a model included, and start it.
2. In **Settings › Integrations**, turn on the switch on its card. The card shows whether C5
   reaches it.
3. If the Hermes card says _Hermes API Server is not enabled_, click **Enable & Start Gateway**.
   C5 cannot talk to Hermes without it. Only an administrator at the computer running C5 can.
4. If the gateway is not at its usual address, enter its **Host** and **Port** and click **Save**.

**The gateway's token.** On the same computer you normally enter nothing: C5 reads the token from
OpenClaw's or Hermes's own settings. If yours is kept elsewhere, put it in `c5.yaml` as
`OPENCLAW_GATEWAY_TOKEN` or `HERMES_GATEWAY_TOKEN`; see
[Changing the file](/c5/configuration/config-files#changing-the-file).

These are the options on the cards:

| Option | Cards | Default | What it does |
| --- | --- | --- | --- |
| **Host** and **Port** | All three | `127.0.0.1`, and port `18789` for OpenClaw, `8642` for Hermes Agent, `18790` for PicoClaw | Where C5 finds the gateway. Keep it on this computer (loopback) unless you have a reason not to |
| **Auto-Start Gateway** | All three | OpenClaw: off. PicoClaw: on. Hermes Agent: on if Hermes was on this computer when C5 first started | Starts the gateway when C5 starts, while its card is on |
| **LLM Idle Timeout** | OpenClaw | Empty | How many seconds a model may stay silent before OpenClaw gives up on it. At least 1; 510 is recommended |
| **Agent Timeout** | OpenClaw | Empty, which is 48 hours | The longest OpenClaw waits for an answer, in seconds. 1770 is recommended; 0 means no limit |
| **Clarify Timeout** | Hermes Agent | Empty, which is 600 seconds | How long Hermes waits for an answer to a question it asked |
| **Agent Timeout** | Hermes Agent | Empty, which is 1800 seconds | The longest Hermes waits for one turn of an agent |

The OpenClaw and Hermes cards also open the gateway's own dashboard in the browser: **Launch** on
the OpenClaw card, and **Launch** or **Open** on the Hermes card while Hermes is connected. The arrow
beside the Hermes button has **Start Service** and **Stop Service** for that dashboard, for an
administrator. The Hermes button opens the address C5 uses for the dashboard: the one in
`HERMES_DASHBOARD_URL`, if you set it, and otherwise usually port `9119` on the gateway's **Host**.

Click **Save** at the top of the tab when you are done. The card's own switch works at once,
without **Save**.

- **A new address is used at once**, without a restart. On OpenClaw, model calls that are already
  running finish on the old gateway; other requests in progress stop with _The gateway address
  changed_.
- **OpenClaw's two timeouts belong below C5's own**, so that OpenClaw gives up first and C5 can try
  again. **LLM Idle Timeout** must be less than C5's **Body Timeout** (540 seconds by default), and
  **Agent Timeout** less than C5's **Abort Signal** (1800 seconds by default). Those two are in
  **Settings › General**. The card warns in red when a number you entered is too high. An empty
  field is not an error: the card only says what OpenClaw does then. Left empty, the idle timeout is
  OpenClaw's own: none for a model on this computer, 5 minutes for a server of your own and 2
  minutes for a cloud model.
- **Who may change them.** Only an administrator at the computer running C5 can change the
  address, Auto-Start and the timeouts. Others see them read-only. When a variable such as
  `OPENCLAW_GATEWAY_URL` sets the address, the card names it and **Host** and **Port** cannot be
  edited; see
  [Local model servers and gateways](/c5/cli/environment#local-model-servers-and-gateways).

**If the gateway does not come up.** When C5 starts OpenClaw or Hermes and it is still not running
about three minutes later, administrators get the notification _The OpenClaw gateway did not
start_ or _The Hermes gateway did not start_, and an email if email is set up. Start the gateway by
hand, or look in the log for the cause. The notification closes when C5 sees the gateway running.

## Which tools your agents use

<a id="your-agents-own-tools-come-first"></a>A gateway gives its agents tools of their own,
such as web search, a browser and a command line. Those run inside the gateway, where C5's
approvals, the guardian, the [data-loss checks](/c5/security/data-protection) and the audit
trail never see them. So C5 works the other way round:

- **C5 adds its own tools** to OpenClaw agents: **Settings › Tools › Supplement Gateway with
  C5 Tools** (on by default, for models that can call tools; only an administrator can change
  it). Web search, reading a web page, files, commands, and pictures or video all go through
  C5's versions, which ask for permission where needed, are checked, and are recorded. Files
  and commands work inside your task's working folder, and source code goes to the task's
  [Code Directory](/c5/using-c5/productivity#where-a-tasks-code-goes) when it has one. See also
  [Tools for gateway agents](/c5/tools/what-tools-do#tools-for-gateway-agents).
- **OpenClaw's own shell, web and other network tools are turned off** for every agent, on
  every installation, by default. Its own file tools stay, but reach only the agent's own
  OpenClaw workspace. See [Native network tools](#native-network-tools).
- **Hermes Agent and PicoClaw** can be offered C5's tools through C5's local MCP server
  instead (see
  [Egress gateway](/c5/security/egress-gateway#c5s-tools-for-hermes-agent-and-picoclaw)).
  C5 cannot turn their own tools off, so by default they are used for chat only; see
  [Hermes Agent and PicoClaw are used for chat only](#hermes-agent-and-picoclaw-are-used-for-chat-only).
- **No commands as root.** When a gateway asks C5 before it runs a command of its own, C5 refuses one
  that uses `sudo`, `su` or the like, whatever the gateway's tool is called. It recognises the command
  by the usual names of a call's fields, such as `command`, `cmd` or `script`. A command that the
  gateway runs without asking C5 is not covered. See
  [Commands and the network](/c5/tools/what-tools-do#commands-and-the-network).

If you turn **Supplement Gateway with C5 Tools** off while OpenClaw's own network tools are
off, OpenClaw agents have no web search and no command line at all.

### PicoClaw and Tool Use

**Tool Use** in **Settings › Tools** turns tools off for all agents together. It can also be off for
one agent, in **Fleet › Roster**, or for one task. C5 tells OpenClaw and Hermes Agent to leave their
own tools alone then. PicoClaw has no way to be told: it always runs with its own shell, file and web
tools.

So while tools are off for a request, C5 does not send it to PicoClaw. This counts for chats and for
tasks. The next coordinator that is turned on takes it. If there is none, nothing answers, and C5 says
why: _PicoClaw was not used: tools are off for this request, and C5 cannot switch off the tools
PicoClaw has of its own. If another coordinator is enabled, C5 uses it instead._

- **With Tool Use on**, a single chat or step that asks for an answer without tools does not go to
  PicoClaw either.
- **C5's own short questions** still go there while Tool Use is on, such as the one for a task's title
  or those of the new-task wizard.

If PicoClaw is your only coordinator, leave **Tool Use** on, or turn on another coordinator in
**Settings › Integrations**.

## Work sent to a gateway counts as untrusted

A gateway agent's own tools run inside the gateway, where C5 cannot check each call. Even with
OpenClaw's network tools turned off, an agent still reads the files and memory notes it wrote
earlier in its own workspace, which C5 never sees. So every conversation or run C5 hands to an
OpenClaw, Hermes Agent or PicoClaw agent is treated as having **read untrusted content from
the start**, whatever else is set. No agent is exempt.

The same rules then apply as after reading a web page (see
[Guardrails](/c5/security/guardrails) and **Settings › Extensions › After untrusted
content**): an action that would normally run on a broad approval needs a person, or an
approval for that exact action; commands C5 runs for that work get no network and can change
files only in the task's folder, or in its Code Directory when it has one and the command runs
there; and work nobody is watching skips what needs approval and finishes without it.

You can see it in three places:

- **Untrusted from dispatch** on the agent's card in **Fleet › Roster**.
- A shield on a Kanban card assigned to a gateway agent; hover it for the explanation.
- An **Untrusted from dispatch** notice in a task's details when its run was sent to one.

It also changes a few other things:

- **OpenClaw's own multi-agent mode** (the swarm) is never given a run that has read untrusted
  content, and every run sent to OpenClaw has. Instead, C5 delivers the work already done with
  a note of what is missing, or, with nothing done, the task waits in **Blocked** (see
  [Handing a run to OpenClaw's swarm](#handing-a-run-to-openclaws-swarm)). An administrator who has
  checked what a run read can mark it trusted.
- **What an agent creates in C5 directly.** A gateway agent can create notes, documents,
  deliverables, projects and tasks, and write memory files, in C5 directly, without going
  through C5's tools. These always count as untrusted content: work that later reads them is
  treated as having read untrusted content, a task created this way starts untrusted, and
  pictures in its text that would load from another website are removed.
- **Pictures.** When C5 analyses or describes an image from the web, or any image in work that
  has read untrusted content (so any image a gateway agent asks C5 to look at, and a web
  picture in your Library), it uses only a model with no tools of its own: a cloud model
  provider, or a local model such as [LM Studio](/c5/configuration/lm-studio). It never uses
  an OpenClaw, Hermes Agent or PicoClaw agent for this, even when you picked one in chat.
  Without such a model that can see images, an agent's request to look at one is refused
  with a message saying why. A picture you analyse with the Library's **Analyze** button, or
  attach or reuse in chat or in a new task, gets a note of its type and size made on this
  computer without AI instead; with [**Summarise Untrusted Files Without AI**](/c5/configuration/settings#tools) off, its analysis is refused
  and the picture shows that it failed.
  When a task or a schedule asks for a picture or video to be described, C5 never uses Hermes
  Agent or PicoClaw, even when one leads your chat list: it uses a model that can see images, or
  an OpenClaw agent. Keep a model that can see images set up: without one, a request that the
  rule above does not refuse can be answered without the picture. If Hermes Agent and PicoClaw
  are all you have, the request is refused with a message saying so. A picture you attach to
  a message in a chat with a gateway agent is still sent to that agent with your message.
- **Documents.** The **AI Analysis** of a PDF, spreadsheet, CSV or text file made from web
  content, or saved by work that has read untrusted content, follows the same rule as a
  picture: only a model with no tools of its own, never an OpenClaw, Hermes Agent or
  PicoClaw agent. With none set up it gets a structural summary made without AI, or is
  refused when [**Summarise Untrusted Files Without AI**](/c5/configuration/settings#tools) is off. One an agent fetched from the web is not
  analysed again: its analysis is the summary C5 made when it was fetched.
- **Learning.** When C5 learns rules from work that read untrusted content, or reviews what
  went wrong in such a run, it sends that work's text only to a model with no tools of its
  own, marked as untrusted, never to an OpenClaw, Hermes Agent or PicoClaw agent; with no
  such model, that work is left out of learning (see
  [How C5 learns](/c5/agents/how-c5-learns)).
- **Web pages.** By default, an agent that reads a web page gets a summary written by a model
  with no tools (the **Quarantined reader for web pages**; see
  [Guardrails](/c5/security/guardrails#the-quarantined-reader)).
  If you have only gateways and no cloud or local model, add C5's tool-free web reader agent
  to OpenClaw (below); without either, agents get no page text, and scheduled news and
  research work from search results alone. Hermes Agent and PicoClaw are never used to read
  web pages.

## Handing a run to OpenClaw's swarm

OpenClaw's **swarm** is its own multi-agent mode. It takes a whole job and works on it its own way.
C5 hands a run to it in two cases:

- **By itself**, after the last retry of a step, when the run is at autonomy level 4 or 5.
- **When an administrator asks for it** through C5's API. There is no button for it. The run then works at
  level 5.

C5 cannot check the single steps of a swarm. So it checks the whole run before it goes, and keeps it
when one of these is true:

- A step of the run is held and waits for a person, or a conflict between an agent's level and its work
  is not settled.
- The run handles personal data.
- A step that is not finished needs a higher level than its agent has, or an agent override in
  **Settings › Autonomy** blocks it.
- Any part of the work needs a higher level than the OpenClaw agent the swarm runs as. That is
  OpenClaw's `main` agent, at level 3 on a new installation. Running code needs level 4 there, so runs
  that run code stay with you.
- C5 refused or held a tool during the run, tools are off, or the run has read untrusted content.
- A step had already changed something when its provider failed, or **Halt on Hallucinations** stopped
  it.
- C5 cannot read the autonomy settings.

[The recovery team](/c5/agents/how-it-works#the-recovery-team) explains the conditions on tools,
untrusted content and the OpenClaw agent itself.

**What you see.** After the last retry the task waits in **Blocked** with a sign-off, and the reason is
on it, for example _main is level 3, and code-execute work needs level 4._ When the run has read
untrusted content, or OpenClaw cannot be reached, C5 delivers the work already done instead, with a
note of what is missing; with nothing done, the task waits in **Blocked**. A request through the API
is refused with the reason, and the run stays as it was.

**What to do.** Let C5 run the steps again. Or, if you accept that the swarm does that kind of work with
nobody asked, an administrator lowers the level it needs in **Settings › Autonomy**. That counts for all
agents, not only for the swarm.

**One run is handed over once.** The swarm finishes a run it was given. A second hand-over of the same
run is refused: _The swarm has this run already. If C5 should work on it again, run one of its steps
again._ This holds after a restart of C5 too. If the step that was handed over ends in C5 later, C5 does
not continue the run from it. To let C5 continue by itself, open the run and run one of its steps
again.

> **Warning**
> Once a run is handed over, C5 checks nothing more in it: no levels, no approvals for single steps.
> **Conflict Mode** has no effect there.

## Suggestions on the OpenClaw Config tab

Besides tuning the gateway itself, the OpenClaw **Config** tab's optimizers suggest these,
about how it works with C5:

| Suggestion | Group | What it does |
| --- | --- | --- |
| **Add C5's Lean Health-Ping Agent** | Reliability | Adds a small agent named `c5-ping`, with no tools, no skills and no workspace files, on your agents' default model. C5 uses it to check that the gateway is alive. Without it, C5 checks by sending a message to your `main` agent, whose large prompt can overflow a local model, so a healthy gateway can look dead and be restarted for nothing. |
| **Deny All Tools on C5's Health-Ping Agent** | Reliability | Shown when `c5-ping` exists but still has tools. C5 uses the agent only once all its tools are turned off. |
| **Add C5's Tool-Free Web Reader Agent** | Harden | Adds an agent named `c5-reader` with no tools, no skills and no workspace files or memory, on your agents' default model. C5 reads web pages with it only when you have no cloud or local model, and only after OpenClaw confirms, for every page, that the agent has no tools at all. A cloud or local model, when you have one, is always used first. |
| **Make C5's Web Reader Agent Tool-Free** | Harden | Shown when `c5-reader` exists but still has tools, skills or workspace files. C5 uses it only once they are gone. |
| **C5's Web Reader Agent Is Not Tool-Free** | Harden | Advice only, nothing to apply. Shown when `c5-reader` has its own list of allowed tools, so C5 does not use it to read web pages. Remove that list from the agent by hand; it should only deny every tool. |
| **Trim Native Tools for "…"** | Performance | For an agent with OpenClaw's full tool set: switches it to a small set (files, shell, web, memory, sub-agents, skills). The full set puts about 37,000 tokens of tool descriptions into every prompt, most of a local model's budget. Add back anything the agent needs. The shell and web tools in the set stay off while C5 keeps OpenClaw's own network tools turned off. |
| **Stop Inheriting Global Native Tools** | Harden | When a global tool list gives many agents OpenClaw's own file tools: clears it, so those agents use C5's instead. Agents with their own list (such as `main`) are not affected. |
| **Native Shell and Web Tools Bypass C5's Permissions** | Harden | Advice only, nothing to apply. Shown only while some agents can still use OpenClaw's own shell, web or other network tools, and names them. C5 turns those tools off itself within a few minutes, or before the next work it sends; if you still see this, OpenClaw refused the change (the administrators are notified) or an administrator turned it off. See [Native network tools](#native-network-tools). |

`c5-ping` and `c5-reader` are C5's own agents. They do not appear in your agent lists or in
chat.

If OpenClaw does not load its settings file, see
[OpenClaw ignores its settings file](/c5/troubleshooting/common-issues#openclaw-ignores-its-settings-file).

## When a gateway stops answering

C5 checks each gateway regularly. When OpenClaw stops answering and work is failing, C5
restarts it for you:

1. It first asks OpenClaw to restart itself.
2. If that does not work, it runs `openclaw gateway restart`.
3. Before either, it checks that OpenClaw's settings file is valid. If it is not, C5 does
   not restart onto it (OpenClaw would not come back); the alert lists the settings that are
   wrong.

C5 waits for a gateway that is still starting instead of treating it as down. It does not
restart more than once every ten minutes, waits longer after repeated restarts, and after five
restarts in three hours it stops and alerts the administrators instead, because restarting is
clearly not fixing the problem. A slowdown caused by C5 giving the model to more urgent work
never triggers a restart.

**If you stopped OpenClaw yourself** with `openclaw gateway stop`, C5 leaves it stopped and
files a notice, _Gateway Stopped by an Operator_. Start it again with `openclaw gateway start`
or the **Restart** button; once C5 sees it running again, the notice closes.

### The Restart button

**Settings › Integrations**, on the OpenClaw card: **Restart** (administrators only) uses the
same steps as the automatic restart, including the settings check. Active chats and tasks on
that gateway are interrupted while it starts again, which takes about a minute or two. If a
restart is already running, the button says so instead of starting a second one.

On the Hermes card, **Restart** asks the Hermes dashboard to restart the gateway, and C5
confirms when Hermes is back. If the Hermes dashboard is not running, or requires its own
sign-in, the message says so.

## When Hermes is down

If Hermes Agent is turned on as a coordinator and has not answered for **10 minutes**, C5
sends the administrators a notification, _Hermes has not answered for 10 minutes_. It closes
on its own when Hermes answers again. To look into it: restart Hermes on its card in **Settings ›
Integrations**, open the Hermes **Config** tab and its **Reliability** button, and read Hermes's own
log, `~/.hermes/logs/gateway.log`.

The most common cause is a crash loop at startup caused by cached media files from earlier
conversations. When C5 sees that pattern, it clears those files for you, at most once every
six hours, after copying them into the `backups` folder in the Hermes home folder
(`~/.hermes/backups/`). You do not need to restart anything: Hermes's own supervisor is
already restarting it. Both the clean-up and the recovery are recorded in the
[audit trail](/c5/security/audit-trail).

You can run the same clean-up yourself: Hermes **Config** tab › **Performance** › **Archive &
Clean Native-Inputs Media Cache**.

## Native network tools

A gateway's own tools, such as its web search, browser or command line, run inside the
gateway, so C5's approvals, the guardian, the data-loss checks, your network rules and the
audit trail do not see them. C5 therefore turns them off **by default, on every
installation**, whatever your other network rules say.

### What C5 changes in OpenClaw

C5 turns off OpenClaw's own shell, web and other network tools for every agent: the command
line and background commands, web search and web fetch, the browser, deep research, GitHub,
file transfer to paired devices, speech, image and video generation, and MCP servers
configured in OpenClaw, among others. It checks that OpenClaw accepts the change and records
it in the audit trail. Your agents search, read the web and run commands through C5's own
tools instead, which ask for permission, are checked by the guardian and the data-loss checks,
and are recorded. This removes some things C5 does not fully replace, such as browsing,
speech, GitHub and MCP servers configured in OpenClaw.

- **Checked before every message and task step.** If OpenClaw's settings lose the change (an
  edit by hand, a save from the OpenClaw **Config** tab, `openclaw doctor`, or OpenClaw
  restoring an older copy), C5 notices before it sends the next message or task step. It
  writes the change back first or, if OpenClaw will not accept it, sends nothing to that
  agent until it is fixed and notifies the administrators. C5 also checks every few minutes.
- **No work for an agent that still has one.** If an agent's own tool list still holds one of
  those tools, C5 does not send it work, says why, and notifies the administrators.
- **No sub-agents or new sessions.** C5 also turns off OpenClaw's tools for starting a
  sub-agent or a new session. A sub-agent can choose any folder to work in, your home folder
  included, and from there could change OpenClaw's settings or a shell start-up file and get
  round everything above. Agents can still list, wait for and cancel sub-agents that already
  exist, and OpenClaw's multi-agent mode runs as a single agent in its own workspace, without
  helpers. Turning this protection off (below) gives them back.
- **File tools stay inside the agent's workspace.** OpenClaw's own file tools (read, write,
  edit and apply patch) stay on, but C5 sets OpenClaw's options that keep them inside the
  agent's own OpenClaw workspace, and undoes an agent's own setting that would widen them.
  C5 sends no work to an agent while those options are off, or while its workspace is your
  home folder or holds OpenClaw's own settings: from there the agent could change OpenClaw's
  settings or your shell's start-up files, and turn its tools back on.
- **A conversation set to Full is refused.** In OpenClaw, a session's own permission mode
  overrides those options. C5 does not send a message or task to an OpenClaw session whose
  permission mode is **Full**, or whose folder is your home folder or OpenClaw's settings
  folder. The message says what to do: set that session to **Workspace** in OpenClaw, or
  start a new conversation. C5 does not change the session's mode itself.

Cloud providers' own web search is not used either: OpenRouter's web plugin, `:online` models
and OpenAI's search option are removed from requests, and models that only search the web
(such as Perplexity Sonar) are skipped, so the next model in line answers.

### Hermes Agent and PicoClaw are used for chat only

Hermes Agent and PicoClaw also run their own shell, code and web tools inside their gateways,
and C5 can neither turn them off nor check that they are off. So, by default, C5 sends them
**only chat**:

- A task step, including one of a scheduled task, goes to the first coordinator under **Task
  Priority** that is not Hermes Agent or PicoClaw: an OpenClaw agent, or a cloud or local model.
- C5's own background work (checking new skills, reviews, quality evaluations, practice runs)
  is not sent to them either, because it carries text C5 has not checked yet.
- If Hermes or PicoClaw is the only coordinator under **Task Priority**, or under **System
  Priority** for background work (**Settings › Integrations › Coordinator Priority**), that
  work waits until you add another.
- When Hermes Agent or PicoClaw is the only coordinator for such work, or was chosen for it by
  name, the administrators get one notification explaining it, _C5 did not send work to Hermes
  Agent_ (or _to PicoClaw_).

Chatting with Hermes Agent or PicoClaw works as before.

### Routing the gateways through the egress gateway

**Route agent gateways through C5** (**Settings › Tools**, administrators only; **Auto** by
default, which routes whenever an egress rule is on) still applies your network rules to the
connections the gateways make, and records them. That matters most for what C5 cannot turn
off. It is not a replacement for turning the tools off: a command line that is routed still
runs commands nobody approved. See [Egress gateway](/c5/security/egress-gateway), including
what routing cannot cover.

### Turning it off

Only an administrator can turn this off, with the stored setting **Deny providers' native
network tools** (`native_egress_deny_strategy`) set to `off`; it has no switch in Settings.
See the settings table in [Egress gateway](/c5/security/egress-gateway#the-settings).
Turning it off:

- puts back exactly what C5 changed in OpenClaw's settings, including the options that kept
  its file tools in the workspace;
- lets cloud providers search the web themselves again;
- lets Hermes Agent and PicoClaw take task steps, scheduled tasks and background work again.

Work sent to a gateway agent still counts as untrusted, and OpenClaw's swarm is not used at
all, because it needs an agent with none of those tools. Turn it off only if you accept that
those agents then run commands and reach the web with nobody approving each call.

## Who owns the tasks a gateway creates

Every task belongs to a person. Two settings in **Settings › Tools**, both for administrators
only, say whose tasks the gateways create:

- **Who owns the tasks it creates**, under **Serve C5's tools to Hermes and PicoClaw (MCP)**
  in the **Egress gateway** card: a task Hermes Agent or PicoClaw creates through C5's tools
  belongs to this person. It starts as **Nobody (refuse task requests)**, and while nobody
  is chosen those requests are refused.
- **Chat interceptor account links**: a `/c5 task` sent from a conversation that runs through
  OpenClaw, by a participant your installation allows, belongs to the C5 account linked to
  that participant here, and lands on that person's board. A participant with no link cannot
  create tasks, and is told where the link is set. Participant names are matched ignoring
  capital letters, so the same participant cannot be linked twice.

A link you add or change must name an account that exists and is enabled, or the save is
refused. A link whose account has been disabled since does not stop you linking or removing
anyone else; it creates no tasks until you point it at another account or remove it.

## Where to go next

- [LM Studio](/c5/configuration/lm-studio) — keep a local model loaded between turns.
- [Egress gateway](/c5/security/egress-gateway)
- [What tools do](/c5/tools/what-tools-do)
- [Guardrails](/c5/security/guardrails)
- [Permissions](/c5/security/permissions)
- [Common issues](/c5/troubleshooting/common-issues#gateways-and-local-models)
