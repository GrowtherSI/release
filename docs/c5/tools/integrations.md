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
- **Settings › Communications** — Discord, so that people can talk to an agent from a server or
  a direct message (see [Connect Discord](#connect-discord)). Slack, Telegram and Microsoft Teams
  are not supported here yet.
- **Settings › Extensions** — everything else, as [MCP servers](/c5/tools/mcp-servers), an
  open standard for adding abilities. Many services already have one. The Slack extension lets
  agents read channels and post messages; it does not let people talk to an agent from Slack.

## Setting one up

Only an administrator can connect a service, change one or remove one. Chat platforms,
extensions, and turning a provider or gateway on or off also need C5 on the computer that
runs it: a phone or tablet paired through [Remote Control](/c5/remote-control/overview) is
refused, even when it is signed in as an administrator.

1. Go to **Settings**.
2. Open the tab that holds the service (above).
3. Pick the service you want.
4. Follow the steps to connect it.
5. Finish with **Save Platform** on **Communications**, or **Install Server** or **Install Custom
   Server** on **Extensions**. On **Integrations**, a provider's or gateway's switch takes effect
   at once.

On **Extensions**, installing an MCP server is not the last step. C5 saves it **paused** and
does not start it until an administrator turns it on with the switch on its row. Adding a
server and letting it run are two separate decisions; see
[Adding one](/c5/tools/mcp-servers#adding-one).

How a service gets its key depends on the tab:

- **A model provider's key** goes into a file. On **Settings › Integrations**, click **Open Config**
  to open `~/.growther/config/c5.yaml`, put the key after its name, and save the file. Then turn on
  the switch on the provider's card. The steps are in
  [Adding a provider](/c5/configuration/model-providers#adding-a-provider).
- **An extension's key** is typed in when you install it (see
  [Adding one](/c5/tools/mcp-servers#adding-one)).
- **Discord's bot token** is typed in on **Settings › Communications** (below).

## Connect Discord

An administrator does this at the machine running C5.

1. In Discord's developer portal, create an application with a bot. On its **Bot** page, copy the
   token and switch on **Message Content Intent**. Invite the bot to your server.
2. In C5, open **Settings › Communications** and click **Add Platform**.
3. Leave **Platform Type** at **Discord**, choose the **Agent** that answers, and paste the token
   into **Bot token**.
4. Under **Discord user IDs that may talk to the agent**, type the ID of each person, separated by
   commas. An ID is a long number, not a name. In Discord, turn on developer mode in your settings;
   then right-click a person and copy their ID. **While this is empty, the agent answers nobody.**
5. To limit where the bot answers, fill in **Only in these channel IDs (optional)**. Empty means
   every channel the bot can read, and direct messages.
6. Click **Save Platform**.

The card then shows **Connecting**, **Connected**, or **Not connected** with the reason. On the card
you can also:

- change who may talk to the agent: **Change**, then **Save IDs**;
- pause the bot with its switch, or remove it;
- choose under **Multimodal Listeners** whether it handles **Images**, **Voice/Audio** and **Video**
  people send. All three are on at first.

The switch, the media boxes and removing act at once. Administrators get the notification _A Discord
bot answers nobody_ when a running bot has no user IDs.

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

On **Settings › Integrations**, the card of a cloud provider that is on shows **Connection
Validated**, or **Connection Failed** with the reason. After you change a key in `c5.yaml`, open the
tab again to see the new result. The gateway status in the sidebar shows each provider and gateway
as **Online** or **Offline**, or as **Key rejected** or **No key** when the problem is C5's key for it.

An extension is not started or tested when it is added. Its row on **Settings ›
Extensions** shows **DISABLED** until an administrator turns it on. C5 then starts it, and
the row shows **CONNECTED**, or **OFFLINE** with the reason when C5 knows it (see
[Checking it worked](/c5/tools/mcp-servers#checking-it-worked)).

## Keys and secrets

Provider keys, and the keys you type in for an extension, are kept in
`~/.growther/config/c5.yaml`, a file only your user account can read. The file is not encrypted. To
keep keys in your operating system's keystore or your organisation's vault instead, see
[Secrets and keys](/c5/security/secrets-and-keys).

A key goes only to the service it belongs to, or to the extension that uses it. An administrator can
replace or remove one at any time.

## When something stops working

Integrations usually break for boring reasons:

- **The key expired.** Make a new one and put it where the old one was.
- **A password changed.** Reconnect.
- **Access was revoked** on the other service's side.
- **The service is down.** Check its status page.

Open the service's tab in **Settings** and look at its state, or ask an administrator to. An
extension's row and a Discord card show whether it connected, and why not when C5 knows.

## Removing an integration

Open its tab in **Settings**, find it, and turn it off or remove it. Only an administrator
can do either. Access stops immediately, and work that already used it stays in your
Library. An extension that is switched off stays paused until an administrator turns it on
again.

## Where to go next

- [MCP servers](/c5/tools/mcp-servers) — add abilities beyond the built-in list.
- [Permissions](/c5/security/permissions) — control what agents may do with a connection.
