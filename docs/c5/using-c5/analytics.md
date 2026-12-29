---
title: Analytics
description: Charts that show how well your agents are doing over time.
order: 7
---

# Analytics

Analytics answers one question: **is this working?**

Productivity shows you what is happening now. Analytics shows you the pattern over
weeks and months.

## What you can see

The Analytics area has several views. Each one looks at your agents from a different
angle:

| View               | What it tells you                                              |
| ------------------ | -------------------------------------------------------------- |
| **Intell**         | Performance insights across your agents' work, and the review rules their work is checked against (see [Review rules in Intell](#review-rules-in-intell)). |
| **Agents**         | Which agents finish their work well, and which struggle.        |
| **SubAgents**      | How well work splits up when a job gets divided.                |
| **Skills**         | Which skills get used.                                          |
| **Recipes**        | Which recipes get used, and how they compare with planning from scratch. |
| **Prompts**        | Which kinds of requests get good results.                       |
| **Accountability** | Each agent's penalties, autopsies and quality over the last day, as a leaderboard. |
| **Autonomy**       | How much work finished without needing you.                     |
| **Quality**        | How often work comes out right the first time.                  |
| **Classifier**     | How the [classifier](/c5/tools/local-classifier) does against the usual model, its gate's history and its calibration, for the built-in model or a model chosen from your providers. For administrators; see [Analytics › Classifier and Labs › Classifier](/c5/tools/local-classifier#analytics-classifier-and-labs-classifier). |
| **Resilience**     | How well the system recovers when something goes wrong.         |
| **Retro**          | What the Retrospective Loop found and proposed.                 |
| **Rework**         | How often work had to be done twice.                            |
| **Tools**          | Which tools get used most, and which ones fail.                 |

