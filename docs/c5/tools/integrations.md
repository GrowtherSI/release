---
title: Integrations
description: Connect C5 to the services and programs you already use.
order: 6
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
- **Settings › Communications** — Discord, Slack and Telegram, so that people you name can talk to
  an agent there (see [below](#let-people-talk-to-an-agent-from-a-chat-platform)). Microsoft Teams
  is not supported.
- **Settings › Extensions** — everything else, as [MCP servers](/c5/tools/mcp-servers), an
  open standard for adding abilities. Many services already have one. The Slack extension is
  something else than a Slack bot: it lets agents read channels and post messages. To let people
  talk to an agent from Slack, add Slack on **Communications**.
- **Databases** (PostgreSQL, MySQL, MariaDB, SQL Server, SQLite) are on **Settings › Extensions**
  too, and need no server. See [Connecting a database](/c5/tools/databases).

## Setting one up

Only an administrator can connect a service, change one or remove one. Chat platforms,
extensions, and turning a provider or gateway on or off also need C5 on the computer that
runs it: a phone or tablet paired through [Remote Control](/c5/remote-control/overview) is
refused, even when it is signed in as an administrator.

1. Go to **Settings**.
2. Open the tab that holds the service (above).
3. Pick the service you want.
4. Follow the steps to connect it.
5. Finish with **Save Platform** on **Communications**, or **Install Server**, **Install Custom
   Server** or, for a database, **Add connection** on **Extensions**. On **Integrations**, a
   provider's or gateway's switch takes effect at once.

On **Extensions**, adding a server or a database is not the last step. C5 saves it **paused** and
does not start it until an administrator turns it on with the switch on its row. Adding one
and letting it run are two separate decisions; see
[Adding one](/c5/tools/mcp-servers#adding-one).

How a service gets its key depends on the tab:

- **A model provider's key** goes into a file. On **Settings › Integrations**, click **Open Config**
  to open `~/.growther/config/c5.yaml`, put the key after its name, and save the file. Then turn on
  the switch on the provider's card. The steps are in
  [Adding a provider](/c5/configuration/model-providers#adding-a-provider).
- **An extension's key** is typed in when you install it (see
  [Adding one](/c5/tools/mcp-servers#adding-one)).
- **A database's password** is typed in its form (see
  [Connecting a database](/c5/tools/databases#add-one)).
- **A chat platform's tokens** are typed in on **Settings › Communications** (below).

## Let people talk to an agent from a chat platform

A **bot** on **Settings › Communications** answers people on Discord, Slack or Telegram with one of
your agents. You choose who may talk to it. Everyone else gets no answer.

An administrator does this at the machine running C5. Nothing on the internet has to reach that
machine: C5 connects to the platform. Microsoft Teams is not supported.

The set-up starts on the platform and ends in C5:

- [Connect Discord](#connect-discord)
- [Connect Slack](#connect-slack)
- [Connect Telegram](#connect-telegram)

### Connect Discord

1. In Discord's developer portal, create an application with a bot. On its **Bot** page, copy the
   token and switch on **Message Content Intent**. Invite the bot to your server.
2. In C5, open **Settings › Communications** and click **Add Platform**.
3. Leave **Platform Type** at **Discord**, choose the **Agent** that answers, and paste the token
   into **Bot token**.
4. Under **Discord user IDs that may talk to the agent**, type the ID of each person, separated by
   commas. An ID is a long number, not a name. In Discord, turn on developer mode in your settings;
   then right-click a person and copy their ID. **While this is empty, the agent answers nobody.**
5. To limit where the bot answers, fill in **Only in these channel IDs (optional)**. Empty means
   every channel the bot can read, and direct messages. A Discord thread has an ID of its own, so
   list it too if the bot should answer there.
6. Click **Save Platform**.

The bot answers every message of the people on its list in those places. They do not have to mention
it.

### Connect Slack

1. At `api.slack.com`, create an app for your workspace.
2. Switch on **Socket Mode**, and make an **app-level token** with the scope `connections:write`. It
   begins with `xapp-`.
3. Under **OAuth & Permissions**, add the bot scopes `chat:write` and `files:read`. Then add the
   scope for each place the bot should answer in, and under **Event Subscriptions** switch events on
   and add the bot event beside it:

   | Where the bot answers | Scope | Bot event |
   | --- | --- | --- |
   | Direct messages | `im:history` | `message.im` |
   | Public channels | `channels:history` | `message.channels` |
   | Private channels | `groups:history` | `message.groups` |
   | Group messages | `mpim:history` | `message.mpim` |
   | Only where somebody mentions it | `app_mentions:read` | `app_mention` |

   To have the bot hear only messages that mention it in a channel, use the last row instead of the
   rows for channels.
4. For direct messages, switch on the **Messages Tab** under **App Home**, and allow people to send
   messages from it. Without this, nobody can write to the bot directly.
5. Install the app in your workspace and copy the **bot token**. It begins with `xoxb-`. Whenever you
   change the scopes or events later, install the app again.
6. In Slack, invite the bot to each channel it should answer in.
7. In C5, open **Settings › Communications** and click **Add Platform**. Choose **Slack** as the
   **Platform Type**, choose the **Agent**, and paste the two tokens into **Bot token** and
   **App-level token**.
8. Under **Slack user IDs that may talk to the agent**, type the member ID of each person, separated
   by commas. It begins with `U` or `W`. In Slack, open the person's profile and copy the member ID
   from its menu. **While this is empty, the agent answers nobody.**
9. To limit where the bot answers, fill in **Only in these channel IDs (optional)**. A channel's ID is
   at the bottom of its details in Slack.
10. Click **Save Platform**.

Leave token rotation off in the Slack app. C5 does not support tokens that change by themselves.

### Connect Telegram

1. In Telegram, write to **@BotFather**, make a bot and copy its token.
2. In C5, open **Settings › Communications** and click **Add Platform**. Choose **Telegram** as the
   **Platform Type**, choose the **Agent**, and paste the token into **Bot token**.
3. Leave **Telegram user IDs that may talk to the agent** empty if you do not know the IDs, because
   Telegram does not show them. Click **Save Platform**.
4. Ask the person to write to the bot. The bot does not answer yet, but its card shows the ID that
   wrote, under _Wrote to the bot lately and got no answer_.
5. If you know whose ID it is, click **Add** beside it, then **Save IDs**. The bot answers from that
   person's next message on.

To limit where the bot answers, fill in **Only in these chat IDs (optional)**. The ID of a private
chat is the person's own ID; a group's ID begins with a minus sign.

In a group, a Telegram bot sees only commands and replies to its own messages while **Group Privacy**
is on. You can switch it off with **@BotFather**; then take the bot out of the group and add it
again.

Only one program can receive a Telegram bot's messages. If another one already uses the bot, switch
it off there, or make a bot of its own for C5.

### Who may talk to it

The bot answers only the people on its list. Anyone else gets no answer, not even a refusal. While a
running bot has nobody on its list, administrators get a notification that it answers nobody.

On the bot's card, select **Change** to edit the list, then **Save IDs**. While the list is empty or
open for editing, the card also shows up to five IDs under _Wrote to the bot lately and got no
answer_, each with **Add**.

> **Warning**
> Everyone on the list talks to your agent and can ask it to do things. Add an ID only if you know
> whose it is.

Each list holds up to 200 IDs. The bot belongs to the workspace you were in when you added it, and
so do its conversations and what they cost.

A message from a chat platform counts as untrusted content, like a web page, so riskier tools ask a
person first. The question appears in C5, not on the chat platform, so somebody has to be at C5 to
answer it. See [After untrusted content](/c5/tools/what-tools-do#after-untrusted-content).

### Pause it, change it or remove it

The card shows **Connecting**, **Connected**, **Not connected** with the reason, or **Paused**. What
you do on it takes effect at once:

- **The switch** pauses the bot and starts it again.
- **Change** edits who may talk to it, and where.
- **Multimodal Listeners** chooses which files people send are handled: **Images**, **Voice/Audio** and
  **Video**. For a new bot **Images** is on, and the other two are off. A kind that is off is not
  downloaded. Documents, such as PDFs, are always handled.
- **Remove** deletes the bot and its tokens from C5.

The tokens and the agent cannot be changed on the card. Remove the platform and add it again.

### How a bot answers

- **In order.** Messages in one conversation are answered one after the other. A long answer comes as
  several messages, and shows no previews of links.
- **In threads.** An answer to a message in a Slack thread or a Telegram topic goes to that thread or
  topic, which is a conversation of its own. So is a Discord thread.
- **Voice notes** are turned into text when **Voice/Audio** is on, with the speech providers and
  spending limit in **Settings › Voice** (see [Voice](/c5/using-c5/voice)).
- **Files.** One message can bring up to 20 files, of up to 25 MB each (20 MB on Telegram) and 40 MB
  together. The rest is left out.
- **Not on Telegram.** The bot does not read stickers, locations or edited messages.
- **While it was paused.** What people write before you add the bot, or while it is paused, is not
  answered later.
- **While C5 was off.** What people write then is answered only if the platform still delivers it.
  Telegram keeps messages for about a day, Slack repeats them for a short time, and Discord does not.

**A second agent.** Each Slack or Telegram bot can be added only once, because its messages go to one
receiver. For a second agent, make a second bot. A Discord bot can be added again for another agent:
give each one its own channel IDs, because in a channel both may answer in, both answer.

### When a bot does not answer

If somebody on the list asks something and C5 cannot answer, the bot says so:

- _Sorry, I could not answer this message. Please try again later._ The agent could not finish its
  answer. If a part of it arrived, the person gets _Sorry, the rest of this answer could not be
  sent._ The reason is never sent to the chat.
- Nothing, when the platform did not confirm the answer: it may be there already, so C5 does not send
  it a second time. The bot's card then says _It is not known whether an answer arrived_. Look in the
  conversation, and ask again if the answer is missing.
- After a restart of C5, a bot does not answer an old message by itself. It asks to check what was done
  and to send the message again.
- _Sorry, I could not read the file you sent. Please try again, or send a smaller one._ They sent only
  a file, and it is too large or the bot may not fetch it. When there are words with the file, the
  agent answers the words.
- _C5 was restarted before it could answer you here. If you asked it to do something, check whether
  that was done, and then send your message again._ C5 does not start the request again by itself, so
  nothing is done twice. This comes once, when the bot is connected again.

The bot stays silent to people who are not on its list, when a message holds nothing it may read (a
sticker, or a kind of file you switched off, without any words), and when you pause it while somebody
is waiting.

The card shows **Last problem**, with the time and what to do. It can say **Connected** at the same
time: the connection works, one answer did not. The line goes away with the next answer that works.

| What happens | What to do |
| --- | --- |
| The bot answers nobody | Enter the IDs of the people it may answer, under **Change** |
| The agent did not finish an answer | Ask the same agent something in **Chat**. The reason is shown there |
| The token was not accepted | Copy the current token from the platform, remove the platform in C5 and add it again |
| The bot may not write in a channel | Give the bot permission to send messages there, or invite it to the channel. A Slack app also needs the scope `chat:write` |
| The person blocked the bot, or the channel is archived | The person has to unblock the bot, or the bot has to be used in another channel |
| A file could not be read | It is too large, or the bot may not fetch it. A Slack app needs the scope `files:read` |
| The service could not be reached, or takes no more messages for now | Wait a little and write again |
| Discord: _Switch on Message Content Intent for this bot_ | Do that on its **Bot** page in Discord's developer portal, then pause the bot in C5 and start it again |
| Slack: the card says **Connected**, but the bot is silent | Check the member ID on the card, the scopes and events, that the app was installed again after a change, and that the bot is in the channel |
| Slack: _Sending messages to this app has been turned off_ | Switch on the **Messages Tab** under **App Home** |
| Slack: Socket Mode is switched off | Switch it on at Slack, then pause the bot in C5 and start it again |
| Telegram: _Another program receives this bot's messages_ | Switch the other program off, or make a bot of its own for C5 |
| _C5 already has a … bot with this token_ | Remove that bot, or make another one for this agent. It may be in another workspace |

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

A database can be tested before you add it and at any time after, with **Test connection** (see
[What the test tells you](/c5/tools/databases#what-the-test-tells-you)). A chat bot's card says
whether it is connected.

## Keys and secrets

Provider keys, a database's password, and the keys you type in for an extension, are kept in
`~/.growther/config/c5.yaml`, a file only your user account can read. The file is not encrypted. To
keep keys in your operating system's keystore or your organisation's vault instead, see
[Secrets and keys](/c5/security/secrets-and-keys).

A chat bot's tokens are kept in C5's database instead, and are never shown again.

A key goes only to the service it belongs to, or to the extension that uses it. An administrator can
replace or remove one at any time.

## When something stops working

Integrations usually break for boring reasons:

- **The key expired.** Make a new one and put it where the old one was.
- **A password changed.** Reconnect.
- **Access was revoked** on the other service's side.
- **The service is down.** Check its status page.

Open the service's tab in **Settings** and look at its state, or ask an administrator to. An
extension's row and a chat platform's card show whether it connected, and why not when C5 knows. See
[When a bot does not answer](#when-a-bot-does-not-answer) and, for a database,
[When it does not connect or answer](/c5/tools/databases#when-it-does-not-connect-or-answer).

## Removing an integration

Open its tab in **Settings**, find it, and turn it off or remove it. Only an administrator
can do either. Access stops immediately, and work that already used it stays in your
Library. An extension that is switched off stays paused until an administrator turns it on
again.

## Where to go next

- [MCP servers](/c5/tools/mcp-servers) — add abilities beyond the built-in list.
- [Connecting a database](/c5/tools/databases) — let agents look things up in your own data.
- [Permissions](/c5/security/permissions) — control what agents may do with a connection.
