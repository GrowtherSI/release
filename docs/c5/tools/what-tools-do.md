---
title: What tools do
description: How agents reach outside the chat window to do real work.
order: 1
---

# What tools do

A **tool** is something an agent can use to affect the real world. Without tools, an
agent can only talk. With tools, it can do.

## Examples of tools

- Reading and writing files on your computer
- Searching the web and reading pages
- Running commands
- Talking to other programs you use
- Controlling your screen, keyboard, and mouse

## How an agent uses one

When an agent decides it needs a tool, it says so, uses it, and gets a result back. All
of that shows up in the conversation. You can see:

- Which tool it used
- What it asked for
- What came back

Nothing is hidden. If an agent read a file, you will see which file.

## You decide what is allowed

**Tool Use** in **Settings › Tools** turns tools on or off for all agents together. It is **ON** on
a new installation. While it is **OFF**, C5 gives no agent a tool. The agent gateways also have
tools of their own. C5 tells OpenClaw and Hermes Agent not to use those, but cannot enforce it.
PicoClaw cannot be told, so while tools are off C5 gives it no work: the next coordinator that is
turned on takes it, or C5 says why it could not go on. Only an administrator can change **Tool
Use**. See [Settings](/c5/configuration/settings#tools).

An agent can only use a tool its permissions allow. In a task run or a schedule that C5
started itself, tools that only read — a file, a page, a search — are used without asking,
and so are file writes inside the task's own folder when the task's autonomy allows it
(see [Writing files](#writing-files)). Anything else asks first, and in a chat every tool
does, until it has been allowed.

An administrator gives each tool one of four positions under **Master Tool Authorizations**
in **Settings › Extensions**:

- **On** — every agent may use it without asking.
- **Prompt** — C5 asks before every call, whatever an agent was allowed, an **Always** for
  one file or address included.
- **Off** — the switch stands aside, and each agent's own answers decide; anything not
  covered by an **Always** or one of C5's automatic approvals still asks. It is not a block. A tool nobody has set is at
  **Off**.
- **Disabled** — no agent may use the tool, and nobody is asked. It beats every other rule.

A change takes effect when you press **Save**.

If you answer **Always Allow** for a tool at **Prompt** or **Disabled**, C5 tells you that
your answer is saved but will not take effect while the tool stays there.

Above the list, the panel says in one line what changes once work has read untrusted
content: _After work reads untrusted content, On and Always no longer cover changes outside
the task, MCP writes or task changes, and shell commands run only offline after a Guardian
check._ (See [After untrusted content](#after-untrusted-content).)

C5 stops and asks before anything risky — deleting things, spending money, sending data
off your computer. You get a clear message describing exactly what it wants to do.

This is covered fully in [Permissions](/c5/security/permissions).

## Built-in safety

Beyond asking you, C5 has guards that work on their own:

- **A tool that keeps failing gets switched off** for a while, instead of retrying
  forever. This stops one broken thing from burning your budget.
- **Information leaving your computer is checked** as a backstop against an accidental
  leak. It catches common patterns, not everything — do not rely on it to notice a
  secret. In work nobody is watching, a call carrying a value the check would mask is
  blocked instead, and the agent is told to try again without it.
- **Everything is recorded**, so you can look back at what happened.
- **The same web request is not made twice in one task.** While a task runs, a
  `web_search` or `read_url` that asks for exactly what was already fetched in the last 15
  minutes gets the earlier answer, and two steps asking for the same thing at once share one
  request. A `read_url` that attaches the page's image always fetches afresh, and so does a
  page the quarantined reader could not read, or one read before the reader was turned on.
- **A busy search provider is waited for.** When Brave search answers that too many
  requests were made, C5 pauses — for as long as Brave asks, when it says — and tries
  again, up to three times, holding back other searches meanwhile, instead of failing the
  step at once. If Brave still refuses after that, C5 skips Brave for a while (a minute at
  first, up to 15 minutes) and uses your next search provider, so later searches do not
  wait for the same refusal.
- **A placeholder is never saved as a result.** `write_file` (and its other name,
  `create_file`) refuses to write an empty file, and refuses any text written to a video,
  image, PDF, Office or ZIP file (`.mp4`, `.mov`, `.webm`, `.mkv`, `.avi`, `.png`, `.jpg`,
  `.jpeg`, `.webp`, `.gif`, `.pdf`, `.docx`, `.xlsx`, `.pptx`, `.zip`) — except a PDF whose
  text really is a PDF. Its refusal tells the agent which tool makes the real thing, or to
  write Markdown that C5 turns into the deliverable. So an agent that cannot make a file
  says so, rather than leaving a file that only looks like one.

## Reading and querying your attachments

When you attach files to a chat task, Kanban task, or schedule, C5 generates a concise **AI
Analysis** briefing for the Intent Wizard and Planner — and also exposes the full attached
files to specialists through dedicated read-only tools so they never have to guess from a
summary or a truncated preview (a file from the web is the exception; see below):

- **`query_csv`** — inspects schema, filters, sorts, and computes exact aggregations
  (`sum`, `avg`, `min`, `max`, `count`, `p50`/`p75`/`p90`/`p95`, `group_by`, and
  `date_bucket`) across **every row** of attached CSV, TSV, and Excel (`.xlsx`/`.xls`,
  including multi-sheet workbooks) files. Specialists use it instead of manually summing
  rows in prose.
- **`read_attachment` and `read_file`** — read, paginate, and search the full contents of
  attached PDFs (by page range `start_page`/`end_page` or `search_query`), Word
  (`.docx`), PowerPoint (`.pptx`), HTML, RTF, plain text/Markdown/JSON/XML, SVG, logs
  (`.log`), notebooks (`.ipynb`), config files (`.yaml`, `.toml`, `.ini`), SQLite/Parquet/BSON
  databases, and ZIP/JAR/WAR/TAR/GZ/RAR archives. Attached `.env` files are readable by
  attachment ID through `read_attachment`, while `.env` files on your computer's disk stay
  blocked by C5's secret-file guard.
- **Review spot-checks.** Before a task passes review, C5's review and gate agents can
  spot-check key totals, quotes, and citations directly against the source attachments
  using these read-only tools.

**Whose files.** These tools read only attachments the person the agent works for may open,
in the same workspace: an agent working for one person cannot read, total or filter another
person's attachment, even by naming it.

**Files from the web.** A file an agent fetched from the web is never handed over as its own
text or cells. Reading it by its attachment, or totalling or filtering it with `query_csv`,
gives the agent the same short reading a separate model with no tools made when the file
was fetched — the reading `fetch_web_file` gave. To see the exact text, a person must
approve fetching the file again with its raw text; an agent can still work on the file with
a command, whose output counts as untrusted content too.

**Untrusted content.** Totalling or filtering your own spreadsheet or CSV file does not mark
a task as having read untrusted content, and a task that has read untrusted content can
still use `query_csv` like any other read. A spreadsheet that came from the web or was made
from web content, or one C5 cannot identify, marks the task, as reading it would (see
[After untrusted content](#after-untrusted-content)).

**The AI Analysis of a file from the web.** The **AI Analysis** of a PDF, spreadsheet, CSV
or text file that an agent fetched from the web is the short reading C5 made when the file
was fetched. C5 does not open the file again to analyse it, and a file flagged as possible
prompt injection says so instead of being analysed. A document made from web content, or
saved by work that has read untrusted content, is analysed only by a model with no tools of
its own — a cloud or local model, never an OpenClaw, Hermes Agent or PicoClaw agent. With
none set up, it is a summary of the file's pages, sheets, columns and sizes made on this
computer without AI, labelled as not an AI analysis, or it is refused when
[**Summarise Untrusted Files Without AI**](/c5/configuration/settings#tools) is off, as for pictures (see
[Pictures and video](#pictures-and-video)). Your own uploads are analysed as before.

## Writing files

In a task run, the task's autonomy lets `write_file` and C5's other file-editing tools
write without asking only inside the task's own folder. A write anywhere else — the task's
**Code Directory** included — needs a grant (that agent's **Always Allow**, the tool at
**On**, or a folder an administrator listed under **Permitted Directory Paths**), or asks
first. **Permitted Directory Paths** only skips the question. The folder must also be inside the
**Agent Working Folder** or a **Development Folder** on **Settings › Locations**. Otherwise **Strict
Path Boundary**, on by default, refuses the write. Files an agent writes by putting them in its
answer follow the same rules: one it may not write is not written, and the task notes why. Source
code that may not go into the Code Directory is kept in the task's folder instead, and the note
says so.

A coding, bug, test, DevOps or data science task uses your first **Development Folder** as its
Code Directory, in a new subfolder, unless you choose another or turn it off. Source files go
there; notes, reports and data files (`.md`, `.txt`, `.json`, `.csv`, `.pdf` and the like) stay in
the task's folder unless the agent says they belong with the code. Files a project needs to build,
such as `package.json` or `requirements.txt`, go with the code. When an agent lists or searches
files without naming a folder, it looks in both. See
[Where a task's code goes](/c5/using-c5/productivity#where-a-tasks-code-goes).

A write is judged by where it really lands. A file name in the task's folder that is a
shortcut (a symbolic link) pointing outside it, or a broken one, counts as a write outside
the task: it is refused, or asked about like any other such write, never saved through the
link into your home folder. The same holds for `save_attachment_to_file`, `attach_file`,
`render_svg` and `render_video`. A shortcut that stays inside the task's folder still works, unless
an ordinary-looking name leads to a file that runs as code, such as a git hook. The same goes for the
task's Code Directory. In another task's folder, or anywhere else in a Development Folder, a write
through any shortcut is refused. The agent is told where the shortcut leads; writing there directly
is judged like any other write.
What a shortcut to somewhere else points at is not put into the task's PDFs or shown to a reviewer
either (see [Getting files out](/c5/using-c5/library#getting-files-out)).

A note, document or deliverable an agent creates without naming a task
(`create_note`, `create_document`, `create_deliverable`) is attached to the task it is
working on, in a task run or a scheduled task alike. It can be linked only to a task,
project or note its person may change (see
[Who owns the work](/c5/security/permissions#who-owns-the-work)).

A missing file's **Regenerate** button, and regenerating all missing files, follow the
same rules. When the agent's permissions do not allow writing a file, C5 says so instead of
rewriting it, and regenerating never uses up an agent's limited-use permission. A source file
goes back to the Code Directory. Regenerating one file replaces what is there; regenerating all
missing files leaves alone a source file that differs from the step's output, because it may be
newer.

## Reading the web

Agents search with `web_search` (and `image_search` for pictures), read a page with
`read_url`, download a document with `fetch_web_file` and save a picture with
`fetch_web_image`. By default a model provider's own web search is not used: it is taken
out of every request, and models that do nothing but search are skipped.

**A page comes back as a summary.** The **Quarantined reader for web pages**, under **Web
Content** in **Settings › Guardrails**, is on by default, and only an administrator can turn
it off. While it is on, an agent that reads a page gets a summary written by a separate
model with no tools — not the page itself, its list of links or the address of its picture.
Each page costs one extra model call. The reader uses a cloud or local model you have set
up; an installation with only agent gateways can add C5's tool-free reader agent to
OpenClaw instead (see [OpenClaw and Hermes](/c5/configuration/agent-gateways#suggestions-on-the-openclaw-config-tab)),
and without either, agents get no text from a page. More in
[Guardrails](/c5/security/guardrails#the-quarantined-reader).

**A page's own text needs a person, every time.** An agent that asks for a page's raw
text or its list of links needs a person's approval for that one request. The prompt
offers only **Approve Once** and **Deny**, because no saved choice can answer it; declining
reads nothing, and the agent can read the page again for the summary. In chat you are
asked, and a task you started waits for your answer. Scheduled work never waits: asking
for the text gets the summary instead, and asking for the links is refused. Agents are
told to take article links from a web search.

**Documents work the same way.** `fetch_web_file` brings a PDF, a Word, Excel or PowerPoint
file, a CSV or a text or data file into the task. It is checked and opened safely, never
run. A PDF or Office file is kept only as its text (`report.pdf` is saved as
`report.pdf.txt`), and on a computer with no operating-system sandbox those kinds are
refused. The agent gets a summary, key facts and quotes from the reader, which is always
on for downloads. The document's own text needs a person's approval, as for a page;
scheduled work gets the summary, and the download is still saved to the task.

**An address the work was not shown is checked.** In tasks and schedules, an agent may
open a web address without a check only when the work was shown it: a person wrote it in
the task, a web or image search returned it, or a page the agent read linked to it or
pictured it — an address you wrote counts even when the agent opens several pages at once
at the start. Any other address — one the agent wrote itself, or one in a task an agent
wrote — is checked by the Guardian first, and refused if the Guardian blocks it or gives no
answer, or if **Guardian Vetting** is off. This covers reading pages, downloading
documents and saving pictures, and an extension's page-reading tool that is given its
address in any other way than a plain address. Chat is not checked this way until it has
read untrusted content (see [below](#after-untrusted-content)). Scheduled news and research
keep running without asking anyone.

## Reading documents

`read_file` reads a **PDF**, a **Word document (`.docx`)** or a **PowerPoint (`.pptx`)** as
its text, so an agent can work with a document in its task folder rather than seeing raw file
data. The text is extracted on this machine; nothing is sent anywhere. It works for files up
to 25 MB. A scanned PDF that is only pictures has no text to read, and the agent is told so. Put it
in a [QMD Data Folder](/c5/tools/memory-search#images-and-scans) to make its text searchable.
Spreadsheets (`.xlsx`) are not read this way.

**Very large files.** C5's file tools do not read or edit a file over 512 MB. The agent is told the
limit, and can take the part it needs out of the file with a command.

A file that was downloaded from the web is different, whatever its kind: `read_file` gives
the agent the same summary the download gave, not the file's text. C5 knows such a file by
its contents, so a copy, a renamed or moved file, or the same file read from another task
or from chat gets the summary too — or nothing at all, when the download is one this work
may not see (another workspace's, or another person's). A copy the agent has changed,
under a name of its own, is read as the agent's own file. The text still needs a person's
approval of a download that asks for it, and an agent can still work on the file with a
command.

## Commands and the network

`run_command` runs a command on this computer, inside an operating-system sandbox on
macOS and Linux:

- **It writes only in its task's folder** (and in the task's **Code Directory**, when it has one
  and the command runs inside it), plus a temporary folder of its own that is removed
  afterwards; `mktemp` and `npm install` keep working. Everything else on the computer is
  read-only to it — your shell start-up files and login items, other tasks' folders, C5's
  own data. A folder outside the task's folder that the command starts in is read-only too:
  in chat C5 asks first, naming the folder, and only that one command may write there if you
  approve; no saved **Always** answers that question, and a task run or schedule is not
  paused for it.
- **It cannot read secrets**: C5's settings file with your provider keys, its databases and
  device key, the agent gateways' sign-ins, and common stores of credentials such as your
  SSH keys, cloud and GitHub command-line sign-ins, keychains and browser profiles, and the
  token files of package registries and similar tools (Cargo, RubyGems, Composer, Maven,
  Terraform, Vault, PostgreSQL, hub, Poetry) — also where C5's environment has moved those
  tools' folders. Nor can it read the text copies C5 keeps of your PDF and Office files for
  [memory search](/c5/tools/memory-search#your-own-folders-qmd-data-folders).
  The tools' general settings stay readable, so builds keep their mirrors. See
  [Egress gateway](/c5/security/egress-gateway#run_command-is-confined-by-default) for the
  full list.
- **It says where it may write.** A command that fails because it tried to write somewhere
  it may not (on a Mac, the shared `/tmp`, for example) is told so, with the folders it may
  write in, so the agent tries again in the right place.
- **Here-documents on a Mac.** The shell first stores the text of a here-document
  (`cat > file <<EOF`) in the folder the command runs in. If that folder is read-only to the command,
  it fails with _cannot create temp file for here document_. C5 tells the agent what to do: go to the
  temporary folder first and use the whole path of the file, as in
  `cd "$TMPDIR" && cat > /whole/path/of/the/file <<'EOF'`. The file itself must be in a folder the
  command may write. You do not need to change a setting.
- **Build tools keep working.** Compilers and package tools (clang and swiftc, `go`, pip,
  npm, pnpm 11 or later, yarn, uv, bun, deno, cargo) keep their caches in the command's own
  temporary folder, so every command starts with an empty cache and a first build may take a
  little longer. A command with no network can still use the Go modules, and the pnpm or yarn
  Corepack fetched, that are already on this computer. See
  [Egress gateway](/c5/security/egress-gateway#run_command-is-confined-by-default).
- **Git cannot be turned against you.** In a folder that is not the task's own (your Code
  Directory, or a folder you approved), the git hooks and git settings stay read-only — its
  submodules' (on Linux, submodules inside submodules too), hooks the project keeps in its own
  files (husky's `.husky` folder, a `.githooks` folder), and those of every other project kept
  inside that folder — so a command cannot plant something your own `git` would run later.
  `git commit` and everyday git work still work there; updating submodules, creating git
  worktrees, and setting up or editing hooks from an agent's command do not, so do those
  yourself. On Linux, a command is refused when the folder is too large to check every
  project in it.
- **It never runs as root.** C5 refuses a command that uses `sudo`, `su` or another way to become
  an administrator, in the sandbox and outside it, before anybody is asked. No setting, approval or
  policy changes that. It holds for the command tools of extensions too, and for those of OpenClaw
  and Hermes Agent when they ask C5 before they run a command. The agent is told to do the step
  without root, or to ask you to run it yourself, in your own terminal. C5 reads the command, not the
  scripts it starts; in the sandbox, a `sudo` inside such a script fails too. A text that only
  mentions such a command, an install guide for example, can still be written to a file. If C5
  refuses a command that does so, ask the agent to write the file with its file tool instead.
- **Nothing runs a command for it.** On a Mac it cannot open apps, files or web addresses
  (`open`), change any app's preferences (`defaults write`) or control other apps with
  AppleScript; on Linux it cannot ask the desktop's message bus or your user's systemd to
  start a program. On every computer it cannot use a running terminal multiplexer or editor
  server (tmux, GNU screen, zellij, Emacs, Neovim, kitty, WezTerm), connect to the agent
  gateways on this computer, use a container engine such as Docker or Podman, or, on a Mac
  with **Remote Login** on, `ssh` into this same computer.
- **Its network goes through C5's [egress gateway](/c5/security/egress-gateway)**, which
  applies your network rules and records each connection. Web downloads over HTTPS
  (`git clone https://…`, `npm`, `pip`) still work, and so do services on this machine
  while Network Containment and offline are off. `ssh` and `git@host:` remotes to other
  machines are blocked; use an `https://` remote instead. An administrator can turn this
  part off in **Settings › Tools › Command network confinement**.

A command that fetches anything over the network, or reads a file that came from untrusted
work, makes its chat or run count as having read untrusted content, so the commands after
it get no network at all (see [below](#after-untrusted-content)). With command network
confinement turned off, or on a computer with no sandbox, C5 cannot tell what a command
fetched, so every command counts.

**A command needs a grant.** In a task run, a command runs without asking only on an
explicit grant: that agent's **Always Allow**, an **Always** for that exact command, or the
tool at **On**. A grant never covers code that was written or changed while the task was
running, however the command gets to it — a script run by name or without its extension
(`bash deploy`), a script in another folder the command moves into, a file written beside
the script it runs, code the task added to its dependencies (`node_modules`, a Python
virtual environment), a build or test tool (`make`, `npm test`, `pytest`) whose files the
task changed, a git hook, or an older script moved into place: C5 asks first. Reports and data files the task wrote do not count. An
approval covers the script as it was when you gave it; if the task changes it afterwards,
the command asks again. A **Send Request** schedule has nobody to ask, so a command there
that would run a script the request wrote or changed is skipped at once, with a
notification saying why; scripts that were there before it started run as granted.

**Without a sandbox** — Windows, Linux without a working bubblewrap, or the shell sandbox
switched off by an administrator — task runs, schedules and gateway calls never run a
command, whatever is granted. In chat every command asks, with a warning that it would run
unconfined, and one you approve counts as having read web content, so under the default
setting the chat runs no further commands until you start a fresh conversation.

## Pictures and video

Agents can make images and short videos on this machine, look at pictures, and fetch images
from the web:

- **`render_svg`** draws an image (PNG by default, or JPEG or WebP), from the agent's own
  drawing or from a ready-made card: `editorial_card` (a headline card), `stat_callout` (a
  big number), `quote_card` (a quotation) or `badge_banner` (a slim header banner, 1200×240
  unless asked otherwise, with an optional badge, a one-line title and subtitle, and the
  source and date).
- **`render_video`** makes a video from slides: an H.264 `.mp4`, 1920×1080 unless asked
  otherwise, with each slide's caption shown on it and, for a task, written beside it as a
  `.vtt` caption file. It uses **ffmpeg** on this machine, which C5 does not ship. C5 looks
  for it first at the **FFmpeg location** in **Settings › Tools**, then in `FFMPEG_PATH`,
  then on your `PATH`, then in `/opt/homebrew/bin`, `/usr/local/bin`, `/opt/local/bin` and
  `/usr/bin`. Set the location when ffmpeg is anywhere else, or when C5 starts at sign-in,
  which does not see your shell's `PATH` or an `FFMPEG_PATH` you exported. It must be the
  full path to a file named `ffmpeg`, and only an administrator can set it; a save with
  anything else is refused and says why. C5 notices a newly installed ffmpeg within a
  minute, without a restart, and one you removed the next time it looks: it then uses the
  next ffmpeg on the list, or reports none. Without it, the tool refuses and suggests
  `render_svg` instead, and a task that asks for a video is told when it is planned that
  ffmpeg was not found, so it delivers the frames and a storyboard rather than a video.
- **`analyze_image`** and **`analyze_video`** let an agent look at a picture or a video in
  the task. They can use only the task's own pictures and ones the person the agent works
  for may open in the Library, in the same workspace. A picture from the web — or made from
  one, such as a video rendered from a web picture — and any picture looked at by work that
  has read untrusted content, is shown only to a model with no tools of its own — a cloud or
  local model — never to an OpenClaw, Hermes Agent or PicoClaw agent. The same goes
  when C5 describes a Library picture that came from the web or was made from one — with the
  Library's **Analyze** button, or one you attach in chat or to a new task — even with a
  gateway agent selected in chat. With no such model set up for pictures, an agent's look is
  refused with a message saying why. A picture you analyse or attach gets a note of its type
  and size made on this computer without AI instead, or, with
  [**Summarise Untrusted Files Without AI**](/c5/configuration/settings#tools) off, its analysis is refused and the picture shows
  that it failed.
  A document's **AI Analysis** follows the same rule (see
  [Reading and querying your attachments](#reading-and-querying-your-attachments)).
  A task or schedule never sends a picture to Hermes Agent or PicoClaw to be described, even
  when one leads your chat list: it uses a model that can see images, or an OpenClaw agent.
  Without a model that can see, a request that the rule above does not refuse can be answered
  without the picture; if Hermes Agent and PicoClaw are all you have, it is refused with a
  message saying so. When the model at work cannot see, C5 picks a cloud model of another
  provider only when you have ticked
  it; see [Which models look at
  pictures](/c5/configuration/model-providers#which-models-look-at-pictures).
- **`fetch_web_image`** downloads one image from an address into the task, as an attachment
  with a readable file name and a line naming where it came from. Any agent may use it — a
  planner, reviewer or manager included — when its permissions allow. To find a page's main
  image, `read_url` reads the image the page itself names for sharing (its Open Graph,
  Twitter Card or Schema.org image) and can attach it, even while the reader keeps the
  image's address from the agent; with the reader on, C5 names the saved file itself (for
  example `web-image-1a2b3c4d.png`) unless the agent gives a name, never after the image's
  address or the page title. Reading a page asks nothing in a task run C5 started, but
  a `read_url` that attaches the image saves a file, so it is treated like
  `fetch_web_image`: it asks for approval unless a grant or its master switch covers
  `read_url`, and the guardian checks it. Both follow the address check in
  [Reading the web](#reading-the-web).

A result is kept with the task, up to 25 MB; a larger one is refused, as a video or an
image, by its kind. Each of these tools has a switch under **Master
Tool Authorizations** (see [Permissions](/c5/security/permissions#setting-the-level)).

## After untrusted content

Web pages, search results, results from an extension (MCP server), pictures from the web
and files downloaded from it were written by people you do not know, and some are written
to trick an agent. A picture of your screen can show such text too, so it counts as well. C5
calls that **untrusted content**, and it remembers which chats, task runs and scheduled runs have
read it. What such work writes, and any task it creates, counts as untrusted too, and so does reading such a file — or listing a folder that holds
one, since a file's name can carry instructions. A read that fails does not count. So does everything sent to a gateway agent, and so do work and
files from before C5 kept this record. Under the default setting, once work has read
untrusted content:

- **Broad approvals give way.** A tool at **On**, an agent's **Always Allow** and C5's
  automatic approvals no longer cover the riskier actions — a write outside the task's
  folder (its Code Directory included), moving a file, another task's notes or documents,
  changing a task, an extension that writes, paid image or video generation, or a tool C5
  does not know. A person is asked instead. Driving your screen asks too, and is refused
  outright in tasks and schedules: once such work has looked at the screen, it can do no more
  there (see [Computer use](/c5/tools/computer-use#staying-in-control)). An **Always** for that
  exact file, address or command
  still applies, except for a file that runs as code (a script, a build or package file, a
  git hook, a CI pipeline file, a Python start-up file), any hidden file or file in a
  hidden folder (an editor's settings, an SSH config), and after content was flagged as a
  likely injection. An **Always Deny** still refuses.
  Reading, the run's own deliverable and notes, and writing in the task's folder are
  unaffected, and an approval you give here does not use up a grant's remaining uses.
  `create_task` from work started without a task asks a person too, since it files an
  ordinary board task; work serving a task still files its sub-tasks held for a person.
- **Commands run checked and offline.** A command still runs on its grant, but only after
  the Guardian checks it, told what the work read. It gets no network at all, not even
  this computer's own services, and it may write only where any command may (see
  [Commands and the network](#commands-and-the-network)). Without a sandbox it is not run at all, even in chat.
- **Searches are checked and short.** The Guardian checks every search first. A search may
  be at most 256 characters — several sent at once count together — and one call may send
  about 1,000 characters in all; a longer one is refused and the agent searches again with
  fewer words. A secret in a search, a web address or an extension tool that reads is
  blocked whatever the data-loss setting. Personal data such as an email address in a
  search follows your data-loss setting as it would otherwise: by default it is masked in
  chat and blocked in tasks and schedules.
- **New addresses are checked.** An address the work was not shown is checked by the
  Guardian before it is opened. After content flagged as a likely injection it is not
  opened at all, and the agent is told to follow a link it was given.
- **With Guardian Vetting off**, chat asks you instead. Tasks and schedules do not open
  new addresses or run commands, but they can still search with C5's own web search: C5
  checks each search itself and skips one that carries a web address in any form (a plain site
  name such as `bbc.co.uk` is fine), a code-like string, an unusually long number,
  a secret, or personal data such as an email address or phone number, and the run is
  told to search again with a few plain words. Those searches go only to Brave or Keyless
  (DuckDuckGo), never to xAI, which hands a search to a model that can open pages; with
  xAI as your only search provider, search reports that it is unavailable. A search tool
  from an extension, such as a SearXNG or Brave MCP server, is skipped there.
- **If the Guardian cannot be reached**, scheduled work keeps searching the same way, and
  goes on doing the work inside its own task (saving its article, the images and files it
  found, its own deliverables and notes); commands, new addresses and anything outside the
  task are refused until the Guardian answers again. See
  [When the Guardian cannot be reached](/c5/security/guardrails#when-the-guardian-cannot-be-reached).
- **The approval prompt says why.** It opens with **Read untrusted content** (or **Read
  content a safety scan flagged**), naming the sites or kinds of source the work read, and
  says when the action would otherwise have run without asking. The waiting row in **Tool
  Activity** shows the same line.
- **Scheduled work does not wait.** An action that needs a person is skipped, the run
  finishes without it, and one notification per run offers **Allow for this run** and
  **Re-run step** (see [Schedules](/c5/using-c5/schedules)). News and research schedules
  complete with nothing skipped, given the agent's **Always** for saving web pictures and
  publishing its deliverable, and for commands in research.

In chat, **Start a fresh conversation** makes the agent forget what it read and start
clean, and an administrator can mark work trusted, with a reason. An administrator sets how
strict all this is on the **After untrusted content** card in **Settings › Extensions**:
**On (recommended)**, the default; **Strict**, which also asks before every command, every
search and every address the work was not given, so scheduled research and news may
produce less; **Observe only**, which blocks nothing and only records what **On** would
have done; or **Off**. Observe only and Off turn the protection off. The details are in
[Guardrails](/c5/security/guardrails#6-after-untrusted-content) and
[Permissions](/c5/security/permissions).

## Tools for gateway agents

Agents that run in an OpenClaw, Hermes Agent or PicoClaw gateway have tools of their own,
which run inside the gateway, where C5 cannot check each call. So everything sent to a
gateway agent counts as untrusted content from the start, and its Roster card shows
**Untrusted from dispatch** to say so.

**OpenClaw's own shell, web and other network tools are switched off** for every agent by
default — its command line, web search and page fetch, browser, GitHub, speech, image and
video generation, and MCP servers set up in OpenClaw, among others. C5 checks that
OpenClaw accepted the change, and it will not send work to an agent that still has one.
OpenClaw's own file tools reach only the agent's own workspace. Only an administrator can
turn this off, and routing the gateway through the egress gateway is not a substitute; see
[Native network tools](/c5/configuration/agent-gateways#native-network-tools).

**C5 adds its own tools** to an OpenClaw agent's instead: that is **Supplement Gateway with
C5 Tools** in **Settings › Tools**, on by default, for models that can call tools; only an
administrator can change it. C5 offers its file, command, web search, page reader, picture
and video tools even where the agent has a look-alike of its own, and runs those tool calls
itself, with its usual permission checks, Guardian, data-loss checks and records.

**PicoClaw gets no work while tools are off**, for all agents, for one agent or for a task, because
C5 cannot tell it to leave its own tools alone. See
[PicoClaw and Tool Use](/c5/configuration/agent-gateways#picoclaw-and-tool-use).

**Hermes Agent and PicoClaw** run shell and web tools that C5 can neither turn off nor
check, so by default C5 uses them for chat only, never for task steps or schedules (see
[OpenClaw and Hermes](/c5/configuration/agent-gateways#hermes-agent-and-picoclaw-are-used-for-chat-only)). C5
does not add its tools to them directly; an administrator can offer them through C5's
local MCP server (see
[Egress gateway](/c5/security/egress-gateway#c5s-tools-for-hermes-agent-and-picoclaw)).
Nobody can answer an approval there, so a call that needs one is refused at once, with a
notification saying what to grant.

## Adding more tools

Three ways:

- **Integrations** connect C5 to services you already use. See
  [Integrations](/c5/tools/integrations).
- **MCP servers** are a standard way to add new abilities. A new one is installed paused,
  and only an administrator can turn it on. See [MCP servers](/c5/tools/mcp-servers).
- **Databases** let agents read, and where you allow it change, the data in a database you connect.
  See [Connecting a database](/c5/tools/databases).

## Seeing which tools get used

The **Tools** view in [Analytics](/c5/using-c5/analytics) shows which tools your agents
reach for most, and which ones fail. A tool that fails often is usually misconfigured
rather than broken.

## Where to go next

- [Permissions](/c5/security/permissions) — set the rules.
- [Guardrails](/c5/security/guardrails) — web content, the data-loss checks and what changes after untrusted content.
- [MCP servers](/c5/tools/mcp-servers) — add new abilities.
- [Connecting a database](/c5/tools/databases) — let agents look things up in your own data.
- [Computer use](/c5/tools/computer-use) — let an agent drive your screen.
- [Agent-S](/c5/tools/agent-s) — plan longer jobs on your screen with two models of your choice.
