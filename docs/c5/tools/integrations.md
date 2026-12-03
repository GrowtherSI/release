---
title: Integrations
description: Connect C5 to the services and programs you already use.
order: 4
---

# Integrations

An **integration** connects C5 to something you already use, so your agents can work
with it directly.

## Which services can I connect?

The current list is in the app — it is the accurate answer, and it grows between
releases, which is why this page does not try to repeat it. It is spread over three tabs:

- **Settings › Integrations** — the model providers and agent gateways (OpenClaw, Hermes
  Agent, PicoClaw) your agents run on, and GitHub for backups. See
  [Model providers](/c5/configuration/model-providers). By default, Hermes Agent and
  PicoClaw are given chat only: task steps and C5's own background work go to the next
  coordinator in your list (see
  [OpenClaw and Hermes](/c5/configuration/agent-gateways#hermes-agent-and-picoclaw-are-used-for-chat-only)).
- **Settings › Communications** — chat platforms such as Slack, Discord, Teams and Telegram.
- **Settings › Extensions** — everything else, as [MCP servers](/c5/tools/mcp-servers), an
  open standard for adding abilities. Many services already have one.

## Setting one up

Only an administrator can connect a service, change one or remove one. Chat platforms,
extensions, and turning a provider or gateway on or off also need C5 on the computer that
runs it: a phone or tablet paired through [Remote Control](/c5/remote-control/overview) is
refused, even when it is signed in as an administrator.

1. Go to **Settings**.
2. Open the tab that holds the service (above).
3. Pick the service you want.
4. Follow the steps to connect it.
5. Click **Save** (on **Communications**, **Save Platform**; on **Extensions**, **Install
   Server** or **Install Custom Server**).

On **Extensions**, installing an MCP server is not the last step. C5 saves it **paused** and
does not start it until an administrator turns it on with the switch on its row. Adding a
server and letting it run are two separate decisions; see
[Adding one](/c5/tools/mcp-servers#adding-one).

Most services connect by pasting in a key, or by signing in and approving access.

## Choosing what it can do

Every integration lets you pick how much access to give. Give the least that gets the
job done.

If an agent only needs to read your calendar, do not also let it delete events. You can
always add more later. Each tool an extension offers has its own switch under **Master Tool
Authorizations** on the **Extensions** tab, and only an administrator can change those (see
[Turning individual abilities on and off](/c5/tools/mcp-servers#turning-individual-abilities-on-and-off)).

Whatever an extension sends back counts as untrusted content, because someone outside
could have written it. So does work handed to an agent gateway, which can read the web with
tools C5 cannot check (see
[Work sent to a gateway counts as untrusted](/c5/configuration/agent-gateways#work-sent-to-a-gateway-counts-as-untrusted)).
Under the default setting, work that has read it no longer does the riskier things on a
blanket approval. A person is asked instead, and scheduled work skips them and carries on (see
[After untrusted content](/c5/tools/what-tools-do#after-untrusted-content)).

> **Tip**
> Where a service supports it, make a separate key just for C5. If you ever want to cut
> access, you can turn off that one key without disturbing anything else.

## Checking the connection

Each provider and gateway on **Settings › Integrations** shows whether C5 can reach it:
**Online** or **Offline**, or **Key rejected** or **No key** when the problem is C5's key for
it. C5 tests the connection when you save, so you find out immediately rather than when a
task fails at midnight.

An extension is not started or tested when it is added. Its row on **Settings ›
Extensions** shows **DISABLED** until an administrator turns it on. C5 then starts it, and
the row shows **CONNECTED**, or **OFFLINE** with the reason when C5 knows it (see
[Checking it worked](/c5/tools/mcp-servers#checking-it-worked)).

## Keys and secrets

Keys you paste in are stored encrypted on your own computer. They are never sent
anywhere except to the service they belong to.

An administrator can replace or remove a key at any time. Removing it stops all access
right away.

See [Local encryption](/c5/security/encryption) for how storage works.

## When something stops working

Integrations usually break for boring reasons:

- **The key expired.** Make a new one and paste it in.
- **A password changed.** Reconnect.
- **Access was revoked** on the other service's side.
- **The service is down.** Check its status page.

Open the service's tab in **Settings** and reconnect, or ask an administrator to. A provider
or gateway is tested as you save; an extension's row shows whether it connected, and why
not when C5 knows.

## Removing an integration

Open its tab in **Settings**, find it, and turn it off or remove it. Only an administrator
can do either. Access stops immediately, and work that already used it stays in your
Library. An extension that is switched off stays paused until an administrator turns it on
again.

## Where to go next

- [MCP servers](/c5/tools/mcp-servers) — add abilities beyond the built-in list.
- [Permissions](/c5/security/permissions) — control what agents may do with a connection.
