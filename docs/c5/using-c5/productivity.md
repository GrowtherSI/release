---
title: Productivity
description: The Kanban board — watch, manage, and organize the work your agents are doing, from To do to Done.
order: 3
keywords:
  - kanban
  - kanban board
  - task board
  - board
  - columns
  - to do
  - in progress
  - blocked
  - review
  - done
  - drag and drop
  - sub-tasks
  - pending sub-tasks
  - task queue
  - task orchestration
  - agent network
  - virtual office
  - task owner
  - untrusted content
  - code directory
  - development folder
---

# Productivity

Productivity is the task board — a **Kanban** board. Every job your agents are doing for you
shows up here as a card, so you can see the whole picture at once.

The tabs at the top of the page switch between four views of the same work:

| Tab                    | What it shows                                                   |
| ---------------------- | --------------------------------------------------------------- |
| **Kanban**             | The board: one card per task, in columns from **To do** to **Done**. |
| **Task Orchestration** | How a task's steps connect and where each one stands.           |
| **Agent Network**      | Your agents, and the work passing between them.                 |
| **Virtual Office**     | Your agents at work in a 3D office, with a small Kanban board on the wall. It needs 3D graphics (WebGL) in your browser; without them it shows a card that says so, and everything else in C5 works as usual. |

## The Kanban board

Work moves across columns from left to right as it goes:

| Column       | What it means                                     |
| ------------ | ------------------------------------------------- |
| **To do**    | Lined up and waiting to start, or paused until an agent's request is answered. |
| **In progress** | An agent is working on it right now.           |
| **Blocked**  | The work stopped before it passed. The card says why. |
| **Review**   | The work passed C5's final check and waits for you to approve it. |
| **Done**     | Finished. Results are in your Library.            |

For work your agents do, **Review** means the work passed. C5 moves a task there once its
final check has passed the work, while **Automated Review** is off; with it on, work that
passes goes straight to **Done**. Open the task to approve or deny it (see below).

**Blocked** means the work stopped before it passed. When C5 stops it, the card says why. If
C5 needs a decision from you, the card asks for it: write a note, then click **Approve** or
**Reject**. Otherwise it shows the reason. A long one is cut to two lines: point at it or tap
it to read the rest, or open the task to see it in full under **Why this is blocked**.

You can drag cards between columns to change what happens next. Move something into
**To do** to queue it up, or out of the way if you changed your mind.

A card with **AI Enabled** off is work for people, and it stays where you put it. Drag one
into **In progress** and it stays there until someone moves it; C5 no longer sends it back
to **To do** after a few idle minutes. A card with **AI Enabled** on that sits in **In
progress** with nothing running is still moved back to **To do**, so C5 can start it again.

