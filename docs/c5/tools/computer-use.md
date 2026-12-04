---
title: Computer use
description: Let an agent see your screen and control your mouse and keyboard.
order: 3
---

# Computer use

**Computer use** lets an agent look at your screen and control your mouse and keyboard,
the way a person would.

It is the most powerful thing C5 can do, and the one to be most careful with.

## When it is useful

Most work does not need it. Reach for computer use when a program has no other way in:

- An old desktop program with no way to connect to it
- A website that only works by clicking through it
- Copying information between two programs that do not talk to each other
- Anything where "just click these buttons in order" is the real task

If a tool or integration can do the job instead, use that. It is faster and safer.

## How it works

The agent takes a picture of your screen, decides what to do, then moves the mouse or
types. Then it looks again to see what happened, and repeats.

You can watch it happen: it works on your real screen, not hidden away in the background.

## Turning it on

Computer use is **off** until an administrator turns it on. Even then, tasks, the
**Create Task** card and schedules leave it off until someone chooses it for them (see
[Tasks, chats and schedules](#tasks-chats-and-schedules)).

1. Go to **Settings › Tools**.
2. Turn on **System Control** (_Permits agents to interact with the OS and GUI visually via
   MCP._) and press **Save**. It needs global **Tool Use** on; while that is off the switch
   is greyed out. Only an administrator at the machine running C5 can turn it on or off: for
   a teammate who may change other settings, or on a paired phone, the whole tab is greyed
   out with the reason under its heading (see
   [Settings only an administrator can change](/c5/security/permissions#settings-only-an-administrator-can-change)).
   The panel under the switch shows how System Control stands; its safeguards are set on the
   **Guardrails** tab, under **Computer Use (System Control)**. The switch, and the System
   Control options on tasks, schedules and the chat's task card, always show it the way C5
   enforces it, even for a setting saved long ago in an unusual form.
3. In **Settings › Extensions**, under **Master Tool Authorizations**, leave the **System
   Control** tools at **Off**, so an action asks you unless you gave that agent an **Always
   Allow** for it, or set them to **Prompt** so they ask every time, even where you once
   chose **Always Allow**. **Disabled** blocks them for every agent. Avoid **On**: it lets
   every agent act without asking, in work nobody is watching too. Only an administrator
   can change these. See [Permissions](/c5/security/permissions).

Your operating system will also ask for permission the first time. That is normal — the
operating system protects screen access and input control by design.

Turning System Control on starts System Control's own programs, as long as they are
switched on in **Settings › Extensions**, and turning it off stops them. It never starts an
extension that is waiting for an administrator: not one whose name only makes it look like
part of System Control, and not System Control's own program re-installed with a different
command. Such an extension stays paused until an administrator turns it on in
**Settings › Extensions** (see [Checking it worked](/c5/tools/mcp-servers#checking-it-worked)).

## Tasks, chats and schedules

The switch in **Settings › Tools** is the master switch. A task or a schedule also has a
System Control option of its own, and its actions run only while both are on; otherwise
they are refused at once, and nobody is asked. Turning the master switch off stops System Control everywhere, whatever
a task's own option says.

- **In a chat**, the agent you are talking to can use System Control while the master switch
  is on.
- **A task** has a **Computer Control** switch under **Agentic Features**, shown while
  System Control and the task's **Tools** are on. It starts off on a new task, unless an
  administrator has turned on **Manual task default**. A task that never had it set is off.
- **The Create Task card** in a chat has a **System Control** option, shown while System
  Control and the card's **Tools** are on. It starts off, and switches itself on only for the
  kinds of request an administrator has chosen: **Chat context-aware default** turned on,
  and the kind ticked under **Chat** in **Settings › Tools**. Out of the box that is off, with
  none ticked. Writing "no computer use" in your request keeps it off. A task an agent creates
  for you from a chat gets System Control by the same rule — except one held for your
  approval after the chat read outside content: a task you apply from such a card never gets
  System Control from the chat default, so switch it on on the task if you want it.
- **A schedule** has a **System Control** box in **Add Schedule** and **Edit Schedule**. It
  is off for every new schedule, and greyed out while System Control is off (see
  [Schedules](/c5/using-c5/schedules#system-control)).
- **An escalation you approve** — an agent asking, through **Tool & Web Escalation**, for a
  public web resource and System Control with it — also switches System Control on for that
  task, still only while the master switch is on (see
  [When an agent lacks a tool](/c5/security/permissions#when-an-agent-lacks-a-tool)).

**Manual task default** and **Chat context-aware default** are on the **Guardrails** tab,
under **Computer Use (System Control)**. Only an administrator at the machine running C5 can
change them, the **Chat** choices, or the master switch.

## Staying in control

- **Approve each action.** An action asks you first, with a screenshot of what the agent is
  about to act on, unless you gave that agent an **Always Allow** for it.
- **Watch it work.** You see every action as it happens.
- **Stop any time.** Click **Stop** and it ends. Note that moving your own mouse does
  *not* interrupt it — the agent and you share one pointer, so use the Stop button rather
  than trying to wrestle it.
- **Web addresses need an allowed host.** An action that names a web address runs only if
  the address's host is on **System Control allowed hosts**, on the **Guardrails** tab. The
  list starts empty, so every address is refused until an administrator adds its host. When
  one is refused, administrators get a notification with an **Allow _host_ for System
  Control** button. If one run has several refused hosts in a short time, a single warning
  comes instead, without the button: check the run before allowing anything. An address
  counts however it is written: with or without `http://` or `https://` (`example.com/page`
  typed into a browser's address bar), with another prefix, or as an IP address. Text that
  looks like an address, such as a file name (`report.pdf`), is checked as one too: add the
  host, or type it another way. C5 sees only addresses written into the action itself, not
  where a click takes a program, so treat this as a backstop, not a fence. See
  [Guardrails](/c5/security/guardrails#3-system-control-guardrails).
- **When nobody can answer.** In a task run, an action that needs your approval waits for
  it. A **Send Request** schedule cannot wait, so an action is refused unless it is already
  approved, and an **Always Allow** for the whole tool counts there only if it was set to
  last **1 hour** or **10 uses** (**Require a budgeted grant**, on by default).
- **After untrusted content.** With **After untrusted content** in **Settings › Extensions**
  at its default, **On**, once a chat has read a web page, search results or other outside
  content, every System Control action asks you, even one you gave an **Always Allow**. A
  task run or a schedule that has read such content cannot use System Control at all. See
  [After work reads untrusted content](/c5/security/permissions#after-work-reads-untrusted-content).

> **Danger**
> Never let an agent type a password, a card number, or a security code on your behalf.
> If a task needs those, do that part yourself. C5 is built to ask you rather than
> handle them, but the safest habit is to keep credentials out of any automated flow.

## Good habits

- **Try it on something harmless first** so you can see how it behaves.
- **Close what it does not need.** Fewer open windows means fewer mistakes.
- **Be exact.** "Click the blue Export button at the top right" beats "export it."
- **Do not walk away** the first few times you use it.
- **Keep approvals short.** When you choose **Always Allow** for a System Control action,
  set **“Always” lasts** to **1 hour** or **10 uses** rather than **Forever**.

## What gets recorded

Every action is written down: what was clicked, what was typed, what was on screen. You
can review it afterwards in the task's history.

Screenshots are stored on your computer, in your data folder, along with the rest of your
work. See [Local encryption](/c5/security/encryption) for how that folder is protected —
and what that protection does not cover.

## Where to go next

- [Permissions](/c5/security/permissions) — where the limits are set.
- [Guardrails](/c5/security/guardrails#3-system-control-guardrails) — System Control's own
  safeguards and its allowed hosts.
- [What tools do](/c5/tools/what-tools-do) — the safer alternatives to reach for first.
- [AI automation on your own computer](https://growther.si/ai-automation-on-your-computer) — on
  growther.si: tools first, screen last, and the approvals around it.
