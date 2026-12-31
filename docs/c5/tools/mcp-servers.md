---
title: MCP servers
description: Add new abilities to your agents using a shared open standard.
order: 2
---

# MCP servers

**MCP** stands for Model Context Protocol. It is an open standard for giving SI agents
new abilities.

Because it is a standard, tools built for it work with C5 without anyone writing special
code for each one. If someone publishes an MCP server for a service, your agents can use
it.

## What an MCP server gives you

Each server adds a set of abilities. There are servers for things like:

- Using a specific company's service
- Reading a certain kind of file
- Talking to an internal system your team runs

For a database you do not need a server: C5 connects to PostgreSQL, MySQL, MariaDB, SQL Server and
SQLite by itself. See [Connecting a database](/c5/tools/databases).

## Adding one

Only an administrator, using C5 on the machine itself, can add an extension, turn one on or
off, choose its sandbox, or remove one. For anyone else the on/off switch and the sandbox
menu are held back (pointing at one says why), and nothing can be added or removed (see
[Settings only an administrator can change](/c5/security/permissions#settings-only-an-administrator-can-change)).

1. Go to **Settings**.
2. Open the **Extensions** tab.
3. Select **Add Extension**. The **Install MCP Server** card opens.
4. Under **Curated Marketplace**, pick one from the list, fill in what it asks for, and select
   **Install Server**. For a server that is not on the list, use
   [**Custom Config**](#a-server-that-is-not-on-the-list).

C5 saves the new extension **paused**: it is not started, and its row says _Paused. A new
extension does not start until an administrator turns it on._ Adding a server and letting it
run are two separate decisions. When an administrator turns it on with its switch, C5 starts
it and lists the abilities it offers, and you then choose which ones your agents may use
(below). If you want it to run in the operating system's sandbox, choose that before turning
it on (see [Running an extension in the OS sandbox](#running-an-extension-in-the-os-sandbox)).

### What is on the list

| Name | What it does | What it asks for |
| --- | --- | --- |
| **GitHub API** | Reads and acts on GitHub repositories, issues and pull requests | `GITHUB_PERSONAL_ACCESS_TOKEN` |
| **Puppeteer Web Scraper** | Opens web pages in a browser of its own | Nothing |
| **Knowledge Graph Memory** | Keeps notes as a graph | Nothing |
| **Slack Integration** | Reads channels and posts messages in Slack | `SLACK_BOT_TOKEN`, `SLACK_TEAM_ID` |
| **Google Maps API** | Finds places and directions | `GOOGLE_MAPS_API_KEY` |

One you have already installed is not on the list. Remove it, and it comes back. The list also
holds the [search services](#adding-a-search-service) you have not added yet.

The group **Databases** at the end of the list is different: C5 connects to those by itself, and you
can add as many as you like. See [Connecting a database](/c5/tools/databases).

**Slack Integration** lets agents read and post in Slack. It does not let people talk to an agent
from Slack; a bot on **Settings › Communications** does that (see
[Connect Slack](/c5/tools/integrations#connect-slack)).

**Keys you have already stored.** The key boxes start empty. If C5 has a key for one, the box says
_Stored:_ with the first four characters of the key. Leave the box empty to keep that key, or type a
new one to replace it. C5 also tries a stored GitHub, Slack or Google Maps key and says whether it
works.

### A server that is not on the list

Choose **Custom Config** and fill in:

- **Server Name**: any name you like.
- **Command**: the program that starts it, such as `npx`, `python` or `docker`.
- **Arguments**: separated by spaces. If one contains a space, write them all as a list, such as
  `["-y", "my server"]`.
- **Environment Variables**: the names and values the server needs, such as its key. Leave a value
  empty to use the one already stored in `~/.growther/config/c5.yaml` under that name.

Then select **Install Custom Server**.

### Adding a search service

Agents search the web with the services in the **Web Search** panel. The panel appears once you
have added one; until then C5's own web search does not work. C5 knows three:

| Name | Key |
| --- | --- |
| **Keyless (DuckDuckGo)** | None. Lower quality, limited, and sometimes unavailable |
| **Brave Search** | `BRAVE_API_KEY` |
| **xAI Grok Web Search** | `XAI_API_KEY` |

**DuckDuckGo:** select **Add Extension**, pick **Keyless (DuckDuckGo)** and select **Add**.

**Brave or xAI:**

1. Open `~/.growther/config/c5.yaml` in a text editor and add your key on a line of its own, for
   example `BRAVE_API_KEY: "your key"`. Save the file. The key is not entered in C5.
2. Select **Add Extension**, pick the service and select **Check and add**. C5 need not restart.

In the panel, C5 tries the services from top to bottom until one gives results. The arrows change
the order. The switch turns a service off without removing it; with all of them off, web search
does not work. To remove DuckDuckGo, use its delete button. To remove Brave or xAI, take
its key out of `c5.yaml`. These changes act at once.

### Installing again, and where keys are kept

Every install adds a separate extension, paused, even when you already have one running the
same server. The one you had is not replaced: it keeps running, or stays paused, as it was.
To change an extension's command, arguments or keys, remove it and add it again; the new one
waits for an administrator like any other.

The keys and settings a server needs are kept in C5's configuration file, `c5.yaml`. A server
cannot use that to change how C5 itself is run: C5 refuses any key that would change its
network settings (the proxy, certificate authorities, the platform address) or who may sign
in (the identity provider, which group becomes an administrator, whether single sign-on is
required, the SCIM token).

### When a server starts without its key

C5 gives a stored GitHub, Slack, Brave or Google Maps key only to that service's own extension from
the list, or to an extension that names the key. Another program for the same service, for example
one that runs in Docker, starts without it. Administrators then get the notification _"…" starts
without a stored key_. If the extension needs the key:

1. In **Settings › Extensions**, add the extension again under **Custom Config**, with the same
   command and arguments.
2. Under **Environment Variables**, add the name from the notification, such as
   `GITHUB_PERSONAL_ACCESS_TOKEN`, and leave its value empty. C5 uses the key it has stored.
3. Switch the new extension on, and delete the old one.

If it does not need the key, dismiss the notification. C5 does not repeat it for the same extension
and the same keys.

## Checking it worked

Each extension's row under **Settings › Extensions** shows its state:

- **CONNECTED** — working, and its tools are available.
- **OFFLINE** — switched on, but not connected. When C5 knows why, the reason is shown
  beside it.
- **DISABLED** — paused, so it is not started. A new extension waiting for an administrator
  shows this, and so does one switched off with its toggle.

A paused extension stays stopped until an administrator turns it on. Restarting C5 does not
start it, and nor does C5's automatic reconnection. Turning on **System Control** in
**Settings › Tools** starts only System Control's own server, never an
extension that is waiting for an administrator. C5's built-in extensions (marked **BUILT IN**)
and System Control's server (marked **MANAGED BY SYSTEM CONTROL**) come switched on, and
System Control decides when its own server runs (see [Computer use](/c5/tools/computer-use)).

If an extension is offline, the usual causes are a wrong command, a missing key, the server
needing something installed first, or a sandbox this computer cannot provide (below). For a
database, see [When it does not connect or answer](/c5/tools/databases#when-it-does-not-connect-or-answer).

If a row says _This extension is no longer offered, so C5 does not start it. You can remove it._,
delete it with its delete button. It cannot be switched on or installed again.

### An extension stays OFFLINE

An extension also shows **OFFLINE** while it is starting. C5 waits up to 60 seconds for one whose
command is `npx`, which may have to download it first, and up to 30 seconds for most others. If it
has not answered by then, C5 stops it and tries again by itself: about a minute later, then with
longer and longer pauses of up to ten minutes. After C5 restarts, a slow extension can therefore
become available a little later than the others.

To find the cause:

1. If the row says that the command _was not found on PATH_, that program is missing on this
   computer. Install it (`npx` comes with Node.js), then restart C5. C5 does not try again by itself
   in this case.
2. Otherwise, open `logs/errors.log` in your C5 folder (`~/.growther` unless you moved it) and look
   for the newest lines with `"source":"mcp"`. The part named `stderr`, when there is one, is the end
   of what the extension printed, for example that it did not accept its key. C5 writes `***` in place
   of the keys and passwords it recognizes there.
3. When the cause is gone, switch the extension off and on again. C5 then tries at once.

**With `npx`, you can name an exact version**, such as `-y some-server@1.2.3` under **Arguments**. C5
then first uses the copy already on this computer, which starts quickly, even while npm cannot be
reached. Without a version, npm looks for the newest one at every start: you get updates, but a start
takes longer and can fail while npm cannot be reached.

## Memory search is built in

**QMD**, C5's own [memory search](/c5/tools/memory-search), is on the tab as **BUILT IN**. It cannot
be turned off or removed. Beside **MEMORY SOURCES** is a switch for each agent gateway you use. While
one is on, as each is at first, C5 also searches that gateway's memory files. Off takes them out of
the search at once.

## Turning individual abilities on and off

A server might offer ten abilities when you only want two. Each ability is a tool with its
own switch under **Master Tool Authorizations**, on the same **Extensions** tab. Its tools
appear there once the extension has connected, and stay listed, marked **offline — last
known**, if it later goes offline. Set a tool to **Disabled** to block it for every agent, or
to **Prompt** to be asked every time it is used, then press **Save**. Only an administrator can
change these switches. On a narrow screen, such as a phone, each tool's four-position switch
(**Disabled**, **Off**, **Prompt**, **On**) sits on its own line under the tool's name and
description. You can also answer **Always Deny** when an agent asks for one you never want it to
use. Such answers are listed under **Per-Agent Tool Authorizations**, where **Remove Rule** takes
one back. See [Permissions](/c5/security/permissions#setting-the-level).

Start with less. Turn on more when you find you need it.

## Running an extension in the OS sandbox

> **Warning**
> An MCP server is a program running on your computer. Unless it runs in the sandbox, it has
> the same access to your files and the network as your own account. Only add servers from
> sources you trust, the same way you would with any software.

An administrator can choose, for each extension, to run it inside the operating system's
sandbox, the same one that confines the commands agents run (see
[Egress gateway](/c5/security/egress-gateway#run_command-is-confined-by-default)). Use the
**OS sandbox** menu on the extension's row:

| Choice | What it does |
| --- | --- |
| **Not sandboxed** | The default. The extension runs with your account's access, as described above. |
| **Sandboxed** | It cannot read C5's settings, secrets or databases, the agent gateways' sign-ins, or your saved credentials (SSH keys, cloud logins, keychains, browser profiles). It can write only in a folder of its own. It cannot use Docker, Podman or another container engine, reach the agent gateways on this computer (OpenClaw, Hermes Agent, PicoClaw), or, on a Mac with **Remote Login** on, `ssh` into this computer. Its network stays open, so a search or service extension keeps working. |
| **Sandboxed, offline** | As **Sandboxed**, and no network at all. |

A sandboxed extension's folder is inside `mcp-sandbox` in your C5 folder (`~/.growther`
unless you moved it), one folder per extension. The extension starts in that folder and
keeps its temporary files and download caches there, so one that keeps its own database or
settings file where it starts works sandboxed. It still gets the keys it was given when it
was added.

The sandbox is opt-in because many extensions need more than it allows. One that writes
settings elsewhere in your home folder, saves files outside its own folder, or reads one of
the places listed above will not work sandboxed. If an extension stops connecting once it is
sandboxed, that is the likely reason.

On Linux, a sandboxed extension cannot see or reach C5's own running program. Because the
Linux sandbox cannot close single ports with the network open, an extension set to
**Sandboxed** is not started while one of the agent gateways is installed or running, or on
a computer whose desktop message bus is of the older kind (started by `dbus-launch`); choose
**Sandboxed, offline** there. An extension that needs a container engine must run **Not
sandboxed**.

On a computer that cannot sandbox it (Windows, Linux without a working bubblewrap, or with
the **Shell sandbox** setting switched off), an extension set to **Sandboxed** or
**Sandboxed, offline** is not started at all, rather than run unprotected, and its row
shows **OFFLINE**.

A change here takes effect at once, without **Save**. A running extension, or one that is
still starting, is stopped and started again with the new choice. A paused one keeps the
choice for when it is turned on. The menu is not offered for C5's built-in extensions, System
Control's, or a [database connection](/c5/tools/databases).

## Permissions still apply

Adding a server does not bypass your rules. Anything an MCP tool does still goes through
the same permission checks as everything else, and still gets recorded. See
[Permissions](/c5/security/permissions).

**An extension's tool runs no command as root.** When a call holds a command line, a script or
something to type into a terminal, C5 checks it for `sudo`, `su` and the like and refuses it before
you are asked, even if the tool is set to **Always** or **On** and with **Guardian Vetting** off.
Files, messages, issues and database queries that only mention `sudo` are not affected. C5
recognises a command by the usual names of a call's fields, such as `command`, `cmd` or `script`. It
sees what the agent sends to the extension, not what the extension then does by itself, so add only
extensions you trust.

Whatever an extension returns, memory search included, counts as untrusted content:
someone outside could have written it. Once a chat or run has read untrusted content, and
**After untrusted content** is at its default, **On**:

- An extension tool that C5 cannot tell is read-only no longer runs on a blanket approval
  (the tool at **On**, an agent's **Always Allow**, C5's automatic approvals). A person is
  asked instead, and scheduled work skips it and carries on.
- An extension tool that only reads keeps its approval, but a secret in what the agent sends
  it is blocked, whatever the data-loss setting.
- A web search or page-reading tool C5 recognises in an extension (a Brave or SearXNG MCP
  server's, for example) is treated like C5's own: the Guardian checks each search, and each
  address the work was not given, before it goes out.
- With **Guardian Vetting** switched off, tasks and schedules skip a search tool from an
  extension (a SearXNG or Brave MCP server, for example), because whoever runs that server
  would see every search. C5's own web search still runs there, with C5's own check of each
  search, and in chat you are asked instead.

See [After untrusted content](/c5/tools/what-tools-do#after-untrusted-content) and
[When Guardian Vetting is off](/c5/security/guardrails#when-guardian-vetting-is-off).

## Removing one

Open **Settings › Extensions**, find the server, select its delete button and confirm. Its
abilities disappear right away. Work that already finished is unaffected. To stop using a
server for a while without removing it, switch its toggle off instead; it then stays paused
until an administrator turns it on again. Only an administrator can do either.

The keys you entered when you installed it are removed from `c5.yaml` too, unless another extension
or C5 itself uses them. A key that was there before, for which you left the box empty, stays.

Deleting a [database connection](/c5/tools/databases#change-pause-or-delete-one) removes its password
too. Your database is not touched.

C5's own System Control server cannot be removed for good: C5 adds it again at its next start. Turn
**System Control** off in **Settings › Tools** instead. A server you added yourself stays removed.

## Where to go next

- [What tools do](/c5/tools/what-tools-do) — the basics.
- [Connecting a database](/c5/tools/databases) — let agents look things up in your own data.
- [Integrations](/c5/tools/integrations) — connecting services you already use.
- [Permissions](/c5/security/permissions) — who may change what, and when agents ask.
