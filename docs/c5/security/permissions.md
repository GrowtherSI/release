---
title: Permissions
description: Decide what your agents may do alone, and what needs your say-so.
order: 2
---

# Permissions

Permissions decide what your agents may do on their own, and what has to stop and ask
you first.

This is the most important setting in C5. It is worth ten minutes. Everyone who uses C5
benefits from reading it; many of the switches it describes can be changed only by an
administrator (see
[Settings only an administrator can change](#settings-only-an-administrator-can-change)
and [Who counts as an administrator](#who-counts-as-an-administrator)).

> **Human teammate access & user permissions (RBAC)**
> Looking to control what human team members can see, edit, or execute in the C5 interface?
> This page covers autonomous **agent** permissions, who owns the work agents do, and who counts as an administrator. To configure role-based access control (RBAC), feature locks, and server controls for human teammates, see [Access & user permissions (RBAC)](/c5/configuration/settings#access-user-permissions-rbac) in Settings.
> From the release with crash reports on, those switches hold everywhere, not only on the screen (in v372 and earlier, some of them only hide what is on the screen; see [Updating](/c5/getting-started/updating#updating-to-the-release-with-crash-reports)): a page that is off for a teammate is also closed to requests sent from their account, and live updates follow the same switches.

## The ladder

Think of it as a ladder, from safest to most powerful:

| Level          | What it covers                                          | Default   |
| -------------- | ------------------------------------------------------- | --------- |
| **Read**       | Looking at files and pages. Changes nothing.            | Allowed in task runs; asks in chat |
| **Write**      | Creating and editing files.                             | Asks you  |
| **Run**        | Running commands on your computer.                      | Asks you  |
| **Send**       | Sending anything off your machine — email, posts, calls.| Asks you  |
| **Delete**     | Removing files or data permanently.                     | Asks you  |
| **Spend**      | Anything that costs money beyond normal model usage.    | Asks you  |
| **Control**    | Driving your screen, mouse, and keyboard.               | Off       |

Reading is safe: worst case, an agent wastes time. Deleting and sending are not: worst
case, something is gone or something private went somewhere public. In a task run or a
schedule nobody is there to answer, so C5's own tools that only read go ahead there; in a
chat they ask until you allow them (see
[Reads in unattended work](#reads-in-unattended-work)).

> **Note**
> Writing asks you by default, wherever the file is. A write goes ahead without asking only
> where you have said so: a folder you listed under the write-allowed paths in
> **Settings › Extensions** (empty until you add to it) and that is also inside the **Agent Working
> Folder** or a **Development Folder**, an **Always Allow** you gave that
> agent for that tool, or the tool set to **On** in **Settings › Extensions**. An
> orchestrated run you have given filesystem autonomy can also write inside its own task
> workspace without asking, and only there. Files an agent writes by putting them in its
> answer, rather than with a file tool, follow the same rules: one it may not write is not
> written, and the task notes why. Once the work has read untrusted content, only a write
> inside the task's own folder, or an **Always Allow** for that exact file, still goes ahead
> without asking (see [After work reads untrusted content](#after-work-reads-untrusted-content)).
>
> **Settings › Locations** is a different setting. It decides which folders agents work with, but
> it does not let one write without asking: a task's **Code Directory** under a **Development
> Folder** still asks. The write-allowed paths work the other way: they only skip the question, and
> a folder outside both is still refused while **Strict Path Boundary** is on. See the warning
> further down this page.

## When an agent asks

You get a clear message saying exactly what it wants to do — which file, which address,
which command. Then you choose:

- **Approve Once** — just this time.
- **Deny** — not this time; the agent finds another way or stops.
- **Always Allow** — do not ask again for this agent and this tool. It covers only the agent
  that asked: every other agent is still asked, and an **Always Deny** you gave another agent
  stands. Where the prompt offers it, **Apply "Always" to** limits this to the one file,
  address or command it asked about (**Only this …**, where the prompt starts) or widens it
  to **Any use of** the tool. Under **"Always" lasts** you pick how long it holds:
  **Forever**, **1 hour** or **10 uses**.
- **Always Deny** — refuse this agent and this tool from now on, without asking (or only that
  file or address, if you chose that).

In a task run that has read untrusted content, the prompt also offers
**Allow for this run** (see [Allow for this run](#allow-for-this-run)). An agent's saved
answers go with it: when an agent is removed, its **Always Allow** and **Always Deny**
answers are deleted, so a new agent with the same name starts with none.

**An "Always" is about this agent.** It never sets the tool's switch under **Master Tool
Authorizations** (below) to **On**, which would let every agent use the tool without asking.
The one move it can make is the other way: an **Always Deny** for the whole tool turns a
switch that is **On** to **Off**, because while it is On every agent runs the tool, this one
included, whatever its own rule says. A switch at **Prompt**, **Off** or **Disabled** is left
as it is, and an "Always" for one file or address moves no switch.

**Under Prompt, C5 still asks.** A tool at **Prompt** asks before every call, whatever an
agent's own rule says, so your answer tells you so: _read_file is set to Prompt in Master
Tool Authorizations, which asks before every call to it, so C5 will still ask. Your “Always
Allow” for researcher is saved and applies if that switch is set to Off in Settings ›
Extensions._ A tool at **Disabled** is refused for every agent, and an **Always Allow** for
it says that too: _read_file is Disabled in Master Tool Authorizations, which refuses it for
every agent, so it will not run._

If C5 could not save part of your choice, a message says which part, for example _“Always
Allow” for read_file was not saved (HTTP 403), so C5 will ask again next time._ or, for an
Always Deny that had to turn the switch off, _The Master Tool Authorizations switch for
read_file was not changed (…); it is still On, so every agent still runs read_file without
asking. Set it to Off in Settings › Extensions._ When C5 cannot read the switches, it changes
none of them and says so, so the other tools' switches are never reset. A remembered choice
that was not saved never holds up your answer to the call itself.

**An "Always" is saved only once your answer gets through.** If your answer to the call is
not saved — the connection dropped, or C5 refused it — the prompt stays, with the same
choices, and says _Your approval was not saved, so the call was not answered. Try again._
(**Allow for this run** says the same.) If the request is no longer waiting — answered on
another screen or device, timed out, or its run ended — the prompt closes instead and says
_This request was no longer waiting for an answer (answered elsewhere, timed out, or its run
ended), so your answer was not applied._ In both cases nothing is remembered and no switch
under **Master Tool Authorizations** is moved, and the message adds that your **Always
Allow** or **Always Deny** was not saved either. The buttons wait while an answer is on its
way, so a second click never takes the prompt away before you know whether the first got
through.

**The prompt says when the work has read untrusted content.** When the work asking has read
content from outside — a web page, search results, an extension's answer, a file made from
one — the prompt says so at the top, under **Read untrusted content** (or **Read content a
safety scan flagged**), naming the sites or kinds of source. When the request would
otherwise have gone ahead without asking, it adds _Without that, this would have run without
asking._ The waiting row in **Tool Activity** shows the same line, and a task run's prompt
still names the untrusted-content rule that asked when C5 restarted while it waited. See
[After work reads untrusted content](#after-work-reads-untrusted-content).

**Who sees a request.** A request shows exactly what the tool would do, and that can include
private text. So only two kinds of people see it: the person whose work it is, and
administrators. A request from work that belongs to nobody, or to several people at once, is shown
to administrators only.

**Only an administrator at the machine can answer.** A teammate sees a request of their own work
with _Only an administrator can answer tool requests._ in place of the buttons (on a paired
device, an administrator reads _You can answer tool requests only on the machine running C5._), and
a **Close** button, which Escape presses too. If your own work is waiting, ask an administrator to
open the request. A change to C5's own data has a rule of its own; see
[Changes to C5's data](#changes-to-c5s-data). **Close** only takes the prompt off that screen: nothing is
sent, and the request waits for an administrator until it times out. In the notification
list's **Tool Activity**, a call waiting for an answer shows its **Approve** and **Deny**
buttons to an administrator only; a teammate who may act on that list reads _Only an
administrator can approve or deny tool requests._ instead.

**Taking an "Always" back.** Go to **Settings › Extensions** and find the answer under
**Per-Agent Tool Authorizations**, on the **Saved Tool Authorizations** card. Each row names the
agent, the tool, the one file, address or command if you limited it, when it ends and how often it
was used. Click **Remove Rule** and confirm. From then on the agent asks again. Answers for the
whole tool are hidden, and only counted, while that tool's master switch is **On**; turn the switch
off to see them. Only an administrator at the machine can do this.

You can also take one back on the **Security** page, in the table **External Extension Audit
Logs**. It lists the answers for a whole tool and those for one file, address or command. Press
**Withdraw** beside an answer that reads **Always**, then **Yes, withdraw**.

- **Who may do it:** administrators, and teammates with **User Edit** on **Security** in
  **Settings › Access**.
- **What happens:** the agent asks again before the next call, unless something else still allows
  it: the tool's switch is **On** under **Master Tool Authorizations**, you withdrew the answer for
  one file and the one for the whole tool is still there, or the file is in a permitted folder.
- **An answer that denies a tool** has no **Withdraw** button. An administrator changes it in
  **Settings › Extensions**.
- **If the answer changed** while the page was open, nothing is removed, and C5 says _This answer
  changed in the meantime. Read the list again._

Every withdrawal is recorded in the [audit trail](/c5/security/audit-trail).

> **Tip**
> Be slow with **Always Allow**. It is the choice people regret. **Approve Once** costs you
> two seconds and keeps you in the loop.

### Requests that are asked every time

Some requests no saved answer can cover. The prompt offers only what applies to them:

- **A page's own text or its list of links, or a downloaded document's own text.** An agent
  normally gets a summary of what it reads on the web, written by a separate model with no
  tools. Asking for the page itself, its links, or a downloaded document's text needs your
  approval every time: the prompt offers only **Approve Once** and **Deny**, and says _This
  request is asked every time: no saved choice answers it._ **Deny** runs nothing; the agent
  can read it again without asking for the text, and gets the summary. Reading a downloaded
  file with `read_file` — or a copy of it, renamed or moved, from any task or chat — gives the
  agent the same summary, not the file's text. In scheduled work nobody is asked: a request for the
  text gets only the summary, and a request for the list of links is refused. A page that
  [Prevent Prompt Injection](/c5/security/guardrails#prevent-prompt-injection) withheld is asked
  about in the same way when the agent wants to read it all the same.
- **A command that would run unconfined.** On a computer where C5 cannot sandbox the
  commands agents run — Windows, Linux without a working sandbox, or where it has been
  switched off — task runs, schedules, and Hermes Agent or PicoClaw calling C5's tools never
  run a command, whatever you granted. In chat every command asks, with a warning that it
  would run unconfined. A command you approve there counts as having read web content, so,
  with **After untrusted content** at **On**, that chat's later commands are not run at all
  until you **Start a fresh conversation**.
- **A command that would write outside its task's folder.** A command can write only in its
  task's folder (and in the task's **Code Directory**, when it has one and the command runs
  inside it). In chat, a
  command that starts in another folder asks first, naming the folder, and only that one
  command may write there; no saved **Always** answers it. Task runs and schedules are never
  paused for it: the folder simply stays read-only to them. See
  [Egress gateway](/c5/security/egress-gateway#run_command-is-confined-by-default).
- **A command that would run code changed during the task.** A command allowed by an
  **Always Allow** still asks first when it would run a script written or changed while the
  task was running — including a script in another folder the command moves into, one run
  without its extension, a build or test tool (`make`, `npm test`, `pytest`) whose files the
  task changed, a git hook, or an older script moved into place. Reports and data files the
  task wrote do not count. The same goes for code the command loads from its dependencies
  (`node_modules`, a Python virtual environment, `site-packages`) that the task itself added
  or changed — a task that installs dependencies and then runs an allowed command over them
  is asked too — and for a file the task wrote beside the script the command runs (a
  `json.py` next to `tools/report.py`). Dependencies that were there before the task started
  do not count. In a scheduled request, where nobody can answer, such a command is
  skipped and a notification says why. An approval you give a command that runs a script the
  task wrote covers the script as it was then: if the task changes it afterwards, the same
  command asks again.
- **Changing data in a [connected database](/c5/tools/databases#letting-agents-change-data).** No
  **Always Allow** and no switch at **On** skips it, and scheduled work cannot do it.
- **A change to C5's own data**, while **Require approval for DB writes** is on
  ([below](#changes-to-c5s-data)).
- **An escalation request** (below).

**Never asked, always refused: commands as root.** C5 never runs an agent's command as root
(`sudo`, `su` and the like). There is no setting for it. The call is refused before you are asked,
and the agent is told to do the step without root or to ask you to run it yourself. The same holds
for a tool of an extension or a gateway when the call holds such a command. A text that only
mentions `sudo` can be written to a file.

### Approving a file that an agent attaches

When you approve `attach_file`, you approve the file as it was when you were asked. If the file
changes before it is attached, C5 does not attach it. It asks again and says that the file has
changed. Open the file, check it, and answer the new request.

If you keep being asked about the same file, the agent is probably making it again each time its
step restarts. Answer while the request is open on your screen, so the step does not have to
restart.

### Changes to C5's data

**Require approval for DB writes**, in **Settings › General** under **Changes by agents**, makes
every change an agent wants to make to C5's own data wait for a person: tasks, notes, documents,
projects, deliverables, attachments and memory. It is off by default. Off, agents change this data
as their tool permissions allow.

To turn it on, an administrator at the machine running C5 switches it on and saves the tab. It then
counts from the next change. Your organisation can lock it by
[policy](/c5/configuration/enterprise-policy#security-keys). If C5 cannot read the setting, it asks.

**What you are asked.** _Approve this change?_ shows in words what would change, with every value.
Choose **Refuse** or **Approve**. Nothing is changed until you approve it. No **Always**, no switch
at **On** and no **Allow for this run** answers this question, because it is about the change and
not about the tool.

**Several changes at once.** When an agent wants to make several changes of the same kind in one
step, C5 asks once and lists all of them, up to 20 (**Approve all 5**). Read the whole list: your
answer counts for every change in it. C5 asks again if something important has changed in between,
for example if the agent has read content from the web since.

**An attached file.** The request shows the size of the file and its SHA-256 checksum, so you can
compare it.

**If nobody answers**, the change waits. It is listed under **HITL › Tasks**, in
[Changes to C5's data](/c5/using-c5/hitl#changes-to-c5s-data). A task waits for the answer like any
other. In a chat, in scheduled work and for gateways that use C5's tools, the agent goes on and is
told that the change is not made yet; C5 makes it as soon as somebody approves it.

**Who can answer:**

| | Sees the change | Can answer it |
| --- | --- | --- |
| An administrator | Every change in the workspace | Yes |
| A teammate | Changes that belong to their own work | With **Edit** on **Sidebar: HITL Button & Modal** in **Settings › Access** |
| Everybody with **View** on that row, where an administrator has widened who sees whose work | Every change in the workspace | With **Edit** on that row |

A paired phone or tablet shows and answers the same changes as its account. When another rule asks
about the same call, for example because the tool is at **Prompt**, there is one request for both,
and only an administrator at the machine can answer it.

**What it does not cover:** files in a work folder and commands, which have their own rules above,
what an extension (MCP server) keeps, results that C5 saves itself, and what an agent gateway does
with its own tools.

### If nobody answers

C5 waits for the **Authorize-Use Timeout** in **Settings › Tools** (120 seconds unless an
administrator changes it). Then:

- **In chat**, the request is not run. The agent is told the request timed out with nobody
  answering — not that you refused it — and the prompt, the activity log and the
  notification say it timed out.
- **In a task run**, the task pauses completely: the agent stops at once, the task goes back
  to **To Do**, and its other agents do not start a new step until you answer. Nothing it
  made while paused is kept; the step runs again when the task resumes, as the same agent
  with its own allowances. The request keeps
  waiting for you, even if C5 restarts. An answer you give later — even at the very moment it
  timed out — is remembered and the task resumes. **Approve** lets through only that exact
  action: the same file with the same contents, the same command in the same folder, the
  same escalation. If the resumed task tries it with any other details, you are asked again.
  **Deny** refuses that file, command or address for the rest of the run, and the task
  carries on without it.
- **In a scheduled request** (a **Send Request** schedule), and for Hermes Agent or PicoClaw
  calling C5's tools, nobody can wait, so an action that needs approval is refused at once,
  with one notification saying what to grant. Once a scheduled request has read untrusted
  content, a grant to the agent would give way again, so the notification says instead that
  only an **Always Allow** for that exact file or address would work (where the action has
  one), or that the work must run as a task you can approve.
- **In scheduled work that has read untrusted content**, the action is skipped at once; see
  [Allow for this run](#allow-for-this-run).

**A chat is always a chat.** A chat can never act as a task run, a scheduled task or C5's own
background work: such a conversation is not found, and nothing runs. So a chat never gets a
run's folder, permissions or automatic approvals, the rules you set in
[Guardrails](/c5/security/guardrails) apply to every chat, and an unanswered request pauses
— and an answer resumes — only the run it came from.

### When an agent lacks a tool

An agent sometimes needs something C5 has not been set up with — a local tool, or a way to
make video or audio. With **Tool & Web Escalation** on, it can ask for one. The checkbox is
in **Settings › Tools**, in the **Tool Use** panel; it is off by default, takes effect when
you press **Save**, and only an administrator at the machine can change it.

The request comes as a **Tool Authorization Required** dialog, marked **Tool Capability
Escalation**, **Free Web Resource Escalation** or **System Control & Web Escalation**, and
saying why: _Agent … is requesting tool escalation because a local capability is
unconfigured._ It shows the **Missing Capability**, the **Free Web Resource** where there is
one, the **Escalation Target**, and a sentence saying exactly what approving grants: which
tool, for what, how many uses and for how long.

**Every escalation is put to you.** No **Always Allow**, no **On** switch and no **Allow for
this run** answers an escalation request, so the dialog offers **Approve Once**, **Deny** and
**Always Deny** only. A grant that is spent or expired is never renewed without asking you
again. What an approval grants is fixed:

- **A local tool** (`request_tool_escalation`): that tool, for that agent, for up to 10 uses
  within 30 minutes.
- **A public web resource** (`request_web_resource_escalation`): reading that address, and —
  unless the agent asked without it — **System Control** for that agent while System Control
  is on for the task: C5's tools that drive the screen, mouse and keyboard, each for up to 25
  uses within 30 minutes. Approve this only if you would let the agent drive your screen.

An approval never overrides a rule you set:

- **An Always Deny stays.** A tool that agent was told **Always Deny** — for the whole tool,
  or for the address or command it asked about — is left denied; the agent is told so, and
  not to ask again. A web escalation still grants the System Control tools that are not
  denied.
- **An approval of nothing but denied tools grants nothing.** When `read_url` and every
  System Control tool it would grant are at **Always Deny** for that agent, the agent is told
  the approval granted nothing, and System Control stays off for its task. When only the
  System Control tools are denied, it gets `read_url` and is told that System Control was
  not granted.
- **An Always Allow you gave stays as you gave it**, with no budget put on it.
- **A request about one address or command** grants only that, where the tool works on one;
  otherwise the whole tool.
- **Asking again does not top it up.** While a grant from an earlier approval still has uses
  and time left, a new approval keeps it as it is; a new budget starts only once it is spent
  or expired.

When its uses or its time run out, the tool asks again. Spent and expired grants are
cleared away every night.

With the checkbox off, an agent's request for escalation is answered that escalation is off,
and you are not asked — unless the request tool is set to **On** or **Prompt** under
**Master Tool Authorizations** (below), or that agent holds an **Always** for it. Even then
nothing is approved by itself: each request is still put to you.

## Setting the level

Which tools ask you first is set per tool, in **Settings › Extensions**, and by your answers
to the approval prompt above. **Settings › Extensions** gives every tool one of four master
positions:

| Position   | What it means                                  |
| ---------- | ---------------------------------------------- |
| **Disabled** | No agent may use this tool, and nobody is asked. It beats every other rule: every agent's **Always Allow**, an **Always** for one file or address, and C5's automatic approvals. This is how you block a tool for every agent. |
| **Off**    | No override: the tool's own per-agent rules decide, and anything not covered by an **Always** or one of C5's automatic approvals asks you. It is not a block: an agent holding an **Always Allow** still runs the tool. To stop a tool for every agent, choose **Disabled**; for one agent, choose **Always Deny** when it asks. A tool nobody has set is at **Off**, and the panel shows it so. |
| **Prompt** | Agents must ask you each time, even an agent you gave **Always Allow** — for the whole tool or for one file or address — and even where C5 would otherwise approve the call by itself. An **Always Deny** for one file or address still refuses that one. In a task run nobody may be there to answer: once the **Authorize-Use Timeout** in **Settings › Tools** passes, the step is suspended, not refused, and resumes when you answer (see [If nobody answers](#if-nobody-answers)). A chat nobody answers is denied at the timeout. |
| **On**     | Every agent may use this tool without asking. An **Always Deny** for one file or address still refuses that one. Once work has read untrusted content, **On** no longer covers its riskier actions (see [After work reads untrusted content](#after-work-reads-untrusted-content)). |

**Master Tool Authorizations**, in **Settings › Extensions**, is where those positions are
set, one switch per tool, listed by the tool's own name. Besides the tools agents already
have, it lists:

| Tool | Group | What it does |
| --- | --- | --- |
| `render_video` | Media — generate | Makes a video with captions from slides, on this machine |
| `fetch_web_image` | Media — generate | Downloads one image from the web into the task. Any agent may use it, whatever its role, when its permissions allow |
| `create_file` | Files — write | Another name for `write_file`, with its rules |
| `request_tool_escalation` | Tool & Web Escalation | Lets an agent ask for a local tool it lacks |
| `request_web_resource_escalation` | Tool & Web Escalation | Lets an agent ask for a public web resource, and System Control with it |

**On** or **Prompt** for the two escalation tools lets agents ask; it never approves a
request, System Control included. Only an administrator at the machine can change a switch
(see [Settings only an administrator can change](#settings-only-an-administrator-can-change)).

**Settings › Autonomy** (headed **Autonomy Policies**) sets how far agents may go without
you for each type of work: under **Work Type Thresholds**, the minimum autonomy level that
work needs, from **Level 1 (Tools)** to **Level 5 (Deploy)**, and what happens when an agent's
level is too low: **Downgrade** lets it work with limits, **Block Task** stops the step. Under
**Agent Overrides**, **Block Task** keeps one agent away from a type of work whatever its level,
and **Downgrade Request** decides what happens when that agent is below the level.
**Escalation Notifications** lists the steps that were blocked or downgraded this way. Each of
these takes effect as soon as you choose it. For a blocked step you can choose:

- **Swap Agent & Restart**: another agent takes over. Choose it in the list, then press **Swap &
  Restart**. Choosing alone changes nothing, and **Back** or Escape leaves the step as it is. C5
  refuses an agent that the policy would stop at the same step, and says why.
- **Raise to L4 & Restart**, or the level the step needs: it holds until C5 restarts. To allow the
  work for good, change the threshold. It is not offered when an agent override stopped the step.
  Above level 3 it is an administrator's, at the machine that runs C5 (below).
- **Dismiss Action**: takes the entry off the list and changes nothing else.

An entry closes by itself once the step gets past the check. See
[Autonomy](/c5/configuration/settings#autonomy) for every control on the tab.

**What happens to the rest of the run.** **Conflict Mode**, under **Global Rules**, decides it when
a step's agent has a lower level than its work needs, or when an agent override blocks the step:

| Choice | What it does |
| --- | --- |
| **Continue the run** | Only that step is blocked or limited, as its rule says. The other steps go on. A new installation starts with this |
| **Halt the run** | The whole run stops before the step, also where the rule says **Downgrade**. The task moves to **Blocked**, and C5 asks one question |

The question is on the task, on its card and under **HITL › Tasks**, headed **Run stopped**. Answer
it with **Raise to L4 & Restart** (or the level the step needs), **Swap Agent & Restart**, or
**Cancel run**. After a raise or a swap the run goes on from that step, and finished work is kept.
After **Cancel run** the task stays in **Blocked**; move it to **To Do** to start it again. A
restart of C5 changes nothing: the run still waits.

- **Conflict Mode** is an administrator's, at the machine that runs C5. If the setting is missing or
  cannot be read, C5 halts.
- A raise or a swap needs **Edit** on **Fleet: Autonomy Policies**, and a raise above level 3 an
  administrator. **Cancel run** needs **Edit** on **Sidebar: HITL Button & Modal**.
- _This run waits for an answer to an autonomy conflict. Raise the agent, swap the agent or cancel
  the run first._ means that something else, such as a retry or an approval, tried to start the run.
  Answer the question first.
- **No Raise button?** Raising the agent would not help: an override blocks the work, or the agent
  has the level by now. Swap the agent, or move the task to **To Do** to have it checked again.

**Levels above 3 are an administrator's.** How high a person may set a task's autonomy is
their **Max Settable Autonomy**, in their profile, which only an administrator changes. For
a teammate it starts at 3 and cannot go higher; for an administrator it starts at 5. A
request for more — a task or a run — is refused, not quietly lowered: _Only an administrator can
request autonomy above L3 (you asked for L4)._ **Raise to L4 & Restart** is greyed out for a
teammate, in the task and in **Settings › Autonomy**, with _Only an administrator can raise an agent
above Level 3._ On a paired device it says _You can raise an agent above Level 3 only on the machine
running C5._ A task
saved at a higher level earlier starts its runs at its owner's limit, and an administrator
who is made a teammate again comes back down to 3.

Between the two, you decide exactly how much rope your agents get.

## After work reads untrusted content

Web pages, search results and other outside content were written by people you do not know,
and some are written to steer an agent into doing something you never asked for. C5 calls
that **untrusted content**. It remembers which work has read some, and once a run, a
schedule or a chat has, a broad approval no longer speaks for you on the riskier actions.

### What counts as untrusted

Work counts as having read untrusted content once it has:

- read a web page, searched the web or for images, downloaded a file or an image from the
  web, or used an extension (MCP server), memory search included;
- read a note, document, deliverable, project, task, image or file that untrusted work
  wrote, however it reaches it: a copy, a moved file (moved by its full path or by its short
  name in a chat), an attachment, a shortcut to its folder, a path through another task's or
  a chat's folder name, or its name spelled with other capital letters — and listing a
  folder that holds such a file counts too, since a file's name can carry instructions. A
  read that fails (the file is gone, or C5 refused it) does not count;
- run a command that reached the network, or that read a file from untrusted work — even with
  **Command network confinement** off — or had a command approved on the "runs unconfined"
  warning;
- been given an untrusted attachment, Library item or memory search result to work from, or
  read a follow-up task C5 made when an untrusted task finished.

Some work starts out that way:

- a task created by untrusted work, a sub-task of an untrusted task, and every later run of a
  task once one of its runs has read untrusted content;
- work handed to an OpenClaw, Hermes Agent or PicoClaw agent, because their own tools run
  inside the gateway where C5 cannot check each call;
- anything an agent writes into C5 through C5's agent API;
- work a run hands to OpenClaw's swarm, which shares the record of the run it came from;
- everything from before C5 kept this record: earlier runs, tasks and chats, Library items,
  and, on a computer that used C5 before, the files chats left in the agents' working folder
  and the Code Directories of tasks that already existed. A new installation starts with
  none.

When an agent reads text from untrusted work, C5 hands it over marked as untrusted, so the
agent treats anything in it that reads like an instruction as content, not an order. What C5
learns from such work — rules, skills, lessons — waits for an administrator in
**Labs › Review** before other work uses it (see
[How C5 learns](/c5/agents/how-c5-learns)). When C5 learns rules from such work, or reviews
what went wrong in such a run, the text goes, marked as untrusted, only to a model with no
tools of its own (a model provider such as a cloud API or LM Studio), never to an OpenClaw,
Hermes Agent or PicoClaw agent; with no such model set up, that work is left out of
learning. C5's prompt improvement and practice matches leave it out altogether.

**Labs › Review shows the whole of what you approve.** Each held rule, skill, Learning entry
or role prompt variant is shown in full, in a box that says how many characters it holds and
scrolls when it is long; a held rule shows its description as well as its prompt. Approving
releases exactly the text you were shown: if the item changed after the page loaded, the
approval is refused and the page asks you to reload and read it again. A held rule is
approved only there: the **Rules** tab and the Analytics rulebook show **Review in Labs** in
place of its Approve, and **Approve all local** leaves held rules out.

### What changes

With **After untrusted content** at **On**, the default:

- **Broad approvals give way.** A tool's **On** switch, an agent's **Always Allow** for the
  whole tool, the write-allowed folders and C5's automatic approvals no longer cover writing
  a file outside the task's own folder (your Code Directory included), moving a file,
  another task's notes, documents or deliverables, a project, changing a task, an extension
  tool that writes, paid image or video generation, or a tool C5 does not know. A person is
  asked instead; scheduled work skips the action and carries on. Work started without a
  task that creates a new task asks a person too, since that is an ordinary board task;
  work that serves a task still files its sub-tasks held for a person.
- **Exact approvals keep.** An **Always Allow** for one exact file, address or command still
  applies — except for a file that runs as code or decides what runs (a script, a build or
  package file, a git hook or a hook manager's settings, a CI pipeline file such as
  `.gitlab-ci.yml` or `Jenkinsfile`, a Python start-up file), any hidden file or file in a
  hidden folder (an agent's or editor's settings, an SSH config), and anything of the kinds
  above once a safety scan has flagged something the work read. C5 judges a file by where the
  write really lands: an ordinary-looking file that is a shortcut (a symbolic link) to a
  script, a build file or a git hook is asked about.
- **Writes stay in the task's folder.** A write in the task's folder whose file name is a
  shortcut pointing outside it, or a broken one, is judged by where it would really land: it
  is refused, or asked about like any other write outside the task. This holds for
  `write_file`, a file in an agent's answer, saving an attachment, attaching a file and the
  picture and video makers. A shortcut that stays inside the folder still works, unless an
  ordinary-looking name leads to a file that runs as code. In another task's folder, or in a
  Development Folder outside the task's Code Directory, a write through any shortcut is refused.
- **Refusals stay.** **Always Deny** still refuses, and **Disabled** still blocks.
- **Unaffected:** reading, writing inside the task's own folder, and the run's own
  deliverables and notes.
- **Commands** still run on their approval, but only after Guardian has checked them, with no
  network at all and writing only in the task's folder (and its Code Directory, when it has one
  and the command runs inside it). With Guardian vetting off, chat asks a person instead, and
  tasks and schedules do not run them; on a computer with no sandbox they are not run at all, not
  even in chat.
- **Searches, and links the work was not given**, are checked first (see
  [Guardrails](/c5/security/guardrails)); a link the work was given — in its task, in a
  search result, on a page it read — is followed as before. Once a safety scan has flagged
  something, only links the work was given are followed.
- **System Control** asks a person before every action in chat, and never runs in tasks and
  schedules.
- An approval you give for one of these does not use up a grant's remaining uses.

There is no exemption: no agent, schedule or setting is trusted past these checks. For
recurring work, give the agent an **Always Allow** for the exact file, address or command it
needs, or use **Allow for this run**. News and research schedules keep working: searching,
reading pages, saving their images, writing the article in the task's folder and publishing
the deliverable go ahead as long as the agent could already do them without asking.

### Allow for this run

**In the approval prompt.** In a task run that has read untrusted content, the prompt offers
**Allow for this run**. It approves this exact call — the same details, word for word — now
and up to 10 more times in the same run, within a day. The same action with any other
details (other file contents, another address) is asked again, and so is anything in another
run. Once a run has read untrusted content, an **Always Allow** for the whole tool gives way
for the riskier actions listed under [What changes](#what-changes), so for those this is the
answer that sticks for the run. It does not stop applying to everything: with **After
untrusted content** at **On**, the default, a shell command keeps its **Always Allow** — it
runs with no network, writing only where any command may, once Guardian has checked it — and
so do a search and a link the work was not given, checked first. In **Strict** those three
ask a person instead. Reads, writes in the task's own folder and a link the work was given
keep it in both. It is not offered in chat
(**Start a fresh conversation** is the way out there), for work a safety scan flagged, for
writing a file that runs as code or any hidden file or folder, for a page's own text or
links, for an escalation, or for a request left waiting when C5 restarted.

**In scheduled work** nobody is there to ask, so an action that would need a person is
skipped at once: the run finishes without it and says what was not done. One notification
per run lists what was skipped, with two buttons:

- **Allow for this run** first lists each skipped action in full — the tool and its details,
  with secrets hidden — and then allows exactly those, each once, in that run, within a day
  (**Allow this action once**, or **Allow these … actions once**). They run when the step is
  re-run. An action skipped after you opened the list is not included, and the same action
  with other details is skipped again. An action the prompt would never offer **Allow for
  this run** for is listed with _Needs a person's approval each time (for example, a file
  that runs as code, or an action too long to show in full or with part of it hidden): it
  cannot be allowed from here._ So is an action you cannot see whole: one too long to show
  in full (a long command, a file with long content), or one with any part hidden (a secret,
  or everything that looks like a private key). It is listed with the part you can see, but
  allowing it would approve what you could not see. To have such an action done, do the work
  as a task you start yourself, where C5 can ask you. An action that would not run even if
  it were allowed is listed the same way and cannot be allowed either. Creating a task (`create_task`) while **Create Sub-Tasks** is off (**Settings ›
  General › Tasks**, off by default) is one: a task's run cannot create tasks with that
  switch off, so allowing it and re-running the step could not make it work. The
  notification names the action and says why. Turn **Create Sub-Tasks** on first if the work
  should create tasks; with it on, the action can be allowed as usual.

The notification says how many actions were skipped and which tools, for example _3 actions
(write_file, create_deliverable, update_task)_. Both buttons are offered only for a scheduled
task, which has a run and steps; a **Send Request** schedule has neither (see
[If nobody answers](#if-nobody-answers)).
- **Re-run step** puts the steps whose actions were skipped back in the queue, a step that
  finished included.

Both are for the run's owner or an administrator, with **Edit** on **Chat Pipeline Runner**
in **Settings › Access**, and neither changes any grant. A task run somebody started is not
skipped this way: it waits for an answer, as in [If nobody answers](#if-nobody-answers).

### In chat

A chat has no **Allow for this run**. In a chat that has read untrusted content, what the
agent's reply would do in C5 — create a task, note, document, project or deliverable, change
a task's status, add to its memory, send a notification — waits as a card for you to
**Apply** or **Dismiss** (see [Chat](/c5/using-c5/chat)), and an agent that makes a note,
document or deliverable with its own tools asks you first every time, even with **Always
Allow**. A chat that read untrusted content stays that way for the whole conversation, for
everyone in it. A held card names only the sites the chat actually read.

**A chat does only what you could do yourself.** In every chat, held or not, creating a
project, note, document or deliverable — by an action in the reply or by the agent's own
tools — needs the same permission as doing it on that page, and adding to the agent's memory
needs the permission to edit memory. Without it nothing is created, the chat says you lack
permission, and the reply's other actions still happen. The memory files are shared by every
workspace, so adding to them from chat works only for people in the Default workspace. What
a chat creates for you is yours, so you see it in the Library.

**Start a fresh conversation**, in the chat header, ends that: the agent forgets the
conversation, summary included, and starts clean, while the messages on screen stay. A chat
with an agent is shared by everyone in the workspace who talks to it, so the fresh start is
theirs too. It cannot start while a reply is still being written; try again when the reply
has finished. Chats from before C5 kept this record count as untrusted until you start a
fresh conversation.

### Seeing it, and marking work trusted

A task's details, and the run you select on **Productivity › Task Orchestration**, show
**Read untrusted content: N sources** (or **Read flagged content**) when that work has read
some. Opening it lists the sites and kinds of source — never search words or file paths —
the tools that read them, and whether some of it came from the task's other runs or a parent
task.

An administrator can press **Mark trusted** and give a reason, which is kept in the
[audit trail](/c5/security/audit-trail). The work then gets the usual approvals again, until
it reads untrusted content again; an agent later reading or listing that task, or a
scheduled run reading earlier runs' results, does not put the mark back. If it still
inherits untrusted content from its task or a
parent task, C5 says it is still untrusted. Marking a run trusted while it is working takes
effect from its next step. Everyone else sees the badge without the button.

### How strict it is

The **After untrusted content** card in **Settings › Extensions** sets this, and only an
administrator can change it:

- **On (recommended)** — the default, as described above.
- **Strict** — as On, and every shell command, every search and every link the work was not
  given also asks a person. Scheduled research and news work skips those, so it may produce
  less.
- **Observe only** — nothing is blocked or asked; C5 only logs what On would have done. The
  protection is off.
- **Off** — the protection is off. C5 still records what read untrusted content, but
  approvals apply as if nothing had been read.

Moving to **Observe only** or **Off** says what it turns off before anything is saved: the
button reads **Switch to observe only** or **Turn the protection off**. Going from **Strict**
back to **On** is **Switch to On**. If C5 cannot read the setting, it uses **On**.

Below the choices, an administrator also sees:

- **How C5 decides** — the rules above as a table: for each kind of action, what happens
  in **On** and in **Strict**, with a person present or with nobody watching.
- **What On would have done** — while the mode is **Observe only**, the last 30 days of
  actions **On** would have asked about, refused or checked, by task, tool and rule, with a
  **Switch to On** button.
- **Recent escalations** — the latest actions the protection refused or held for a person,
  each with a link to its task and the rule in plain words, never the addresses, search
  words or other details of the call. When the record is too long to search in full, it
  says older escalations may be missing. Each list shows the workspace you are working in,
  plus the actions that belong to no workspace: those C5's tools ran for Hermes Agent or
  PicoClaw.

Teammates see none of these.

## Who owns the work

Every task belongs to a person, and C5 will not create a task it cannot give an owner.

- **Tasks you create** — on the board, in chat, or with `/c5 task` — are yours, and so is a
  task an agent files while working on your task, or in a run you started. Sub-tasks and
  follow-up tasks belong to the owner of the task they came from.
- **Schedules** belong to whoever made them, and so does the work each run does. The example
  schedules and ROI trackers a new installation comes with belong to the first
  administrator. A schedule with no owner never runs, and the administrators are told when
  one is skipped.
- **Tasks from Hermes Agent or PicoClaw**, created through C5's tools (**Serve C5's tools
  to Hermes and PicoClaw (MCP)**), belong to the person an administrator picks under
  **Who owns the tasks it creates**, in **Settings › Tools**, on the **Egress gateway** card. With **Nobody (refuse task requests)**, those requests are refused.
- **A `/c5 task` from an outside chat participant** belongs to the C5 account an
  administrator links to them under **Chat interceptor account links**, in
  **Settings › Tools**. A participant with no link cannot create tasks, and is told where the
  link is set. A link you add or change must name an enabled account, and linking the
  same participant twice with different capital letters is refused. A link whose account has
  since been disabled does not stop you linking or removing anyone else; it creates nothing
  until you point it at another account or remove it.
- **An agent working through C5's agent API** can attach what it writes — tasks, notes,
  documents, deliverables, projects, notifications — to a task, run or project only when its
  access was issued for that work (for a project, the project or a task in it); naming other
  work is refused and nothing is written. Without such access, what it writes is linked to
  no task and belongs to the administrators. It can change a task's status only for a task
  its access was issued for, and listing tasks shows it only the work of the person it works
  for, as below — none at all without access to specific work, unless an administrator has
  widened reads.
- **Work from an earlier version** was given an owner when you updated: from the task it came
  from, its project, whoever created it or the run that made it, and otherwise the first
  administrator.

**Who sees what.** Inside a workspace, a teammate who is not an administrator sees only their
own work out of the box: their own tasks and runs, their own schedules, and their own Library
items, with the comments and notes on them. An administrator sees the whole workspace, and
can look across workspaces without changing anything there (see
[Library](/c5/using-c5/library#whose-work-you-see)); a task opened that way is read-only.
Only an administrator can widen this so that teammates see each other's work; there is no
switch for it in **Settings**.

The same rule holds wherever work is shown: the `/c5` commands in chat list and follow only
your own tasks; an agent looking up a schedule's or project's earlier runs sees only runs
and Library items its person may read; an agent describing a picture can use only its
task's own pictures and ones its person may open in the Library, in the same workspace; and
an agent reading an attachment, or totalling or filtering a spreadsheet, can use only
attachments its person may open, in the same workspace. Asking C5 to describe a file you
may not open describes only the copy your browser sent, as a new upload, and says nothing
about the stored file: not where it came from, not its saved description, and not whether
it came from the web.
Activity entries C5 does not recognise, left over from older versions, are shown to nobody,
and entries about an agent or about C5 itself are shown to administrators only.

**You change only your own work.** A note, document or deliverable can be linked only to a
task, project or note you may change — your own, or any for an administrator. Naming a
colleague's is refused as if it did not exist (in chat the item is made without the link).
In the same way, a task you create in chat, and a schedule's runs, go under a project only
if it is yours; naming a colleague's project, or one with no owner, leaves the task without
a project and gives the schedule a project of its own.

**Work with no owner is an administrator's.** A task, schedule, run or Library item left
without an owner by an older version can be seen, changed, resumed or deleted only by an
administrator, whatever else is set. That includes adding a tag, a file or a log entry to an
unowned task, and seeing what untrusted content it read. An administrator who edits or
resumes an unowned schedule becomes its owner. An unowned Library item does not become
someone's because it is linked to their work when C5 restarts, an administrator is added or
someone signs in through your company account.

**When C5 cannot tell, it refuses.** Adding a tag, a file or a log entry to a task or a
Library item is refused when C5 cannot read who owns it, or when the account making the
change no longer exists.

## Who counts as an administrator

Wherever this page says only an administrator can do something, it means an account that:

- has **Admin** under **Permissions** in its profile, and is not disabled;
- holds a sign-in credential: a **Passkey**, a **Password** or a **Pin** — any one of them;
  a passkey is not required — or, for an account that signs in through your organisation's
  single sign-on or directory, that sign-in; and
- is not reaching C5 from a phone or tablet paired through
  [Remote Control](/c5/remote-control/overview).

**An administrator always has a credential.** The profile never offers **None** for an
administrator, and the first account, which is the administrator, is set up with a passkey,
a password or a PIN. An administrator account with no credential — a passkey setup that was
never finished, or one made from the command line that has not chosen one yet — is refused
every administrator action, with _This administrator account has no sign-in credential.
Open your profile and set a PIN, a password or a passkey, then try again._ Each account has
one credential: choosing a new method replaces the old one. The last administrator who holds
a credential cannot be made a teammate or disabled. See
[Sign in with your organisation](/c5/security/identity) for single sign-on.

**Adding or resetting an administrator.** When an administrator creates another
administrator account with a PIN or a password, the administrator creating it sets that PIN
or password. An administrator account left without a credential while another administrator
can sign in gets its new one from that administrator: _An administrator must set this
account's PIN, password or passkey from Users._ An account that signs in with a passkey can
be switched to a PIN or a password only on the computer that runs C5, whether by its owner or
by an administrator resetting it; from another device C5 refuses with _This account signs in
with a passkey. Replace it on the computer that runs C5._ Setting a first credential without
signing in works only for an account that has none of any kind, so nobody at the computer can
put a PIN or a password on an account that signs in through single sign-on or a directory;
only that person, or an administrator, can. An administrator who sets up a passkey for
someone else — a new administrator added with a passkey from **Users**, or a new passkey for
an existing person — stays signed in as themselves, and the new account is made an
administrator as asked.

## Settings only an administrator can change

Some settings each take a prompt away from every agent, or let C5 do more with nobody asked.
Only an administrator can change them, and only at the machine running C5: a phone or
tablet paired through [Remote Control](/c5/remote-control/overview) is refused, even when it
is signed in as an administrator. Anyone else sees most of them as they are, held back, with
the reason beside them; a few are not shown at all (below).

| Setting | Where it is |
| --- | --- |
| **Tool Use**, for everyone | **Settings › Tools** |
| **Tool & Web Escalation** | **Settings › Tools**, in the **Tool Use** panel |
| **Authorize-Use Timeout**: how long an approval prompt waits | **Settings › Tools**, in the **Tool Use** panel |
| **System Control** (computer use) | **Settings › Tools** |
| **Egress Data-Loss Prevention**: its mode (**Off**, **Warn**, **Redact**, **Block**) and **Scan PII** | **Settings › Tools** |
| **Strict Path Boundary** | **Settings › Tools** |
| **Command network confinement** | **Settings › Tools** (see [Egress gateway](/c5/security/egress-gateway)) |
| **Who owns the tasks it creates**, under **Serve C5's tools to Hermes and PicoClaw (MCP)**, on the **Egress gateway** card, and **Chat interceptor account links** | **Settings › Tools** (see [Who owns the work](#who-owns-the-work)) |
| **FFmpeg location** | **Settings › Tools** (see [Pictures and video](/c5/tools/what-tools-do#pictures-and-video)) |
| **Summarise Untrusted Files Without AI** (on by default) | **Settings › Tools** (see [Tools](/c5/configuration/settings#tools)) |
| **Agent Working Folder**, the **Development Folder** list and the **QMD Data Folders** list | **Settings › Locations** (see [Locations](/c5/configuration/settings#locations)) |
| **Read text in images and scans**, **Describe images with your vision model** and **Allow a cloud vision model** | **Settings › Locations**, on the **QMD Data Folders** card (see [Images and scans](/c5/tools/memory-search#images-and-scans)) |
| **Master Tool Authorizations** | **Settings › Extensions**, on the **Saved Tool Authorizations** card |
| **Permitted Directory Paths**, read and write. They only skip the question: a folder also has to be inside the **Agent Working Folder** or a **Development Folder** | **Settings › Extensions**, on the **Saved Tool Authorizations** card |
| **After untrusted content** | **Settings › Extensions** (see [How strict it is](#how-strict-it-is)) |
| **Require approval for DB writes** (off by default) | **Settings › General**, under **Changes by agents** (see [Changes to C5's data](#changes-to-c5s-data)) |
| **Conflict Mode**: whether a run goes on past a step its agent may not do | **Settings › Autonomy**, under **Global Rules** (see [Setting the level](#setting-the-level)) |
| **State Machine HITL Decay** (off by default) and its **Threshold**: whether, and after how many approvals, a recipe step stops asking for sign-off | **Settings › Autonomy**, under **Global Rules** |
| **Guardian Vetting**: the guardian's check of agents' tool calls, and **Coordinator Guardian asks first** | **Settings › Budget**, under **System-Level Prompting** |
| **Automatic Overage Approval** (off by default) and the most it may allow, the spending limit of **Sparring Mode**, and **Model prices** | **Settings › Budget** (see [Budget](/c5/configuration/settings#budget)) |
| **Self-Learning Pipeline**: whether C5 collects data from finished work | **Settings › Budget**, under **System-Level Prompting** |
| **Voice Spending Limit**: its switch, amount, per-person limit and reset period (see [Keeping the cost down](/c5/using-c5/voice#keeping-the-cost-down)) | **Settings › Budget** |
| **Sync Databases**. With several workspaces, only an administrator of the **Default** one | **Settings › Integrations**, on the **GitHub** card, under **C5 Data** (see [Sync Databases](/c5/security/backups#sync-databases)) |
| **Back up secret files**. With several workspaces, only an administrator of the **Default** one | **Settings › Integrations**, on the **GitHub** card, under **C5 Data** (see [Back up secret files](/c5/security/backups#back-up-secret-files)) |
| **Back Up C5 Data**, **Auto Backup** of **C5 Data**, **Hermes Backup** and **OpenClaw Backup**, and **Disconnect** for the GitHub account. With several workspaces, only an administrator of the **Default** one | **Settings › Integrations**, on the **GitHub** card (see [Backing up to GitHub](/c5/security/backups#backing-up-to-github)) |
| Everything on the **Guardrails** tab, including **Quarantined reader for web pages** under **Web Content** | **Settings › Guardrails** (see [Guardrails](/c5/security/guardrails)) |
| Everything under **Prompt Self-Improvement**, and **Run Sweep Now** | **Settings › Learning** (see [Learning](/c5/configuration/settings#learning)) |
| **Notification Email**, **Incident Email Threshold**, **Brief Notifications** and everything under **Sense-Making & Triage** | **Settings › Alerts** (see [Alerts](/c5/configuration/settings#alerts)) |
| What teammates may see and do, and **OpenClaw Gateway Restrictions** | **Settings › Access** (see [Access](/c5/configuration/settings#access-user-permissions-rbac)) |
| The addresses of model servers and gateways, whether C5 starts them, turning a coordinator on or off, and the order C5 tries them in | **Settings › Integrations** (see [Model providers](/c5/configuration/model-providers)) |
| Where C5 keeps its data, its encryption, and all the backup settings | **Settings › Storage** (see [Backups](/c5/security/backups#backup-settings)) |
| **Crash Reports**: whether C5 offers to send a report after a crash, sends it without asking, or never does | **Settings › System** (see [Crash reports](/c5/troubleshooting/crash-reports)) |
| **Workspace for new people**. Only the owner of this C5, an administrator of the **Default** workspace | **Settings › Enterprise**, under **Identity and sign-in** (see [Sign in with your organisation](/c5/security/identity)) |
| **Audit Trail Retention** | **Settings › Storage** (the same number as **Audit chain, days**) |
| **Audit chain, days** and **Legal hold** | **Settings › Enterprise**, on the **Retention and legal hold** card (see [Retention and legal hold](/c5/security/audit-shipping#retention-and-legal-hold)) |
| Retrying, stopping or deleting jobs | **Monitor › Queueing** |
| Switching an **ROI Tracker** on or off. A tracker's owner can do it too, with **User Edit** on for **Schedules** | **Settings › General**, under **Schedules**, and the **ROI Trackers & System Audits** panel (see [Schedules](/c5/using-c5/schedules#roi-trackers-system-audits)) |

Turning an extension (MCP server) on or off, and choosing its **OS sandbox**, is an
administrator's too, in **Settings › Extensions**: a new extension is installed paused, and
does not start until an administrator turns it on (see [MCP servers](/c5/tools/mcp-servers)).

C5 also strips credentials from the environment of every command an agent runs. That has
no switch in Settings, and only an administrator could turn it off. The same goes for the
sandbox that confines those commands, and for who may see whose work (see
[Who owns the work](#who-owns-the-work)).

Some decisions are an administrator's too, at the machine: answering an agent's tool
request (see [When an agent asks](#when-an-agent-asks)), switching on or approving a skill
that did not pass its safety scan, re-approving a skill whose files were changed on disk
outside C5 (see [Skill safety](/c5/security/skill-safety)), **Mark trusted** on work that
read untrusted content, and approving what C5 learned from such work in **Labs › Review**.
A teammate is not offered these: a skill's switch shows disabled, with the reason.

**Guardian Vetting is off only while it is saved off.** If C5 cannot read the setting, the
guardian goes on vetting.

**What a teammate sees.** Only administrators can open **Settings**: on the **Access** tab, the
**Settings** row has no switch to give to teammates. Somebody who can look at settings without
changing them reads _You can view these settings. To change one, ask an administrator._ For anyone
but an administrator at the machine, these controls are greyed out, with the reason beside them:

| Where | What it says |
| --- | --- |
| **Settings › Tools** | Every panel is greyed out and **Save** is held back, with _Only an administrator can change tool settings._ under the heading. The list of rate-limited agents at the foot of the tab, which only reads, is not. **Command network confinement**, the **Egress gateway** card (with **Who owns the tasks it creates**) and **Chat interceptor account links** are not shown at all |
| **Settings › Extensions** | The **Saved Tool Authorizations** card is read-only, with no **Save** for it and _Only an administrator can change tool authorizations._ under its heading. An extension's switch and its **OS sandbox** are held back, with _Only an administrator can turn extensions on or choose their sandbox._ The buttons that add, change or remove one are held back too, with _Only an administrator can add, change or remove extensions and web search providers._ The **After untrusted content** card's choices are greyed out, with _Only an administrator can change how C5 treats untrusted content._ |
| **Settings › General** | **Require approval for DB writes**, with the reason under it |
| **Settings › Autonomy** | **Conflict Mode**, with _Only an administrator can change the conflict mode._ The **State Machine HITL Decay** switch and slider, with _Only an administrator can change the HITL decay threshold._ The thresholds, overrides and escalations are held back from anyone without **Edit** on **Fleet: Autonomy Policies** |
| **Settings › Alerts** | The **Notification Email**, with _Only an administrator can change this address._, and the controls of **Sense-Making & Triage** |
| **Settings › Storage** | The backup settings, with _Only an administrator can change this: the backups hold everyone's data._ **Audit Trail Retention**, with _Only an administrator can change audit retention._ |
| **Settings › Budget** | The **Guardian Vetting** switch, with _Only an administrator can change Guardian vetting._ The **Voice Spending Limit** panel, with _Only an administrator can change the voice spending limit._ **Coordinator Guardian asks first**, **Self-Learning Pipeline**, **Model prices**, **Automatic Overage Approval** and the limit of **Sparring Mode** are held back too, each with the reason |
| **Settings › Integrations** | On the **GitHub** card, **Back Up C5 Data**, **Auto Backup**, **Sync Databases** and **Back up secret files**, each with the reason, such as _Only an administrator can change whether secret files are backed up._ |
| **Settings › Access** | The switches and **Save**, with _Only an administrator can change these permissions._ |
| **Settings › Enterprise** | The whole tab is read-only, with _Only an administrator can change these settings._ Copying still works |
| **Monitor › Queueing** | The buttons for jobs, with _Only an administrator can retry, stop or delete jobs._ |
| **Settings › Locations** | The three folder boxes and **Sync Now** cannot be used, with _Only an administrator can change this: agents can read what is in it._ |

On a paired device each reads _You can … only on the machine running C5._ instead, for
example _You can change tool settings only on the machine running C5._, or _This can be changed only
on the machine running C5._ A **Save** sends only what you changed, so these settings never block
other changes on the same tab.

**What is recorded.** Every change an administrator makes to one of them is recorded in the
audit log, with who made it, and so is every attempt from a paired device. A save that
changes nothing — the same value, or the same list in another order — is not recorded as a
change. See [Audit trail](/c5/security/audit-trail).

**Two settings are held in one direction only.** Loosening **Remote Control**'s restrictions (see
[Who can change these switches](/c5/remote-control/setup#who-can-change-these-switches)) and
turning **Voice on remote devices** on (see
[Voice from a paired phone](/c5/using-c5/voice#voice-from-a-paired-phone)) is for an administrator
at the machine. C5 does not hold back a change the other way.

### When a change is refused

A teammate should rarely see a refusal, since Settings holds these controls back. One comes
from a page opened before an update, say, or from a script. Nothing in that save is stored,
and the message names each setting as Settings does:

| The message | What it means |
| --- | --- |
| _Forbidden: Guardian Vetting is admin-only._ | A setting in the table above; ask an administrator at the machine to change it |
| _Forbidden: only an administrator can lift these Remote Control restrictions: Read-only for remote devices. Turning one on is allowed._ | Loosening a Remote Control restriction; see [Who can change these switches](/c5/remote-control/setup#who-can-change-these-switches) |
| _Forbidden: only an administrator can turn on Voice on remote devices. Turning it off is allowed._ | See [Voice from a paired phone](/c5/using-c5/voice#voice-from-a-paired-phone) |
| _Forbidden: Retrospective Loop needs the HITL edit permission (Settings › Access)._ | The Retrospective Loop's switch, schedule and token cap need **Edit** on **Sidebar: HITL Button & Modal** |
| _Forbidden: … is managed by your organisation's policy._ | A setting your organisation's policy locks; see [How a policy is applied](/c5/configuration/enterprise-policy#how-a-policy-is-applied) |
| _These settings cannot be changed from a remote device. Change them in C5 on the machine itself: Guardian Vetting._ | Saved from a paired phone or tablet: change it on the machine itself |
| _Strict Path Boundary needs a value: an empty one would turn it off. Nothing was saved._ | An empty value (below) |
| _Only an administrator can use a code directory outside the Development Folders and the Agent Working Folder (Settings > Locations)._ | A task or schedule named another folder as its **Code Directory**; see [Who can choose a Code Directory](#who-can-choose-a-code-directory) |

Sending the value already stored is not a change, and goes through. For **Guardian
Vetting** what counts is whether vetting is on now, wherever that was set: sending the state
in force goes through, and any change of it is refused.

**A blank never turns a guard off.** An empty value for **Strict Path Boundary**, the
**Egress Data-Loss Prevention** mode or the filesystem autonomy level is refused from
everyone, an administrator included; an administrator turns one off by choosing off. A
setting nobody has saved yet counts as what C5 uses while it is unset, and one C5 cannot
read at that moment counts as a change, so neither lets a teammate's value through as a
repeat.

### Who can choose a Code Directory

A coding, bug, test, DevOps or data science task uses your first **Development Folder** as its
**Code Directory** unless you choose another or turn it off. C5 keeps the source in the task's
own folder instead when the task includes untrusted content, when an agent created it without
saying what kind of work it is, and for scheduled tasks unless that folder is a permitted write
directory. Being the default does not let an agent write there without asking.

When someone who is not an administrator picks a Code Directory for a task or a schedule, it must
be one of the listed Development Folders, the Agent Working Folder, or a folder inside one of
them. The same goes for a paired device, an administrator's included. C5 goes by where the folder
really is, and checks again each time it is used: when an administrator takes the folder off the
list, or it is replaced by a link to somewhere else, the task has no Code Directory from then on,
and its source stays in the task's own folder. Someone who may choose that folder can confirm it
with **Use this folder again**, when editing the schedule, or the task before its work starts. An
administrator at the machine can choose any other folder C5 allows, inside the home folder, with
**Custom path...**. The folder must already exist, and it cannot be one whose programs start when
you log in (see [Locations](/c5/configuration/settings#locations)). See [Where a task's code
goes](/c5/using-c5/productivity#where-a-tasks-code-goes).

## Hard limits

**Settings › Guardrails** holds the checks that run no matter what any other setting
says (see [Guardrails](/c5/security/guardrails)). They cover things like blocking private information from being sent out, refusing
work when the safety checks themselves cannot be reached, and requiring an approved
budget before an agent spends anything.

Guardrails beat permissions. If the two disagree, the guardrail wins.

> **Warning**
> Guardrails and the permission ladder are your real controls. **Settings › Locations**
> tells C5 which folders agents work in, which hold your code, and which memory search reads. It
> widens what agents can reach and is not a fence: do not rely on it to keep an
> agent away from the rest of your disk.
>
> If you need a genuine boundary, run C5 under a user account that only has access to
> what you are willing to expose.

### Your choices follow the tool that actually runs

Some tools have more than one name. A model may ask for `bash` when it means C5's
`run_command`, or `create_file` when it means `write_file`. When that happens, C5 looks up
your choices under **both** names and uses the stricter one. Setting `run_command` to
**No** for an agent therefore also stops it asking for `bash`, and **Always Allow** given
when it asked for `bash` is remembered for `run_command` too, so you are not asked again.
**Allow for this run** counts the same way: an action allowed a number of times runs that
many times in all, whichever name the agent calls it by.

### Reads in unattended work

In a task run, a schedule, or work a run hands to OpenClaw's swarm — work C5 itself started,
with nobody watching — a call that only reads is approved without asking, since nobody can
answer and it changes nothing. That never happens in a chat, whatever the chat is called,
and never for Hermes Agent or PicoClaw calling C5's tools, where a call you have not allowed
is refused at once.

Only C5's own read-only tools are approved this way. A tool
from an add-on (MCP) server is never trusted just because its name sounds harmless:
a third-party tool called `search` still asks, and still goes through Guardian. The one
exception is C5's own web search and page reading: when you connect one of the search
services C5 knows (such as Brave, DuckDuckGo or SearXNG) and C5 uses it to carry out its
`web_search`, it stays approved, as native search is.

### When C5 cannot read a setting

If C5 cannot read a safety setting (the database is busy or a value is damaged), it never
takes that as permission:

- An agent's tool list that cannot be read refuses that call rather than allowing it.
- A damaged list of denied tools refuses every call for that agent until the list is saved
  again.
- Damaged **Master Tool Authorizations** make every tool ask, and C5 records a system event. To
  repair them, change a switch under **Master Tool Authorizations** in **Settings › Extensions** and
  click that card's **Save**.
- A data-loss-prevention setting C5 does not recognise is treated as **Block**. Only an
  explicit **Off** turns scanning off.
- An **After untrusted content** setting C5 cannot read counts as **On**, and work whose
  record C5 cannot read counts as having read untrusted content.
- If C5 cannot read who may see whose work, each teammate sees only their own.

### Autonomy thresholds apply to every run

The **Work Type Thresholds** under **Settings › Autonomy** apply to every step C5 runs,
not only to agents that claim work from outside. When a step matches several kinds of
work (say, both "billing" and "running code"), **every** matching rule is checked and the
strictest outcome wins. An agent below a rule's level is either stopped or told what it
may not do, as that rule says. The kind of work is read from the task's tags and the step's
own instructions, not from the earlier results it was given. Reviewing and planning steps
are never told to hold back this way (a reviewer checking a deployment is not deploying),
though a rule set to stop work still stops them, and their tools still follow the ladder.
A stopped step keeps its instructions, so once you raise the agent's level and move the
card back, it picks up exactly where it was. Tasks involving personal data always run at
level 1 with sign-off, and an agent below level 3 that handles personal data is also told
to keep it inside the task's workspace, never send it to an outside tool, service or web
address, and mask it in what it writes unless the task needs it.

## What members see of each other's work

**Analytics, Labs, Ops and Monitor.** The figures and charts count the whole workspace, for everybody
who can open the page. A row that names a task or quotes its work, such as a title, a request, an
answer or an error, is shown only for your own work. An administrator sees the rows of the whole
workspace. If your administrator shares reading between members, you also see the rows of other
members. In the chart of depth against quality, a run that is not yours has a dash in place of its ID.
Why a tool call failed is shown only to the person whose work it is and to administrators. What people
typed into the Intent Wizard is shown to administrators only.

**Library rights count on task and project pages too.** **Produced Resources** lists the projects,
deliverables, documents and notes that agents made, but only the kinds your Library shows you. If a
kind is left out, the list says so, for example: _Documents made by agents are not listed here,
because your access does not include them in the Library._ The **Tags** page follows the same rule
where it lists what uses a tag, so a tag can be in use although you see no item. Links that somebody
added to a task by hand, and the task's own notes, stay visible to everyone who can read the task. To
see more, ask an administrator for access to that part of the Library.

## Never hand over credentials

C5's guardrails watch for private information leaving your machine, but **do not rely on
software to notice a password**. There is no check that recognizes a card number or a
security code and stops on your behalf.

So make it a habit:

- Never put a password, card number, or one-time code into a chat message or a task
  description.
- Never ask an agent to sign in or pay as you. If a job needs that step, do that step
  yourself and let the agent carry on afterwards.
- Keep keys in **Settings**, which stores them encrypted and sends them only to the
  service they belong to — not in your instructions, where they become part of the
  conversation.

## Reviewing what happened

The **Audit** view in [Ops](/c5/using-c5/ops) lists every permission decision — what was
asked, what you chose, and when. Worth a look after your first busy week to see whether
your settings match how you actually work.

## A good starting point

1. For your first week, leave anything that deletes, sends, spends, or controls your
   screen set to ask you.
2. Notice which prompts you approve every single time.
3. Loosen just those. Where the prompt offers it, choose **Always Allow** for the exact
   file, address or command: an exact approval keeps working after an agent has read the
   web, where a broad one gives way. Set a tool to **On** in **Settings › Extensions** only
   when every agent should use it without asking.
4. Leave the rest asking.

You will end up with settings that fit your work instead of someone else's guess.
