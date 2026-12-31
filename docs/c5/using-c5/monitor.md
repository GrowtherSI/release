---
title: Monitor
description: Check that C5 itself is healthy and running well.
order: 9
---

# Monitor

Monitor is about C5 itself, not about your work. It answers: is everything running the
way it should be?

Most of the time you will never open this page. When something feels wrong, this is
where you look.

## What it shows

| Tab          | What it tells you                                             |
| ------------ | -------------------------------------------------------------- |
| **Summary**  | One screen with the overall state of things.                    |
| **Health**   | Whether each part of C5 is responding normally.                 |
| **Database** | The state of your stored data, its size, and its backups.       |
| **Tools**    | How reliable and fast each tool is, and whether any is paused after failures. |
| **Queueing** | How much work is waiting, and whether it is moving.             |

On the **Tools** tab, **Guardrail decisions** lists the calls C5's protections stopped,
changed or escalated. You see those of the workspace you are working in; administrators also
see the ones that belong to no workspace, such as calls C5's tools ran for Hermes Agent or
PicoClaw.

The error texts on this tab are shown to administrators only, unless an administrator has opened the
workspace so that members can read each other's work.

On the **Health** tab, **Error Log** lists the latest 50 warnings and errors of C5 itself and of the
workspace you are working in, for example a page that stopped working or an extension that did not
start. The same lines with all their details are in `logs/errors.log` in your C5 folder
(`~/.growther` unless you moved it).

When no notification email address is set, administrators at the machine running C5 see a reminder
here, _No notification email configured_, with a box to fill it in. It is the same address as in
**Settings › Alerts**; see [Alerts](/c5/configuration/settings#alerts).

The full record of blocked actions and anything unusual is on the **Security** page.

## Reading the health view

Each part gets a simple state:

- **Green** — working normally.
- **Yellow** — slow or struggling, but still going.
- **Red** — not working. Something needs attention.

Click any item that is not green. C5 explains what it means and usually what to do.

## When work seems stuck

Open **Queueing**. It shows the jobs waiting and how fast they are moving, in three tables:

- **Task Jobs** — the steps of your tasks: **Pending**, **Active**, **Completed**,
  **Failed**, **Suspended** (a pause symbol) or **Cancelled** (a struck-through circle). A
  job is suspended when its step stopped to wait for someone to answer a Tool Authorization;
  approving it queues a fresh job, so this one does not run again. A job is cancelled when
  the run or step behind it ended without it, for example a cancelled run; it will not run.
  The outcome of the run itself, and why a failed run stays failed when its card is moved,
  is in [How a run's outcome is counted](/c5/using-c5/analytics#how-a-runs-outcome-is-counted).
- **LLM Leases** — the model slots C5 hands out to the work that runs: **Active** while
  held, **Completed** once used, **Failed** when one expired unused.
- **System Jobs** — C5's background requests to a model, such as improving a task's
  description or the self-improvement work that runs in the gaps between real work. These
  show **Pending**, **Success** (a check mark) or **Expired** (a muted timer): a background
  job still waiting 7 days after it was queued expires without running, and is kept in the
  list (a request to improve a task's description never expires).

Each table's filter starts at **All Statuses** and offers that table's own statuses: Task
Jobs **Pending**, **Active**, **Completed**, **Failed**, **Suspended** and **Cancelled**;
LLM Leases **Active**, **Completed** and **Failed** (a lease is never pending); System Jobs
**Pending**, **Success** and **Expired**. Rows come newest first.

Click a row for its details. An administrator at the machine running C5 can also tick rows and
delete them, and use **Force Retry** and **Force Fail** in the details of a task job. Anyone else
sees the tables without these.

A queue that is long but shrinking is fine — it is just busy. A queue that is not moving
at all points at something blocking, usually a missing API key, a
[spending limit](/c5/using-c5/ops#what-happens-at-the-limit), or a task waiting for
[your approval](/c5/using-c5/hitl).

## Self-healing

C5 is built to fix itself where it can. If your browser closes, your internet drops, an
SI provider goes down, or the power goes out, C5 keeps track of what it was doing and
picks up where it left off when things come back.

Its data storage repairs, backs up, and recovers itself too. Monitor is where you can
see that this happened.

This means "something went wrong" usually does not mean "start over."

## Disk space

The **Database** tab shows how much room your data takes up. It grows as you use C5 —
history, files, and backups all add up.

If space gets tight, you can shorten how long old history is kept. See
[Backups and recovery](/c5/security/backups).

## When to worry

Open Monitor when:

- Work is much slower than usual
- Tasks are queued but nothing is starting
- You saw an error you did not understand
- You are running low on disk space

Otherwise, leave it alone. A quiet Monitor page is a good sign.

For specific problems and their fixes, see
[Common issues](/c5/troubleshooting/common-issues).
