---
title: Workspaces
description: Keep separate streams of work apart, and sign finished work.
order: 4
---

# Workspaces

A **workspace** keeps one stream of work separate from another. Think of it as a
different desk for a different job.

## When you need one

You probably do not, at first. One workspace is fine for most people.

Consider adding one when:

- You work for **more than one client** and their work must not mix
- You want **personal and work** things kept apart
- Different jobs need to stay **separately identified**, each with its own signing identity
- You need to **hand over proof** that a finished piece came from you

## What each workspace has

Each one keeps its own:

- Projects, files, and history
- Assigned agents
- Its people — each person belongs to exactly one workspace
- An owner

Budgets, model choices and folder access are **not** per-workspace: they are set once for
your whole install under **Settings**, and apply to every workspace.

Work in one workspace does not show up in another — the same tools, a different set of
papers. Each person sees only their own workspace's tasks, chats, schedules, Library, tags
and notifications, and inside it, out of the box, only their own work (see
[Whose work you see](#whose-work-you-see)). Agents can be assigned to more than one.

## Creating one

Only an administrator can create, edit or delete a workspace.

1. Go to **Workspaces**.
2. Click **Add Workspace**.
3. Give it a **Name** that will still make sense in six months, and a **Description** if
   you like.
4. Click **Create Workspace**.

## Who is in which workspace

An administrator decides, at the machine running C5. Select **Edit** on a workspace's card,
then choose its people under **Human Assignment** and its agents under **Agent Routing
(Fleet)**, and click **Save Workspace**. Or set **Workspace Assignment** in a person's
profile.

A new person goes into the **Default Workspace** unless the administrator adding them picks
another under **Workspace Assignment**, and anyone taken out of a workspace goes back to the
**Default Workspace**. Somebody whose account is made by single sign-on or a directory joins the
workspace chosen under
[Workspace for new people](/c5/configuration/settings#workspace-for-new-people), which is the
**Default Workspace** at first. A person already in another workspace shows as _Assigned elsewhere_
and cannot be picked until they are taken out of it, or moved with **Workspace Assignment**.
Only an administrator can move anyone, themselves included: a member cannot move themselves
into another workspace. A phone or tablet paired through
[Remote Control](/c5/remote-control/overview) cannot move anyone, even when it is signed in
as an administrator.

Moving someone does not move the work they have already done: it stays in the workspace
where it was done, and so do their schedules.

## Whose work you see

Inside a workspace, almost every task, schedule, run and Library item belongs to a person (see
[Who owns the work](/c5/security/permissions#who-owns-the-work)). Out of the box:

- **A member sees only their own work**: their own tasks and runs, their own schedules, and
  their own projects, deliverables, documents, notes and files in the Library, with the
  comments and notes on them. A colleague's work is not in their lists or searches.
- **An administrator sees everything in their own workspace.** An administrator account that
  has no sign-in credential yet sees only its own work, like a member, until it sets one (see
  [Who counts as an administrator](/c5/security/permissions#who-counts-as-an-administrator)).
- **Work with no owner is an administrator's.** A task, schedule, run or Library item with no
  owner, such as one an older version of C5 left or something an outside agent filed without
  working on a task, is seen and changed only by an administrator, and so is what untrusted
  content it read.
- **A conversation with an agent is shared** by everyone in the workspace who chats with
  that agent (see [Chat](/c5/using-c5/chat#starting-a-fresh-conversation)).

Only an administrator can widen this, so that every member sees all of the workspace's work.
There is no switch for it in **Settings**. See also
[Library](/c5/using-c5/library#whose-work-you-see) and
[Schedules](/c5/using-c5/schedules#who-a-schedule-belongs-to).

### Every workspace at once

Administrators, too, see only their own workspace's work, with one exception. On **Ops**,
**Labs**, **Analytics** and the **Library**, an administrator can switch on **All
workspaces** in the page header (the stacked layers icon on a narrower window) to see every
workspace on this install together. It is for looking, not for changing:

- In the **Library**, the header shows **All workspaces · read-only**, and nothing can be
  added, edited or deleted until it is turned off again (see
  [Every workspace at once](/c5/using-c5/library#every-workspace-at-once)).
- On **Ops**, **Labs** and **Analytics**, it shows **All workspaces · others read-only**: the
  administrator's own workspace's items still change as usual, while another workspace's are
  shown without their edit and delete controls.

It works only at the machine running C5: from a paired phone or tablet these pages show your
own workspace. The task board, **Schedules** and **Chat** always show your own workspace. The
choice is remembered for that administrator in that browser, and is off until they turn it
on.

## Signing your work

A workspace can sign finished work. A signature is proof of two things:

- **It came from you**, from this workspace.
- **It has not been changed** since you signed it.

A signed deliverable carries proof of where it came from. If it is altered afterwards,
that proof no longer checks out, and the person you sent it to can tell.

This matters when you deliver work to a client who needs to trust where it came from.

## How signing works

You do not sign anything by hand. A deliverable is signed **when it is produced**, and the
workspace it came from is recorded inside the signature, so everything your agents finish
carries its provenance already. The signing secret is one per install, not one per
workspace — the workspace is named in the token, it does not hold a key of its own.

What the Library gives you is the other half — **Validate**, which checks a file against its
signature and tells you whether it is intact and where it came from. Use it on something you
have received, or to re-confirm your own work before you send it.

Verification is done by this C5 — yours, or one you have given someone access to. There is
no public key to hand out yet, so a third party cannot verify a deliverable independently.

## Keeping workspaces tidy

- **Name them clearly.** "Acme Corp" beats "Work 2".
- **Budgets and folder access are install-wide**, not per workspace — set them
  once under **Settings › Budget** and **Settings › Locations**.
- **Think before deleting one.** Deleting a workspace is permanent. Its people go back to
  the **Default Workspace** and its agents are unassigned, but the work done in it does not
  go with them. The **Default Workspace** itself cannot be deleted.

## Where to go next

- [Settings](/c5/configuration/settings) — the install-wide settings every workspace
  shares.
- [Library](/c5/using-c5/library) — where signed deliverables live.
- [Permissions](/c5/security/permissions#who-owns-the-work) — who owns each task, schedule
  and run, and who counts as an administrator.
