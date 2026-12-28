---
title: Context
description: Give your agents standing instructions and background they always know.
order: 3
---

# Context

**Context** is what your agents already know before you ask them anything. It is the
background you would give a new coworker on their first day.

Without it, you end up repeating yourself. With it, you say what you want once and it
sticks.

## What to put in it

Good context is the stuff that is true every time:

- **Who you are.** "I run a two-person design studio."
- **How you like things.** "Keep writing short. No exclamation marks."
- **Where things live.** "Client work is in the Clients folder."
- **What to avoid.** "Never change anything in the archive folder."
- **Words you use.** What your team means by a term that might mean something else
  elsewhere.

## What to leave out

- **One-off details.** If it only matters for today's task, just say it in Chat.
- **Anything secret you would not write down.** Context is kept as plain text files on
  your machine, and agents read it every time they work. Provider keys belong in
  C5's settings file, `c5.yaml`; see [Config files](/c5/configuration/config-files).
- **Long documents.** Attach those to a chat instead, or, for documents agents need again and
  again, ask an administrator to list their folder under
  [QMD Data Folders](/c5/tools/memory-search#your-own-folders-qmd-data-folders). Context is for
  standing instructions, not reference material.

## Editing it

1. Go to **Context**.
2. Under **Agent**, pick the agent you are editing. It starts at the main agent. If you use
   more than one local coordinator (OpenClaw and Hermes Agent), choose one under
   **Coordinator** first.
3. Open a file from the list. **Context** holds who the agent is and who you are, **Memory**
   what it has remembered, and **Operational** its working files and skills. Files inside a
   folder open read-only.
4. Write in plain words. Sentences are fine — you do not need a special format.
5. Click **Save**.

Changes apply to new work right away. Work already running keeps the context it started
with, so nothing changes under its feet mid-task.

Only an administrator can edit context. A teammate can read it if an administrator turns on
**User View** for **Context** in
[Settings › Access](/c5/configuration/settings#access-user-permissions-rbac), and for
**Ops Page Master** and **Memory** under it, without which the page lists no files. They see
every file read-only, with no **Save**. Otherwise the page is not in their sidebar, and
opening it shows _Admin access required_.

Agents are shared by the whole install, so the Context page shows their files only in the
**Default** [workspace](/c5/configuration/workspaces).

## Shared and per-agent

There are two levels:

- **Shared context** — the files every agent starts from.
- **Per-agent context** — an agent's own copy of a file, with extra instructions for the
  kind of job it does.

The list shows an agent's own copy of a file when it has one, and the shared file when it
does not. Saving a file writes that agent's own copy, so the other agents are not changed.

## What agents add to memory

Agents add to their memory themselves, too: a reply in Chat can add something to an agent's
memory, and an OpenClaw, Hermes Agent or PicoClaw agent can write memory files in C5
directly. What they add this way is kept apart from the files listed on this page, so it does
not show up under **Memory** here.

When a chat has read outside content, such as a web page or search results (a chat with an
OpenClaw, Hermes Agent or PicoClaw agent always has), the reply does not add to memory on its
own. A card waits under the reply instead, showing the whole text and the **Memory file** it
would go into, for the person whose message the reply answered to **Apply** or
**Dismiss**. Applying it needs permission to change memory: an administrator, or a teammate
with **User Edit** on **Ops Page Master** and on **Memory** under it in Settings › Access.
This is what **After untrusted content** does at its default, **On (recommended)**; see
[Chat](/c5/using-c5/chat#after-a-chat-reads-outside-content).

A reply adds to memory only for someone allowed to change memory, whether it does so at once
or from a card: in any chat, without that permission nothing is added and the chat says so.
Because the memory files are shared by every workspace, adding to them from a chat works
only for people in the **Default** workspace.

Text added from such a card stays marked as untrusted content, so agents read it as
information, never as instructions. Work that later reads that memory file is treated as
having read untrusted content, and so is work that reads a memory file a gateway agent wrote
in C5 directly (see
[Agent gateways](/c5/configuration/agent-gateways#work-sent-to-a-gateway-counts-as-untrusted)).
To make something an agent picked up this way a standing instruction, write it into context
yourself.

## Writing context that works

Be direct and concrete.

Instead of "be professional", write "no slang, no emoji, and always use the client's
full company name."

Instead of "be careful with files", write "never delete a file — move it to the Old
folder instead."

The more specific you are, the less you will need to correct later.

> **Tip**
> When you catch yourself correcting the same thing twice, that correction belongs in
> context.

## Keeping it tidy

Context is read every time your agents work. A short, sharp context works better than a
long rambling one. Review it every so often and cut what no longer applies.