You can switch AI on or off from a card's menu too: **Enable AI** or **Disable AI**, then
confirm. **Disable AI** never leaves a card with nobody on it. The card stays with the person
it is assigned to, or comes to you if nobody is, including a card that was started from chat.
Switching AI on for a paused card does not start it (see
[Changing what happens next](#changing-what-happens-next)).

A card with no categories or tags shows a quiet _No categories yet_. Click it to open the
task, where you can add them. It is not shown to people who can only view tasks, on deleted
or archived tasks, or while C5 is still picking a new task's categories. See
[How a new task gets its title and categories](/c5/using-c5/chat#how-a-new-task-gets-its-title-and-categories).

A sub-task that orchestration created waits in its own block under **To do** until you
approve it. See [Sub-tasks](#sub-tasks).

A card assigned to an OpenClaw, Hermes Agent or PicoClaw agent carries a small shield. Point
at it to read why: work sent to such an agent counts as untrusted content from the start. See
[Work that read untrusted content](#work-that-read-untrusted-content).

### Whose tasks you see

Every task belongs to a person. The tasks you create, on the board or in
[Chat](/c5/using-c5/chat#asking-for-something), are yours, and so is a task an agent files
while working on your task or in a run you started. A sub-task, and a follow-up task that a
[post-completion recipe](#running-recipes-after-a-task-finishes) starts, belongs to the owner
of the task it came from. See [Who owns the work](/c5/security/permissions#who-owns-the-work).

Out of the box, a teammate who is not an administrator sees only their own tasks on the
board, and only their own runs on **Task Orchestration**. An administrator sees every task in
their own workspace. A task that an older version of C5 left without an owner is an
administrator's: only an administrator can see it, change it, rule on it or see what
untrusted content it read. Only an administrator can widen this so that teammates see each
other's tasks; there is no switch for it in **Settings**. See
[Whose work you see](/c5/configuration/workspaces#whose-work-you-see).

## Creating a task

1. Click **New Task** at the top right of the page.
2. Give the task a title and describe the work.
3. Click **Create Task**.

You can also create a task from [Chat](/c5/using-c5/chat#asking-for-something).

### The Intent Wizard in the task window

The **Intent Wizard** under the description of a new task helps you turn a short
description into a clear brief: what to do, how and why, what to leave out, and what a good
result looks like. It works the same way as on the
[Create Task card in Chat](/c5/using-c5/chat#sharpening-a-request-with-the-intent-wizard).
The button can be clicked once the description has some text in it. It is there only while
**Intent Wizard** is on in **Settings › Budget** (it is to begin with).

1. Click **Intent Wizard**. C5 fills in **Depth (What/How/Why)** and **Exclusions (What
   to avoid)** from what you wrote. Change anything you like.
2. Click **Next** to have C5 rewrite the description. **Skip** puts your answers into the
   description as they are, and the **×** closes the wizard.
3. While C5 works, the wizard says **Enhancing Intent** (or **Queued** while it waits its
   turn), and the description cannot be edited.
4. Read the new description over, change it if you want, and click **Create Task**.

While the description is being rewritten, or any attached image or document is still being
analyzed, **Create Task** shows moving dots and waits. Point at it for the reason: _Waiting
for the intent enhancement to finish_, _Waiting for the image analysis to finish_, or
_Waiting for the attachment analysis to finish_. Attached files show a shaded tile while
queued, moving dots while analyzing, and their **AI Analysis** tooltip once ready — and
each summary is folded into the `# Attachments` section of the task description so the
Intent Wizard and Planner can use it right away.

**Abort**, beside **Enhancing Intent**, stops the rewrite for good. Your description goes
back to what it was before you clicked **Next**, and C5 does not try that rewrite again: an
answer that arrives late from it is ignored.

If something goes wrong:

- **You reload the page, or C5 restarts.** The wizard picks up where it was: it finishes,
  or says what went wrong. **Abort** still puts your earlier description back.
- **The rewrite fails.** The wizard says why, with **Retry** and **Abort**.
- **A budget cap is holding it.** The wizard says _Held by the budget cap — Abort to create
  the task without enhancement_. Click **Abort**, then **Create Task**.
- **The Intent Wizard is switched off while you use it.** The wizard goes back to your answers and
  says _The Intent Wizard is switched off. Your text is kept._ Click **Use this text** to put them
  into the description. If a budget cap was holding the rewrite, it says _The Intent Wizard is
  switched off, so this will not run — Abort to go back to your text_: click **Abort** first. If the
  wizard is switched on again, your answers are still there and so is **Next**.

### The readiness check

Before a new task is created, C5 takes a quick look at its title and description to see
whether they say enough for the work to start well. The check runs whether **AI Enabled**
is on or off. While it runs, **Create Task** shows a few moving dots, and pointing at it
says _Checking task description readiness_. It gives up after 90 seconds at most.

If the description looks thin, a box opens under the button: **More detail recommended**,
a short reason, and a list of what seems to be missing. You choose what happens next:

- **Edit** closes the box so you can add detail. So does **Esc**, or simply typing in the
  title or description. Click **Create Task** again when you are ready, and C5 checks the
  new text.
- **Intent Wizard** opens the wizard to sharpen the description with you. It is offered
  when the wizard is available and you have not used it on this task yet.
- **Create Anyway** creates the task as it is. C5 does not ask again about the same text.
- **Cancel** asks first: _Cancel task creation?_ _This task has not been created yet.
  Cancelling now will discard it._ **Keep** goes back; **Discard** throws the new task away.

The check never stops you creating a task. If it cannot get an answer — the model is busy
or offline, or it takes too long — the task is created as if the check had passed. A
description the Intent Wizard has already sharpened, and that you have not changed since,
is usually not checked again.

The check, and the AI that names, tags and sizes up the new task, never see the
**AI Analysis** of an attached file from the web or one made from web content: that part is
left out of what they read, and the rest of the request is checked as usual. The task itself
keeps it, marked as untrusted.

The same check runs when you click **Auto Create** on a task card in
[Chat](/c5/using-c5/chat#asking-for-something), with the same box and the same choices.

### Images and files you attach

When an agent works on a step, it is given the task's attached images, with a few limits
so a request is never too big for the model to accept:

- At most **five images** per step, and about **1.5 MB** of images in all. An image sent
  twice counts once. Large images are scaled down to fit within 1024 × 1024 pixels first.
- Images beyond the limit are not sent, but the agent is told their names, so it knows they
  are on the task.
- Steps that plan or check the work are told the images' names instead of being sent the
  images themselves.
- Other files, such as PDFs and documents, are passed on as text where C5 can read them,
  up to 12,000 characters each, and never as images.
- A file an agent downloaded from the web is passed on as C5's summary of it, never its own
  text. If a safety scan flagged it, the step is told only that it was held back.

If a model still refuses a request because of the images in it, C5 tries that step once
more with the images left out (the agent is told their names), so the work can carry on.

A picture or file that came from the web, or was made from untrusted content, is untrusted
content itself: a step that is given one counts as having read it (see
[Work that read untrusted content](#work-that-read-untrusted-content)). When you attach such a
picture, C5 describes it only with a model that has no tools of its own, one of your
[model providers](/c5/configuration/model-providers). If none of them can read pictures, the
picture gets a note of its type and size made on this computer, labelled as not an AI
analysis, instead of a description. If an administrator has turned
[**Summarise Untrusted Files Without AI**](/c5/configuration/settings#tools) off, it cannot
be described at all: it is ringed in red, and says so when you point at it.

Such a file's **AI Analysis** is marked as untrusted everywhere the task uses it: in the
agents' steps, and in the reviews and the final check that judge the work, which also count
the task as having read untrusted content. Its name is shown on one shortened line, so a
file's name cannot add text of its own to those checks.

### Picking a recipe

Under **Recipe**, pick one of your [recipes](/c5/using-c5/labs#recipes), and the task
follows it. Leave it on **— No Recipe (Standard Planning) —**, and C5 plans the work from
scratch. If the recipe you picked has been deleted by the time the work starts, C5 plans
from scratch instead.

If C5 knows a recipe that suits what you wrote, it suggests it under the picker, as
**Suggested recipe:** and the recipe's name. **Use** picks it; **Dismiss** hides the
suggestion.

If the picker is still there when you edit the task later, you can change the recipe and
click **Save**. Once the work has started, the picker is gone.

A recipe you chose on the **Create Task** card in [Chat](/c5/using-c5/chat#asking-for-something)
comes with you: click **User Defined** on the card, and the task window opens with that recipe
already chosen.

### Where a task's code goes

Every task has a folder of its own in the **Agent Working Folder**, named after the task and the start
of its id, such as `Fix-The-Login-1a2b3c4d`. Work that produces code can put its source in a **Code Directory** instead: a folder of yours, such as a repository.

A task of type **Coding**, **Bug**, **Test**, **DevOps** or **Data Science** uses your first
**Development Folder** (see [Locations](/c5/configuration/settings#locations)), in a new subfolder
named after the task. So does a **General** task that C5 sorts under **Software, Data & AI**. Its
task window shows no **Code Directory** until it has a folder, so to choose one or switch it off
beforehand, pick one of those types.

For those types, the task window shows the folder under **Code Directory** while you create the
task, or edit it before its work starts:

- **Write to repo** switches it on or off. Off means the code stays in the task's own folder, and
  C5 keeps that choice.
- **The folder list** holds your Development Folders. An administrator also sees **Custom
  path...** for any other folder.
- **Make new subdirectory** puts the work in a subfolder of its own. Untick it to work directly in
  the folder, for example in a repository you already have.

A **Design** task has the same choice, but uses a Code Directory only when you switch it on.

Source and build files go to the Code Directory. Notes, reports and data files stay in the task's
folder, unless the agent says they are part of the project. A sub-task, or a recipe that follows
the task, continues in the same folder as the task it came from.

**C5 keeps the code in the task's own folder** when:

- no **Development Folder** is set;
- the task, or a file on it, includes untrusted content, such as a document from the web;
- an agent created the task without saying what kind of work it is;
- the task was made with `/c5 orch -i` in Chat, which does not record what kind of work it is;
- it is a scheduled task, and the folder is not a permitted write directory (see
  [Where a schedule's code goes](/c5/using-c5/schedules#where-a-schedules-code-goes));
- an earlier run of the task already did its work there;
- the folder is not there, or cannot be written to: it was moved, its disk is not connected, or
  the disk is full. The task's notes say which.

Choose a folder yourself to use one all the same: open the task before its work starts and pick it
under **Code Directory**. In a task that includes untrusted content, a write there then normally
asks a person, and files the agent only puts in its answer stay in the task's own folder. Once the
run has started the folder cannot be changed; to use another one, create a new task. An open task
shows its folder under **Code Directory**, with _(the default for this kind of work)_ when C5
picked it.

**The folder must exist.** C5 makes the subfolder for the task, but not the folder you name, so a
mistyped path is refused: _The code directory … does not exist. Choose a folder that exists, or
create it first._ If the folder or its disk goes away while the task works, new source is kept in
the task's own folder, with a note. Create the folder or connect the disk, and C5 uses it again
from the next file. What was kept in the task's folder meanwhile stays there, so copy it over if
you need it in the project.

When a listed **Development Folder** is not there, an administrator at the machine is told before the
work starts: the task window, a schedule and the card in Chat say _C5 does not use this folder. It
does not exist. Create it or connect its disk._

**If C5 stops using the folder**, because an administrator took it off the list or a link now leads
somewhere else, new source goes to the task's own folder and the task says so under **Code
Directory**. Before the work starts you can edit the task: when C5 asks you to confirm the folder,
check where it leads, press **Use this folder again** and save, or choose another one.

Being the default does not let an agent write there without asking: a write into the Code
Directory needs an approval, or a grant an administrator gave (see
[When an agent asks](/c5/security/permissions#when-an-agent-asks)). Only an administrator can
choose a folder outside your Development Folders and the Agent Working Folder; see
[Who can choose a Code Directory](/c5/security/permissions#who-can-choose-a-code-directory).

### Searching your documents

**QMD Enabled**, under **Agentic Features**, lets the task search memory. It starts on when
**QMD Data Folders** are set, and the task then searches those folders for documents that match
its title, goal and description. When it finds one, the task counts as having read untrusted
content and asks for approval more often, so switch it off for work that does not need your
documents. See [Memory search](/c5/tools/memory-search#how-agents-use-it).

### If the pipeline hand-off fails

With **AI Enabled** and **Orchestration** both on, **Create Task** saves the task first, then
hands it to the pipeline. If that hand-off fails, you see _Task created, but its pipeline
hand-off failed. The pipeline will start on its own within a few minutes._

You do not need to do anything. The task is saved. If you created it in **To do**, C5 starts
its pipeline itself within a few minutes, as long as the task is still in **To do** with
**AI Enabled** on, and has not been archived or deleted. If you created it in another column,
its pipeline already started when you created it.

## Looking inside a task

Click any card to open it. Inside you will find:

- **The plan** — every step, and which ones are finished
- **The work** — what each agent did and what came back
- **The cost** — how much this task has used so far
- **The files** — anything made along the way
- **Post-completion recipes** — follow-up recipes that start automatically once this task's work is approved
- **Untrusted content** — whether its work read anything written outside C5, such as web pages, and where from
- **The history** — a full record of what happened, in order

This is the place to look when you want to know *why* something turned out the way it
did.

### Opening a task's files

Once a task has made something, its card lists the files, with **Open Directory** for its working folder.
Anyone who can see a task can open its files and folder this way, not only administrators.
Source code in a [Code Directory](#where-a-tasks-code-goes) is not in that folder: open the task
and look under **Code Directory** for where it is.

Files open on the computer running C5. If one cannot be opened, the card says why:

- _That file is no longer on disk, or is not one you can open._
- _That file is outside C5's working folder, so it cannot be opened from here._
- _Files open on the machine running C5, not from a remote device._ — you are using C5
  through [Remote Control](/c5/remote-control/overview).

### Approving work in review

**A task waiting for review** shows **Human Review Required** inside it. Enter your
reasoning, then choose **Approve** or **Deny**. The ruling is offered to someone with
**Edit** on **Sidebar: HITL Button & Modal** in **Settings › Access** who is also the task's
owner or an administrator. Every task has an owner, including one an agent or C5 itself
created (see [Whose tasks you see](#whose-tasks-you-see)); a task left without one by an
older version of C5 is an administrator's to rule on. Anyone else sees why instead of the
buttons: _Needs HITL edit permission to approve or reject tasks._, or _Only this task's
owner or an administrator can approve or reject it._ See [Human review (HITL)](/c5/using-c5/hitl).

When you edit a task, the title, description and reasoning boxes each have a small microphone.
Click it, say what you mean, and click again to stop — your words land in the box so you can read
them over before saving. Reasoning is the one people dictate most: it is the field where you are
explaining yourself rather than naming something, and it is quicker said than typed. See
[Voice](/c5/using-c5/voice).

### Work that read untrusted content

Web pages, search results, files and pictures from the web, and what an extension (MCP
server) returns were written by people you do not know, and some are written to steer an
agent. C5 calls that **untrusted content**, and it remembers which tasks and runs have read
some. A task created by such work, a task an agent created through C5's agent API, a
sub-task or follow-up task of an untrusted task, and every later run of a task once one of
its runs has read untrusted content count as untrusted from the start. So do tasks and runs
from before C5 kept this record.

When a task's work has read some, its details show **Read untrusted content: N sources** (or
**Read flagged content**, when a safety scan flagged some of it), and so does the run you pick
on the **Task Orchestration** tab. Click it to see where it came from: the sites and kinds of
source (never search words or file paths), the tools that read them, under **Read with:**,
and whether some of it came from this task's other runs or a parent task. With **After
untrusted content** in **Settings › Extensions** at **On**, the default, or **Strict**,
actions that would normally run on their own ask a person first, and scheduled work skips
them and carries on. Only an administrator can change that setting. See
[After work reads untrusted content](/c5/security/permissions#after-work-reads-untrusted-content).

An administrator at the machine running C5 can click **Mark trusted**, answer **Why is this
task safe to trust?**, and confirm with **Mark trusted** (on a run, the question asks about
the run). The reason is kept in the [audit trail](/c5/security/audit-trail). The task then
gets the usual checks again, until it reads untrusted content again. Marked while it is
working, it is trusted from its next step. If it still inherits untrusted content (a task
from a parent task, a run from its task), C5 says it is still untrusted. Everyone else sees
the badge without the button.

**Work sent to a gateway agent.** An OpenClaw, Hermes Agent or PicoClaw agent runs tools of
its own inside its gateway, where C5 cannot check each call, so everything sent to one counts
as untrusted from the start. A task whose run was sent to one shows an **Untrusted from
dispatch** notice in its details. See
[Tools for gateway agents](/c5/tools/what-tools-do#tools-for-gateway-agents).

## Sub-tasks

While it works on a task, orchestration can split part of the task into a **sub-task**: a
separate task on the board for one piece of the work. This only happens with **Create
Sub-Tasks** turned on in **Settings › General › Tasks**. It is **off** by default, and while
it is off, tasks are never split. See
[the Tasks panel](/c5/configuration/settings#general-the-tasks-panel).

Nothing a sub-task does starts without you. Every new sub-task waits for your approval. A
sub-task belongs to the owner of the task it came from, so it appears on that person's
board; if C5 cannot find an owner for it, the sub-task is not made.

### Telling a sub-task apart

A sub-task's id starts with `task_`, like many other tasks, so look at its id badge
instead: on a sub-task it is **yellow with black text**, on its card and in its task window.
Point at the badge and, under the usual _Click to copy Task ID_ line, it shows **Parent
task:** and the parent's title. Click the title to open the parent task. While you are
editing the sub-task, the parent's name is shown as plain text, so a click cannot throw
your changes away; **Save** or **Cancel** brings the link back.

If a link to a task cannot be opened — the task was removed, or it is not one you may see —
C5 says _That task is not available. It may have been removed, or you may not have access to
it._, and the window stays on what you had open.

### Pending sub-tasks

New sub-tasks wait in a separate block at the bottom of **To do**, headed **Pending
sub-tasks** with a count. The block only appears while there are sub-tasks in it, or while
you are dragging a sub-task.

Nothing in that block is picked up by orchestration. Agents cannot move a pending sub-task
either; only a person dragging it on the board can. Point at the block's heading or the
space between its cards (not at a card) to see a reminder of how it works.

### Approving a sub-task

Drag a sub-task up out of the block into **To do** to approve it. Approving does not start
it at once:

- **Sub-tasks are created with AI Enabled off.** An approved sub-task with AI still off
  stays in **To do** for people to work on.
- **With AI Enabled on,** an approved sub-task is picked up in the normal task order, like
  any other task waiting in **To do**.

To let agents do a sub-task, open it, turn **AI Enabled** on, and click **Save**. You can do
this while it is still pending; it then starts in the normal order once you approve it. On
a sub-task that is pending, or approved but not started yet, the **Orchestration** switch
follows **AI Enabled** and cannot be set on its own. The line under it says where the
sub-task stands: _On with AI Enabled. Waiting for approval — once moved into the upper To Do
area it is picked up by the normal task order._, or, once approved, _On with AI Enabled.
Approved — starts by the normal task order._

You can also drag a pending sub-task straight to another column. Dragged to **In
progress**, it is released for work there: with **AI Enabled** on, its work starts; with it
off, it stays in **In progress** for people.

### Stopping a sub-task

Drag a sub-task back into the **Pending sub-tasks** block, from **To do** or any other
column, to stop work on it. It stays stopped until someone drags it out again. A pending
sub-task asks for no sign-offs, and dragging one into the block withdraws any it was
waiting on; to decide it, drag it out first.

Only sub-tasks can go in the block. Normal tasks cannot be dropped there.

Turning **Create Sub-Tasks** off stops new sub-tasks from being made. Sub-tasks that already
exist stay where they are, pending ones included, until someone moves them.

### The To do count

The count beside **To do** counts tasks and sub-tasks separately. It shows one number when
only one kind is there (**0** when the column is empty), and two when both are: **3/2** means
three tasks and two sub-tasks. Sub-tasks you approved still count as sub-tasks. Point at
the count to see **Tasks: 3** and **Sub-Tasks: 2**, listing only the kinds that are there.

The **ⓘ** beside the page title explains the same rules under **💡 How Sub-Tasks Are
Approved**. That is the place to look on a phone, where the block's own reminder does not
appear.

## Running recipes after a task finishes

Sometimes finishing a task is only the first step. For example, one task might write a
social post and make an image for it. Once that post and image are ready, you might want a
recipe that posts to X.com and another recipe that posts to LinkedIn.

**Post-Completion Recipes** let you line up recipes on a task so they start automatically
as soon as the task's deliverables are approved — using the finished work and images the
task just made.

### When they start

Post-completion recipes wait until the task is approved and moves to **Done**:

- If **Automated Review** is on, the recipes start as soon as C5's review passes the work.
- If the task waits for your sign-off (**Human Review Required**), the recipes start right
  after you click **Approve**.

You can add, remove, or reorder post-completion recipes at any time before the task is
**Done**.

A recipe step lists the files it is handed. For a file from the web, or one made from web
content, it does not copy the file's **AI Analysis** into its own request, and the step
starts out counted as having read untrusted content; its agents still get the file, marked
as untrusted.

### Setting up a recipe list

When you open a task, the **Post-Completion Recipes** section shows any recipes already
lined up, or _No post-completion recipes configured for this task._ if none are set yet.

1. Open the task and click **+ Add Recipes** (or **Manage** if recipes are already set,
   or double-click the **Post-Completion Recipes** section, or click **Edit** at the top).
2. Under **Post-Completion Recipes**, open **Select a recipe to trigger after completion...**,
   pick a recipe and click **Add Recipe**.
3. Add as many recipes as you need.
4. Drag the handle on the left of any recipe — or use its up and down arrows — to put the
   list in the order you want. Click the trash button to take one off the list.
5. Click **Save**.

### Saving and reusing Recipe Bundles

If there is a set of follow-up recipes you use often — like posting to X.com, then
LinkedIn two hours later, then drafting a newsletter — you can save the whole setup as a
**Recipe Bundle** and apply it to future tasks in one click:

1. In the **Post-Completion Recipes** editor, click **Recipe Bundles** in the top-right
   corner of the section.
2. To save your current list (including its Serial or Parallel mode, custom notes, file
   filters, and wait timers), type a name in **Bundle name** and click **Save Bundle**.
3. On any future task, open **Recipe Bundles** and click **Apply** next to a saved bundle
   to load the entire chain right away.

Your bundles are listed under **Saved Recipe Chain Bundles**, for everyone in the workspace. The trash
button beside one deletes it. If you save under a name that is already there, the new list replaces
the old one. Only the bundle's owner or an administrator can replace or delete it, and saving needs
**Edit** on **Productivity**. A workspace holds up to 50. When it is full, C5 says _This workspace has
as many bundles as it can hold. Delete one, then save again._

### One after another, or all at once

Choose how the recipes run with the **Serial** and **Parallel** buttons at the top of the
section. The choice matters once your list has two or more recipes:

- **Serial** runs them one by one from top to bottom. Recipe 1 starts when your task
  is approved. Once Recipe 1 finishes and its work is approved, Recipe 2 starts next, and
  so on down the list.
- **Parallel** starts every recipe on the list at the same time as soon as your task is
  approved.

The editor follows the button you choose. Once recipes are on the list, the line under them
starts with **Serial order:** or **Parallel fan-out:**. While the list is still empty, the
example under the picker changes with it: with **Serial** it describes
_posting to X.com, then LinkedIn_ in serial order, and with **Parallel**,
_posting to X.com and LinkedIn_ in parallel order.

### Extra instructions, auto-matched file filters, and step delays

Click **Options** on any recipe in your list to tailor how that step runs:

- **Custom instructions / channel overrides** — write a short note for just that recipe.
  For example, tell your X.com recipe _"Keep it punchy and add 3 hashtags"_ and your
  LinkedIn recipe _"Use a warm, professional tone for founders."_
- **Deliverables to pass to this recipe (with Auto-match)** — by default (**All types**),
  C5 hands every approved piece of work and image from the task to the recipe. When you
  add a recipe whose purpose is clear (such as a social graphic post, a code deployment,
  or a design review), C5 automatically pre-selects the matching file types (**Document**,
  **Code**, **Design**, or **Image**) and marks them **Auto-matched**. You can click any
  filter pill to change the selection, or click **Auto-match** to restore C5's suggested
  file types.
- **Step Delay Offset (Wait Before Trigger)** — if you want a pause before a recipe
  starts (for example, waiting **+2 hours** after an X.com post before publishing on
  LinkedIn, or **+24 hours** before sending a follow-up summary), pick a delay from the
  dropdown (**Immediate**, **+15 minutes**, **+30 minutes**, **+1 hour**, **+2 hours**,
  **+4 hours**, **+12 hours**, or **+24 hours**).

### Watching the chain and jumping between tasks

On the board, any card that has post-completion recipes — or was started by one — wears a
small **Chain** badge:

- **Chain 2** (indigo) — 2 recipes are lined up and waiting for this task to finish.
- **Chain 1/2** (amber) — step 1 of 2 is running now.
- **Chain 2/2 ✓** (green) — every recipe in the chain has finished.
- **Chain 1/2 !** (red) — the chain stopped and needs your attention.

Inside the task, the **Post-Completion Recipes** section shows which step is running and
gives you one-click buttons — **Jump to Triggered Task**, **Parent Task**, and **Root
Task** — so you can hop straight from the original task to the follow-up tasks it created,
and back again.

When a recipe step is waiting on a **Step Delay** timer, the task shows a **Chain
scheduled** badge along with the time the next recipe is set to start. If you do not want
to wait, click **Run Now** to skip the timer and start that recipe immediately.

### If a chain stops

If a recipe in the chain cannot start (for example, because that recipe was deleted) or a
step in a serial chain fails, the chain stops and tells you why in plain words. Once you
fix the problem, open the task and click **Resume Chain** to start the stopped step and
keep the rest of the chain going.

## Seeing your agents work together

The **Agent Network** view draws your agents as a picture. Lines connect agents that are
passing work to each other, and they light up as work moves.

It is a fast way to spot a bottleneck — if everything is pointing at one busy agent, you
will see it right away.

## Keeping things organized

As you use C5 more, the board fills up. A few ways to keep it under control:

- **Archive** finished work you no longer need to see. **Archived** on the board (_Show
  archived tasks_) opens the archived tasks, and **Filter archived…** finds one again.
- Deleting a task that has attachments asks what to do with them first. All of them are
  chosen to be deleted with the task; unselect the ones to keep in your Library, or use
  **Select None** and **Select All**. If C5 can't delete the chosen files, for example
  because they are locked, it keeps the task too and tells you. To delete only the task,
  choose **Select None**, then **Confirm Delete**. When only some of the chosen files are
  locked, C5 deletes the task and the others, and the locked ones stay in your Library. A
  file that another task uses, or that is not yours to delete, stays as well.
- **Deleted** tasks have a drawer of their own (_Show deleted tasks_), with **Filter
  deleted…**, for those with **User View** on **Kanban Deleted Column** in **Settings › Access**. For
  anyone else, a deleted task cannot be opened, nor its run, notes or files.
- **Scheduled** work that finished in the past 7 days is always in **Done**. Older finished cards
  and those still waiting to start are hidden until you choose _Show scheduled tasks &
  requests_. A scheduled card that is running, waiting on you, or that you paused with
  `/c5 pause` shows either way, so you can always drag a paused one to **In Progress** to
  resume it. C5 clears finished scheduled cards off the board once a week, unless you
  [change that](/c5/using-c5/schedules#watching-them-run).
- **Tag** related work so you can pull it up together later. See
  [Tags](/c5/configuration/tags).
- **Put tasks in a project** so client work stays separate from your own. See
  [Projects](/c5/using-c5/library#projects).

## Changing what happens next

You are not stuck with the plan C5 made. You can:

- **Reorder** the queue by dragging cards
- **Pause** a task and come back to it
- **Cancel** a task you no longer want
- **Retry** a task that failed, after you fix what caused it

Moving a card to **Blocked** or archiving it after its run has finished closes the run with
the outcome it really had: failed if the Team Lead did not pass the work or a step failed.
A run you cancel keeps that outcome even if C5 was finishing it at the same moment, and a
run waiting for your answer keeps waiting. See
[How a run's outcome is counted](/c5/using-c5/analytics#how-a-runs-outcome-is-counted).

**A card you stop stays stopped.** Moving a card to **Blocked**, archiving it, deleting it,
or pausing it with [`/c5 pause`](/c5/using-c5/chat#commands) stops its work for good, also
when its run had already failed: C5's automatic recovery does not restart that run or move
the card back to **In progress**. An automated-review card you moved to **Blocked** is not
sent back to **To do** either, so it is not started again on new work, and its open
question is not answered for you. A paused card stays in **To do**: C5 does not start it
again on a fresh run a few minutes later, and does not move it on to **Review**, **Done** or
**Blocked**. That holds for a card paused before C5 had started any work on it, and for a
step that was still working when you stopped the card: it stops too, and nothing it finishes
afterwards moves the card or asks you anything.

To start the work again, move the card to **To do** or **In progress** (a paused card is
already in To do, so drag it to **In progress**), press **Resume from this step** on the step
the stop cancelled, press **Retry** on a step that failed, or answer one of its sign-off
questions. **Resume from this step** is in the step's details on the run graph and in the
card's details. Its run picks up where it stopped: finished steps stay finished, the stopped
step runs again, and the steps after it follow in order. A step that was waiting on a
sign-off when you stopped the card runs again too, so the card finishes its work. A paused
card whose work had already finished, or that C5 had not started yet, starts fresh work
straight away when you drag it to **In progress**. From then on, automatic recovery looks
after it again.

A paused card says **Paused** on the board: _Paused. Nothing starts until you drag it to In
Progress._ That holds whether you paused it before C5 had started any work on it or while C5
was working on it. Switching its AI off and on again does not start it. When you switch AI on
for a paused card, from the card's menu (**Enable AI**) or in the card's details, C5 says so:
_AI is on, but this card is paused, so nothing has started. Drag it to In Progress to resume
it._
Stopping work part-way also withdraws any sign-off question it was waiting on (see
[Human review](/c5/using-c5/hitl#tasks)).

**Restoring a card does what its column says.** Dragging a card out of the archive or the
deleted list works the same way for both:

- Dropped in **To do** or **In progress**, its work starts again where it stopped, even if
  it was stopped at its very first step.
- Dropped in **Blocked**, **Review** or **Done**, it comes back stopped, as you left it. C5
  does not restart it or move it out of Blocked. Drag it to **In progress** later and its
  work starts.

While a card is archived or deleted, **Retry** and **Resume from this step** on its run do
nothing except tell you to restore the card first: _This card is archived. Restore it first,
then retry — restoring it into To Do or In Progress resumes its work._ Restoring it into **To
do** or **In progress** is how you resume it.

## When an agent may not do a step

Each kind of work needs a level of autonomy, set in **Settings › Autonomy**. When a step goes to an
agent that may not do it, the card and the task window show **Autonomy Blocked**, or **Run stopped**
when the whole run waits: that is decided by **Conflict Mode** on the same tab. In a stopped run no
step starts until you answer, and finished work is kept, also when C5 restarts.

- **Swap Agent & Restart** gives the step to another agent. Choose it in the list, then select
  **Swap & Restart**. **Back** leaves the step as it is.
- **Raise to L… & Restart** gives the agent the level it needs, until C5 restarts. The button is
  missing when a higher level would not help, for example because an override blocks the work.
- **Cancel run**, offered for a stopped run, ends it. The task stays in **Blocked**; move it to **To
  do** to start it again.

The first two need **Edit** on **Fleet: Autonomy Policies** in **Settings › Access**, and raising
above level 3 needs an administrator. **Cancel run** needs **Edit** on **Sidebar: HITL Button &
Modal**. **Retry** and **Approve** cannot start a stopped run. See [Setting the
level](/c5/security/permissions#setting-the-level).

## When an agent asks for approval

Some actions need a person's say-so when no approval already covers them, such as running a
command or writing outside the task's own folder. The agent asks with a **Tool Authorization
Required** prompt, which only an administrator at the machine running C5 can answer (see
[When an agent asks](/c5/security/permissions#when-an-agent-asks)). You see the requests for your
own tasks, and administrators see everybody's. The task waits for the answer.

While **Require approval for DB writes** is on in **Settings › General**, a task also waits before
an agent changes a task, note, document, project, deliverable, attachment or memory. The request
shows what would change, and whoever has **Edit** on **Sidebar: HITL Button & Modal** can answer it,
in the prompt or in the [HITL window](/c5/using-c5/hitl). Several changes of one kind are asked
about together, up to 20. For a file that an agent attaches, the request shows its size and
checksum; if the file changes before it is attached, C5 asks again. See [When an agent changes C5's
data](/c5/using-c5/chat#when-an-agent-changes-c5s-data).

If nobody answers within the **Authorize-Use Timeout**, the agent stops and the task goes
back to **To do**, paused: none of its agents starts a new step until the request is
answered, and nothing it made while paused is kept. The request keeps waiting, even if C5
restarts. Answer it later and the task carries on, running that step again. **Approve** lets
through only that exact action: if the task tries it with any other details, such as other
file contents, it asks again. **Deny** refuses that file, command or address for the rest of
the run, and the task carries on without it. See [If nobody answers](/c5/security/permissions#if-nobody-answers).

When the task's work has read untrusted content, the prompt opens with **Read untrusted
content** (or **Read content a safety scan flagged**) and the sites or kinds of source it
read. Unless a safety scan flagged it, the prompt also offers **Allow for this run**. That
approves this exact call — the same details, word for word — now and up to 10 more times in
the same run, within a day. The same action with other details is asked again, and so is
anything in another run. It is not offered for writing a file that runs as code or any
hidden file or folder, for a page's own text or links, for an escalation, or for a request
left waiting when C5 restarted. See
[Allow for this run](/c5/security/permissions#allow-for-this-run).

A task a schedule started does not wait once its work has read untrusted content: an action
that needs a person is skipped at once, the run carries on without it, and its owner gets a
notification listing what was skipped. See
[Skipped, not stopped](/c5/using-c5/schedules#skipped-not-stopped).

## The LLM Queue badge

The small badge in the page header, beside the title, is the **LLM Queue**: how many agents
are running right now against how many may run at once, for example **2/3**. Its dot is the
queue's health — green while agents are working, grey while nothing is queued, yellow while
a step is waiting to retry, red when a step has been stuck for longer than your stalled-job
timeout, and grey again while **Master Pause** is on.

When a paid provider is first in **Task Priority**, the badge shows one pair per kind of
provider, each behind an icon: a **server** for local models and gateways (OpenClaw, Hermes
Agent, PicoClaw, LM Studio, Ollama), a **cloud** for paid providers. So **⛁ 1/1 · ☁ 0/2**
means one local agent running of one allowed, and none of two cloud agents. The two
allowances are the **Concurrent Agents** and **Cloud Concurrent Agents** sliders in
**Settings › General** — see [Settings](/c5/configuration/settings#general-how-many-agents-run-at-once).

Hover the badge for the detail: a row per kind of provider named after its slider, and
**Active Agent Slots**, one line per running agent with the provider serving it, the
server or cloud icon beside it, its role, and the step it is on. A gateway always shows
under the server icon, because that is the allowance it counts against — a gateway may
still forward a request to a paid model. Administrators also get a restart button here
for stalled steps.

## Pausing everything

**Master Pause**, the pause button in the page header, halts all new AI task steps, for
everyone using this C5. Its tooltip says _Halt all new AI task steps. Click to pause._, and
while it is on the button glows red: _AI orchestration is halted. Click to resume._ Click it
again to resume.

It is for administrators, and for anyone given **Edit** on **Orchestration Master Pause
Button** in **Settings › Access**, which is enough on its own. For anyone else it is greyed
out, with _Needs the Orchestration Master Pause permission (Settings › Access)._ in its
tooltip. Permission to change other settings does not include it. If C5 refuses the change,
the button goes back to how it was.

## When something fails

Failed tasks turn red and move to **Blocked**. Open the card and C5 tells you what went
wrong in plain words.

Most failures are simple: a missing API key, a file that moved, a spending limit reached.
Fix the cause and click **Retry**.

**To keep it from happening again**, open the failed task and click **Analyse this failure**. A
model looks at why the agent failed and may propose a rule that catches the same failure next time.
The rule does nothing until somebody approves it in the [HITL window](/c5/using-c5/hitl), on the
**Rules** tab.

- You must own the task or be an administrator, and have **Edit** on **Chat Pipeline Runner** in
  **Settings › Access**.
- The analysis runs when no other work needs the model, and waits while the budget cap is reached.
- Each agent can be analysed 3 times in 2 hours, with a pause in between: 10 minutes, unless
  **Autopsy Cooldown** in **Settings › Autonomy** says otherwise. The window tells you when you can
  start the next one.
- If the work read content from outside, only a model that cannot use tools may look at it. If you
  have none, the window says so.

**When a step says something untrue about its own work.** With **Halt on Hallucinations** on in
**Settings › Guardrails**, C5 compares what an agent says it did with what C5 recorded, and sends
the step back. After at most two more tries the task is **Blocked** and asks you. The refused text
is in the task's comments. The switch is off unless an administrator turned it on.

**When a provider fails in the middle of a step**, C5 goes on with the next one and tells it what
was already done. If it cannot, the task waits and names the tools the agent had used. Check whether
those things were done, then approve a retry or move the card.

**When a task has used up its rework attempts.** Its window shows **Max Rework Cycles Exhausted**. To
give the agent at least one more attempt, with stricter instructions:

1. Open the task and read what the last review found.
2. Click **Retry Rework (directive mode)**.

If the retry cannot start, C5 says why, and the task stays **Blocked** with its question open. The
number of attempts is **Task Max Rework Attempts** in
[Settings › General](/c5/configuration/settings#general-the-tasks-panel).

**When a task is paused at a limit.** The **Task Cost** panel says which limit was exceeded, for
example _Cost Limit Exceeded — Task Paused_, with the figures. The message goes away by itself once
somebody has decided, here or in the HITL window.

- **At one of the task's own limits**, click **Allow Overage & Continue** to let it go on at once. It
  gets the same limits again, counted from that moment. To give it a higher limit instead, see
  [Limits for each task](/c5/using-c5/ops#limits-for-each-task).
- **At the Hard Budget Cap**, the button reads **Continue**. It does not lift the cap. Raise the cap in
  **Settings › Budget** first, or wait for the next period. While the cap is reached, the task pauses
  again after its next step.
- **If the task goes on without you**, an administrator has turned **Automatic Overage Approval** on
  in **Settings › Budget**. At **Max Cost per Task**, a model may then allow a small extra amount
  once. The **Task Cost** panel shows it as **Allowed by the budget evaluator**, and a comment gives
  the reason. It never lifts the Hard Budget Cap, and it is off at first.

These buttons are for the task's owner or an administrator. A teammate also needs **Edit** on **Sidebar:
HITL Button & Modal** and on **Chat Pipeline Runner** in **Settings › Access**, because each also
answers the open question about the task in the [HITL window](/c5/using-c5/hitl). Anyone else sees the
reason in place of the button that lets a paused task go on.

If a task keeps failing, see [Common issues](/c5/troubleshooting/common-issues).

## Where to go next

- [Chat](/c5/using-c5/chat) — hand your agents new work in plain words.
- [Library](/c5/using-c5/library) — pick up what your finished tasks made.
- [Schedules](/c5/using-c5/schedules) — run work on a timer.
- [Ops](/c5/using-c5/ops) — set spending limits.
- [Analytics](/c5/using-c5/analytics) — see how your agents are trending.
