---
title: Chat
description: Talk to your agents, hand off work, and share files.
order: 2
---

# Chat

Chat is where you tell C5 what you need. You type in plain words. C5 figures out the
rest. For a guided tour, watch the **Agent Chat & Tasks** video (see
[Video tutorials](/c5/getting-started/quickstart#video-tutorials)).

## Asking for something

Type what you want and press enter. You do not need special words or a set format.
These all work:

> Summarize these three reports and tell me where they disagree.

> Find every place in my project that still uses the old company name.

> Draft a reply to this email. Keep it short and friendly.

C5 reads your request, makes a plan, and starts working. You will see the plan before
the work begins, so you always know what is about to happen.

The **orchestration** button (the network icon) beside the message box decides what
**Enter** does. While it is on, which it is to begin with, the box reads _Describe goal to
orchestrate... (Enter)_ and each message becomes a **Create Task** card for your agents.
Turn it off to simply talk with your agent. **Ctrl+Enter** sends your message and turns
orchestration on. Hold **Shift** while you press **Enter** to start a new line.

The **Create Task** card also holds the task's options, such as **Tools**, **Orchestration**,
**Auto Review**, the task type and the priority. C5 suggests a task type from what you
wrote. Once you pick one yourself, a suggestion that arrives later leaves your pick alone,
and the card keeps what you chose if you reload the page or come back to the chat.

Two of its options decide which of your folders the task uses:

- **Code Directory** is where source code goes. For coding, bug, test, DevOps and data science
  work it starts on, with your first **Development Folder** and **Make new subdirectory** ticked;
  pick another folder, or switch it off to keep the code in the task's own folder. On a
  **General** task the card may say _If this turns out to be coding work, its source goes in …_
  with **Keep it in the task folder** beside it. See
  [Where a task's code goes](/c5/using-c5/productivity#where-a-tasks-code-goes).
- **QMD Enabled** lets the task search memory. It starts on when **QMD Data Folders** are set, and
  then the task searches those folders for documents that match the request; switch it off for a
  task that does not need them. See [Memory search](/c5/tools/memory-search#how-agents-use-it).

**System Control**, which lets an agent drive your screen, mouse and keyboard, appears on
the card only when an administrator has turned it on in **Settings › Tools**, and only
while the card's **Tools** option is on. It starts off, and switches itself on only for the
kinds of request an administrator has chosen: **Chat context-aware default** turned on in
**Settings › Guardrails**, and the kind ticked under **Chat** in **Settings › Tools**. When it is
turned on and something still keeps it off, the switch is greyed out and the card says why. For goals
that take several steps the agent can hand the screen to [Agent-S](/c5/tools/agent-s), if you have set it
up. See [Computer use](/c5/tools/computer-use).

With **Orchestration** on, the card also offers your [recipes](/c5/using-c5/labs#recipes),
plans C5 saved from work that went well. It reads **No Recipe** until you pick one. The
recipe you pick is the recipe the task runs, whether you click **Auto Create** or
**User Defined**. **User Defined** opens the full task window with your recipe still
chosen, and the task follows it once you click **Create Task** there. Your pick holds even
if C5 restarts before the work begins.

**Auto Create** first checks that the request says enough for the work to start well. While
it checks, the button shows a few moving dots. If the request looks thin, a box opens,
**More detail recommended**, with what seems to be missing, and you can **Edit** the
request, sharpen it with the **Intent Wizard** (when the wizard is on and you have not used it yet), **Create Anyway**, or **Cancel**.
**Edit** opens a box that already holds your request, so you only add what is missing. The check
never stops you: if it cannot get an answer, the task is created. The task window runs the
same check on **Create Task**; see
[The readiness check](/c5/using-c5/productivity#the-readiness-check).

### How a new task gets its title and categories

When a task is created, C5 gives it a short title, picks its categories from C5's list, and
estimates how much work it is. Your task keeps everything you wrote; these three steps read
less of it:

- **Only your own words.** Text copied in from a web page or other content C5 marked as
  untrusted is left out, and so are characters you cannot see: hidden control,
  direction-changing and zero-width characters, and the ones used to hide text inside an
  emoji or a blank-looking character (so an emoji may show in its plain style to these steps
  only). An attached file's description is left out when the file is untrusted (from the web,
  or saved by work that read untrusted content) or when C5 cannot check whose file it is. An
  untrusted file's name is left out too, so these steps, and the check of whether your
  request says enough, see only that a file is attached; your own files keep their names. A
  long request is read up to its first 4,000 characters.
- **A model with no tools for untrusted work.** When the task has already read content from
  the web or an untrusted file, these steps use a model with no tools of its own (one of your
  [model providers](/c5/configuration/model-providers), never an agent gateway such as
  OpenClaw or Hermes) when one is set up, and never switch to a gateway part way. The Intent
  Wizard does the same when your request includes such a file. With no such model, they run
  as before, on your own words only.
- **The title** is always one plain line: links, web addresses, formatting marks and hidden
  characters are left out of it, including a web address broken up by a formatting mark (a
  backtick, a star, a tilde) or an aside. If C5 cannot come up with a title, it uses the
  first line you wrote, never an attached file's name or description, shortened to eight
  words, or _Untitled task_ when there is nothing to use.
- **Categories** are kept only when their names match one on C5's list exactly (capital
  letters, spacing and "&" versus "and" do not matter), at most three per task. C5 never
  guesses a category from a near miss or from words in the AI's explanation.
- **When C5 cannot pick them**, because its AI is unavailable or gives no answer, the task
  can still get categories, from trusted sources only: a sub-task takes its parent's; a
  scheduled task takes those of earlier runs of the same schedule (see
  [How a scheduled task gets its categories](/c5/using-c5/schedules#how-a-scheduled-task-gets-its-categories));
  otherwise a category whose exact name you wrote in your request, never one named only in
  an attached file. Categories filled in this way are never used to train or check the
  [classifier](/c5/configuration/settings#classifier) as if an AI had chosen them.

If none of these gives the task a category, it is left without one for you to add, and its
card says _No categories yet_ (see
[The Kanban board](/c5/using-c5/productivity#the-kanban-board)).

## Sharpening a request with the Intent Wizard

The **Intent Wizard** helps you turn a short request into a clear brief for your agents:
what to do, how and why, what to leave out, and what a good result looks like. It is on
to begin with. An administrator can turn it off, for everyone, with **Intent Wizard** in
**Settings › Budget**.

1. On the **Create Task** card, click **Intent Wizard**. (**Skip** leaves your request as
   it is and takes you to **Auto Create** and **User Defined**.)
2. C5 fills in **Depth (What/How/Why)** and **Exclusions (What to avoid)** from what you
   wrote. Moving dots show while it reads your request. Change anything you like.
3. Click **Next**. C5 writes a fuller description into **Enhanced Task Context**; moving
   dots show while it works. Or click **Skip** to use your answers as they are.
4. Read it over and edit it if you want. Once you have changed it, **Review** sends your
   edited text through the wizard again.
5. Click **Auto Create** or **User Defined**.

The task window has the same wizard; see
[The Intent Wizard in the task window](/c5/using-c5/productivity#the-intent-wizard-in-the-task-window).

**When the Intent Wizard is off**, the card shows **Auto Create** and **User Defined** straight
away, without **Intent Wizard**, **Skip** or **Review**. Windows that are already open notice the
change within about a minute. If you were in the middle of the wizard, nothing you typed is lost:
the card says _The Intent Wizard is switched off. Your text is kept._ and shows **Use this text** in
place of **Next**.

### Attachments that are still being read

When you attach a file — whether a photo, a PDF, a spreadsheet, a Word or PowerPoint
document, a text or log file, a code or config file, a database, or an archive — C5 writes
a short **AI Analysis** briefing of it. For raster images, a vision model describes what
the picture shows; for documents, spreadsheets, logs, code, databases, SVG graphics, and
archives, C5 extracts the structure and content and a model writes a concise summary, told
to treat the file's contents strictly as data, never as instructions. A file from the web,
or made from web content, is handled more strictly; see [Sharing files](#sharing-files).

While files are being analyzed in the composer, on a **Create Task** card, in the task
window, or in the **Schedules** modal:

- **Queued files** appear shaded and dimmed (**Pending Analysis...** on hover).
- **The file currently running** shows moving dots (**Analyzing attachment with AI...** on
  hover).
- **Finished files** appear clear and unshaded — point at any tile to read its **AI
  Analysis**.
- **A file that could not be analyzed** is ringed in red and says so when you point at it,
  offering **Retry** on **Create Task** cards and in the task window.

Until every attached file on a **Create Task** card has its description, **Auto Create**
and **User Defined** show moving dots and wait. Point at one and it says _Waiting for the
image analysis to finish_ (for images) or _Waiting for the attachment analysis to finish_
(when documents or data files are included). You do not have to wait to keep chatting: you
can send more messages, and queue more tasks, meanwhile.

As each description lands, C5 folds it into the `# Attachments` section
(`<attachment id="..." name="...">...</attachment>`) of the Intent Wizard, **Enhanced Task
Context**, and final task description, so the Intent Wizard and Planner start with full
awareness of every attached file. Downstream specialists still read the raw files directly
with tools when doing exact quotes, clauses, or calculations — except a file from the web,
which they get only as its short web reading.

A picture or document that came from the web is analysed only by a model with no tools of
its own; see [Sharing files](#sharing-files).

The description that goes into a message, task, Intent Wizard request or schedule is always
C5's own saved description of a file you may open, never the text your browser sent; a file
you may not open (another person's, or one in another workspace) adds nothing. When that
file came from the web, or was made from web content:

- Its description is marked as untrusted wherever it appears, and the task counts as having
  read untrusted content from the moment it is created.
- The Intent Wizard refines the request only with a model that has no tools of its own. With
  none set up, it goes ahead with the file described only by its shape (such as its type,
  size, pages or columns), never its words; if an administrator has turned [**Summarise Untrusted Files Without AI**](/c5/configuration/settings#tools) off, it stops and says so instead.
- The quick checks before a task is created (whether it says enough, its categories and its
  size), and the AI that names, tags and sizes up a new task, do not see that description or
  the file's name at all, only that a file is attached; they check the rest of the request as
  usual. The task itself still has both.
- When the wizard could read such a file only as its shape, because no model with no tools
  was available, **Depth (What/How/Why)** and **Exclusions (What to avoid)** say
  _Structural summary — made without AI_, so you know the file's words were not read.
- A web address that appears only in the description does not count as one you gave, so
  work that runs on its own still checks it before opening it (see
  [Addresses an agent was not given](/c5/security/guardrails#addresses-an-agent-was-not-given)).

### If the wizard is interrupted

Once you click **Next**, the wizard only moves forward, or tells you plainly that it could
not finish:

- **Reloads and restarts.** If you reload the page, lose your connection, or C5 restarts
  while the wizard is working, the card picks up where it was. It finishes the job, or
  says what went wrong and offers **Retry**.
- **A failed attempt** is tried again on its own. Point at the dots and they say
  _Retrying intent enhancement..._; **Retry now** skips the wait. If it still fails, the
  card says why, with **Retry**.
- **Depth and Exclusions that could not be filled in** show what went wrong, with
  **Retry**.
- **A budget cap holding the wizard.** If one of your
  [spending limits](/c5/using-c5/ops) is holding the work, the dots say _Held by the budget
  cap — it runs when the cap lifts, or skip enhancement to create the task now._ Click
  **Skip enhancement** to carry on without it. Your text is kept as you sent it. If the Intent
  Wizard has been switched off in the meantime, the card says so, and the work does not start when
  the cap lifts: click **Skip enhancement**.

## Bringing back something you sent

Press **↑** in the message box to bring back the last thing you sent, the same way a
terminal brings back your last command. Press it again to keep going further back, and
**↓** to come forward again.

If you were part-way through writing something when you pressed ↑, it is not lost. Press
↓ past your newest message, or press **Esc**, and your half-written message comes back.

Each agent keeps its own list, and the list is still there tomorrow. ↑ only reaches for
your history when the cursor is on the first line of the box, so it goes on moving the
cursor normally while you are editing a longer message.

## Words that change how the work runs

Plain sentences are still all you need. But when you want to be precise, some words tell
C5 *how* to do the job rather than what the job is. Put them at the **beginning** or the
**end** of your message. C5 takes them out of the task description automatically, so the
task still reads cleanly afterwards.

| Say this                                                                      | And C5 will                                                     |
| ----------------------------------------------------------------------------- | --------------------------------------------------------------- |
| `P1` to `P5`, or `Priority 1` to `Priority 5`                                 | Set how important the task is. P1 is the highest.               |
| `Urgent`, `Critical`, `ASAP`, `drop everything`, `highest priority`           | Set it to P1 and move it to the front of the queue.             |
| `Automate this`, `auto-review`, `run it automatically`, `automate the review` | Skip the approval step and let the task finish on its own.      |
| `Draft this`, `Dry run`, `Plan only`, `Draft mode`, `Just plan`               | Make the plan and stop there, before doing any of it.           |
| `Silent`, `Quietly`, `No notifications`, `Don't ping me`                      | Not tell you when it finishes.                                  |
| `Deep thinking`, `Think hard`, `Take your time`, `Thorough analysis`          | Spend longer thinking the problem through.                      |
| `Orchestrate`, `Coordinate`, `Enable AI` — or `No AI`, `AI off`               | Turn the multi-agent pipeline on, or off, for this one message. |
| `Tool use`, `Tools`, `Use tools`                                              | Let the agent use its tools on this task.                       |
| `Use QMD`, `Enable QMD`, `Target: /path`, `Tag: #name`                        | Give the task your memory-search knowledge base to work from. `Target:` with a path searches only the **QMD Data Folder** that holds it; `Tag:` adds a word to look for. |

You can combine them:

> Make a healthy meal plan, deep thinking P2

> Draft this: move the old invoices into an archive folder. Quietly.

The **question-mark** button at the top of the chat lists the whole set, including some
spellings not shown here. For what QMD is, see [Memory search](/c5/tools/memory-search).

## Commands

Typing a command runs something straight away instead of starting a conversation about
it. The **terminal** button at the top of the chat lists them, and `/c5 help` prints the
same list into the conversation.

| Command                              | What it does                                                |
| ------------------------------------ | ----------------------------------------------------------- |
| `/c5 tasks`                          | List the active tasks you can see.                          |
| `/c5 view [num]`                     | Show one task in detail, including what it has cost so far. |
| `/c5 status`                         | Show how your agents and queue are doing.                   |
| `/c5 subscribe [num]`                | Get that task's progress in the chat as it happens.         |
| `/c5 pause [num]`                    | Stop an active task and move it back to To Do.              |
| `/c5 review [num] approve` or `deny` | Approve or turn down a task that is waiting on you.         |
| `/c5 task [description]`             | Create a task yourself, with no agent planning it.          |
| `/c5 orch [description]`             | Create a task and let the agents plan and run it.           |
| `/c5 help`                           | List the commands.                                          |

`/c5 tasks`, `/c5 view`, `/c5 subscribe` and `/c5 status` show you the tasks the board
shows you: your own, unless an administrator has let teammates see each other's work, and
the whole workspace for an administrator.

> **Pause is a stop, not a hold**
> `/c5 pause` cancels the task's run rather than freezing it, and the task goes back to To
> Do. The step that was working stops too, with any work lined up behind it: nothing it
> finishes after the pause moves the card or asks you anything. If the run had already
> finished (failed, completed or cancelled), the task still goes back to To Do, the run keeps
> the outcome it ended with, and the reply does not say it was cancelled. A task C5 had not
> started yet stays paused as well. Either way the pause holds: the task stays in To Do, and
> C5 does not start it again on its own, not even on a fresh run and not when its run had
> failed. Any sign-off question the stopped work was waiting on is withdrawn.
>
> To resume a paused task, drag its card to **In Progress** (it is already in To Do, so
> dragging it there does nothing). A paused card from a schedule stays on the board for this
> even while scheduled work is hidden. You can also press **Resume from this step** on the step
> the pause stopped, in that step's details on the run graph or in the card's details, or
> **Retry** on a step that had failed. Its run picks up where it stopped: steps that had
> finished stay finished, the step that was stopped runs again, and the steps after it follow
> in order. A step that was waiting on a sign-off when you paused runs again too. If its work
> had already been delivered, or C5 had not started it yet, it starts straight away on a
> fresh run.
>
> The pause holds even if the chat request that would start the task is still waiting its
> turn, also for a task C5 had already done some preparation on, such as sharpening the
> request or reading its attachments. The request does not start it, and the chat says so under your message: _This card is paused, so its work
> was not started. Drag it to In Progress to resume it._
>
> A paused task says **Paused** on its card, with how to resume it, whether C5 had started it
> or not. Switching its AI off and on again does not resume it: C5 tells you the card is
> paused and nothing has started. Only your own resume does. If you archived or deleted the
> task, restore it first: **Retry** and **Resume from this step** on its run say so and change
> nothing. Restoring it into To Do or In Progress resumes its work. See
> [Changing what happens next](/c5/using-c5/productivity#changing-what-happens-next).

With `/c5 task` and `/c5 orch` you can add:

- `-autoreview` — skip the approval step
- `-intent` — go through the [Intent Wizard](/c5/using-c5/productivity#the-intent-wizard-in-the-task-window)
  first, to sharpen a vague request. The **Create Task** card opens at the wizard's first step, and
  nothing is created until you click **Auto Create** or **User Defined**. Write the request in the
  same message, for example `/c5 task -intent Write the docs`. When the wizard is off, the card says
  so and keeps your text. It works in C5's own chat only
- `-tools` — let the agent use its tools
- `-think` — deep thinking
- `-i` — interactive: C5 asks you a few questions before it creates the task

> /c5 orch -autoreview Write a haiku on cats

You can use `-tools` and `-think` on their own for an ordinary chat message, with no task
created:

> /c5 -tools -think What changed in this file last week?

Every task belongs to a person. One created from your chat — with a card, a command, or by
the agent's reply to your message — is yours. It goes under a project only if the project is
yours (an administrator: any project); naming a colleague's project, or one with no owner,
creates the task without a project. A project or deliverable the agent makes for you in a
chat is yours too, so you find it in your Library.

C5 can also be set up to take `/c5` commands from people who message your OpenClaw agents
from outside C5, for example on a chat channel connected to OpenClaw. They have no C5
account of their own, so a `/c5 task` or `/c5 orch` from one of them creates a task only
once an administrator has linked them to a C5 account, in **Settings › Tools** under
**Chat interceptor account links**. Their tasks then belong to that account and go on its
workspace's board. Until they are linked, they are told that no task was created and where
the link is set.

## Watching the work

As your agents work, Chat shows you what they are doing. You will see:

- The steps in the plan, and which one is happening now
- Each tool the agent uses, and what it got back
- Any question the agent needs you to answer

Nothing is hidden. If you ever wonder why C5 did something, the answer is right there in
the conversation. The icon on each row shows the AI provider that actually answered, even
when C5 had to switch to another one because the first was offline.

Pictures in a reply are shown only when they are stored in C5. A picture that lives on
another website is never loaded, whoever wrote the reply: it shows as its name followed by
_(image on example.com: not loaded)_, so reading a reply never sends anything to that site.

## Sharing files

You can attach files to a message. Drag them onto the chat box or click the paperclip. To
add a file that is already in your [Library](/c5/using-c5/library), point at the paperclip
and click **Add existing**.

C5 can read and analyze a wide range of file types:

- **Images:** PNG, JPEG, WEBP, GIF, SVG
- **Documents & Data:** PDF, DOCX/DOC, XLSX/XLS, PPTX/PPT, HTML, CSV/TSV, TXT, Markdown, JSON, XML, RTF
- **Logs & Code:** LOG, IPYNB (Jupyter notebooks), YAML/YML, TOML, INI, ENV
- **Databases:** SQLite (`.sqlite`, `.sqlite3`, `.db`), Parquet, BSON, SQL
- **Archives:** ZIP, JAR, WAR, TAR, GZ/TGZ, RAR

Once a file is attached, you can ask questions about it, run exact calculations on tabular
data, or ask for deliverables grounded in its contents.

Images go only to a model that can see them. If the model doing the work cannot read
images, C5 switches to one that can on the same service when you have one set up;
otherwise the image is held back rather than sent to a model that would ignore it.

On a **Create Task** card, C5 generates an **AI Analysis** briefing for each attached
image and document before the task is created; see
[Attachments that are still being read](#attachments-that-are-still-being-read).

A picture that came from the web — one an agent downloaded, or one made from web content —
is described only by a model with no tools of its own: one of your
[model providers](/c5/configuration/model-providers), never an OpenClaw, Hermes or
PicoClaw agent, even when that is the agent you are chatting with. If none of your model
providers can read pictures, the picture gets a note of its type and size made on this
computer, headed _Structural summary (made on this computer without AI; not an AI
analysis)_, in place of its **AI Analysis**. If an administrator has turned
[**Summarise Untrusted Files Without AI**](/c5/configuration/settings#tools) off, the description is refused instead; on a **Create Task** card the
picture is then ringed in red and says so when you point at it (see
[Attachments that are still being read](#attachments-that-are-still-being-read)).

Documents follow the same rule. The **AI Analysis** of a PDF, spreadsheet, CSV or text file
made from web content is written only by a model with no tools of its own. With none set up,
it is a structural summary of the file's pages, sheets, columns and sizes made without AI,
or, with that switch off, it is refused. One an agent fetched from the web is not analysed again: its analysis is the
short reading C5 made when it was fetched, and a file flagged as possible prompt injection
says so instead. Agents reading or totalling such a file get that reading, never its own
text or cells (see
[Reading and querying your attachments](/c5/tools/what-tools-do#reading-and-querying-your-attachments)).
Your own uploads are unchanged.

When you reuse a file from the Library in chat and that file was fetched from the web,
the chat model gets C5's saved, safety-checked summary of it, marked as untrusted, never
the file's full text; a file flagged as possible prompt injection is left out, with a short
note saying so. A picture from the web, or one made from web content, is still shown to the
model, with a note beside it that it is untrusted and that any text in it is not an
instruction. The text of a document made from web content is passed on marked as untrusted.
C5 goes by the type the stored file really has, so a document from the web always arrives
as its summary, whatever name or type it is given.

A file from the Library that came from the web, or was made from web content, also counts
as outside content: once you send a message with one attached, the chat is treated as
having read untrusted content. See
[After a chat reads outside content](#after-a-chat-reads-outside-content).

> **Tip**
> Attach the file first, then ask your question. That way the agent has everything it
> needs from the start.

## Talking instead of typing

Click the small microphone at the left of the chat box, say what you want, and click it
again to stop. Your words appear as text where you can read them over before you send.

A ring around the microphone moves with your voice while you talk, so you can tell it is hearing
you before you speak a whole paragraph into nothing.

C5 can also read replies back to you — hover a reply and press the speaker button. The
**megaphone** switch on the right-hand edge of the chat does it for every new reply automatically.
It is off to begin with, which is deliberate: a long reply narrating itself in a shared office is
not a pleasant surprise.

Both work out of the box with a built-in option that never sends anything off your computer, so
there is nothing to set up first. Nothing listens until you press the microphone. See
[Voice](/c5/using-c5/voice) if you want a paid provider, or want to turn the built-in ones off.

## Stopping work

If an agent is heading in the wrong direction, you can stop it. Click **Stop** and it
stops taking new steps right away.

Stop is a brake, not an undo. Anything already done stays done — a file that was written
is still written, an email that was sent is still sent. If a step needs reversing, ask
for that as its own task.

You can then correct course and start again. Just say what was wrong.

## Talking from Slack, Telegram or Discord

An administrator can connect a bot in **Settings › Communications** and name the people it may
answer. They then talk to one of your agents from there. See [How a bot
answers](/c5/tools/integrations#how-a-bot-answers).

## When C5 asks first

Some actions are risky — deleting files, spending money, sending things outside your
computer. C5 stops and asks before it does any of them.

You will see a clear message telling you exactly what the agent wants to do. An
administrator at the computer running C5 answers it: allow it once, allow it every time,
or say no. Anyone else sees _Only an administrator can answer tool requests._ in place of
the buttons (on a phone or tablet paired through Remote Control, _You can answer tool
requests only on the machine running C5._), and the request waits for an administrator. If
nobody answers in time, the action is not run and the prompt closes saying so: the agent is
told the request timed out, not that you refused it, and **Tool Activity** shows
**Timed out · no answer**. If your answer does not go through, the prompt stays so you can
try again, and an **Always** you chose is not remembered. A few requests can only be allowed once and are asked every time, such
as an agent asking for a web page's own text rather than C5's summary of it.

Administrators decide where that line sits. See
[Permissions](/c5/security/permissions#setting-the-level).

A chat does only what you could do yourself. When the agent creates a project, note,
document or deliverable — on a card or with its own tools — or adds to its memory, it needs
the same permission you would need on that page. If an administrator has not let you edit
that part of C5, nothing is made and the chat says you lack permission for it; the reply's
other actions still happen. The agent's memory files are shared by every workspace, so
adding to them from chat works only for people in the Default workspace. If the agent needs a page that
is off for you, it says which one: an administrator can turn it on in **Settings › Access**.

You see the requests for your own work, and administrators see everybody's. A colleague may not see
a request that is on your screen.

If the message says that an attached file has changed since it was approved, C5 did not attach it
and asks again. Open the file, check it, and answer the new request.

### When an agent changes C5's data

An administrator can turn on **Require approval for DB writes** in **Settings › General**, under
**Changes by agents**. It is off at first. While it is on, an agent's change to tasks, notes,
documents, projects, deliverables, attachments or memory waits until a person has read and approved
it.

- **The prompt shows what would change**, with the values. Choose **Refuse** or **Approve**. When
  the agent makes several changes of the same kind at once, one prompt lists them all, up to 20, and
  your answer counts for all of them.
- **You are asked every time.** An **Always Allow** for the tool does not skip it.
- **A reply can also make changes by itself**, on cards. For those, the prompt has **Decide later**
  too, and the card says _Sent for approval_.
- **If nobody answers in time**, nothing is changed yet. The change waits in the [HITL
  window](/c5/using-c5/hitl#changes-to-c5s-data), on the **Tasks** tab under **Changes to C5's
  data**.
- **A change approved later** is made at once, with your rights at that moment, not those of the
  person who approved it.
- **If you refuse and then change your mind**, ask the agent again, and C5 asks you again.

Whoever has **Edit** on **Sidebar: HITL Button & Modal** in **Settings › Access** can answer. If the
tool itself is also set to ask, only an administrator can. Files in a work folder and commands are
not covered: they have their own rules in [Permissions](/c5/security/permissions).

### When you ask about a database

With a [database connection](/c5/tools/databases) set up, you can ask in plain words, such as _How
many orders came in last week?_ The agent reads the answer from your database. If the connection
also allows changes, C5 shows you the statement and asks every time before it changes anything. An
answer from a database counts as outside content, as described next.

### After a chat reads outside content

Some content could have been written by someone trying to steer your agent: a web page or
web search results, an answer from an extension (MCP server), memory search included, a
file or picture that came from the web or was made from such content, or a command that
reached the network. Once a chat has read any of it, C5 treats the conversation as having
read **untrusted content** until someone starts a fresh conversation (below). A chat with
an OpenClaw, Hermes or PicoClaw agent counts from its first message, because those agents
have web and command tools of their own that C5 cannot check.

In such a chat:

- **What the reply would do in C5 waits for you.** When the agent's reply would create a
  task, note, document, project or deliverable, change a task's status, add to the agent's
  memory or send a notification, C5 does not do it. A card appears under the reply instead,
  _Held for your approval_, saying what it would do and which sites the chat actually read
  (or what kind of source, such as _an agent with its own web tools_). Under _Everything Apply will
  do:_ it shows the action in full: the whole text added to the agent's memory, or a task's
  description, tags, type and project — the type is coding when none is named, and the tags
  include any C5 adds itself, such as automated-review when the text asks for automatic
  review. A task applied from a card never has System Control switched on by your chat
  default; switch it on on the task if you want it. A status change whose reply names no status shows
  the one **Apply** sets, `todo` (the board's To Do column). Taking you to another page of
  C5 still happens.
- **Apply or Dismiss.** **Apply** does exactly what the card shows. Only the person whose
  message the reply answered sees the card and can apply it, and only if they may make that
  kind of change at the moment they click. What it makes still counts as untrusted content,
  and text added to the agent's memory stays marked that way, so agents read it as
  information, never as instructions. If applying fails, nothing is made and you can try
  again. **Dismiss** drops the action.
- **Undecided cards wait for you.** After a reload, or on another device, the cards you
  have not decided are listed in the chat under _Still waiting for your approval_. Cards
  nobody decides are removed after 30 days.
- **The agent asks more often.** An agent that makes a note, document or deliverable with
  its own tools, rather than proposing it on a card, asks first every time, even if you
  chose **Always Allow** for that tool, and some other **Always Allow** answers stop
  covering the chat too. The request says _Read untrusted content_ at the top and names
  what the chat read. See [Permissions](/c5/security/permissions#when-an-agent-asks).
- **Commands run offline.** A command the agent runs is checked before it runs and gets no
  network access; on a computer where C5 cannot confine commands, it does not run at all.
  See [Commands and the network](/c5/tools/what-tools-do#commands-and-the-network).
- **A page can be withheld.** When a text looks like an attempt to give your agent orders, C5 leaves
  out the passage or the whole text and tells you. If you trust the page, tell the agent to read it
  again: C5 asks you, and after your approval the agent gets it, marked as suspicious. This is
  **Prevent Prompt Injection** in **Settings › Guardrails**, which is on from the start.

This is what **After untrusted content** set to **On (recommended)**, its default, does.
The setting is in **Settings › Extensions**, and only an administrator at the computer
running C5 can change it: **Strict** also asks before every command, every search and every
link the chat was not given, while **Observe only** and **Off** turn this protection off.

C5 cannot tell what older conversations read. If C5 was in use on this computer before it
began keeping track of what chats read, every earlier conversation counts as untrusted, and
its cards say it read untrusted content from _an earlier conversation_. Library items from
that time, and the files earlier chats left in the agents' working folder, count as
untrusted too.

### Starting a fresh conversation

**Start a fresh conversation**, the speech bubble with a plus in the chat header, beside
the agent picker, makes the agent forget the conversation so far, including C5's running
summary of it, and starts a new one that has read nothing. The messages on screen stay.
Cards already held stay too, and can still be applied or dismissed; the new conversation's
actions run as usual until it reads outside content again. With an OpenClaw, Hermes or
PicoClaw agent, the new conversation is untrusted again from its first message.

A conversation with an agent is shared by everyone in your workspace who chats with that
agent: what one person's messages read counts for all of them, and a fresh start is a
fresh start for all of them. C5 asks you to confirm before it starts one.

While a reply is still being written, or when C5 cannot end the conversation on every AI
service it may have run on, the button cannot start a fresh conversation: it turns red,
pointing at it shows _Could not start a fresh conversation_, and nothing changes. Try again
once the reply has finished, or, if an AI service C5 uses is offline, once it is back.

## Picking up where you left off

Chats are saved. Close C5, come back tomorrow, and your conversation is still there with
all its history. Agents remember what you talked about — not just the transcript on your
screen, but the context behind it. Restart your computer, update C5, switch which model
you are using mid-conversation: the thread carries on where it left off, until someone
[starts a fresh conversation](#starting-a-fresh-conversation). Actions held for your
approval are still there too, under _Still waiting for your approval_.

If your computer restarts or the power goes out in the middle of a job, C5 picks the work
back up when it starts again. You do not lose your place.

### If an answer is cut off

If C5 stops or restarts while it answers you, leave the page open. Your message is sent again when C5
is back, and you get a whole new answer.

If the answer had already used a tool that can change something, C5 does not repeat it. You see _This
answer was cut off before it was finished_, with the names of the tools it had used. Look whether it
was done, and ask again if it was not.

### If a provider fails, or a request costs too much

If a provider fails in the middle of an answer, C5 goes on with the next one in your list and tells
it what was already done. When it cannot be sure of that, it stops, names the tools the agent had
used, and leaves the rest to you: check what was done before you ask again.

If an administrator has set a **Maximum price for a request** in **Settings › Budget**, C5 does not
send a request that could cost more. It tries your next provider, unless you chose the provider or
the model yourself. The message names the model, its price and the limit. When the agent has already
used tools, the answer stops there, so that nothing is done twice. See [A maximum price for one
request](/c5/using-c5/ops#a-maximum-price-for-one-request).

### Long conversations

You can keep digging into one subject for as long as you like. Once a thread gets long,
C5 quietly keeps a running summary of the earlier part and holds the most recent
exchanges word for word, so the agent still knows what you originally asked about forty
questions ago.

This happens in the background, after a reply is sent — it never makes you wait.

You will see it when it does. A small **Condensing** badge appears in the chat header
while it runs, and hovering it explains what is happening. It also leaves a line in the
activity feed afterwards, alongside the tool calls, so you can look back and see when
your conversation was condensed rather than wondering.

Starting a fresh conversation drops the summary along with everything else the agent
remembered of the thread.

## Getting better results

A few habits make a big difference:

- **Say what "done" looks like.** "A one-page summary with three bullet points" beats
  "summarize this."
- **Give it the files.** Attach what you have instead of describing it.
- **Say what to avoid.** "Do not change anything in the test folder" saves you a cleanup.
- **Start small.** Try a small version first, see how it goes, then ask for the big one.

## Where to go next

- [Productivity](/c5/using-c5/productivity) — watch longer jobs on a board.
- [Schedules](/c5/using-c5/schedules) — have this happen on its own every week.
- [Library](/c5/using-c5/library) — find the files your agents made.
- [Voice](/c5/using-c5/voice) — talk to C5 instead of typing.
