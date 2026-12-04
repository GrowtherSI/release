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

- Working with a particular database
- Using a specific company's service
- Reading a certain kind of file
- Talking to an internal system your team runs

## Adding one

Only an administrator, using C5 on the machine itself, can add an extension, turn one on or
off, choose its sandbox, or remove one. For anyone else the on/off switch and the sandbox
menu are held back (pointing at one says why), and an install or removal is refused (see
[Settings only an administrator can change](/c5/security/permissions#settings-only-an-administrator-can-change)).

1. Go to **Settings**.
2. Open the **Extensions** tab.
3. Select **Add Extension**. The **Install MCP Server** card opens.
4. Pick a server from **Curated Marketplace**, fill in any keys it asks for, and select
   **Install Server**. Or choose **Custom Config** and fill in **Server Name**, **Command**
   (such as `npx`, `python` or `docker`), **Arguments** and any **Environment Variables**,
   then select **Install Custom Server**.

C5 saves the new extension **paused**: it is not started, and its row says _Paused. A new
extension does not start until an administrator turns it on._ Adding a server and letting it
run are two separate decisions. When an administrator turns it on with its switch, C5 starts
it and lists the abilities it offers, and you then choose which ones your agents may use
(below). If you want it to run in the operating system's sandbox, choose that before turning
it on (see [Running an extension in the OS sandbox](#running-an-extension-in-the-os-sandbox)).

**Brave Search** from **Curated Marketplace** is the exception: it is listed in the
**Web Search** panel instead of as a row of its own, and the switch there turns C5's own
Brave search on or off, using the key you entered. The extension itself stays paused.

Every install adds a separate extension, paused, even when you already have one running the
same server. The one you had is not replaced: it keeps running, or stays paused, as it was.
To change an extension's command, arguments or keys, remove it and add it again; the new one
waits for an administrator like any other.

The keys and settings a server needs are kept in C5's configuration file, `c5.yaml`, and
removed with the server unless another extension, or C5 itself, still uses them. A server
cannot use that to change how C5 itself is run: C5 refuses any key that would change its
network settings (the proxy, certificate authorities, the platform address) or who may sign
in (the identity provider, which group becomes an administrator, whether single sign-on is
required, the SCIM token). Removing a server never removes your own values for those keys.

## Checking it worked

Each extension's row under **Settings › Extensions** shows its state:

- **CONNECTED** — working, and its tools are available.
- **OFFLINE** — switched on, but not connected. When C5 knows why, the reason is shown
  beside it.
- **DISABLED** — paused, so it is not started. A new extension waiting for an administrator
  shows this, and so does one switched off with its toggle.

A paused extension stays stopped until an administrator turns it on. Restarting C5 does not
start it, and nor does C5's automatic reconnection. Turning on **System Control** in
**Settings › Tools** starts only System Control's own servers that are switched on, never an
extension that is waiting for an administrator. C5's built-in extensions (marked **BUILT IN**)
and System Control's servers (marked **MANAGED BY SYSTEM CONTROL**) come switched on, and
System Control decides when its own servers run (see [Computer use](/c5/tools/computer-use)).

If an extension is offline, the usual causes are a wrong command, a missing key, the server
needing something installed first, or a sandbox this computer cannot provide (below).

## Turning individual abilities on and off

A server might offer ten abilities when you only want two. Each ability is a tool with its
own switch under **Master Tool Authorizations**, on the same **Extensions** tab. Its tools
appear there once the extension has connected, and stay listed, marked **offline — last
known**, if it later goes offline. Set a tool to **Disabled** to block it for every agent, or
to **Prompt** to be asked every time it is used. Only an administrator can change these
switches. On a narrow screen, such as a phone, each tool's four-position switch (**Disabled**,
**Off**, **Prompt**, **On**) sits on its own line under the tool's name and description. You can also answer **Always Deny** when an agent asks for one you never want it
to use. See [Permissions](/c5/security/permissions#setting-the-level).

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
choice for when it is turned on. The menu is not offered for C5's built-in extensions or
System Control's.

## Permissions still apply

Adding a server does not bypass your rules. Anything an MCP tool does still goes through
the same permission checks as everything else, and still gets recorded. See
[Permissions](/c5/security/permissions).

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

## Where to go next

- [What tools do](/c5/tools/what-tools-do) — the basics.
- [Integrations](/c5/tools/integrations) — connecting services you already use.
- [Permissions](/c5/security/permissions) — who may change what, and when agents ask.
