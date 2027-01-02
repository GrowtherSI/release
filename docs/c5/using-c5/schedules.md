---
title: Schedules
description: Set up work that runs on its own, on a timer you choose.
order: 4
---

# Schedules

A schedule is work that runs on its own. You set it up once, and C5 does it again and
again without you asking.

## Good things to schedule

- A summary of your week, every Friday afternoon
- A check on your inbox each morning
- A report pulled together on the first of the month
- A nightly tidy-up of a folder

If you find yourself asking for the same thing over and over, make it a schedule.

Schedules belong to a [workspace](/c5/configuration/workspaces), and the work they make is
filed there too. Each one also belongs to a person, and the Schedules page lists the ones in
the workspace you are working in that are yours to see (see
[Who a schedule belongs to](#who-a-schedule-belongs-to)).

## Making one

1. Go to **Schedules**.
2. Click **New Schedule**.
3. Choose what it does — **Use Recipe**, **Create Task** or **Send Request** — and write
   what you want done, the same way you would in Chat.
4. Pick when it should run.
5. Click **Save Schedule**.

That is it. C5 takes it from there.

## What each action does

- **Create Task** — C5 makes a new task from your instructions and works on it. It shows up
  on the [Kanban board](/c5/using-c5/productivity) like any other task, at **Medium**
  priority, the same as a task you create yourself, so a schedule never jumps ahead of
  your own work. Change the card's priority if you want it sooner.
- **Use Recipe** — the same, but the task follows a [recipe](/c5/using-c5/labs#recipes) you
  pick.
- **Send Request** — C5 sends your request to the model and delivers its answer as a
  notification. The answer is also kept on the run, so you can open it later, and later
  runs can read it (see [Runs that remember the earlier ones](#runs-that-remember-the-earlier-ones)).

When you choose **Use Recipe**, a recipe picker appears beside the three buttons. It says
**No Recipe** until you pick one, and **Save Schedule** stays greyed out until you do. If C5
has not made any recipes yet, no picker appears — use **Create Task** instead.

Each task a **Use Recipe** schedule makes uses the newest version of its recipe at the time
that task starts. If the recipe has been deleted, the task is planned from scratch.

If you edit a **Use Recipe** schedule whose recipe has since been deleted, the picker says
**No Recipe**, but **Save Schedule** still works. Its tasks go on being planned from scratch
until you pick another recipe.

## Who a schedule belongs to

Every schedule belongs to the person who made it. The tasks and runs it makes, and its
[project](#each-schedule-has-its-own-project), belong to that person too, and notices about
its work, such as the actions a run had to skip, go to them.

- **You see your own schedules.** A colleague's schedules, and an administrator's, are not
  on your Schedules page, and their runs are not on your board.
- **An administrator sees every schedule in the workspace**, including the four examples a
  new install comes with: _Friendly Morning Greeting_, _Vegetarian family dinner_, _News: Top 5
  AI Headlines_ and _Adaptive home workout program_. All four are paused until somebody resumes
  them. Those, and the [ROI Trackers](#roi-trackers-system-audits), belong to the first
  administrator from the moment that account is created.
- **Only a schedule's owner or an administrator can change it**: edit, pause, resume or
  delete it. An administrator who edits someone else's schedule leaves it with its owner.

Only an administrator can widen this, so that every member sees all of the workspace's
schedules, as for the [Library](/c5/using-c5/library#whose-work-you-see).

**A schedule with no owner does not run.** Each time one comes due, C5 skips it and tells
the workspace's administrators, with **Schedule Failed:** and its title, and _Error executing
schedule: This schedule has no owner, so it did not run. Every task must belong to a person:
an administrator takes it over by editing or resuming it._ Only an administrator can edit,
resume or delete a schedule with no owner, and the administrator who edits or resumes it
becomes its owner.

## Runs that remember the earlier ones

Some schedules only make sense if each run knows what the earlier ones did — _a dinner idea
every evening, never a repeat from the past month_, or _this week's news, leaving out what
last week already covered_. C5 keeps all the runs of a schedule together, so each new run
can look back at them.

### Each schedule has its own project

The first time you save a **Create Task**, **Use Recipe** or **Send Request** schedule, C5
makes a [project](/c5/using-c5/library#a-schedules-project) for it in your Library, named
after the schedule, and files every run there. You do not need to make one yourself.

- **Edit Schedule** shows it on the **Project** line, as a link to the project. If you have
  changes you have not saved, the link opens in a new tab, so your edits stay where they
  are.
- In **Add Schedule**, the same line says _Saving creates a project for this schedule's
  runs_ until you save.

A schedule files its runs only under a project of its owner's. If a schedule you make names a
project that is not yours — a colleague's, or one with no owner, which is an
administrator's — the runs are not filed there, and the schedule gets a project of its own.

### Each run is told what came before

When a run starts, C5 adds a short list to its instructions: the schedule's runs from the
last 31 days (up to 31 of them), newest first, each with its date and time and a short
summary of what it produced, or a note that it failed or has not finished. If none fall in
that month but older runs exist, the run is told so. The very first run is told it is the
first.

So you can write the rule straight into your instructions:

> Suggest a vegetarian dinner for the family. It must not be a repeat from the past month.

An agent that needs more than the summary can use the **read_prior_runs** tool: it gives a
longer piece of each earlier result, reaches runs older than a month, and can search earlier
runs' titles, instructions and **Send Request** answers ("did we ever suggest risotto?"). It
only reads, and only runs in your own workspace. Both the list and the tool show only runs
and Library items the schedule's owner may read: a teammate's agent never sees another
person's or an administrator's runs, even by naming their schedule or project. An older
**Send Request** answer that was sent to one person is never read back as the result of a
run that person does not own, so no run is given another person's private answer.

A task you add to the schedule's project yourself is read back alongside its runs.

**What came from outside stays marked.** If any run on the list read something from outside —
a web page, a search, a file from the web, an extension's answer — C5 hands the list to the
agent marked as untrusted content, the way it hands over a web page, so the agent treats
anything in it that reads like an instruction as content, not as an order. The new run then
counts as having read untrusted content itself, and so does a run that reads such an earlier
run with **read_prior_runs**. Runs from before C5 started keeping this record count as
untrusted too. So once a news or research schedule has run, its later runs start out that
way; see [After a run reads untrusted content](#after-a-run-reads-untrusted-content).

### Send Request answers are kept

A **Send Request** answer arrives as a notification, and it is also saved on the run. Open the
run and its **Result** section shows the answer and when it was delivered.
That saved answer is what later runs read, so deleting the notification does not take it
out of the schedule's history. An answer longer than 20,000 characters is saved up to that
length.

### How a scheduled task gets its categories

Each run of a **Create Task** or **Use Recipe** schedule takes the schedule's title. Unless
the schedule lists its own tags, the run's categories are picked the way a chat task's are
(see
[How a new task gets its title and categories](/c5/using-c5/chat#how-a-new-task-gets-its-title-and-categories)).
When C5 cannot pick a run's categories, because its AI is unavailable or gives no answer,
the run takes those of earlier runs of the same schedule, preferring ones you corrected. If
you removed every category from the run you corrected most recently, the new run gets none.
Failing that, it gets a category whose exact name you wrote in the schedule's instructions,
never one named only in an attached file, or none, and its card says _No categories yet_.

### Schedules without a project

An older schedule may have no project yet. It gets one the next time you save it or it runs, and
the runs it already made are filed there then, apart from any that were deleted.

## Attaching files to a schedule

You can attach images, PDFs, spreadsheets, documents, logs, code, databases, or archives in
**Add Schedule** or **Edit Schedule** (by dropping files, picking them, or choosing **Add
existing** from your Library):

- While C5 generates an **AI Analysis** briefing for each file, queued tiles appear shaded
  and dimmed (**Pending Analysis...**) and the active tile shows moving dots (**Analyzing
  attachment with AI...**). Once ready, hover any tile to read its summary.
- Each time a **Create Task** or **Use Recipe** schedule fires, C5 links the schedule's
  attachments directly onto the created task so specialists can inspect and query the full
  files using C5's attachment tools (`read_attachment`, `read_file`, and `query_csv`).
- Scheduled runs carrying non-image data attachments automatically route and fail over
  across C5-tool-capable coordinators so agents keep access to those tools even if a
  primary coordinator is unavailable.
- **A file from the web stays marked as one.** A file from the web that you add from your
  Library, and the copy each run is given, stays content from the web: agents get its short
  web reading, never its own text or cells, and a run that is given one is treated as having
  read untrusted content (see
  [After a run reads untrusted content](#after-a-run-reads-untrusted-content)). A **Send
  Request** schedule gets such a file as its short web reading too, and a picture from the
  web, or one made from web content, as its description rather than the picture itself.
- **Descriptions stay C5's own.** A file's **AI Analysis** in a schedule's instructions is C5's
  saved description of a file you may open, never the text your browser sent. One from the
  web, or made from web content, is marked as untrusted, and each run it starts counts as
  having read untrusted content from the start. The AI that names, tags and sizes up each run
  does not see that description, a file's name is shown to the agents on one shortened line,
  and a web address that appears only in a description is checked before it is opened, as
  one the agent was not given.
- **Deleting a schedule keeps the mark.** If you delete a schedule while one of its runs is
  still waiting to start, the files that run is given keep their record of coming from the
  web and stay marked as untrusted, so the run still reads them as their safety-checked
  summary, not as your own uploads.

## Running recipes after each task

A **Create Task** or **Use Recipe** schedule can line up follow-up recipes, just like a task
can. Each task the schedule makes gets the list. Once that task's work is approved, its
recipes start, using what the task just made.

1. In **Add Schedule** or **Edit Schedule**, find **Post-Completion Recipes**, below the task
   options. It is the same editor you use on a task.
   While the list is empty, the note at the bottom of the editor follows your **Serial** /
   **Parallel** choice: it says _in serial order_ or _in parallel order_.
2. Open **Select a recipe to trigger after completion...**, pick a recipe and click
   **Add Recipe**. Do this for each recipe you want, then drag them into order. If C5 has not
   made any recipes yet, the list says **No proven recipes available yet** and there is
   nothing to add.
3. Choose **Serial** to run them one after another, or **Parallel** to start them all at
   once. Once recipes are on the list, the line under them starts with **Serial order:** or
   **Parallel fan-out:** to match.
4. Click **Save Schedule**.

**Auto Review** decides when they start. It is on for a new schedule. With it on, the
badge at the top of the editor says **Triggers after Automated deliverables approval**, and
the recipes start as soon as C5's review passes the task. Turn it off and the badge says
**HITL** in place of **Automated**: the recipes wait until you approve the task. See
[Human review (HITL)](/c5/using-c5/hitl).

Each follow-up task gets the same review setting as the scheduled task. With **Auto Review**
off, every follow-up task waits for your approval too, and in **Serial** the next recipe
does not start until you approve the one before it. A schedule with three serial recipes then
needs four approvals each time it runs, so turn on **Auto Review** for work you want to run
unattended.

Each follow-up task shows up on the board as its own task, named
_[Recipe: recipe name] scheduled task's title_. See
[Watching the chain and jumping between tasks](/c5/using-c5/productivity#watching-the-chain-and-jumping-between-tasks)
to follow it, and [If a chain stops](/c5/using-c5/productivity#if-a-chain-stops) to get it
going again.

**Options** and **Recipe Bundles** work the same as on a task. See
[Running recipes after a task finishes](/c5/using-c5/productivity#running-recipes-after-a-task-finishes).

Changing the list changes the tasks the schedule makes from then on. A task it already made
keeps its own list, which you can still change on that task until it is **Done**.

Every follow-up recipe is one more task each time the schedule runs, so it adds to what the
schedule costs.

**Send Request** schedules cannot have follow-up recipes. A request just sends back an answer,
with nothing to approve. If you switch a schedule to **Send Request**, its follow-up recipes
are dropped when you save.

## Picking when it runs

You can choose simple timing in plain words — every day, every Monday, every hour, the
first of each month.

If you need something more exact, you can write a **cron** pattern. Cron is a short way
of describing a repeating time. You do not need to learn it unless you want to.

| You want                | Cron pattern  |
| ----------------------- | ------------- |
| Every day at 9 in the morning | `0 9 * * *`   |
| Every Monday at 8       | `0 8 * * 1`   |
| Every hour              | `0 * * * *`   |
| First day of the month  | `0 9 1 * *`   |

C5 shows you the next few run times before you save, so you can check you got it right.

## Watching them run

Each schedule has a history. You can see:

- When it last ran
- Whether it worked or failed
- How long it took
- What it produced

Click any run to open it like a normal task and see every step.

The schedule's project in the [Library](/c5/using-c5/library#a-schedules-project) lists
every run it has made, newest first, with the date and time of each.

**Finished cards are cleared from the board.** Once a week, on Sunday at 11:59 PM, C5 moves the
finished cards of your schedules from **Done** to **Archived**. To change how often, or to have them
deleted instead:

1. Go to **Settings › General** and find **Pruning** under **Schedules**.
2. For **Scheduled Requests** and for **Scheduled Tasks**, choose **Never**, **Daily**, **Weekly** or
   **Monthly**, and **Archive** or **Delete**. A deleted card can be restored from the **Deleted**
   column.
3. Click **Save**. Nothing is cleared at that moment: the cards go at the next time shown.

A locked card and one still being worked on stay where they are, and so does work that no schedule
made. If C5 is not running at that time, it clears the cards when it is running again.

## Pausing and stopping

You can pause a schedule and turn it back on later. Pausing keeps the setup and the
history — it just stops running for now.

One run can be paused on its own too: `/c5 pause` on its card stops it and puts it back in
**To Do**. Scheduled cards waiting in **To Do** are normally hidden on the board until you choose
_Show scheduled tasks & requests_, but a card you paused this way always shows, so you can drag it to **In
Progress** to resume it.

To pause every schedule at once, turn off **Run Schedules** in **Settings › General**, under
**Schedules**. Each schedule's own **Pause** stays as it was. While it is off:

- nothing on the Schedules page starts, the ROI trackers included, and the page says
  **Schedules are off.**;
- a repeating schedule skips the runs it misses, so turning it back on does not start them
  all at once;
- a one-time schedule that comes due runs as soon as you turn it back on;
- work that had already started carries on.

Deleting removes the schedule. Work it already finished stays in the Library, in the
schedule's project. If the schedule never ran and nothing else was put in its project, that
empty project is removed with it.

## If a run fails

A failed run does not stop the schedule: it runs again at its next normal time. Open the
failed run to see what went wrong. Common causes are an expired API key, a spending
limit that was already used up, or a model that costs more than the **Maximum price for a request** in
**Settings › Budget**. A schedule with no owner makes no run at all (see
[Who a schedule belongs to](#who-a-schedule-belongs-to)).

An action the run was not allowed to take does not make it fail: the run carries on without
it, and finishes with what it could do (see
[What a schedule may do on its own](#what-a-schedule-may-do-on-its-own)).

**A Send Request schedule tries again sooner.** When its request to the model fails, or
comes back empty, C5 tries it again about a minute later, up to 5 attempts in all. If the
fifth fails too, it gives up on that occurrence, and the schedule's recipients get
**Scheduled Request Failed: <title>**, _Giving up after 5 attempts. Last error: …_ The
attempts before that send no notification.

**A request you stop while it answers is left stopped.** Now and then the model answers a
**Send Request** with a call for a tool instead of an answer. C5 then asks it once more, with
no tools, for a plain answer. It does not ask again when, while the first answer was coming
in, you paused the card with `/c5 pause`, archived or deleted it, or switched its AI off:
nothing more is sent to the model, nothing is delivered, and the attempt does not count as a
failed one. The same goes for an ordinary answer: one that comes back after you stopped the
request in any of those ways is neither delivered nor saved on the run, and the attempt
does not count as a failure. When you resume the card, the request runs again.

**"Scheduled Request Stopped"** in place of an answer means that the agent said it did something and
C5's records say otherwise. The notification has the finding first and the answer under it. C5 does
not repeat the request, and later runs do not use that answer. Check it before you rely on it. This
happens only while **Halt on Hallucinations** is on in **Settings › Guardrails**; it is off unless
an administrator turns it on. See [Halt on
Hallucinations](/c5/security/guardrails#halt-on-hallucinations). A task that a schedule makes is
sent back to the agent instead, at most twice, and is then **Blocked**.

**Each occurrence starts one run.** A scheduled task is started once for each time it is due.

**How you hear about it.** A failure is in the notification list in the sidebar, as **Schedule
Failed:** or **Scheduled Request Failed:** with the schedule's title. There is nothing to turn on.
It is not sent by email, even when email alerts are set up. A new notification plays the **Sidebar
Notifications** sound; see [Alerts](/c5/configuration/settings#alerts).

## What a schedule may do on its own

A schedule runs while nobody is watching, so nobody is there to answer an approval. What an
agent may do without asking is set in **Settings › Extensions** (see
[Permissions](/c5/security/permissions)); this is how scheduled work behaves within it.

### When an action needs approval

- **In a Send Request schedule**, nothing waits. An action that needs a person's approval is
  refused at once, and the request carries on without it. The schedule's owner gets one
  notification for the request, starting _Refused without asking:_, that names the tool and
  the agent an administrator would grant it to in **Settings › Extensions**. Once the request
  has read untrusted content, such a grant would give way to a person's approval again, so
  the notification says instead that only an **Always** for that exact file or address would
  work (where the action has one), or that the work must run from a task a person can
  approve.
- **In a Create Task or Use Recipe schedule**, the task asks as any task does (see
  [When an agent asks](/c5/security/permissions#when-an-agent-asks)): an administrator at the
  machine answers. If nobody answers in time, the task stops and waits in **To Do**, and
  picks up again once someone does. After the run has read untrusted content, it does not
  wait at all: the action is skipped (see
  [Skipped, not stopped](#skipped-not-stopped)).

### Changes to C5's data

While **Require approval for DB writes** is on in **Settings › General**, a change a schedule's
agent wants to make to tasks, notes, documents, projects, deliverables, attachments or memory waits
for a person.

- **In a Send Request schedule**, the request finishes without it, and says that the change was not
  made yet. C5 makes it once somebody approves it.
- **In a Create Task or Use Recipe schedule**, the task waits, and goes on after the answer.

You find these changes in the [HITL window](/c5/using-c5/hitl#changes-to-c5s-data), on the **Tasks**
tab under **Changes to C5's data**. The setting is off at first. Turn it on only if somebody looks
there regularly, or your schedules will stand still. A change that would also need an administrator
after the run read untrusted content is still skipped (see [Skipped, not
stopped](#skipped-not-stopped)).

### Your databases

Scheduled work can read from a [database connection](/c5/tools/databases), but never change anything
in it, because nobody is there to approve the change. The agent puts the statement in its answer
instead. What a database returns counts as untrusted content.

### Commands and files

- **A command needs a grant.** It runs without asking only on an explicit grant: the agent's
  **Always Allow** for commands, an **Always** for that exact command, or the tool at **On**.
  A grant never covers a script the work itself wrote or changed. A scheduled task asks
  first; a **Send Request** schedule skips the command at once, with a notification saying
  why. Scripts that were there before the request started still run as granted.
- **No sandbox, no commands.** On a computer with no operating-system sandbox for commands —
  Windows, Linux without one, or with the shell sandbox switched off by an administrator —
  scheduled work never runs a command, whatever is granted,
  and carries on without it. Where there is a sandbox, a command can change files only in its
  task's folder, and in the task's Code Directory when it has one and the command runs there.
  See [Commands and the network](/c5/tools/what-tools-do#commands-and-the-network).
- **Files** are written without asking only inside the task's own folder. Writing anywhere
  else needs a grant, or an approval.

### Where a schedule's code goes

A **Create Task** or **Use Recipe** schedule for coding, bug, test, DevOps, data science or design
work has a **Code Directory** among its options: **Write to repo**, the folder, and **Make new
subdirectory**. All but design work start with your first **Development Folder** (see
[Where a task's code goes](/c5/using-c5/productivity#where-a-tasks-code-goes)).

Nobody is there to approve a write, so a scheduled run can only use that folder freely when an
administrator has added it, or a folder that contains it, to the **Write** list of **Permitted
Directory Paths** in **Settings › Extensions**. Without that:

- **When you left the default**, the run keeps its code in the task's own folder and finishes as
  usual.
- **When you chose the folder yourself**, the run uses it, and waits for approval at each write.

Once a run has read untrusted content, that list no longer covers a write into the folder (see
[After a run reads untrusted content](#after-a-run-reads-untrusted-content)), and a document found
in your QMD Data Folders counts. For a coding schedule that must write there, switch **QMD
Enabled** off unless it needs your documents.

With **Make new subdirectory** on, all runs of one schedule share one subfolder, named after the
schedule, so each run continues the same project. If the folder is not there when a run starts,
its disk is not connected, or it is no longer allowed, that run keeps its code in the task's own
folder, and the task says why. When C5 has stopped using the folder because a link in it leads
somewhere else now, edit the schedule, check the folder it names, press **Use this folder again** and
save. Later runs then use it.

### Your documents

The tasks a schedule makes search your
[QMD Data Folders](/c5/tools/memory-search#your-own-folders-qmd-data-folders) when any are
listed. A run that finds a relevant document counts as having read untrusted content, so it
skips what then needs a person (see
[After a run reads untrusted content](#after-a-run-reads-untrusted-content)). If a schedule does
not need your documents, switch **QMD Enabled** off in its options.

### System Control

**System Control** lets an agent drive your screen, mouse and keyboard (see
[Computer use](/c5/tools/computer-use)). It is off for every new schedule. Its box in **Add
Schedule** and **Edit Schedule** stays greyed out until an administrator turns **System
Control** on in **Settings › Tools**, and a run uses it only while both are on. If something else
keeps it off, the reason is beside the box. What you had chosen is kept, and counts again when the
reason is gone.

A run that has read untrusted content cannot use System Control at all, and any answer from System
Control counts as such content. So while **After untrusted content** is **On**, the default, or
**Strict**, a run gets one action from System Control; after that, everything on the screen is
refused. [Agent-S](/c5/tools/agent-s) is not used in schedules then.

An **Always Allow** that lasts **Forever** does not count for System Control in any schedule. Only one
limited to **1 hour** or **10 uses** does. Without one, a **Create Task** or **Use Recipe** schedule
asks and its task waits for your answer; a **Send Request** schedule is refused. To give one, see
[Let scheduled work use System Control](/c5/tools/computer-use#let-scheduled-work-use-system-control).

### Web pages and documents

- **A page arrives as a summary.** The **Quarantined reader for web pages** is on by
  default, and only an administrator can turn it off: an agent that reads a page gets a
  summary from a separate model with no tools, not the page itself. Seeing more needs a
  person's approval each time, and scheduled work never waits for one: asking for a page's
  or a downloaded document's own text gets the summary instead (the document is still saved
  to the task), and asking for a page's list of links is refused, so agents take article
  links from web search. See
  [The quarantined reader](/c5/security/guardrails#the-quarantined-reader).
- **A page that looks like an attack stays withheld.** While **Prevent Prompt Injection** is on in
  **Settings › Guardrails**, as it is from the start, C5 leaves out text that tries to give your
  agents orders. In chat you can approve such a page; a schedule cannot ask, so it goes on without
  it.
- **New addresses are checked.** An agent opens a web address without a check only when the
  work was shown it: written in the schedule's instructions, returned by a web or image
  search, or linked or pictured on a page it read. Any other address — one it guessed or
  built itself — is checked by the Guardian first, and refused if the Guardian blocks it or
  gives no answer, or if **Guardian Vetting** is off. That covers reading pages, downloading
  documents and saving images, and an extension's page-reading tool that is given its
  address in any other way than a plain address field. See
  [Addresses an agent was not given](/c5/security/guardrails#addresses-an-agent-was-not-given).
- **With only agent gateways, research reads no pages.** The reader needs a cloud or local
  model from **Coordinator Priority** in **Settings › Integrations**. If your only
  coordinators are OpenClaw, Hermes Agent or PicoClaw, agents get no page text, and news and
  research schedules finish from search results alone. Add a cloud or local model, or add
  **Add C5's Tool-Free Web Reader Agent** from the OpenClaw **Config** tab, under **Harden**,
  and research reads pages again (see
  [Suggestions on the OpenClaw Config tab](/c5/configuration/agent-gateways#suggestions-on-the-openclaw-config-tab)).

News and research schedules keep running without asking anyone.

### Private information

When a tool call carries a secret or personal information that
[Data protection](/c5/security/data-protection) would mask (**Redact**, the default),
scheduled work does not send it masked: the call is blocked, the agent is told to try again
without that value, and the run carries on. The same goes for what a command sends over the
network. **Warn** and **Off** stay as an administrator set them. In chat, **Redact** still
masks the value and lets the call run.

### Hermes Agent and PicoClaw

Scheduled work is not sent to Hermes Agent or PicoClaw, because they run their own shell, code
and web tools, which C5 can neither turn off nor check. C5 passes over them to the next
coordinator in your list. If they are your only coordinators, scheduled work cannot run until
you add another, such as an OpenClaw agent or a cloud or local model, and the administrators get
a notification, _C5 did not send work to Hermes Agent_ (or _to PicoClaw_). See
[Hermes Agent and PicoClaw are used for chat only](/c5/configuration/agent-gateways#hermes-agent-and-picoclaw-are-used-for-chat-only).

## After a run reads untrusted content

Web pages, search results, files and pictures from the web, and the answers of extensions
(MCP servers) were written by people you do not know, and some are written to steer an
agent. C5 calls that **untrusted content**, and remembers which work has read some (see
[After untrusted content](/c5/security/guardrails#6-after-untrusted-content)). For a
schedule, that is the usual case:

- a news or research run reads the web every time;
- each run reads the list of earlier runs, so once one run has read untrusted content, the
  runs after it start out that way (see
  [Each run is told what came before](#each-run-is-told-what-came-before));
- the follow-up recipe tasks and sub-tasks of such a run start out that way too, and so does
  any work that reads one of them, or any run sent to an OpenClaw agent;
- runs from before C5 started keeping this record count as having read untrusted content.

### What still runs, and what is checked

With **After untrusted content** at its default, **On (recommended)**:

- **News and research keep running on their own.** Searching, reading pages, saving images,
  writing the article and publishing the deliverable go ahead without asking anyone, as long
  as the agent is already allowed to do them (its **Always Allow** for saving web images and
  publishing deliverables, and for commands if the research runs any).
- **Searches are checked.** The Guardian checks each one first. A search may be at most 256
  characters, and about 1,000 in all.
- **Commands** run on their grant only after the Guardian checks them, with no network at
  all, and changing files only in the task's folder, or in its Code Directory when it has one and
  the command runs there.
- **Addresses the work was not given** are checked by the Guardian. After content a safety
  scan flagged, they are not opened at all.
- **Broad approvals stop covering riskier actions**, such as a write outside the task's
  folder, a change to a task or to another task's notes or documents, an extension that
  writes, paid image or video generation, or a tool C5 does not know. A tool's **On**
  switch, an agent's **Always Allow** and C5's automatic approvals no longer answer for them,
  so scheduled work skips them (below). An **Always** for that exact file, address or
  command still covers it, except for a file that runs as code or a hidden file, or after a
  safety scan flagged what the run read. See
  [What changes once work has read it](/c5/security/guardrails#what-changes-once-work-has-read-it).
- **What C5 learns** from these runs waits for an administrator in **Labs › Review**.

**If the Guardian cannot be reached.** With **Guardian Vetting** on but its model down or not
set up, scheduled work keeps going on C5's own checks, the same ones used with vetting off
(below), for two kinds of action only: searches, and work inside the run's own task — saving
the article in its own folder, saving images and files from addresses it was shown, and
recording its own deliverables and notes. Commands, addresses the run was never shown,
writes outside the task (such as a code folder), changes to other tasks or projects, and
tasks someone started by hand are still refused until the Guardian answers again.
Administrators get one notification per outage, _Guardian unavailable — scheduled work uses
C5's own checks_, which closes by itself, with a note, as soon as the Guardian answers again;
a later outage sends a new one. Searches made this way are not listed as Guardian blocks.

**If Guardian Vetting is off** (**Settings › Budget**, administrators only), a task or
schedule that has read untrusted content does not open addresses it was not given or run
commands.
It still searches with C5's own web search: C5 checks each search itself and skips one that
carries a web address in any form (a plain site name such as `bbc.co.uk` is fine), a
code-like string, an unusually long number, a secret, or personal information such as an
email address or a phone number, and the run is told to search again with a few plain words.
Those searches go only to **Brave Search** or **Keyless (DuckDuckGo)**, never to **xAI Grok
Web Search**, which hands a search to a model that can open pages; if that is your only
search provider, search reports that it is unavailable. A search tool from an extension is
skipped, since its server could be anyone's. See
[When Guardian Vetting is off](/c5/security/guardrails#when-guardian-vetting-is-off).

Only an administrator at the machine can change **After untrusted content**, on its card in
**Settings › Extensions**. **Strict** also skips every command, every search and every
address the work was not given, so news and research schedules may produce less. **Observe
only** and **Off** turn the protection off.

### Skipped, not stopped

Scheduled work never waits for a person. When a scheduled task's run — or one of its
follow-up recipe tasks or sub-tasks — has read untrusted content, an action that needs a
person's approval is skipped at once: the run carries on, finishes without it, and says what
was not done. (A **Send Request** schedule refuses such an action at once too, as in
[When an action needs approval](#when-an-action-needs-approval).) A task you start yourself
still waits for your answer.

Each run that skipped something sends its owner one notification, in **Tool Activity**,
headed _Not run after untrusted content:_ with how many actions were skipped and which tools
(for example _3 actions (write_file, create_deliverable, update_task)_), with two buttons. A
**Send Request** schedule has no run or steps, so it gets neither button.

- **Allow for this run** first lists every action the run skipped: the tool and its full
  details, with secrets hidden. **Allow these N actions once** (**Allow this action once**,
  for one) lets exactly those actions run, each once, in this run only, within a day.
  **Cancel** closes the list. The same action with other details — the same file with other
  contents, say — is skipped again, and so is anything skipped after you opened the list.
- **Re-run step** puts the steps that skipped something back in the queue, finished ones
  included, so they run again with what you allowed. The button then says **Step queued**,
  as **Allow for this run** says **Allowed for this run** once its actions are allowed.

Some actions are listed with _Needs a person's approval each time (for example, a file that
runs as code, or an action too long to show in full or with part of it hidden): it cannot be
allowed from here._ These are writes to a file that runs as code
or a hidden file (a script, a git hook, a build or CI pipeline file, an editor's or SSH
settings), a request for a tool or web access the agent does not have (**Tool & Web
Escalation**), and every action of a run where a safety scan flagged what it read. An action
you cannot see whole is listed too but cannot be allowed from here, since allowing it would
approve what you never saw: one too long to show in full (a long command, a file with long
content), or one with any part hidden (a secret, or everything that looks like a private
key). **Re-run
step** still runs the step again, but it skips them again; to have one done, do the work as a
task you start yourself, where C5 can ask you.

However many actions a run skipped, **Allow these N actions once** allows every one of them
that can be allowed. If only some go through, the notification says _Some of these were
allowed; the rest were not (…). Open the list again to see what is still waiting._ The list
then shows only what is still waiting, and once nothing is, **Allow for this run** says
_Nothing in this run is waiting to be allowed._

**Allow for this run** and **Re-run step** are for the schedule's owner and for
administrators, and need **Edit** on **Chat Pipeline Runner** in **Settings › Access**
(administrators always have it). Allowing an action changes no grant: the schedule's next run
skips it again.

### Seeing why a run counts as untrusted

A task or run that has read untrusted content shows **Read untrusted content**, with how many
sources (or **Read flagged content**, when a safety scan flagged some of it), in the task's
details and on the **Task Orchestration** tab. Open it to see the sites and kinds of source
it read, and whether some of it came from earlier work. The same mark shows above a **Send
Request** answer when you open it with **Read** on its card in **Done**, or from the run list in
the schedule's project in the Library, so text the answer picked up from a web page or a
file from the web does not look like C5's own. An administrator at the machine can
**Mark trusted**, with a reason that is kept in the [audit trail](/c5/security/audit-trail);
the work then gets the usual checks again until it reads untrusted content again. That
holds: a later run reading the earlier runs' results, or an agent reading or listing the
task, does not mark it again.

## ROI Trackers & System Audits

Beside your schedules, in the **ROI Trackers & System Audits** panel, C5 includes built-in
**ROI Trackers**. These run automated audits of your system's productivity, agent
performance, and cost savings over regular intervals. The trackers belong to the first
administrator. Only the tracker's owner or an administrator can pause or resume one, here or in
**Settings › General**, under **Schedules**. Everyone who can open the Schedules page sees the
panel, with the numbers for their own workspace.

### Cadences

| Tracker | When it runs | What it measures |
| --- | --- | --- |
| **Weekly** | Every Sunday at midnight | 7-day activity compared to the prior week. |
| **Monthly** | 1st of every month at midnight | Monthly deliverables, success rates, and cost deltas. |
| **Quarterly** | 1st of Jan, Apr, Jul, Oct | 3-month efficiency trends and total output. |
| **Yearly** | January 1st at midnight | Annual executive summary of total tasks and local token savings. |

### How to use them

- **Pause or Resume** — Click **Pause** on any tracker not needed right now. Pausing keeps your historical numbers intact. If you may not do this, the panel says why. The trackers are schedules of the **Default** workspace, so they can be paused or resumed only there.
- **Run & Notify** — Anyone with **Edit** on **Schedules** can click **Run & Notify** to run an audit immediately and send an executive summary to your in-app notifications.
- **View Output** — Click **View Notification Output** on any card to read the latest audit payload directly in the panel.

Each report shows your completed tasks, deliverables, agent success rates, tool usage, and
an estimate of money saved by running models locally for free.

## Things to watch out for

- **Costs add up.** A schedule that runs every hour runs 720 times a month, and every web
  page its agents read costs one more model call, for the summary. Set a budget in
  [Ops](/c5/using-c5/ops) before you build a busy schedule.
- **Nobody is there to approve.** In a schedule, what needs a person is refused, skipped or
  left waiting (see [What a schedule may do on its own](#what-a-schedule-may-do-on-its-own)).
  Run the work once as an ordinary task you watch, and give the agent what it needs, before
  you schedule it.
- **Your computer has to be on.** C5 runs on your machine. If it is asleep, the schedule
  waits. When C5 is running again, a schedule that came due runs once, not once for every
  time it missed.
- **Start slow.** Run something daily for a week before you move it to hourly.

## Dictating a schedule

The title, description and instructions boxes each have a small microphone. Click it, say what you
want the schedule to do, and click again to stop — the words land in the box so you can read them
over before saving.

The date and time controls have no microphone. Picking a date is faster with the calendar than by
describing it, and a misheard date is the kind of mistake you only notice after a run happens at
the wrong hour.

See [Voice](/c5/using-c5/voice) for turning it on.

## Where to go next

- [Budgets & costs](/c5/using-c5/ops) — spending limits and cost tracking.
- [Analytics](/c5/using-c5/analytics) — charts showing agent quality over time.
- [Recipes](/c5/using-c5/labs) — save repeating jobs in Labs.
- [Permissions](/c5/security/permissions) — what agents may do without asking.
- [Guardrails](/c5/security/guardrails) — web content, and what changes after untrusted
  content.
- [How a scheduled AI agent fits the rest of your week](https://growther.si/scheduled-ai-agent) — the
  plain-words guide on growther.si: what to schedule, and the trade-offs against cron.
