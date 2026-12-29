---
title: Labs
description: Try changes safely before you use them for real work.
order: 8
---

# Labs

Labs is the safe place to try things. Changes you make here do not touch your real work
until you decide they should.

Think of it as a workshop next to your office. You can take something apart in the
workshop without stopping the work happening next door.

## What Labs is for

- Testing a change before it affects your daily work
- Comparing two ways of doing the same job
- Building a reusable set of steps for something you do often
- Keeping useful abilities in one place

## What is inside

| Tab            | What it is for                                                    |
| -------------- | ----------------------------------------------------------------- |
| **Evolution**  | A record of what improved over time.                               |
| **Factorial**  | Structured tests that compare options fairly. C5 quietly re-runs a small share of steps with deliberate obstacles (time pressure, a nudge to doubt itself, a misleading hint, missing context, or the task reworded), in a balanced rotation, and the **Main effects** table shows how much each obstacle costs in quality, with a range. A wide range just means there are not enough runs yet. |
| **Classifier** | A what-if for the [classifier](/c5/tools/local-classifier)'s confidence threshold, for the built-in model or a model chosen from your providers. It changes nothing. Shown to accounts that may view Settings. |
| **Variants**   | Different versions of a setup, so you can compare them.            |
| **Skills**     | Specific abilities your agents can use, each checked before it is switched on. Here you also give a skill to an agent. |
| **Recipes**    | Saved sets of steps for jobs you do again and again.               |
| **Review**     | What C5 learned from work that read untrusted content, and every prompt C5 wrote for an agent, held until an administrator approves it. Shown to administrators only. |