Administrators can always open Analytics. For anyone else it is off until an administrator
turns on **User View** for **Analytics** in
[Settings › Access](/c5/configuration/settings#access-user-permissions-rbac). The same switch shows
them the figures in the sidebar and above the chat.

**Who sees why a tool call failed.** In **Tools**, everybody in the workspace sees that a call was
stopped or failed. The reason can quote private text, so only the person whose work it was and
administrators see it. For a call made in a chat, and for the errors listed under **Monitor ›
Tools**, only administrators do. Where an administrator has opened the workspace so that members can
read each other's work, all members see the reasons.

## Review rules in Intell

At the bottom of **Intell**, the **Cognitive Flywheel Rulebook** lists the review rules C5
checks its agents' work against, with each rule's agent role, severity, stage,
**Effectiveness** and **Status**:

- **Active** — in force.
- **Held for review** — waiting for an administrator. Every rule C5 proposes starts here,
  and so does every rule shared with you through Mothership. A held rule is not used in any
  review or in any agent's instructions, even if it is switched on.
- **Pending** — not held, but switched off: after **Deactivate**, for example, or when an
  administrator released a rule in [Labs › Review](/c5/using-c5/labs#review) that was not
  switched on.

**Approve** puts a pending rule in force, as **Approve** does in
[Human review › Rules](/c5/using-c5/hitl#rules). A held rule shows **Review in Labs**
instead: it is released only in [Labs › Review](/c5/using-c5/labs#review), where its whole
text is shown.
**Deactivate** switches an active rule off, and **Archive** removes a rule. These buttons,
and **Fine-Distill Rules & Defects**, work only for an administrator using C5 on the machine
itself: anyone else who presses one is told it could not be done, and nothing changes.

The rulebook leaves out proposed rules the model was not sure enough of: those with a score below the
**Rule Confidence Threshold** in [Settings › Autonomy](/c5/configuration/settings#rule-confidence-threshold).
A line says how many, and **Show them** lists them too. A rule without a score is always listed.

A rule an administrator rejected in Labs › Review is not listed here and can never be
approved. A proposal nobody reviews for 30 days expires and leaves the list (see
[Human review › Rules](/c5/using-c5/hitl#rules)).

## Whose numbers you see

Analytics shows **your own workspace**: the work done there and how it scored. Someone in
another [workspace](/c5/configuration/workspaces) on the same install sees yours only if
they are an administrator and turn on **All workspaces**.

Administrators have an **All workspaces** switch in the page header (the stacked layers icon
on a narrower window). Turn it on to see every workspace on this install combined; the header
then shows **All workspaces · others read-only**. Another workspace's numbers are there to
look at, not to change: what you change applies only to your own workspace and to what the
whole install shares, such as the review rules in Intell. Turn it off to go back to your own.
It is off until you turn it on, and C5 remembers the choice in this browser.

The switch works only on the machine running C5. On a device paired through
[Remote Control](/c5/remote-control/overview), Analytics shows your own workspace however
it is set. The same switch is on [Ops](/c5/using-c5/ops#whose-numbers-you-see) and
[Labs](/c5/using-c5/labs#whose-results-you-see).

## How a run's outcome is counted

The success rates and outcomes in Analytics, and the result shown for each run in the
[Library](/c5/using-c5/library), count every run with the outcome it really had:

- **Closed from the board.** When you move a card to **Blocked** or archive it after every
  step of its run has finished, the run closes the way it would have closed on its own: as
  **failed** if the Team Lead did not pass the work or a step failed, and as **completed**
  otherwise. A run that had already finished keeps the outcome it finished with, so
  archiving a failed run does not turn it into a success.
- **Stopped while C5 was finishing it.** A run you cancel, or close from the board, in the
  same moment C5 is finishing it on its own keeps the outcome you gave it. C5 does not then
  record it as completed, move its card to **Done** or learn from it.
- **Waiting on you.** A run that pauses to ask you something — an approval, a budget
  overage, a tool permission — keeps waiting for your answer, even if C5 was finishing it at
  that moment. It is not closed, its card does not move on, and nothing is learned from it
  until you answer.
- **A run that had already failed stays failed.** Moving its card to **Blocked**, archiving
  it, deleting it, pausing its task with [`/c5 pause`](/c5/using-c5/chat#commands), or C5's
  own background tidying of archived and deleted tasks never relabels a failed run as
  cancelled, so it still counts as a failure wherever failed runs are counted. A run that is
  still working is cancelled by the move.
- **Background clean-ups keep the outcome too.** C5 stops leftover runs on its own — for a
  task already marked done, for a run whose task is gone, for a task whose work is being
  stopped as it starts a step, and for a duplicate run made when a task is created. A run
  that failed or finished at that same moment is not relabelled as cancelled: it keeps the
  outcome it ended with, so it still counts wherever failed and completed runs are counted.
- **A task that stopped too early and is sent back to the queue** starts again on a fresh
  run. Its previous run, which had failed, stays failed, and is not restarted beside the new
  one: the same task is never worked twice at once.

## Reading the charts

Most charts show a line over time. What matters is the **direction**, not any one day.

- **Going up on quality and autonomy** means things are getting better.
- **Going up on rework** means something changed for the worse.
- **A sudden jump** usually points at a change you made — a new model, a new setting, a
  new kind of task — but it can also be a change in C5 itself.

If you spot a change, look at what you did around that date, and at what C5 changed. When an
update changes the checklist a role is graded on, that role's average and its prompt-variant
scores start again on the new scale, so its line can jump although the work is the same.
**Rework › Improvement Timeline** records such a change as a _rubric cutover_; no other chart
marks it.

## When one check fails almost every step

Each graded step is scored against a checklist (the role's quality rubric). When nearly
every step of a role fails the same check, the check may not fit what that role is asked to
do.

So every night at 23:55 C5 looks at each role scored in the last 30 days: at its last 20
scored steps on its current rubric. When at least 10 of them are scored on one check and at
least 90% of those fail it, administrators get a notification, **Scoring check: <role> steps
fail "<check>" almost every time**, saying how many failed. Nothing is changed: the scores
stand until the rubric or the role's instructions are corrected.

It is raised once for each role, check and rubric version, and does not come back once
acknowledged. A notification you delete is raised again the next night if the check still
fails. If C5 was off, asleep or restarting at 23:55, the check runs once when C5 next
starts, or within the hour if it was already running, and never twice in one day.

## Getting better over time

C5 learns from how you use it. As it sees more of your work, it gets better at it. The
Analytics charts are where you watch that happen.

Some of what it learns waits for an administrator before any other task uses it: every
review rule it proposes, every new version of a role prompt it writes for itself, and
anything learned from work that read untrusted content, such as a web page. See
[Held until an administrator approves](/c5/agents/how-c5-learns#held-until-an-administrator-approves).

If you connect to [Mothership](/c5/mothership/overview), your setup also benefits from
what works well across the whole Growther community, not just your own history. Review
rules shared that way wait for an administrator too.

## Using this day to day

You do not need to read Analytics often. Check in when:

- **Something feels slower or worse** — compare this week to last.
- **You changed a setting** — see whether it helped.
- **You are deciding what to automate next** — look at what already works well.
- **Costs went up** — pair this with [Budgets](/c5/using-c5/ops) to find the cause.

## What is not here

Analytics measures your own setup, on your own machine. These numbers are yours. They
are not shared with anyone unless you choose to connect to Mothership, and even then
what is shared is limited — see [Privacy](/c5/mothership/privacy).
