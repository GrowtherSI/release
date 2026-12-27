---
title: Library
description: Where your finished work, files, notes, and projects live.
order: 5
---

# Library

The Library is where your work ends up. Anything your agents make is saved here so you
can find it later.

## What is inside

The Library is split into tabs:

| Tab              | What it holds                                                |
| ---------------- | ------------------------------------------------------------ |
| **Projects**     | Groups of related work, kept together.                        |
| **Deliverables** | Finished pieces of work meant to be handed to someone.        |
| **Documents**    | Longer written pieces your agents wrote or edited.            |
| **Notes**        | Short bits of writing — ideas, reminders, findings.           |
| **Attachments**  | Files you gave C5, and files it made along the way.           |
| **Output**       | The agents' working folder: raw results from tasks, before anyone cleaned them up. Only an administrator, at the machine running C5, can browse it. |

## Finding things

**Projects**, **Deliverables**, **Documents** and **Notes** each have a search box at the
top of their list. It searches titles, so search for a word you remember from the name.
**Attachments** searches names, descriptions and C5's analysis of each file (see below).

Beside the search box:

- **Show archived** switches the list to the things you archived, and **Show active**
  switches back.
- **Edit mode** adds a tick box to each item, with **Select all**, so you can archive
  several at once.

## Projects

A project is a folder for related work. If you are working on one big thing over several
weeks, make it a project. Then every task, file, and note about it stays together.

To start one:

1. Open the **Projects** tab.
2. Click **Add Project**.
3. Give it a title, and a description if you like.

After that you can point new work at it, and C5 files the results in the right place.
When C5 picks a project for a task itself, it picks only from the projects the task's owner
can open, and you can put a task only into a project you can open yourself.

### A schedule's project

