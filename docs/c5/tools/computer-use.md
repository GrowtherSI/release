---
title: Computer use
description: Let an agent see your screen and control your mouse and keyboard.
order: 4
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

You can watch it happen: it works on the real screen of the computer C5 runs on, and on no other
screen. There is no virtual machine around it, and nothing is hidden away in the background. What you
approve really happens on that computer.

System Control needs **macOS**. C5 has none for Windows and Linux, so an agent there cannot act on the
screen.

For goals that take several steps, C5 can also use **Agent-S**, a program you install yourself. It
plans the steps, and C5 carries them out. See [Agent-S](/c5/tools/agent-s).

## Turning it on

Computer use is **off** until an administrator turns it on. Even then, tasks, the
**Create Task** card and schedules leave it off until someone chooses it for them (see
[Tasks, chats and schedules](#tasks-chats-and-schedules)).

1. Go to **Settings › Tools**.
2. Turn on **System Control** (_Permits agents to interact with the OS and GUI visually via
   MCP._) and press **Save**. It can be turned on only while **Tool Use**, on the same tab, is
   not **OFF**; it can be turned off at any time. Only an administrator at the machine running
   C5 can turn it on or off: for anyone else, and on a paired phone, the whole tab is greyed
   out with the reason under its heading (see
   [Settings only an administrator can change](/c5/security/permissions#settings-only-an-administrator-can-change)).
   If your organisation's policy decides it, nobody can change it here.
3. In the panel that opens under the switch, press **Install & Verify**. C5 checks what System
   Control needs, and the button then reads **Installed & verified**. The panel also shows how
   System Control stands, which driver plans the steps (**C5-native** or **Agent-S**) and which
   policy engine is used. The safeguards and the driver are set on the **Guardrails** tab, under
   **Computer Use (System Control)**.
4. In **Settings › Extensions**, under **Master Tool Authorizations**, leave the **System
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

### If System Control says it is off until you choose

System Control works only on this computer's own screen. Working in an isolated virtual machine is
not offered. A computer that is set to the virtual machine is not switched over by itself: System
Control stays off, and **Settings › Tools** says why, with a link **Open Guardrails**.

1. Sign in as an administrator, at the computer that runs C5.
2. Open **Settings › Guardrails** and go to **Computer Use (System Control)**.
3. Under **System Control is off until you choose**, tick **Use System Control on this computer's own
   screen**.
4. Press **Save**.

If the **System Control** switch in **Settings › Tools** is on, System Control starts at once. If the
switch is off, it stays off until you turn it on.

Tick the box only if that is what you want: the agent then uses the real mouse, keyboard and screen of
this computer. If you do not want that, leave the box empty and turn **System Control** off in
**Settings › Tools**.

You see the box only on a computer that is set to the virtual machine, or while C5 cannot read the
settings file `guardrails.yaml`. In that case C5 does not know what was chosen. **Settings ›
Guardrails** shows where the file is: repair it, or set everything there again and press **Save**.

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

### When the switch is greyed out

System Control can be on in **Settings › Tools** and still be kept off. The switch on a task, on a
schedule and on the **Create Task** card then shows off and cannot be changed, and the reason is
written next to it:

- _System Control is off because C5 cannot read guardrails.yaml, so it does not know what was chosen
  for System Control. An administrator can repair the file or replace it in Settings > Guardrails._
- _System Control is off until an administrator chooses it for this computer's own screen, in
  Settings > Guardrails. The isolated virtual machine it could be set to is no longer offered._

An administrator settles both as in
[If System Control says it is off until you choose](#if-system-control-says-it-is-off-until-you-choose).
What you chose for a task or a schedule is kept, and counts again as soon as the reason is gone. You do
not need to reload the page.

It is the same for work that has already started. If System Control goes off while an action waits for
your approval, the action does not run, even if you approve it, and the agent is told why.

## Staying in control

- **Approve each action.** An action asks you first, with a screenshot of what the agent is
  about to act on, unless you gave that agent an **Always Allow** for it. An **Always Allow**
  that lasts **Forever** counts only in a chat. In a task or a schedule, only one limited to
  **1 hour** or **10 uses** counts.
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
- **When nobody is watching.** Every task counts as work nobody is watching, whether you, a
  schedule or an agent started it. An action that needs your approval waits for it there. A **Send
  Request** schedule cannot wait, so an action is refused unless it is already approved. In
  both, an **Always Allow** for the whole tool counts only if it was set to last **1 hour**
  or **10 uses**. That is **Require a budgeted grant** on the **Guardrails** tab, on by
  default. The next point limits such work further. See
  [Let scheduled work use System Control](#let-scheduled-work-use-system-control).
- **After untrusted content.** A web page, search results and other outside content can hold text
  written to steer an agent. **A picture of your screen counts as such content too**, and so does
  any other answer from System Control. **After untrusted content** in **Settings › Extensions**
  decides what happens then. At **On**, the default, or **Strict**:
  - **In a chat**, every further System Control action asks you, even one you gave an **Always
    Allow**.
  - **In a task or a schedule**, every further System Control action is refused, whatever you
    allowed. So such work can do no more on the screen once it has looked at it.

  See
  [After work reads untrusted content](/c5/security/permissions#after-work-reads-untrusted-content).

> **Danger**
> Never let an agent type a password, a card number, or a security code on your behalf.
> If a task needs those, do that part yourself. C5 is built to ask you rather than
> handle them, but the safest habit is to keep credentials out of any automated flow.

### Let scheduled work use System Control

> **Warning**
> With **After untrusted content** at **On** or **Strict**, a task or a schedule gets one action from
> System Control. After that everything on the screen is refused, because the answer of the first
> action already counts as untrusted content. Work that has to look, click and look again belongs in a
> chat, where you can answer. Only **Observe only** or **Off** lift this limit, for all your agents and
> all their tools, and the protection is then gone. We recommend that you leave it on.

An **Always Allow** that lasts **Forever** does not count when nobody is watching. This is true for
every task and every schedule, while **Require a budgeted grant** on the **Guardrails** tab is on, as it
is by default. Give a limited one instead. It takes the place of the one that lasts forever.

**In a task**, a scheduled one too, the agent asks and the task waits for your answer. If the agent has
an **Always Allow** without a limit, the question says so. Choose **Always Allow** and set **“Always”
lasts** to **1 hour** or **10 uses**. The agent can then use that tool without asking until the time
or the uses run out.

**A Send Request schedule** cannot ask. Give the limited one beforehand, in a chat:

1. If you gave the agent an **Always Allow** for the tool before, remove it: open **Settings ›
   Extensions**, find it under **Per-Agent Tool Authorizations** and choose **Remove Rule**. While it
   is there, C5 does not ask you in a chat.
2. In a chat, ask the agent for a System Control action. When C5 asks for your approval, choose
   **Always Allow** and set **“Always” lasts** to **1 hour** or **10 uses**.

The schedule can use System Control until that runs out, within the limit above. Its own **System
Control** box must be on too.

A System Control tool set to **On** under **Master Tool Authorizations** runs without asking here
too, for every agent. Leave it at **Off** if you want to be asked.

## Good habits

- **Try it on something harmless first** so you can see how it behaves.
- **Close what it does not need.** Fewer open windows means fewer mistakes.
- **Be exact.** "Click the blue Export button at the top right" beats "export it."
- **Do not walk away** the first few times you use it.
- **Keep approvals short.** When you choose **Always Allow** for a System Control action,
  set **“Always” lasts** to **1 hour** or **10 uses** rather than **Forever**.
- **Close what is private.** The pictures go to the model your agent works with. If that is a cloud
  model, they leave your computer.

## What gets recorded

Every action is written down: what was clicked, what was typed, what was on screen. You
can review it afterwards in the task's history.

Screenshots are stored on your computer, in your data folder, along with the rest of your
work. See [Local encryption](/c5/security/encryption) for how that folder is protected —
and what that protection does not cover.

## Where to go next

- [Agent-S](/c5/tools/agent-s) — a second way to plan longer jobs on your screen.
- [Permissions](/c5/security/permissions) — where the limits are set.
- [Guardrails](/c5/security/guardrails#3-system-control-guardrails) — System Control's own
  safeguards and its allowed hosts.
- [What tools do](/c5/tools/what-tools-do) — the safer alternatives to reach for first.
- [AI automation on your own computer](https://growther.si/ai-automation-on-your-computer) — on
  growther.si: tools first, screen last, and the approvals around it.
