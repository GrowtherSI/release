---
title: How C5 learns
description: How C5 works out which prompts, skills and helpers do your work best, and why it can be trusted.
order: 5
---

# How C5 learns

C5 gets better at your work the more it does. It tries small variations, keeps score of
what actually worked, and leans on what has proven itself. This page explains how that
scoring works, so you know what C5 is and is not concluding from your results, and when
something C5 learned has to be approved by an administrator before it is used.

## It counts, it does not guess

Every time a variation of a prompt (a "variant") is used and its work is graded, C5
records two plain numbers: **how many times it was graded**, and **how many of those it
did well**. Decisions are made from those counts, never from a running average.

Why it matters: an average that drifts with the last few results can make a good prompt
look bad after one unlucky day, and an untested prompt look as good as a proven one.
Counts do not. Five good results out of five is weaker evidence than ninety out of a
hundred, and C5 treats it that way.

## New ideas get a fair trial

A new variant starts as **unmeasured**, not as zero. C5 gives unmeasured variants a fair
share of trials until there is enough evidence either way, then shifts toward the ones
that win. It never retires something that simply has not been tried yet.

A variant is retired only when the evidence says, with high confidence, that it wins less
than 15% of the time. A newer variant replaces its parent only when it is clearly better
over at least ten graded trials each.

