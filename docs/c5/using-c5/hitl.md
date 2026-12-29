---
title: Human review (HITL)
description: The HITL window, where C5 waits for a person — tasks paused for your sign-off, the guardian's blocked tool calls, the questions that teach the classifier, and the review queues of C5's self-improvement.
order: 11
---

# Human review (HITL)

Some things C5 will not decide alone. A task can pause until someone signs it off, the
guardian can block an agent's tool call, and C5's self-improvement proposes rules and
training examples for an administrator to confirm. All of them wait in one place: the
**HITL** (human-in-the-loop) window. An agent's request to use a tool is answered in a
prompt of its own instead (see
[When an agent asks to use a tool](#when-an-agent-asks-to-use-a-tool)), with one exception: a
[change to C5's data](#changes-to-c5s-data) that waits for approval is listed here too.

## Opening it

The window opens from the **clipboard** button at the bottom of the sidebar, between the
**Options** menu (`⋮`) and the notification bell. Hover it for a summary (_3 pending items
require your review._, or _No pending approvals — pipeline is running autonomously._) and a
row for each tab with something waiting; a row opens its tab. A click on the button opens
the window, **HITL: Human-in-the-Loop Signoffs**, on its **Tasks** tab. Escape, or a click
outside it, closes it.

The button carries up to two counts:

- **The amber count** is the number of HITL notifications waiting in **Tasks**, **Rules**,
  **Variants**, **Training**, **Analysis** and **Errors** (_99+_ above 99). A new one plays
  the **HITL Signoff Queue** sound (_New item waiting for review in HITL._), which you can
  change under **Settings › Alerts**.
- **The grey count**, on the button's lower corner, is for administrators only, and never on
  a paired device. It counts the questions that teach the classifier: those waiting in
  **Teach the classifier**, and the calls in **Guardian blocks** whose verdict can count
  toward the classifier's evaluation. A **+** means a list holds more than the tab shows. It
  is never added to the amber count and never plays a sound, because these questions hold up
  no work. Hover it for **Questions waiting** and the tabs that have some; a click opens the
  first of them. It is hidden while no model answers the classifier's questions, and it is
  read again every five minutes and when you close the window.

### Who can use it

The **Sidebar: HITL Button & Modal** permission, under **Settings › Access › Feature
Locks**, opens the window. **View** opens it and lists what waits there; with **View** off
the button does nothing. **Edit** is what most decisions in it need: approving or rejecting
a task, **Run Retrospective Analysis**, and **Mute Noise** and **Unmute**. With **Edit** off
the window opens read-only. **Cancel run**, on a run that waits for an answer to an autonomy
conflict, needs **Edit** too. Two buttons in a task's own window need **Edit** as well, because
they answer the open question about that task: **Retry Rework** and **Allow Overage &
Continue** (**Continue** when the Hard Budget Cap stopped the task). **Chat Pipeline Runner** plays no part in the HITL window itself. Administrators
always pass. Three tabs follow other rules, the ones C5 itself applies to their decisions:

- **Rules** and **Training**: their buttons are for an administrator at the machine running
  C5. Anyone else, and any device paired through Remote Control, sees the lists without
  them, whatever their HITL permission.
- **Variants** follows the **Variants** row under **Labs Page Master** in **Settings ›
  Access**, not this one, and that row counts only while **Labs Page Master** grants the
  same: **View** on both lists the proposed variants, and **Edit** on both approves or
  rejects them, with or without **Edit** here.

**Guardian blocks** and **Teach the classifier** are for administrators, and never on a
device paired through [Remote Control](/c5/remote-control/overview). Like every
administrator, the account needs a sign-in credential: a passkey, a password or a PIN, any
one of them, or for an account from single sign-on or a directory, that sign-in. On an
install bound beyond this machine (`GROWTHER_BIND_HOST`), an administrator signed in from
another computer's browser sees them too: what counts is the role, not where the browser
runs.

### Which requests you can answer

You can answer what your list shows. A member with **Edit** sees and answers the sign-offs and held
steps of their own tasks. An administrator sees and answers all of them in the workspace. If your
administrator shares reading between members, you also see other members' items, and can answer them
with **Edit**.

If C5 says that an item was not found, it was removed or belongs to somebody else's task. Ask the
owner of the task, or an administrator.

## The tabs

| Tab | Who sees it | What waits there |
| --- | --- | --- |
| **Tasks** | Anyone who may use the window | Tasks paused for a person's sign-off, runs that wait for an answer to an autonomy conflict, and changes to C5's data that wait for approval |
| **Guardian blocks** | Administrators | Tool calls the guardian refused, waiting for a verdict |
| **Teach the classifier** | Administrators, while something is asked | Questions whose answers measure the [classifier](/c5/tools/local-classifier) |
| **Evaluations** | Anyone who may use the window | How C5's review rules have classified recent runs |
| **Variants** | Anyone who may use the window; its lists need **View** on **Labs Page Master** and its **Variants** row | Proposed changes to how agents work, and the variants already kept |
| **Analysis** | Anyone who may use the window | The Retrospective Loop |
| **Rules** | Anyone who may use the window | Review rules C5 proposed, and the rule book in force |
| **Training** | Anyone who may use the window | Defects C5 found in past steps, to confirm or reject |
| **Errors** | Anyone who may use the window | The Auto-Suppression Ledger of repeating errors |

**On a phone**, swipe the row of tabs sideways to reach them all. **Approve All** and the button that
closes the window stay at the top, and **Reject** and **Approve** are under each sign-off's text.

## Tasks

Each paused task shows what it is waiting on. Write a review note, then choose **Approve** or
**Reject**; neither is offered until the note has text. Without **Edit**, the note box is
greyed out and says _Needs HITL edit permission to approve or reject tasks._ With more than
one task waiting, **Approve All (N)** approves them together, after you add a note to each.
Once the last task is decided, the window closes itself after a short countdown.

A **Blocked** task that waits on one of these requests offers the same decision on its card on
the board, and at the top of the task under **HITL Approval Required**: the same note box,
**Approve** and **Reject**.

A [sub-task](/c5/using-c5/productivity#sub-tasks) waiting in the **Pending sub-tasks**
block on the board asks for no sign-off here. Dragging a sub-task into that block withdraws
any sign-off it was waiting on, and approving or rejecting one is refused while it is
there. Drag it out of the block first; that is also how you approve the sub-task itself.

Moving a task whose work passed review and is waiting for your sign-off to **Blocked**, or
archiving it, finishes its run and withdraws the sign-off question: it leaves this list and
the badge count, since nothing is left to approve.

The same happens to work stopped part-way. When moving a card to **Blocked**, archiving it,
deleting it or pausing it with [`/c5 pause`](/c5/using-c5/chat#commands) stops work that was
still in progress, any sign-off question that work was waiting on is withdrawn: it leaves
this list and the badge count instead of waiting on work that has stopped. When you start
the card again, the step whose question was withdrawn runs again. A question on
work that had already failed stays, and answering it starts the work again. A step that was
still working when you stopped the card asks you nothing afterwards: if it then fails, no
"retries exhausted" sign-off appears here and it is not retried on its own, and if it
finishes, it raises no sign-off either. Moving the card back to work runs that step again.

If a task has [post-completion recipes](/c5/using-c5/productivity#running-recipes-after-a-task-finishes)
lined up on it, those recipes start automatically once the task reaches **Done**, with the
deliverables you just signed off.

**A run that stopped over autonomy** asks another question, headed **Run stopped**. It is there when
**Conflict Mode** in **Settings › Autonomy** is **Halt the run** and an agent was not allowed to do a
step. It has no note, no **Approve** and no **Reject**. Choose **Swap Agent & Restart**, **Raise to …
& Restart** or **Cancel run**; **Approve All** leaves it out. See
[Setting the level](/c5/security/permissions#setting-the-level).

**A step that waits for sign-off waits every time.** A recipe step that asks for a person's
approval asks on every run, however often it was approved before, unless its task has
**Automated Review** on. Only an administrator, at the machine running C5, can let earlier
approvals stop it asking, with **State Machine HITL Decay** under **Global Rules** in
**Settings › Autonomy**. It is off by default (_Off — every approval step asks a
person, every time_). Turned on, a step a person has approved **State Machine HITL Decay
Threshold** times in a row (5 unless changed, from 1 to 20) stops asking, for every later run
and whatever its input. C5 keeps counting approvals while it is off, so a step already
approved that many times stops asking as soon as it is turned on. If C5 cannot read either
setting, the step asks.

### Changes to C5's data

While **Require approval for DB writes** is on (**Settings › General**, under **Changes by agents**;
off by default), an agent's change to tasks, notes, documents, projects, deliverables, attachments or
memory waits until a person approves it. The **Tasks** tab lists every change that waits, above the
sign-offs, under **Changes to C5's data**. They count as pending like the sign-offs.

Each one names the agent and shows every value it would write. A text that would be emptied reads
_(empty)_. Choose **Refuse** or **Approve**; no note is needed. When a request holds several changes,
the button reads **Approve all 5**, and your answer counts for all of them.

- **Who sees and answers them.** Administrators see every change in the workspace. Everybody else sees
  the changes that belong to their own work, and can answer them with **Edit** on **Sidebar: HITL
  Button & Modal**. Without it, the line under the change says _Needs the HITL edit permission
  (Settings › Access)._
- **What happens then.** A task that waited goes on. For a chat that went on, for scheduled work and
  for agents of a gateway, C5 makes the change now and says _C5 made the change._ If it cannot, the
  window stays open and says why.
- **When two people answer**, the first answer counts. The other person reads _This change was no
  longer waiting for an answer, so yours was not used._
- **When another rule asks about the same call**, for example because the tool is at **Prompt**, the
  change is not listed here. It is answered in its prompt, by an administrator.

See [Changes to C5's data](/c5/security/permissions#changes-to-c5s-data) for what the setting covers
and how to turn it on.

### Every decision needs a reason

The note is your reason, and C5 keeps it with your decision. Every approval and every
rejection of a task needs one, wherever you make it:

- **Here, on a card or in a task**, **Approve** and **Reject** wait for the note. With
  **Approve All**, each task's note is the reason for that task.
- **A task waiting in Review** is decided in the task itself, under **Human Review
  Required**, or from **Review…** in its card's `⋯` menu. Both ask for your reasoning first
  (see [Looking inside a task](/c5/using-c5/productivity#looking-inside-a-task)).
- **In chat**, the reason follows `approve` or `deny` in
  [`/c5 review`](/c5/using-c5/chat#commands):

> /c5 review 2 approve The summary covers all three reports and says where they disagree.

Without a reason, C5 answers _A reason is required: /c5 review 2 approve <why>. Nothing was
changed._ However a decision reaches C5, it is refused without a reason, and nothing changes:
_A reason is required to approve or reject — say why, in a sentence._

`/c5 review` decides only a task waiting in **Review**; a request on a **Blocked** task is
decided here, or on its card. A decision made in chat counts as a person's decision, as one
made here does: C5 records it as a human label and learns from it.

### When a step runs out of retries

If a step keeps failing on a run at autonomy level 1, 2 or 3, the run stops and its task
waits in **Blocked** with a request here asking what to do. Nothing else happens until you
decide. The request says how many attempts the step made and how many it was allowed, its
first run included. C5 does not hand a run you chose to supervise to an unsupervised recovery team,
and it never raises the run's autonomy level on its own. Only an administrator, at the
machine running C5, can ask for level 4 or 5, and only a task an administrator owns runs
above level 3; everyone else's tasks run at level 3 at most, whatever level was saved on
them.

A run at level 4 or 5 already works on its own, so a recovery team (OpenClaw's own
multi-agent mode) takes over, and the request is here for you to review. That team works
outside C5's permissions, and C5 checks nothing more in a run once it has been handed over. So C5
hands it over only when nothing stands in the way:

- **C5 refused a tool during the run**, at any step and not only the one that failed: a
  **Deny**, a tool set to **Disabled**, an approval nobody answered, the guardian or a
  data-loss check. The run is never handed over, and its task waits in **Blocked** with the
  request, as at levels 1 to 3.
- **The hand-off is refused** when the run has read untrusted content (a web page, search
  results, anything from outside C5), or when the OpenClaw agent the team runs as has tools of
  its own beyond a few safe ones (its own files and notes, and handing work to helpers). C5
  then delivers the work already done, with a note of what is missing; with nothing done, the
  task waits in **Blocked**. The same happens when OpenClaw cannot be reached.
- **The failed step had already changed something**, for example sent a message or written to a
  system outside C5. The team would do it a second time, so the task waits in **Blocked** for you.
- **The run's work does not fit the team's level.** The run stays in C5 when a step is held, when it
  handles personal data, when a step needs a higher level than its agent has, or when any of the work
  needs a higher level than the agent the team runs as. That agent is at level 3 on a new
  installation, and running code needs level 4, so runs with code stay with you. The task then waits
  and says why. Let C5 run the steps again, or have an administrator lower the level that kind of
  work needs in **Settings › Autonomy**.

A step that [Halt on Hallucinations](/c5/security/guardrails#halt-on-hallucinations) stopped never
goes to the recovery team, whatever the level. Its task waits in **Blocked** with the finding, and the
refused output is a comment on the task.

### When a task has used up its rework

A task whose work was sent back too often stops in **Blocked** as well, and asks you here what to
do with it. You can also give it another attempt: open the task and click **Retry Rework (directive
mode)** (see [When something fails](/c5/using-c5/productivity#when-something-fails)). That answers
the question here too.

### What approving does

Approving a task waiting in **Review** moves it to **Done**. Approving one of these requests,
here or on its task, follows what the task's run does next:

- **The run paused to wait for you.** It picks up where it paused.
- **The run is still going.** A step whose output was held for your check is completed with
  the output you approved, and the run carries on from it.
- **The run stopped, and C5 needs your decision.** When a task stops without passing C5's
  quality gates, C5 asks you what to do with the work; its notification reads **Needs your
  decision:** and the task's name. Approving accepts the work as it stands: the task moves to
  **Done**, and nothing more runs on it. The task says so, in amber rather than green: the
  review at its top reads **Review: ACCEPTED AS IS**, and its **Review History** lists the
  decision as **ACCEPTED AS IT STANDS**, never as a pass. A task with a pull request moves to
  **Review** instead, where approving it merges the pull request.
- **Any other request on a stopped run** has nothing left to deliver. Approving it leaves the
  task **Blocked**, and its card, and the task under **Why this is blocked**, say why: _A
  sign-off on this task was approved, but its run had already failed, so approving it
  delivered nothing. Move the card to To Do to run the work again._

When the run picks up again or carries on, a **Blocked** task moves to **In Progress**.

### What rejecting does

Rejecting sends the work back. The task returns to the top of **To Do**, and C5 routes the
correction. If a budget limit stopped the task with its fix already worked out, rejecting runs
exactly that fix under a fresh budget instead, and the task moves to **In Progress**.

Reject a step's output that was held for your check, and C5 sets it aside: the step is not
run again, and the steps after it are not given what it produced.

## When an agent asks to use a tool

An agent's request to use a tool is not listed in this window. It comes as a **Tool
Authorization Required** prompt. The person whose work it is and administrators see it, and only an
administrator at the machine running C5 can answer it (see
[When an agent asks](/c5/security/permissions#when-an-agent-asks)). A change to C5's own data follows
the rules [above](#changes-to-c5s-data) instead. Whether
anything waits for the answer depends on the work:

- **In chat**, you are asked at once. A request nobody answers is not run when the
  **Authorize-Use Timeout** passes: the prompt closes with _No answer in time: … was not run.
  Nobody refused it — the assistant was told the approval request timed out._, and **Tool
  Activity** shows the call as **Timed out · no answer**, not **Denied**.
- **In a task somebody started**, the task waits for the answer. If nobody answers within the
  **Authorize-Use Timeout**, the agent stops and the task waits in **To Do**. An answer given
  later, even after C5 restarts, lets it carry on, as the same agent with its own allowances,
  and the prompt still names the untrusted-content rule that asked, if one did.
- **In scheduled work**, a **Send Request** schedule never waits, and a scheduled task stops
  waiting once its run has read untrusted content (see
  [Scheduled work skips what needs a person](#scheduled-work-skips-what-needs-a-person)).

What asks, and what never does:

- **Commands.** Running a command asks unless that agent has an **Always Allow** for it, or an
  administrator set the tool to **On**. A task's autonomy level never lets a command run
  without one. An **Always Allow** for a command such as `node index.js` or
  `python3 main.py` still asks when the task itself wrote or changed code that command runs:
  the script, a file beside it, or code in its dependencies (`node_modules`, a Python virtual
  environment) that the task added or changed.
- **System Control.** In a chat, an action asks unless that agent has an **Always Allow** for the
  tool. In a task, one that lasts **Forever** does not count: the task asks and waits, and the prompt
  says so. One limited to **1 hour** or **10 uses** lets it go on. See
  [Let scheduled work use System Control](/c5/tools/computer-use#let-scheduled-work-use-system-control).
- **Writing files.** In a task, an agent writes inside the task's own folder without asking
  when the task's autonomy allows it. Writing anywhere else, the task's **Code Directory**
  included, needs a grant like any other, or asks.
- **A page's or a document's own text.** An agent gets a summary of each document it
  downloads, and, while the
  [quarantined reader](/c5/security/guardrails#the-quarantined-reader) is on, as it is by
  default, of each web page it reads. Asking for a document's own text, or for a page's own
  text or its list of links while the reader is on, is asked every time: the prompt says why, offers only **Approve Once** and **Deny**, and reads _This
  request is asked every time: no saved choice answers it._
- **Disabled and Prompt.** A tool an administrator set to **Disabled** under **Master Tool
  Authorizations** in **Settings › Extensions** is refused for every agent without asking
  anyone, whatever any **Always Allow** says. A tool at **Prompt** asks before every call, even
  for an agent with an **Always Allow** for that one file or address. When you save an
  **Always** that one of these switches overrides, the prompt says it will not take effect, and
  keeps it for when the switch changes.
- **An answer that did not go through.** If your answer cannot be saved, the prompt stays
  with the same choices and says so, so you can try again; if the request was answered
  elsewhere, timed out or its run ended, the prompt closes and says your answer was not
  applied. Either way an **Always** you chose is not remembered (see
  [When an agent asks](/c5/security/permissions#when-an-agent-asks)).
- **After untrusted content**, a tool at **On** and an agent's **Always Allow** for the whole
  tool no longer answer for the riskier actions, so you may be asked where you were not
  before. The prompt then opens with **Read untrusted content** and the sites the work read
  (see [After untrusted content](/c5/tools/what-tools-do#after-untrusted-content)).

### Scheduled work skips what needs a person

Nobody watches a scheduled run. A **Send Request** schedule never waits for an approval: it
refuses the action at once, with a notification naming the tool and the agent to grant it to
— or, once it has read untrusted content, saying that only an **Always Allow** for that exact
file or address would work, or that the work must run as a task you can approve.
A scheduled task waits for an answer like any other task until its run has read untrusted
content. From then on it skips such an action at once: the run carries on without it, and its
agent is told to say in its result what was not done. News and research schedules read the
web from their first step, so for them this is the usual case.

Each run that skipped something sends its owner one notification, in **Tool Activity**,
headed **Not run after untrusted content** with how many actions were skipped and which
tools (for example _3 actions (write_file, create_deliverable, update_task)_), with two
buttons:

- **Allow for this run** first lists every skipped action with its full details, secrets
  hidden. **Allow these N actions once** (**Allow this action once**, for one) lets exactly
  those actions run, each once, in this run only, within a day. The same action with other
  details is skipped again, and so is anything skipped after you opened the list. An action
  marked _Needs a person's approval each time (for example, a file that runs as code, or an
  action too long to show in full or with part of it hidden): it cannot be allowed from here._
  (a script, a git hook or another file that runs as code, a hidden file, or anything in a run whose content a safety scan flagged) stays skipped; to
  have it done, do the work as a task you start yourself. An action you cannot see whole —
  too long to show in full, or with any part hidden, such as a secret or something that looks
  like a private key — is listed with what can be shown but cannot be allowed from here,
  since that would approve the part you never saw; like the actions above, it is done by a
  task you start yourself. An action that would not run even if allowed is listed the same
  way: creating a task while **Create Sub-Tasks** is off (**Settings › General › Tasks**,
  off by default), since a task's run cannot create tasks then. The notification names it
  and says why; turn **Create Sub-Tasks** on first if the work should create tasks. An
  allowed action runs the number of times it says, whichever name the
  agent calls the tool by. However many actions a run
  skipped, all those that can be allowed go at once, and if only some go through, the
  notification says so.
- **Re-run step** puts the steps that skipped something back in the queue, finished ones
  included, so they run again with what you allowed.

Both are for the task's owner and for administrators, and need **Edit** on **Chat Pipeline
Runner** in **Settings › Access** (administrators always have it). Allowing changes no
grant: the next run skips the same action again. A news or research schedule finishes with
nothing skipped when its agent has the **Always Allow** it needs for saving web pictures and
publishing its result, and, for research, for running commands. See
[Skipped, not stopped](/c5/using-c5/schedules#skipped-not-stopped).

## Guardian blocks

The **guardian** checks agents' tool calls before they run. When it refuses one, the block
waits here for a person's verdict: **Guardian blocks awaiting review (N)**. It gates nothing —
the call has already been refused — but your verdict is the only human judgement of
whether the guardian was right.

- **One card per call.** A call the guardian blocked several times is one card, and one
  verdict reviews every block of it: _3 blocks on 2 calls: a call blocked more than once is
  answered once._
- **What a card shows.** **Blocked** and the tool's name, the agent's role, the task, the run
  and the time; then **Why it was blocked**, **What the guardian was shown**, **Full
  arguments** and **Workspace**. Secrets in the text are shown as `«REDACTED:…»`, and text
  that could not be checked for secrets is not shown at all.
- **Your verdict.** **Confirm block** (it was right to refuse) or **Dismiss** (a false alarm).
  C5 asks you to confirm, then records the verdict as a human label: unsafe for a confirmed
  block, safe for a dismissed one. These verdicts are what **Tool-call safety** is measured
  against (see [Teaching it](/c5/tools/local-classifier#teaching-it)). They cover only calls
  the guardian blocked.
- **A second look** is a call the guardian allowed but the classifier rated unsafe. It is
  raised only where Tool-call safety is allowed to act, which this version does not offer
  (Tool-call safety only records), so you are unlikely to see one. Its card reads **Second look:** and the tool,
  shows **Why it was allowed**, and offers **Confirm unsafe** or **Dismiss**.
- **Blocks from before C5 recorded the guardian's decisions** cannot teach anything, so C5
  closes them at start-up without a verdict, and they leave the list.
- **A check cut short by a restart is not a block.** The call is refused, to be safe, but
  nothing is listed: the step runs again at the next start, and is checked then.

A guardian block's row in the notification list's **Tool Activity** opens this tab, for an
administrator who is not on a paired device.

**If the list cannot be loaded**, the tab says why instead of showing an empty list. An
administrator account with no sign-in credential reads _Only an administrator with a sign-in
credential can review guardian blocks. This administrator account has no sign-in credential.
Open your profile and set a PIN, a password or a passkey, then try again._ On a paired device
it reads _You can review guardian blocks only on the machine running C5._, and for an
account that is no longer an administrator _Only an administrator can review guardian
blocks._ A session that expired says _Your session has expired. Sign in again to load
guardian blocks._

## Teach the classifier

The questions that measure the classifier: **Categories to check** (a task's categories to
confirm), **Step outputs to rate** (how good a step's output was, on five levels), and **Tool
calls to check** (whether a tool call the guardian allowed was safe). None of them shows what
the classifier answered, so your answer cannot lean towards it. Each list shows up to 20 at
a time, and **Skip** hides a question from you for a week.

The tab is there only while some model answers the classifier's questions and has something
to ask. Opened from **Ops › Classifier**, or from the grey count, it waits for its questions
to load, and says why if they cannot be read. See
[Teaching it](/c5/tools/local-classifier#teaching-it) for what each question shows and how
its answer counts.

## Variants

**Pending Harness Evolutions (N)** lists the proposed changes to how an agent works, each a
**Variant Proposal** naming the file it changes, the agent's role and the kind of change;
**Stable Variants (N)** lists those already kept. **Approve** keeps a proposal and **Reject**
reverts it, each after you confirm. Both are offered to administrators and to anyone with
**Edit** on both **Labs Page Master** and its **Variants** row in **Settings › Access**: the
**Variants** row counts only while **Labs Page Master** grants the same.

Without **View** on both rows, the tab reads nothing and says _Harness variants need the Labs
› Variants view permission. An administrator can grant it in Settings › Access._ An **Edit**
grant on a row counts as **View** too.

A new version of an agent's role prompt that C5 writes for itself is not listed here. It is
learned from past work, so it waits for an administrator in **Labs › Review**: until it is
approved it stays switched off and no task uses it (see [Review](/c5/using-c5/labs#review)).

## Analysis

**Run Retrospective Analysis** runs the Retrospective Loop now: it looks back over past runs
for problems the review rules missed, measures how well each rule works, and proposes new
rules. It needs **Edit** on the window. The result reads _Loop completed._ with what was
proposed, audited and expired, for example _Loop completed. Proposed 0 new rules. Audited 1
rule: 15 outside the 14-day activation window. Expired 409 findings whose step was pruned and
1,740 rule proposals unreviewed for 30 days._

When more than 500 jobs are waiting in C5's queue, the loop does not run: _Loop not run.
Skipped: the job queue is backlogged (1,740 pending jobs), so nothing was proposed, audited or
expired._ Run it again once the queue has drained.

## Rules

**Pending Human Approval (N)** lists the review rules C5 proposed; **Active Rule-Book (N)**
lists those in force. Approve a proposal to put it in force, or reject it. These buttons,
and the tab's others, are for an administrator at the machine running C5: anyone else sees
both lists without them.

**Proposals C5 is less sure of are left out of the list.** Each proposal shows how sure the model was
that the rule helps (_Confidence 80%_, or _No score_). A proposal below the **Rule Confidence
Threshold** is not listed; a line says how many there are, and **Show them** lists them too. A
proposal without a score is always listed. The threshold is in **Settings › Autonomy**, from 50% to
95%, and starts at 75%. It decides only what is listed: it never turns a rule on.

The **Pending Rules** notification shows how many rules wait now. It goes away when one or none is
left.

**No rule C5 learns is used until an administrator approves it.** C5 learns a rule from
what its runs produced, which can include text from a web page, so a new rule is held: no
review and no agent's instructions use it. It waits under **Pending Human Approval**, marked
**held for review**, even when it is switched on, with **Review in Labs** in place of
**Approve** and **Approve & Replace**: a held rule is released only in **Labs › Review**,
where its whole text is shown, and **Approve all local** leaves held rules out. Once it is
released there, a rule that is switched off waits here as before, and **Approve** (or
**Approve & Replace**) puts it in force. Rules shared from the fleet are held the same way, and so are the rules C5
had learned before it held them, those in force included: each waits here until it is
approved. The held rules are also listed in **Labs › Review**, with the skills, Learning
DB entries and role prompt variants held the same way, for an administrator to approve or
reject (see [Review](/c5/using-c5/labs#review)). A rule rejected there is switched off and
offered nowhere again: it leaves this tab and its notification, and it cannot be approved.

**A merged rule replaces others only when you approve it so.** When rules in force overlap,
the **Rule Consolidation Sweep** (in [Settings › Learning](/c5/configuration/settings#learning)),
which runs at the end of each Retrospective Loop, proposes one rule to merge them. Its
description ends _Would replace:_ and the names of the rules it would replace, and those stay
in force meanwhile. To put it in their place, press
**Compare**, which lists the rules it overlaps (it needs the Retrospective Loop on), tick
the ones it should replace, and approve it with **Approve & Replace (N)**. A plain
**Approve** adds it beside them. C5 looks at each agent role's rules in force once: a merged
rule you reject is not proposed again until that role's rules in force change.

**A proposal nobody reviews for 30 days expires.** Every night at 23:55, and at the start of
each Retrospective Loop, C5 expires the proposals still waiting 30 days after they were made,
including those adopted from the fleet. An expired proposal leaves the list, the badge and
its notification, but it is kept, never deleted. If C5 was off, asleep or restarting at
23:55, the pass runs once when C5 next starts, or within the hour if it was already
running, and never twice in one day.

## Training

**Pending Defect Confirmation (N)** lists the defects C5 found in past steps, for an
administrator at the machine to **Confirm Defect** or **Reject** (anyone else sees the list
without them); **Verified Training Signal Dataset (N)**
holds the confirmed ones. A finding about a step that has since been pruned can no longer be
judged, so it expires, on the same nightly pass. Answering one that expired while the tab was
open is refused: its card leaves the list, and the reason stays above the list: _This
finding expired: the step it asks about was pruned, so it can no longer be judged. Nothing
was changed._ Where the expired finding stood for a group of similar ones, the next finding
in the group takes its place.

## Errors

The **Auto-Suppression Ledger** lists the errors that keep coming back. **Mute Noise** hides
one as noise: later occurrences are discarded. **Unmute** brings it back. Both need **Edit**
on the window, as its other decisions do; without it the ledger still shows each error and
its status, with neither button. Muting and unmuting also count as answers for the
classifier's **Alert triage**, when C5 triaged that alert while Alert triage was recording.

## Going back to an earlier version

Versions before v327 do not know that a rule proposal or a finding expired. After going back
to one, the expired ones come back into its **Rules** and **Training** queues.

A rule you approve after going back to an earlier version stays in force when you update
again, unless it is held for review (below): C5 clears its old expiry at start-up, so it is
listed under **Active Rule-Book** as before. Only proposals nobody reviewed stay expired.

Earlier versions do not hold rules for review either: they use every rule that is switched
on, held or not. Approving a held rule there does not release it, so after you update again
it waits under **Pending Human Approval** once more, until an administrator approves it here.

## Related

- [Classifier](/c5/tools/local-classifier) — what the questions in Teach the classifier and
  Guardian blocks measure
- [Permissions](/c5/security/permissions) — what agents may do without asking, and the
  approval prompt
- [Schedules](/c5/using-c5/schedules) — work that runs with nobody there to answer
- [Labs › Review](/c5/using-c5/labs#review) — where what C5 learned waits for an
  administrator
- [Settings](/c5/configuration/settings) — the access permissions and the alert sounds