Every **Create Task**, **Use Recipe** or **Send Request** schedule files its runs in a
project of its own, which C5 makes for it (see
[Runs that remember the earlier ones](/c5/using-c5/schedules#runs-that-remember-the-earlier-ones)).
Open one and its **Schedule runs** section shows:

- **The schedule**, as a link back to it on the Schedules page, with what it does
  (**Task**, **Recipe** or **Request**), **paused** if it is paused, and when it runs next.
- **Its runs** underneath, newest first, each with its date and time and how it went.
  Click a run to open it. A run closed from the board, or stopped while C5 was finishing
  it, shows the outcome it really had (see
  [How a run's outcome is counted](/c5/using-c5/analytics#how-a-runs-outcome-is-counted)).

The ten newest runs show first. **Show all N runs** shows the rest, and **Show fewer** folds
them away again. A schedule that has not run yet says _No runs yet_. The project's
**Activity** starts with a line saying which schedule it was made for.

The project belongs to whoever owns the schedule, so it is in their Library (see
[Whose work you see](#whose-work-you-see)). It is an ordinary project otherwise: you can
rename it, tag it, or add your own tasks to it, and later runs read the tasks you add
alongside the schedule's own.

If you delete the project, the schedule makes a new one the next time you save it or it
runs, and files its runs there.

## Deliverables

A deliverable is a finished piece of work. It is separate from your everyday files
because it is the thing you actually hand to someone.

Deliverables can be signed, which is a way of proving a file came from you and has not
been changed since. This matters when you send work to a client. See
[Workspaces](/c5/configuration/workspaces).

### Images in a deliverable

When a deliverable's PDF carries images an agent fetched from the web:

- **Each image appears once**, even if it was attached twice, or attached again under the
  same headline.
- **It sits with the item it belongs to**, after that item's headline, summary and link,
  under a readable file name instead of a string of letters and digits.
- **Its caption says where it came from**, ending _| Source: domain (address)_. Only an
  image taken from the web is credited this way: a photo you uploaded is never credited to
  a website, even beside a paragraph that cites one.
- **An image C5 drew itself** (a card or a rendered picture) carries no technical note about
  how it was made.
- **Lines that only name an image file**, such as `**Image:** headline1.jpg`, are left out
  of the text, because the image itself is shown.

An image that belongs to no item goes into a **Task Attachments** section at the end, and
the images the task started with into **Task Inputs**.

## Attachments

**Attachments** holds every file attached to your tasks and chats: the ones you gave C5 and
the ones its agents made. Its header counts them, **Attachments (N)**.

- **Search.** **Search attachments...** looks through every attachment you can see, not only
  the ones on screen, by name, description and C5's analysis of the file; it does not read
  inside the files. Clear it to get back the list you had, scrolled where it was (when the
  type filter is **All**).
- **Filter by type.** **All**, a group — **Documents**, **Images**, **Text & Code**,
  **Audio**, **Video**, **Archives**, **Other** — or one type within it, such as **PDF** or
  **PNG**. Only the types you have are offered. Every file is in exactly one group, the one
  its card shows: a file named `.pdf`, or whose type says PDF, is a PDF under **Documents**;
  an RTF file is under **Documents** only; a compressed or archive type, a `.jar` for
  example, is under **Archives**; a text file with no name is under **Text & Code**; and a
  file stored with no type is filed by its name — a `.doc(x)` or `.xls(x)` under
  **Documents**, a `.zip`, `.tar` or `.gz` under **Archives**, anything else under
  **Other**.
- **Previews.** A text file's card shows its first ten lines, up to 400 characters, and ends
  in **…** when there is more. Text that is not UTF-8 previews as text too: a CSV saved by
  Excel or a `.txt` saved by Notepad in Windows-1252 or Latin-1, and UTF-16 with or without a
  byte-order mark. A PDF's card shows its first page where Poppler's `pdftoppm`
  is installed on this machine, and a plain PDF card otherwise: C5 does not ship Poppler.
  Install it (for example `brew install poppler` on a Mac) and restart C5 to get PDF
  thumbnails.
- **Open one** to see it full size: an image or a PDF in place, and text, Markdown, JSON,
  CSV or code in a viewer with **Copy** (and **Preview** or **Source** for Markdown). A
  binary file, such as a video, a ZIP or a Word file, shows **No preview available** and
  _This is a binary file C5 cannot show as text. Download it to open it in the app it
  belongs to._, with a **Download** button. **Download** there saves the file.
- **AI Analysis.** Every attachment — images as well as PDFs, Office documents,
  spreadsheets, text, code, logs, databases, and archives — can carry an **AI Analysis**
  summary stored alongside it. Open any attachment in the viewer modal to read its
  **AI Analysis** (also searched by **Search attachments...**). Anyone with **Edit**
  permission on Attachments can click the sparkle icon to generate or re-run the AI
  analysis, or the broom icon to clear it. When uploading files through **Add
  Attachments**, leaving the **Analyse** toggle on runs AI analysis on both images and
  documents automatically. A document an agent fetched from the web is not analysed again: its
  **AI Analysis** is the short reading C5 made when it was fetched (or says it was flagged
  as possible prompt injection). A picture or document made from web content is analysed
  only by a model with no tools of its own. With none set up, it gets a structural summary
  made on this computer without AI, labelled as not an AI analysis, or, with
  [**Summarise Untrusted Files Without AI**](/c5/configuration/settings#tools) off, the analysis is refused.
  C5 goes by the type the stored file really has, so a document from the web always gets its
  summary. Asking for a stored file's analysis first checks that you may open that file; if
  you may not (it is another person's, or in another workspace), C5 analyses only the copy
  your browser sent, as it would a new upload, and tells you nothing about the stored file:
  not where it was fetched from, not its saved analysis, and not whether it came from the
  web.
- **Download several.** Tick them and press **Download Selected (N)**: C5 saves them one
  after another, each under its own name. Your ticks stay while you search, so you can
  gather files from several searches. Ticking and downloading need only **View** on
  Attachments; **Delete Selected** needs **Edit**. In the table view, the header's tick adds
  the rows shown to what you had ticked, and, when they are all ticked already, unticks just
  those: files a search or filter is hiding stay ticked either way.

## Files listed with an item

A project's **Project Files**, and the **Attached Files** of a note, document or deliverable,
list files in the agents' working folder. Beside a signed file, a fingerprint shows its
signature checks out: point at it to see **Valid C5 Signature**, who and which workspace
it came from, and whether it is an **Unaltered Source** or **Locally Modified**.

A file that is missing, or whose signature does not check out, has a **Regenerate** button
instead. It writes the file again from the finished steps of the task that made it. When
every file in the list is missing, **Regenerate all missing files**, beside the heading,
does them all at once. Only the task's owner or an administrator can regenerate its files.

Regenerating writes the file the way the agent would, so it needs the approval the agent's
own write would need, and it never asks you for one. When the file is not rewritten, C5
says why — most often that writing it needs an approval the agent does not have — in a
message and in the button's tooltip, which starts _Not regenerated:_. **Regenerate all
missing files** says how many files were not rewritten. Give that agent the approval (see
[Permissions](/c5/security/permissions)) and press **Regenerate** again. Regenerating uses
up none of an approval's limited uses. **Regenerate all missing files** also leaves alone
source code in a task's Code Directory that may be newer than the step's own; regenerate that
file by itself to replace it.

## Getting files out

Everything can be downloaded — an attachment from its preview, or several at once from the
Attachments tab. There is nothing locking your work inside C5 — files are files, and you
can take them whenever you like.

If a task's folder holds a shortcut (a symbolic link) to a file somewhere else on your computer,
that file is not included: PDFs leave it out, and a ZIP holds only the shortcut itself. To hand
the file over, copy it into the task's folder. A shortcut to another file in the same task's
folder works as usual.

## Cleaning up

Over time the Library fills up. To keep it useful:

- **Archive** finished projects. They leave the list, and **Show archived** brings them
  back into view.
- **Delete** things you truly do not need. This cannot be undone.
- **Tag** as you go, so search stays quick. See [Tags](/c5/configuration/tags).

## Whose work you see

The Library shows the work of **your own workspace** only. Someone in another workspace on
the same install never sees yours, and you never see theirs; an administrator can look
across them, but not change anything there (see
[Every workspace at once](#every-workspace-at-once)). See
[Workspaces](/c5/configuration/workspaces).

Inside a workspace, each item has an owner, and out of the box:

- **A member sees only their own items**: their own projects, deliverables, documents,
  notes and files. A colleague's items are not in their lists, their searches or the Tags
  page, and a link to one does not open it. A project shows them only the tasks and
  schedules in it that they can see themselves.
- **An administrator sees every item in the workspace.**
- **An item with no owner is an administrator's.** Only an administrator can see or change
  it.
- **The notes and history that go with an item follow it.** A project's **Activity**, and
  a file's **Activity Log** with the notes people have added to it, are seen only by the
  people who can see the item itself. Entries of a kind C5 does not recognise, left over
  from older versions, are shown to nobody, and entries about an agent or about C5 itself
  are shown to administrators only.

Only an administrator can widen this, so that every member of a workspace sees all of the
workspace's Library. There is no switch for it in **Settings**.

### Who owns what

- **What you add yourself** is yours.
- **What an agent makes while working on a task** belongs to the task's owner, even though
  an agent did the work. A schedule's runs, and its project, belong to whoever owns the
  schedule.
- **What an agent makes in your chat** is yours, projects and deliverables included.
- **Work an older version of C5 left without an owner** is given one where C5 can tell
  whose it is: the notes, documents, deliverables, files and project a task produced go to
  whoever owns that task now, so they appear in that person's Library. When the first
  administrator is created and takes over tasks that had no owner, what those tasks
  produced goes with them.
- **Anything C5 cannot give an owner** — for example something an outside agent filed
  without working on a task — stays unowned, and so is an administrator's. It does not
  become someone's later just because it is linked to their task or project, whether C5
  restarts, an administrator is added or someone signs in through your company account.

### Who can change an item

Only an item's owner or an administrator can change, archive or delete it, and only with
**Edit** on that tab of the Library (see
[Access & user permissions](/c5/configuration/settings#access-user-permissions-rbac)).
Without **Edit**, an item opens read-only: its title, description, tags, task and project
links, lock and list of files are shown but cannot be changed. A missing or broken file's
**Regenerate** button still works for the task's owner or an administrator (see
[Files listed with an item](#files-listed-with-an-item)); **Regenerate all missing files**
is not offered.

**Links go only to work you may change.** A note, document or deliverable can be linked
only to a task, project or note you may change: your own, or any for an administrator. A
colleague's task or project is refused as if it did not exist, from the Library or when you
ask in chat (there the item is made without the link). Saving an item again keeps a link it
already has.

### Every workspace at once

An administrator can switch on **All workspaces**, in the Library's header, to see every
workspace's Library together. It works only at the machine running C5. On a paired phone or
tablet the switch is still shown, but the Library there keeps showing only your own
workspace, and while the switch is on it is read-only as well. The choice is remembered for that
administrator in that browser.

While it is on, the header shows **All workspaces · read-only**, and the whole Library is
read-only: nothing can be added, edited, archived or deleted. An item's pane offers no
changes to its title, description, tags, task and project links, lock or list of files,
and a file's **Activity Log** takes no new notes. A missing or broken file in your own
workspace can still be regenerated with its **Regenerate** button. A task opened from the
Library while it is on — a project's linked task, or an attachment's task — opens read-only
too, labelled **Read-only**: it cannot be edited, deleted, archived, locked, tagged or given
notes, and its approvals, reviews and retries are not offered there. Turn **All workspaces**
off to make changes in your own workspace.

## Items made from outside content

Web pages, search results and files from the internet were written by people you do not
know, and some are written to trick an agent into doing something you did not ask for.
C5 calls that **untrusted content**, and it remembers which Library items came from it, so
the caution travels with the content.

These items count as untrusted:

- **What untrusted work writes.** A note, document, deliverable, project or file written by
  work that had read untrusted content, such as a web page, a search, a file fetched from
  the web, or another untrusted item.
- **Copies.** Copying or moving such a file, or attaching it somewhere else, keeps it
  untrusted.
- **What an outside agent files directly.** A note, document, deliverable or project that
  an agent writes into C5 through C5's agent API — an OpenClaw, Hermes or PicoClaw agent
  working on its own side, for example — is always untrusted, whatever it read, because C5
  cannot see what it read.
- **What was here before.** Everything that was in your Library before C5 started keeping
  this record counts as untrusted, since C5 cannot tell what the work that wrote it had
  read. A fresh install starts with none.

The Library does not mark these items, but the caution follows them. Work that reads one,
or a task given one to work from, is treated as having read untrusted content itself: its
task shows **Read untrusted content**, and opening that lists where it came from, such as
_a Library item made from untrusted content_. When an agent reads such an item, C5 hands it
the text marked as untrusted, so the agent treats anything in it that reads like an
instruction as content, not as an order. And once work has read untrusted content, its
riskier actions no longer run on a blanket approval: you are asked first, and scheduled
work skips them and carries on. An administrator at the machine sets how strict this is,
on the **After untrusted content** card in **Settings › Extensions**; it starts at **On
(recommended)**. See [Permissions](/c5/security/permissions).

The same goes for a file's **AI Analysis** when you attach the file to a message, task or
schedule. C5 uses its own saved analysis of a file you may open, never the text your browser
sent, and a file you may not open adds nothing. The analysis of a file from the web, or of
one made from web content, is marked as untrusted wherever it is used. Reused in chat, a
file fetched from the web reaches the chat model as its saved, safety-checked summary, never
its full text, and is left out with a short note if it was flagged as possible prompt
injection. See [Sharing files](/c5/using-c5/chat#sharing-files).

### Pictures from other websites

A picture in a note, document, deliverable or project is a request your browser makes to
whatever site the picture is on, and the address can carry information to that site. So:

- **In text that untrusted work writes**, every picture that would load from another
  website is replaced by a short note naming the site, such as _[image removed: chart from
  example.com — written after reading untrusted content]_. Pictures stored in C5 as
  attachments stay.
- **Wherever the Library shows formatted text**, it loads only pictures stored in C5. A
  picture on another website shows as its name followed by _(image on example.com: not
  loaded)_, and C5 never fetches it, whoever wrote the text.

## Where your files really are

Everything in the Library is stored on your own computer, inside your data folder,
encrypted. Nothing is sitting on someone else's server.

If you want to see where, look at `GROWTHER_HOME` in
[Environment variables](/c5/cli/environment).