A version of an agent's role prompt that C5 writes for itself has to pass two more gates before
its fair trial starts: it is tried beside the prompt in use, and an administrator has to approve it.
Until then it is **switched off**: no task uses it, and it cannot be switched on in Labs (see
[Held until an administrator approves](#held-until-an-administrator-approves)).

## A new role prompt is tried first

C5 writes a new role prompt in three cases:

- **An agent's work scores poorly.** The **Prompt Optimizer** in **Settings › Budget** does this. It is
  on by default.
- **An agent's work keeps failing**, so that people have to step in more and more. This has no switch of
  its own.
- **Nothing is wrong, but a better prompt may exist.** **Sparring Mode** in **Settings › Budget** does
  this. It is off by default and has a spending limit of its own; see
  [Sparring Mode and its limit](/c5/using-c5/ops#sparring-mode-and-its-limit).

All three need **Auto-Propose Variants** in
[Settings › Learning](/c5/configuration/settings#prompt-self-improvement), which is on unless an
administrator turned it off. Turning it off stops all of this, and ends the trials that are running.

Then the new prompt has to earn its place:

1. The new prompt and the one in use answer the same recent tasks of that agent, five unless you
   change **Shadow Sample Size**.
2. The same rules score both answers, without being told which prompt wrote which.
3. The new one wins if it scores at least 3 points out of 100 better on average (**Minimum Improvement
   Delta**) and wins more tasks than it loses. Otherwise C5 drops it and asks nobody.
4. A winner waits in [Labs › Review](/c5/using-c5/labs#approving-a-prompt-c5-wrote), with its scores,
   for an administrator. No setting puts it to use without that.

**A trial cannot act.** Its answers go nowhere: the prompts have no tools, make no deliverables and send
no notifications. It runs when nothing else does, its cost counts in your budget, and it stops at the
**Hard Budget Cap**.

**Your tasks go to nobody new.** A trial sends the agent's recent tasks only to a model provider without
tools of its own that this agent's work already goes to. OpenClaw, Hermes Agent and the command-line
agents have tools of their own, so an agent that works only through them gets no new prompts. **Settings
› Learning** names the agents left out. To include one, let a model provider do some of its work.

**If you never see a new prompt**, look at the line under **Minimum Improvement Delta** in **Settings ›
Learning**. It says how many trials were won, lost or are still going in the last 30 days, or what is
missing. An agent also needs as many different recent tasks as the **Shadow Sample Size**.

## Two kinds of evidence, kept apart

C5 learns from two different signals:

- **The grade** a reviewer gives the work.
- **Whether a review was right**: did a reviewer that passed work let a real problem
  through, or did it send good work back for nothing?

These are counted separately, so one never distorts the other. When a review turns out
to have been wrong, the blame goes to the reviewer that actually made that decision, once
per decision.

## Skills: suggestions, not surprises

C5 can write skills as well as use them. An agent can write a skill, or rewrite one,
while it works; C5 distils a skill from a finished run in which an agent struggled before
it found what worked, and rewrites a skill that keeps doing badly. Every skill written
this way starts **switched off** and is scanned straight away. It switches on by itself
only when the scan passes. One with findings, minor or serious, stays off until an
administrator has read the findings and approves it. A rewrite works the same way: the
skill switches off until the scan of its new text passes, so new text is never used
before it has been scanned. See [Skill safety](/c5/security/skill-safety) for what the
scan looks for.

Some of these skills also wait for an administrator after their scan passes: one learned
from work that read untrusted content, and every new copy of a skill that C5 splits off
for one kind of task. See
[Held until an administrator approves](#held-until-an-administrator-approves).

C5 tracks which skills help which kinds of agent, taking into account which other skills
were used alongside them, so a skill is not credited for a companion's work.

When a skill is clearly helping an agent role, C5 **suggests** adding it to that role.
Administrators get a notification, and you decide: C5 never adds a skill to a role by itself.
To follow the suggestion, open the skill in **Labs › Skills**, choose the agent under **Assigned
Agents** and click **Assign** (see [Give a skill to an agent](/c5/using-c5/labs#give-a-skill-to-an-agent)).

On a computer that has run C5 for a long time, administrators may get one notification that lists
assignments that look as if C5 made them. Review them, and keep the ones you want: nothing is
removed for you.

## Held until an administrator approves

C5 learns from the work it does, and some of that work reads **untrusted content**:
anything someone outside could have written, such as a web page or search result, a
result from an MCP server, an image from the web, or a note, file or task that such work
wrote. Text like that can be written on purpose to steer an agent. If C5 turned it into a
lesson, a skill or a review rule, the same instruction could reach every later task. So
nothing C5 learns from such work reaches any other task until an administrator has read
it and approved it.

Every task that passes its quality gates feeds this learning, however its run is closed —
by C5 itself, or when someone moves its card on the board first. So what C5 learns from a
finished task is recorded, and anything learned from work that read untrusted content shows
up in **Labs › Review** for an administrator as that work finishes.

What waits for an administrator:

- **Anything learned from work that read untrusted content**: a lesson for the
  **Learning Database** (in [Ops](/c5/using-c5/ops) › Memory), a skill an agent wrote or
  rewrote, or a skill C5 distilled from a run. A skill that such work rewrites waits
  again, even if it was approved before.
- **Some kinds always**, whatever the work read, because C5 cannot trace them back to one
  piece of work: every review rule C5 proposes (including rules offered by the fleet),
  every new version of a role prompt C5 writes for itself, and every copy of a skill C5
  splits off for one kind of task.
- **Everything learned before this protection was added.** C5 cannot tell what earlier
  work read, so the lessons, review rules and skills that agents wrote or C5 distilled
  before then wait too, and the role prompt versions C5 had written for itself were
  switched off to wait with them. The earlier work itself counts as having read
  untrusted content until an administrator marks it trusted.

While something waits:

- A **review rule** is not used in any review or prompt, even if it is switched on. In
  [Human review › Rules](/c5/using-c5/hitl#rules) it is listed with the rules awaiting
  approval, marked **held for review**.
- A **skill** is switched off, and only an administrator's approval switches it on. In
  Labs › Skills it shows **Waiting for security scan** until its scan has run, then
  **Held for administrator approval**. Editing it or scanning it again does not release
  it.
- A **role prompt version** stays off and cannot be switched on in Labs › Variants.
- An agent role keeps the feedback already approved for it while a new rule learned from a
  failed run waits, and keeps it if that rule is rejected.
- A **Learning Database entry** is kept out of every other task's work.

Administrators decide in [Labs › Review](/c5/using-c5/labs#review). The tab is shown
only to administrators, and it cannot be used from a device paired through [Remote
Control](/c5/remote-control/overview). Each item shows its text, where it came from,
what it was learned from and, for a skill, its safety scan. **Approve** releases it;
**Reject** keeps it out of every prompt for good. Both ask you to confirm and take an
optional reason, kept in the [audit trail](/c5/security/audit-trail). Releasing
something does not always switch it on. A review rule C5 proposed starts switched off,
so after **Approve** here it still waits under **Pending Human Approval** in
[Human review › Rules](/c5/using-c5/hitl#rules), where **Approve** (or **Approve & Replace**)
puts it in force. A held rule can be released only here: elsewhere it shows **Review in
Labs**. The text shown here is the whole of what is released, a rule's description included;
if it changed after the page loaded, the approval is refused and you are asked to reload. A skill whose scan found
something stays off until an administrator also approves it with **Approve & Enable** in
Labs › Skills, which releases a held skill too.

Approving a new role prompt version switches it on. A role has at most five versions in use: when all
five places are taken, the card names the weakest, which is switched off at the same moment. If none of
the five has enough scored work to compare, the new version is approved but left off until you make room
in Labs › Variants. One that had already been in use, or retired, before it was held is
approved but left off; switch it on in Labs › Variants if you want it back. A rejected
rule is switched off and is never offered for approval again, and a rejected skill or
prompt version stays off.

This hold applies whatever **After untrusted content** (Settings › Extensions, which only
an administrator can change) is set to.
The role prompts that come with C5, and those adopted from the fleet, are not held (see
[Sharing with the fleet](#sharing-with-the-fleet)).

## Rules come with a score

When C5 proposes a review rule, the model that wrote it also says how sure it is that the rule helps.
You see it beside the rule, as **Confidence 80%** for example, or **No score**. It is the model's own
estimate, not a measurement.

The **Rule Confidence Threshold** in [Settings › Autonomy](/c5/configuration/settings#rule-confidence-threshold),
75% unless you change it, keeps the weaker proposals out of the way. **Human review › Rules**, **Labs ›
Review** and the rulebook in Analytics leave them out, say how many there are, and list them when you
press **Show them**. The threshold only shortens the lists. It never switches a rule on or off, and a
proposal without a score is always listed.

## Merged rules are proposals

C5 looks over the review rules in force for each role and may propose one rule that does the
work of several. This is the **Rule Consolidation Sweep**. It runs at the end of each
Retrospective Loop, which you turn on in **Settings › Budget**. An administrator at the machine can
also start it with **Run Sweep Now** in [Settings › Learning](/c5/configuration/settings#learning).
The merged rule is only a proposal. It names the rules it would replace, and those rules stay
in force until an administrator approves it with **Approve & Replace** in
[Human review › Rules](/c5/using-c5/hitl#rules). Until then nothing changes.

A role whose rules have not changed since its last proposal is not looked at again, so a
merge you reject does not come back unless the rules themselves change.

## Trusted specialists go first

C5 keeps a trust score for each specialist, built from how its past work was judged. When
the planner chooses who does a step, specialists are listed most trusted first. Nobody is
left off the list, and the planner still picks. About one task in ten keeps the old order
on purpose, so C5 can tell whether listing by trust actually helps.

## Every choice is recorded

Whenever C5 picks between options (which prompt variant, which helper service), it
records what it picked, the odds it gave each option at that moment, and what actually
ran. That record is what lets C5, and you, check later whether a choice was a good one,
without having to guess what it was thinking at the time.

## Sharing with the fleet

If you are connected to the [Mothership](/c5/mothership/overview), C5 can share prompts
that have proven themselves, and try ones other deployments have proven. The same rules
apply in both directions:

- C5 only shares a prompt backed by real graded results. A rule or prompt still waiting
  for an administrator's approval is never offered to the fleet.
- A shared prompt is published to the fleet only when the combined evidence is
  confidently positive. The order results arrive in never changes the verdict.
- Anything that fails C5's privacy screen is never used, and that decision is reported
  back so the fleet stops offering it.
- C5 also shares review rules that work well, the text of a review that a person confirmed as
  wrong together with its correction, and the names, technical details and scores of the
  models you use.
- Every text is checked before it is sent. One with a key, an email address, a home folder
  path or an IP address in it stays on your machine. C5 cannot recognize names, or what a
  text is about. See [Privacy](/c5/mothership/privacy) for what is sent.
- Prompts offered for a **trial** arrive switched off; you turn them on. A trial you
  never switch on is reported as declined after a week, so the fleet offers it to
  someone else.
- A fleet prompt that has already proven itself can be switched on automatically (the
  default), and C5 switches it back off and restores what it replaced if your own results
  show it doing worse. What it replaced is switched back on only if it has not since been
  held for review or rejected.
- Review rules from the fleet arrive switched off and wait for an administrator's
  approval, like every rule C5 proposes.

Fleet prompts are not held for an administrator's review the way prompts C5 writes for
itself are. They are not learned from your own work: each one passes the privacy screen,
a trial waits for you to switch it on, and every one is still judged against your own
results.

## Where to go next

- [How work gets done](/c5/agents/how-it-works) — the checks every task goes through.
- [Labs](/c5/using-c5/labs) — the Review tab, where administrators approve or reject what
  C5 learned.
- [Skill safety](/c5/security/skill-safety) — how a skill is scanned before it can be used.
- [Settings › Learning](/c5/configuration/settings#learning) — tune the learning pipeline.
- [Human review](/c5/using-c5/hitl) — where variants and rules can be reviewed by hand.