Members see Labs only once an administrator turns on **User View** for **Labs Page Master**
in [Settings › Access](/c5/configuration/settings#access-user-permissions-rbac). **Variants**,
**Skills** and **Recipes** each have their own row there too. Changing skills or variants also
needs **User Edit** on that row and on **Labs Page Master**. Administrators see every tab.

## Recipes

A recipe is a plan for a job, kept so it can be repeated. You do not write them —
C5 writes them for you, from work that went well. When a task finishes with a
strong result, C5 distils the sequence of agents that produced it; when the same
sequence proves itself across several tasks, that shape is kept too.

The kinds of job this tends to produce a recipe for:

- A weekly report that always pulls from the same places
- A review checklist you apply to every document
- A set-up routine you run at the start of each project

You choose when to use one. Pick a recipe in Chat when you create a task, in the
task editor on the board, or put one on a timer with
[Schedules](/c5/using-c5/schedules). You can also attach one or more recipes to an
existing task as **Post-Completion Recipes** — complete with auto-matched file
filters, step delay timers, and reusable **Recipe Bundles** — so they run in order
(or all at once) using that task's finished work as soon as it is approved; see
[Running recipes after a task finishes](/c5/using-c5/productivity#running-recipes-after-a-task-finishes).
If what you have written closely matches a
task an existing recipe came from, C5 will point that recipe out beside the
picker — as a suggestion you can take or ignore, never as a decision made for
you.

Each recipe is then judged on results. C5 compares the runs it planned against
what similar tasks score when planned from scratch, and shows the difference on
this tab and in [Analytics](/c5/using-c5/analytics). A recipe that turns out to
do worse than planning from scratch stops being suggested. One that has not been
used enough to say shows nothing rather than a score, because no evidence is not
the same as a bad result.

## Skills

A skill is a specific thing an agent knows how to do. Skills are how you teach C5
something particular to your work — the way your team formats reports, the steps your
process requires, the rules a certain client expects.

You can turn skills on and off. An agent only uses the ones that are switched on.

Because a skill is instructions your agents follow, a skill is used only once a security
scan has passed the exact text it holds, or an administrator has approved that exact text
after reading what the scan found. See [Skill safety](/c5/security/skill-safety) for
what is checked and what is not.

### When a skill switches on

- **A new skill starts switched off.** Whether you add it with **Add Skill**, an agent
  writes one during a task, or C5 installs one, it is scanned straight away and switches
  itself on when the scan passes. Until then it shows **Waiting for security scan**.
  Switching on a skill whose text no scan has read queues the scan instead (_Queued for
  its security scan_); the skill switches on if it passes.
- **Saving a change scans it again.** Saving new text for a skill that is on switches it
  off until the scan of the new text passes (_Saved — off until the security scan of the
  new text passes_). Editing a skill that is off leaves it off, and switching it on later
  scans the new text first.
- **A skill can be kept off while it waits.** Archive a new skill while it waits for its
  scan and the scan does not switch it on; once its scan has run, restoring it does not
  switch it on either. Do not use its switch for this: switching on a waiting skill only
  queues its scan, and it comes on if the scan passes.
- **The skills that come with C5 do not wait.** Each was scanned and approved before
  release.

### Skills that wait for an administrator

A skill with a serious finding is switched off automatically, and a new skill with minor
findings stays off. Only an administrator, at the machine running C5, can switch one of
these on: switching it on opens a confirm with **Approve & Enable**. For anyone else the
switch is greyed out and says _Only an administrator can switch on a skill that did not pass
its security scan or is held for review_. An administrator's approval is
recorded in the skill's **Security Audit Log**. Switching such a skill off keeps the scan's
verdict, so it cannot later be switched back on by someone who is not an administrator.

Some skills wait for an administrator even after a clean scan: one C5 learned from work
that read web pages or other untrusted content, and one C5 recovered from a leftover
folder on disk. These show **Held for administrator approval**, and only an administrator
at the machine running C5 releases one: switching it on opens **Approve Held Skill?**. A
skill learned from untrusted content is also listed under [Review](#review). Editing a held skill scans it again,
whoever edits it, and it stays held: passing a scan never releases it. If a skill changed
after its scan, **Approve & Enable** is refused with _This skill changed after its security
scan — it is being scanned again_; approve it once that scan has finished. A skill an
administrator rejects stays off for good.

### Give a skill to an agent

C5 offers its agents the skills that fit a step. To make sure an agent always gets a certain skill,
assign it:

1. Open **Labs › Skills** and open the skill.
2. Under **Assigned Agents**, choose the agent under **Choose an agent**.
3. Click **Assign**.

From its next task step on, the agent gets the skill, ahead of the ones C5 picks. The button beside an
agent takes the skill away from it again. Both need **Edit** on **Skills** and on **Labs Page Master**.

- An assigned skill goes with the steps an agent works on in a task. Reviews, checks and chat replies
  do not get it.
- One step takes at most 20 skills and 12,000 characters of skill text. When an agent has more than
  that, the last ones do not fit, so assign only what the agent needs every time.
- A skill that is off, archived or longer than 12,000 characters reaches no agent, nor does one whose
  files changed on disk. The line under **Assigned Agents** says why.

## Comparing options

When you are not sure which of two approaches is better, do not guess. Set them up as
variants and let C5 run both, then look at the results side by side.

This is more reliable than trying one, feeling good about it, and moving on. Small
differences are hard to see by eye but easy to see in a comparison.

> **Note**
> Comparisons need a few runs before they mean anything. One good result can be luck.

A variant's scores start again when the way its role is graded changes. Until steps graded the
new way score them, its variants show **—** under **Avg Score** and **Win Rate**; their **Runs**
are kept. See [Analytics](/c5/using-c5/analytics#reading-the-charts).

C5 also writes new versions of an agent's role prompt for itself, from past work. That work
may have read text written to steer an agent, so every such version starts switched off: no
task uses it, and it cannot be switched on, until an administrator approves it under
[Review](#review). Approving one that has never been used switches it on. An agent has at most five
prompts in use, so the card first names the one that gives way (see
[Approving a prompt C5 wrote](#approving-a-prompt-c5-wrote)). One that was in use before it was held,
or that C5 had already retired, is approved but left off. A rejected version stays off. The versions
that come with C5, and those from the [Mothership](/c5/mothership/overview) fleet, are not
held.

Two switches in **Settings › Budget** help to decide when C5 writes one: **Prompt Optimizer** for agents
whose work scores poorly, and **Sparring Mode** for a prompt that works already. An agent whose work
keeps failing can get a new one too. **Auto-Propose Variants** in **Settings › Learning** turns all of
it off. Each new version is first tried against the prompt in use,
and only one that does better is offered to you; see
[A new role prompt is tried first](/c5/agents/how-c5-learns#a-new-role-prompt-is-tried-first).

### When a prompt goes out of use

An agent has at most five prompts in use. A rewrite by the **Prompt Optimizer** takes none of them away
while it is written, tried or waiting for you. Only when you approve one that won its trial, and five
are in use already, does the weakest go out of use; [Review](#review) names it before you approve. A
prompt also goes out of use when:

- you switch it off in **Labs › Variants**;
- it keeps losing on its own scores, or another prompt in use beats it;
- sharing is on and a prompt from the Growther network takes its place. This is undone by itself if
  the shared prompt does worse.

## Evolution

Evolution follows how C5's improvements progress, including what is shared with the
[Mothership](/c5/mothership/overview). A defect C5 found in a past step cannot be confirmed
once that step has been pruned, so it expires (see
[Human review](/c5/using-c5/hitl#training)). When nothing else is shared or on its way, the
sharing panel can say so: _2 findings expired unconfirmed because the steps they ask about
were pruned, so there is nothing to share._ Sharing counts are shown only to an
administrator, on the machine running C5.

## Classifier

**What a threshold would do** shows what the classifier would do at a confidence threshold
(τ) you pick: the decisions it would cover, the tasks it would answer alone, the error it
would make and the calls to the usual model it would replace a week. **Evidence budget**
says how many questions it is asked a week and how many have been labelled so far. Nothing
you do here changes anything: a kind of decision acts on the threshold its promotion gate
measured. See [When it starts to act](/c5/tools/local-classifier#when-it-starts-to-act).

While a model from your providers is chosen, **Whose answers** beside the kind of decision
switches between **Built-in model** and that model, so you can try a threshold on either
one's record. See
[What you see in Ops › Classifier](/c5/tools/local-classifier#what-you-see-in-ops-classifier).

## Review

C5 learns from its own work: review rules, skills, entries in its Learning DB, and new
versions of an agent's role prompt. When the work it learned from read untrusted content,
such as web pages, text in that content could have been written to steer an agent. So
what C5 learned there is held, and no other task uses it until an administrator approves
it. A learned rule or skill whose source C5 cannot trace is held the same way, as is every
new version of a role prompt C5 writes for itself, and anything C5 learned before it began
holding these.

Every task that passes its quality gates is learned from, so what such work taught C5
appears here as that work finishes.

**Review** is where an administrator decides. It is for administrators only, and not on a
device paired through [Remote Control](/c5/remote-control/overview), where it says it can be
used only on the machine running C5. Under **Held for review**, each item is marked
**Rule**, **Skill**, **Learning entry** or **Role prompt variant**, with its text, where it
came from, when it was learned and, for a skill, its safety scan. The text is shown whole,
in a box that says how many characters it holds and scrolls when it is long; a rule shows
its description as well as its prompt, since the description is what C5 adds to an agent's
guidance once the rule is approved.

- **Approve** lets other tasks use it — exactly the text you were shown. If the item
  changed after the page loaded, the approval is refused and the page asks you to reload
  and read it again. Approve only once you have read it and it says nothing you would not
  want an agent to follow.
- **Reject** keeps it out of every prompt for good. A rejected rule is switched off, and a
  rejected skill or role prompt version stays off.

Each asks you to confirm, with an optional reason that is kept in the
[audit trail](/c5/security/audit-trail). If someone else decided an item first, C5 says so;
reload to see the list as it is now. When nothing is held, the tab says _Nothing is waiting
for review._

### Approving a prompt C5 wrote

A **Role prompt variant** shows more than its text, so you can judge it:

- why C5 wrote it, and which prompt it was tried against. The card warns you if that prompt is no
  longer in use;
- the result, such as _84 against 78 on average, over 5 tasks: 4 won, 1 lost, 0 tied._;
- **Score of each task**, the scores of both prompts, task by task.

**Not compared** means that C5 has no scores for exactly this text. A score says how well an answer is
made, not whether it is right, so read the prompt before you approve it.

An agent has at most five prompts in use. When all five places are taken, the card names the weakest
one, which gives way: **Approve** switches that one off and the new one on, together. Until you approve,
nothing changes. If none of the five has enough scored work to compare, the new prompt is approved but
stays switched off. Make room in **Variants**, then switch it on there.

### Approving a skill or a rule

Approving a skill whose scan passed switches it on; one still being scanned, or changed
since its scan, switches on when its new scan passes. A skill the scan did not pass keeps
its findings, and still needs an administrator's approval under
[Skills](#skills-that-wait-for-an-administrator). For role prompt versions, see
[Comparing options](#comparing-options). A held rule is approved only here: the **Rules**
tab of [Human review](/c5/using-c5/hitl#rules) and the rulebook in
[Analytics](/c5/using-c5/analytics) show **Review in Labs** for it instead. Once it is
released, a rule that is switched off is switched on from the **Rules** tab. Held
skills can also be approved from the Skills tab.

A rule shows how sure the model was that it helps, as **Confidence 80%** for example, or **No score**.
Rules below the **Rule Confidence Threshold** in **Settings › Autonomy** are left out of the list: the
tab says how many, and **Show them** lists them too. The threshold never approves or rejects a rule.

While a new rule learned from a failed run waits here, the agent role keeps the feedback
already approved for it, and keeps it if the new rule is rejected.

## Whose results you see

Labs shows results from **your own workspace**: the runs, tests and scores of the work
done there. Someone in another workspace on the same install never sees yours, and you
never see theirs.

Admins have one extra switch. **All workspaces** sits in the page header (the stacked
layers icon on a narrower window). Turn it on to see every workspace on this install
combined; the header then shows **All workspaces · others read-only**. Another workspace's
items are there to look at, not to change: what you change applies only to your own
workspace's items and to what the whole install shares, such as skills. A task of another
workspace opened from **Recipes** opens read-only, labelled **Read-only**. Turn it off to go
back to your own. It is off until you turn it on, and C5 remembers your choice in this
browser. The same switch is on Ops and Analytics.

## Should you use Labs?

Not at first. Get comfortable with Chat, Productivity, and Library before you come here.

Labs becomes useful once you notice yourself repeating work, or once you want to
improve results rather than just get them.

## Where to go next

- [Budgets & costs](/c5/using-c5/ops) — spending limits and self-improvement milestones.
- [Schedules](/c5/using-c5/schedules) — run a recipe automatically.
- [Analytics](/c5/using-c5/analytics) — see whether a change actually helped.

