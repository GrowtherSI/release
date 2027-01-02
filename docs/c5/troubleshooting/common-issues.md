---
title: Common issues
description: Problems people actually hit, and how to fix them.
order: 2
---

# Common issues

Start here when something is wrong. If your problem is not listed, run the checkup:

```bash
growther doctor
```

It checks your whole setup and usually names the cause. See
[Running doctor](/c5/cli/doctor).

## Installing and starting

### "growther: command not found"

Your terminal cannot find C5 yet.

Close the terminal window and open a new one, then try again. Shells only pick up PATH
changes in new sessions.

If that does not work, reinstall — see
[Installation](/c5/getting-started/installation).

### C5 will not start

Check whether it is already running:

```bash
growther status
```

If it says running but you cannot reach it, stop and start it:

```bash
growther stop
growther
```

If it still does not start, run `growther doctor`, and read the last lines C5 printed. When C5
crashed while starting, `growther crash-report` shows what happened and, if you want, sends it to
support. See [When C5 does not start](/c5/troubleshooting/crash-reports#when-c5-does-not-start).

### "Something Went Wrong" or "This page stopped working"

A page of C5 hit an error. Your work is on the computer C5 runs on and is not affected. On
_Something Went Wrong_, select **Restart** to show the page again, or **Go to Dashboard**. On _This
page stopped working_, select **Reload**. If it happens again, select **Send crash report**. You see
the whole report before anything is sent, and support can answer you. See [Crash
reports](/c5/troubleshooting/crash-reports).

### A crash report is not sent

- **The button reads "Show crash report".** The report cannot be sent from here, and the form says
  why, for example because C5 is not connected to an account. Copy or save the report instead.
- **There is no button.** **Crash Reports** is **Off** in **Settings › System**, your organisation
  switched it off, or C5 is offline. C5 then offers no report.
- **It stays under "On their way"** in **Help › Crash reports**. C5 tries again by itself for 7
  days. The reason is on the card; **Try again now** does it at once.
- **No confirmation email came.** Look in **Your tickets** on the same page: a report that is listed
  there has arrived. Confirmations are limited to 5 a day for one mailbox.

### "BOOT ABORTED: CRITICAL LICENSE FAILURE"

C5 stops rather than run unlicensed, so it exits instead of staying up in a
half-working state. Read the line under the heading — it says which case you are
in.

**"bound to a different deployment key"** — your licence is fine; the key on this
computer is not the one it expects. This happens after restoring from a backup,
cloning a machine, or moving to a new disk. Give this computer a new key, keeping
the same licence:

```bash
growther rekey
```

If that reports the key is gone or is not the bound one, use recovery, which
confirms in your browser:

```bash
growther rekey --recover
```

**"GROWTHER_C5_LICENSE_SEED is missing"** — no licence file. If this computer was
never paired, run `growther activate`. If it *was* paired and the file has gone,
`growther rekey --recover` restores it without creating a second deployment.

Do not run `growther activate` to fix a key problem on a computer that is already
paired. Activate creates a **new** deployment and leaves the old one stranded;
rekey keeps the one you have, along with its history.

Not sure which you are looking at? `growther doctor` reports the licence and key
state in plain terms.

### "Port already in use"

Something else on your computer is using port 4299. Use a different one:

```bash
PORT=5000 growther
```

### The page will not load in my browser

Confirm C5 is running with `growther status`, then go to `http://localhost:4299`
directly. If you changed the port, use that number instead.

If `growther status` says C5 is running but the browser still cannot reach it,
try `http://127.0.0.1:4299` and `http://[::1]:4299`. `localhost` is two
addresses, and C5 listens on both — but if one of them was unavailable when C5
started, the boot log says so:

```text
[bootstrap] no ::1 listener (EAFNOSUPPORT) — C5 is reachable on 127.0.0.1 only. If a browser resolves localhost to ::1 it will need http://127.0.0.1:4299 instead.
```

Use the address that line names. See
[Why C5 listens on two addresses](/c5/configuration/network#why-c5-listens-on-two-addresses).

### Restart is greyed out or C5 is offline

When C5 is not running, **Restart** is disabled because there is no running server to reboot.

To start C5 again:
- Click the green **Start C5** button in the sidebar menu, on the **Settings → System** page, or on the offline recovery screen.
- Double-click the **Growther.si C5** shortcut on your desktop or Applications folder.
- Run `growther start` (or `growther`) in your terminal.

Once C5 starts, your browser tab reconnects on its own within a few seconds and the controls become active again.

> **Self-help: Missing "Start C5" button on offline screens?**
> The green **Start C5** button on the offline screen and sidebar menu is governed by an administrative RBAC toggle. If your organization has disabled **Sidebar: Restart, Quit, Start C5** in [Settings → Access](/c5/configuration/settings#access-user-permissions-rbac), this button remains hidden for standard users. Ask your administrator to enable the permission for your account.

### "Forbidden: Guardian Vetting is admin-only"

The save touched a setting only an administrator can change, named as Settings names it —
see
[Settings only an administrator can change](/c5/security/permissions#settings-only-an-administrator-can-change).
Nothing in that save was stored. Settings greys these out for anyone else, so this usually
comes from a page opened before an update: reload it, and ask an administrator to make the
change at the machine running C5. The related refusals, for Remote Control, remote voice, a
policy lock, a paired device or an empty value, are under
[When a change is refused](/c5/security/permissions#when-a-change-is-refused).

### "Not saved: … A policy or C5's own configuration decides this"

Some of the settings in that save are locked by your organisation's policy, or by the
configuration C5 was started with. The message names them. **Your other changes were saved** means
the rest is in force. The named fields still show what you typed: press **Discard** to see the
values C5 uses. To change them, ask whoever looks after the policy. See
[Enterprise policy](/c5/configuration/enterprise-policy).

### "Saved, but not in use: the environment C5 was started with sets …"

C5 kept your value, but a variable of the same name was set where C5 is started, and that one
wins. Remove the variable there and restart C5. See
[Environment variables](/c5/cli/environment).

### "C5 was updated. Save or discard your changes, and the page reloads."

C5 was updated while you had changes in Settings that were not saved. The page waits for you.
Press **Save** or **Discard**, and it reloads by itself.

### A field says it wants a reference, not the secret itself

_… must be a secret reference, for example ref:env:NAME …, never the secret itself._ Fields for
passwords and keys on the **Enterprise** tab do not take the secret. Store it first, then paste
the reference C5 gives you: see
[Store one secret](/c5/security/secrets-and-keys#store-one-secret). _… is not a reference C5 can
read_ means the text begins with `ref:` but something in it is misspelt or missing.

### Sign-in with a work account is refused

- _This account is not provisioned in C5._ You have no account in C5 yet, and C5 does not make one
  by itself. An administrator turns on **Create users on first sign-in** in **Settings ›
  Enterprise › Identity**, and you sign in again.
- _Another C5 account already uses this email address._ Two people, or two accounts of one person,
  share an address. Ask the administrator of your identity provider to change the address of one of
  the two, then sign in again. Disabling the other account in C5 does not free the address.

See [Identity](/c5/security/identity).

### A teammate cannot see or do something

A message says that a permission is missing, a button is not there, or, in a chat, the agent says
which page is off for them. In **Settings › Access**, an administrator finds the row of that page
and turns on **User View** to let them see it, or **User Edit** to let them change it. For the pages
under Library, Ops and Labs, the main row of the group has to be on as well. The change also takes
effect in windows that are already open. See [When a teammate cannot see or do
something](/c5/configuration/settings#when-a-teammate-cannot-see-or-do-something).

### Remote Control cannot be turned on and shows "Managed"

Your organisation's policy keeps Remote Control off. Paired devices are signed out, and nobody can
turn it on in C5 while the policy is in force. When the policy is lifted, Remote Control stays off
until an administrator turns it on, and the devices have to be paired again. Ask whoever looks after
the policy. See [Enterprise policy](/c5/configuration/enterprise-policy).

### My device key was seen by somebody else

An administrator replaces it on the computer C5 runs on with `growther key replace`. See [Replace
the device key](/c5/security/secrets-and-keys#replace-the-device-key).

### A provider's card says that a key is stored in C5's database

An earlier version or a script put it there. The card says whether C5 uses it. Make sure that the
key you want is in `c5.yaml` (see [Changing the
file](/c5/configuration/config-files#changing-the-file)), then select **Remove it**; C5 first tells
you what counts once it is gone. C5 cannot bring back what it removed. Only an administrator can do
this. See [A key stored in C5's
database](/c5/security/secrets-and-keys#a-key-stored-in-c5s-database).

### "guardrails.yaml cannot be read"

Usually a mistake from editing the file by hand. Until it is repaired, C5 uses the strict side:
agents cannot reach the web, and **System Control** is off. The notification and **Settings ›
Guardrails** name the file and the error. Either correct the file, and your choices come back
without a restart, or press **Save** on that tab to replace it. A replaced file keeps the web closed
until you add your allowed domains again. See [If the file cannot be
read](/c5/security/guardrails#if-the-file-cannot-be-read).

## Models

### "The policy on this computer does not allow …"

Your organisation limits which providers or models C5 may use, and the one this work needs is not
on the list. C5 did not send anything. Choose another model for the agent, or ask whoever looks
after the policy. If the message says that _C5 cannot tell which one_ a provider would use, choose
a model for that agent. The same limits can stop dictation, read-aloud and web search through
Grok. See
[Allowed providers and models](/c5/configuration/enterprise-policy#allowed-providers-and-models).

### "No model configured"

You have not connected a provider yet. Put its key in C5's `c5.yaml` file, then turn it on in
**Settings › Integrations**. If you turn a provider on without its key, C5 names the line that is
missing, for example _OpenAI API key is missing. Choose Open Config, add OPENAI_API_KEY to
~/.growther/config/c5.yaml and save the file._
[Model providers](/c5/configuration/model-providers) has the steps.

### "Invalid API key"

C5 names the provider that refused its key, and the line to correct, for example _OpenAI rejected its
API key (HTTP 401). Update OPENAI_API_KEY in ~/.growther/config/c5.yaml …_

Nearly always it is a copy-paste problem. Copy the key again, watching for a trailing space, and paste
it between the quotation marks in `c5.yaml`: an administrator can open that file with **Open
Config** in **Settings › Integrations**. Save the file; C5 reads the key at once. If it still
fails, make a new key with the provider. See
[Model providers](/c5/configuration/model-providers).

### "Rate limit reached"

You are asking your provider for more than your plan allows. C5 slows down and retries by
itself, so this usually resolves.

If it keeps happening, raise your limit with the provider or route some work to a
different model.

### OpenRouter requests fail because of a price cap

A **Max Prompt Price** or **Max Completion Price** below the price of the model a request is
routed to makes the request fail, and **0** allows free providers only. Check them on OpenRouter's **Config** tab in Settings, and keep
or clear a stored 0 there. See
[OpenRouter routing settings](/c5/configuration/model-providers#openrouter-routing-settings).

### "C5 cannot read your OpenRouter routing limits …"

A chat or task request to OpenRouter was refused because C5 could not read your price caps
and provider limits, and had not read them once since it started. C5 never sends such a
request without them. Once it has read them, a later fault sends the limits it last read
instead. Open OpenRouter's **Config** tab in Settings to check that they load, and try
again. See
[If C5 cannot read these settings](/c5/configuration/model-providers#if-c5-cannot-read-these-settings).

### A coordinator shows "Skipped — repeated failed generations"

Its recent answers came back empty or broken, so C5 tries it last for a while — a minute at
first, doubling each time it fails again, up to 15 minutes — and asks the others first. It
is tried again on its own when the time runs out; saving the provider again does not change
that, and restarting C5 clears it. If it keeps happening, check the model it runs. See
[When a model is unavailable](/c5/agents/model-routing#when-a-model-is-unavailable).

### A coordinator shows "Tried last — repeated gateway errors"

Recent requests to it got no answer at all: its gateway returned server errors, refused the
connection, or was down. C5 tries it after every other coordinator for a while, on the same
clock as **Skipped**. Its status check can still answer, which is why the card may read
**Online** beside the chip. Check that the gateway or server behind it is running and
healthy. The chip goes on its own once the block ends; restarting C5 clears it too.

### "C5 did not send the request to …: it could cost up to …"

The request could cost more than **Maximum price for a request** in **Settings › Budget**. C5 counts
everything it sends plus the longest answer the model may give, so the figure is higher than the
usual cost. Choose a cheaper model, send less with the request, or have an administrator raise the
amount.

If the message says _it knows no price for_ the model, an administrator can enter the model's price
on the same tab, or set **Models without a known price** to **Allow**. If it says that your
organisation holds the limit, choose another model. See [A maximum price for one
request](/c5/using-c5/ops#a-maximum-price-for-one-request).

### Results got worse

Check what changed. [Analytics](/c5/using-c5/analytics) shows quality over time — find
the day it dropped and think about what you changed then. A model switch is the most
common cause. A change in how C5 grades a role can move its scores too, as the analyst's
rubric did in v327; see [Reading the charts](/c5/using-c5/analytics#reading-the-charts).

### A "Scoring check" notification

_Scoring check: <role> steps fail "<check>" almost every time_ means nearly every recent
step of that role failed one check of its rubric. That usually says the check does not fit
what the role is asked to do, not that the work is bad. Nothing changes on its own; see
[When one check fails almost every step](/c5/using-c5/analytics#when-one-check-fails-almost-every-step).

## Gateways and local models

### "The Hermes gateway did not start" or "The OpenClaw gateway did not start"

C5 is set to start this gateway, and it was still not running about three minutes after C5 itself
started. If C5 cannot launch the program at all, the notification can come at once and gives the
reason. The gateway's agents cannot answer until it runs.

1. In **Settings › Integrations**, press **Restart** on the gateway's card, or start the gateway
   yourself.
2. If it stops again, look in its own log for the cause. For Hermes that is
   `~/.hermes/logs/gateway.log`.

The notification closes by itself once the gateway runs, however it was started.

### "Auto-Start did not find …"

**Auto-Start** is on for a local model server, and C5 could not find its program. Then do one of
these:

- **It is installed somewhere else.** Add its full path to `c5.yaml` under the name the message
  gives (`LMSTUDIO_BIN`, `OLLAMA_BIN`, `LLAMACPP_BIN` or `INFERENCER_BIN`) and restart C5. On macOS
  and Linux C5 looks on your PATH and in the usual folders; on Windows on the PATH only.
- **You start it yourself, or do not use it.** Turn **Auto-Start** off on its card in
  **Settings › Integrations**.

The notification closes at the next start of C5 when Auto-Start is off, when the server is
already running, or when C5 could start it. See
[Environment variables](/c5/cli/environment#programs-c5-starts-for-you).

### "The gateway address changed"

Somebody saved a new **Host** or **Port** for the OpenClaw gateway while C5 was asking the old one
something. C5 uses the new address from then on, without a restart. Try again.

### LM Studio replies are slow to start, or say "Model is unloaded."

LM Studio unloads a model that has been idle for a while, and its idle time can be as short as
a minute. C5 retries the error by itself, but every reload costs time. To raise the idle time, quit
LM Studio and open its **Config** tab in C5. Click the button with a number, **Performance**, leave
**Raise the idle unload time from … to 15 minutes** ticked, click **Apply**, then **Save to LM
Studio**. Reopen LM Studio. See [LM Studio](/c5/configuration/lm-studio).

### "Hermes has not answered for 10 minutes"

Hermes Agent is turned on as a coordinator but has not answered C5's health checks for ten
minutes, so work routed to it is going elsewhere or waiting. If the cause is the startup crash
loop that Hermes's cached media files cause, C5 clears them itself (with a backup in
`~/.hermes/backups/`) and the notification says so. Otherwise check `~/.hermes/logs/gateway.log`
and the Hermes **Config** tab's suggestions, then restart Hermes with **Restart** on its card
in **Settings › Integrations**. The notification closes once Hermes answers. See
[When Hermes is down](/c5/configuration/agent-gateways#when-hermes-is-down).

### "Gateway Stopped by an Operator"

OpenClaw is down and the last thing that happened to it was someone running
`openclaw gateway stop`, so C5 does not restart it on its own. Start it with
`openclaw gateway start`, or **Restart** on the OpenClaw card in **Settings › Integrations**.
If nobody stopped it on purpose, starting it once clears the notice.

### "Gateway Auto-Restart Circuit Breaker Open"

C5 restarted OpenClaw five times in three hours and it kept failing, so C5 stopped restarting
it: restarting is not fixing the cause. Check that the model behind it is loaded and answers,
look at OpenClaw's own logs, and fix what you find; automatic restarts resume once the
three-hour window clears. See
[When a gateway stops answering](/c5/configuration/agent-gateways#when-a-gateway-stops-answering).

### OpenClaw ignores its settings file

OpenClaw refuses its whole settings file when it contains a setting it does not know, and then
keeps running on the old settings or will not start. An update of OpenClaw can stop
accepting a setting that worked before. Run:

```bash
openclaw config validate
```

It names the settings it rejects. Remove them from `~/.openclaw/openclaw.json` (or the
OpenClaw **Config** tab) and save. C5 also runs this check before any restart and, if the file
is invalid, does not restart OpenClaw onto it; the failure notification lists the settings.

### A command an agent runs cannot connect

Commands agents run are confined to C5's [egress gateway](/c5/security/egress-gateway) by
default. HTTPS downloads work; `ssh`, `scp` and `git@host:` remotes to other machines do not,
and the result says the command's network is confined. Use an `https://` remote
(`git clone https://…`) where you can. If the agent needs a direct connection, an
administrator can turn off **Settings › Tools › Command network confinement**, accepting that
its commands then go around your network rules. On Linux, a command cannot reach services
already running on this machine's `localhost`, only ones it starts itself.

**Once a chat or run has read untrusted content, its commands get no network at all**, not
even this machine's own services, whatever **Command network confinement** says (with
**After untrusted content** at **On**, the default, or **Strict**). A command that reached the network counts as
untrusted content too, and so does every command run with confinement off, because C5
cannot tell what it reached. So a first download can work and every command after it in the
same chat or run fails as if offline, and turning confinement off gives a direct connection
to the first command at most. In chat, **Start a fresh conversation** to start clean; for a
task, an administrator using C5 on the machine itself can **Mark trusted** in its details,
with a reason. See
[Once a command has reached the network](/c5/security/egress-gateway#once-a-command-has-reached-the-network)
and [After untrusted content](#after-untrusted-content) below.

### "C5 could not route the … gateway's network" or "Egress gateway routing"

Routing through the egress gateway is active (it is by default whenever an egress rule is on),
and C5 could not apply it to that gateway, or the egress gateway stopped answering and C5 switched the gateways back to
direct connections so they keep working. The notification gives the reason. C5 routes them
again once the egress gateway is back. If C5 says to restart the Hermes gateway, run
`hermes gateway restart`.

## Agents, tools and bots

### "Tool Use is OFF for all agents"

Agents work without tools: they can answer, but not search, open files or run commands. If you
want them to use tools, turn **Tool Use** on in **Settings › Tools**. It is off until somebody
turns it on.

### PicoClaw gets no work

**Tool Use** is off, for everybody, for the agent or for the task. PicoClaw always runs with tools
of its own, which C5 cannot switch off, so C5 does not give it work that may use no tools. The
message says that PicoClaw _was not used: tools are off for this request_. Another coordinator takes
the work, if you have one. Otherwise add one, or turn **Tool Use** on in **Settings › Tools**.

### A command was refused because it wants to become root

C5 never runs an agent's command as root (`sudo`, `su` and the like), also when you approved it, and
there is no setting for it. Run that step yourself in your own terminal. If the agent only wanted to
write a text that mentions `sudo`, such as an install guide, ask it to write the file with its file
tool instead of a command.

### System Control is greyed out, or off "until you choose"

The reason is next to the switch.

- _System Control is off until an administrator chooses it for this computer's own screen, in
  Settings > Guardrails._ This computer was set to an isolated virtual machine, which is no longer
  offered. An administrator opens **Settings › Guardrails**, ticks **Use System Control on this
  computer's own screen** and presses **Save**. An agent then uses your real mouse, keyboard and
  screen.
- _System Control is off because C5 cannot read guardrails.yaml …_ See ["guardrails.yaml cannot be
  read"](#guardrailsyaml-cannot-be-read).
- **Neither of these.** System Control is off in **Settings › Tools**. An administrator turns it on there.

What you chose for a task or a schedule is kept, and counts again as soon as the reason is gone. For
problems with **Agent-S**, see [Agent-S](/c5/tools/agent-s).

### A database does not connect

Select **Test connection** on its row in **Settings › Extensions**. The message names the cause, for
example the host name, the login, the certificate or a firewall. What to do about each is under
[Connecting a database](/c5/tools/databases#when-it-does-not-connect-or-answer).

### An extension stays OFFLINE

C5 could not start it, or it did not answer in time. C5 tries again by itself, unless its program is
missing on this computer. How to find the reason and try again at once is under [An extension stays
OFFLINE](/c5/tools/mcp-servers#an-extension-stays-offline).

### "This extension is no longer offered, so C5 does not start it"

It belonged to a feature C5 no longer has. Delete it with its delete button in **Settings ›
Extensions**.

### "… starts without a stored key"

An extension looks as if it needs a key that C5 keeps for GitHub, Slack, Brave or Google Maps, and
C5 did not give it. C5 gives such a key only to that service's own package, or to an extension that
asks for it by name. If the extension works, you can dismiss the notification. If it needs the key:

1. In **Settings › Extensions**, add the extension again under **Custom Config**, with the
   variable the message names. Leave its value empty to use the key C5 has stored.
2. Switch the new one on and delete the old one.

See [When a server starts without its key](/c5/tools/mcp-servers#when-a-server-starts-without-its-key).

### A Discord, Slack or Telegram bot answers nobody

Administrators get a notification that names the platform, such as _A Slack bot answers nobody_. The bot
runs, but no user IDs are entered for it, and a bot answers only the people on its list. Enter their
IDs in **Settings › Communications**, or pause the bot there. The notification closes when that is
done.

### A chat bot says it could not answer

The person who wrote to the bot sees _Sorry, I could not answer this message. Please try again
later._ Open **Settings › Communications**. The bot's card shows **Last problem**, when it happened
and what to do. The line goes away with the next answer that works.

- **The agent did not finish an answer.** Ask the same agent something in **Chat** to see why; often
  its model could not be reached.
- **A file could not be read.** It is too large, or the bot may not fetch it. A Slack app needs the
  scope `files:read`. Telegram gives bots files of up to 20 MB.
- _C5 was restarted before it could answer you here._ C5 does not start the request again by itself.
  Check whether it was done, then send the message again.

### A Slack bot says "Connected" and does not answer

Check these in turn:

1. The person's member ID is on the bot's card in **Settings › Communications**.
2. At Slack, **Event Subscriptions** is on, with the message events for the places you write in.
3. The app has the scope `chat:write`.
4. You installed the app in your workspace again after changing its scopes or events.
5. The bot is invited to the channel.

If Slack says _Sending messages to this app has been turned off_, switch on the **Messages Tab**
under **App Home** in the app's settings at Slack, and let people send messages from it.

### Another message on a chat bot's card

| Message | What to do |
| --- | --- |
| _Another program receives this bot's messages_ (Telegram) | Only one program can receive a bot's messages. Switch the other one off, or make a bot of its own for C5. C5 keeps trying. |
| _Socket Mode is switched off for this app_ (Slack) | Switch it on in the app's settings at Slack, then pause and resume the bot in C5. |
| _C5 already has a Slack bot with this token_, or a Telegram bot | A Slack or Telegram bot can be added once. Remove the other one, which may belong to another workspace, or make a second bot. |

See [When a bot does not answer](/c5/tools/integrations#when-a-bot-does-not-answer).

## Voice

### The microphone button is greyed out, or voice is unavailable

Point at the button: it says why. If voice is off for your account or for remote devices,
replies have no read-aloud speaker either. Otherwise, when read-aloud fails, point at the
speaker for the reason.

| C5 says | What to do |
| --- | --- |
| _Voice isn't switched on for your account._ | An administrator turned voice off for you. They can turn it back on in **Settings › Access**, on the **Voice** row |
| _Voice is switched off for remote devices._ | You are on a paired phone or tablet. An administrator at the machine running C5 can turn on **Voice on remote devices** in **Settings › Voice** |
| _The voice spending limit has been reached_ (or _Your own voice spending limit …_) | Paid voice is paused until the period resets. An administrator can raise the limit in **Settings › Budget**. The built-in offline engine still works, and costs nothing |
| _Microphone unavailable on this connection_ | Your browser allows the microphone only at `localhost` or an `https://` address. Open C5 at `http://localhost:4299`, or forward the port with [`growther connect`](/c5/cli/commands#growther-connect) |
| _No speech-to-text provider is set up yet._ | Add one in **Settings › Voice**. Right after an install, the built-in engine may still be downloading: **Settings › Voice** shows its progress |
| _The policy on this computer does not allow the speech providers that are set up here._ | Your organisation limits the speech providers. Use the built-in engine, or ask whoever looks after the policy |
| _Too many voice requests in a short time._ | Wait a moment and try again |

See [If something is not working](/c5/using-c5/voice#if-something-is-not-working) on the
Voice page for more.

## Downloaded models

C5 downloads up to five models from Hugging Face, each only for the feature that needs
it: three for [memory search](/c5/tools/memory-search) (about 2.26 GB), one for
[offline voice](/c5/using-c5/voice) (about 60 MB), and one for the
[local classifier](/c5/tools/local-classifier) (about 812 MB). Each is pinned to one exact
file and checked against its size and sha256 before C5 uses it. The full list, with each
model's licence, is in
[Open-source licences and downloaded models](/c5/security/open-source-and-models#check-which-models-c5-downloads).

### Memory search says "query limited" or "reduced capability"

A startup line such as
`[mcp] QMD query limited without download requirements — running (bundled runtime), keyword search and document tools work; …`
means C5 is running normally. Keyword search works; semantic search is waiting for one or
more of its models. The rest of the line says which model is missing, still being
checked, or not the right file.

- **Missing**: C5 fetches it in the background after startup. If your network cannot
  reach Hugging Face, place it by hand — see
  [Placing the models by hand](/c5/tools/memory-search#placing-the-models-by-hand).
- **Being checked**: wait. On the first start after an update, C5 reads each model file
  once to check it, which can take a minute or two on a slow disk.
- **Not the right file**: see the next entry.

`growther qmd-run pull` fetches whatever is missing and says exactly what it did.

### A model file was renamed to `.rejected`

C5 found a file at a model's name that is not the model this release records — a
different upload, a cut-off copy, or a page a proxy saved in its place. It renamed the file
to `<file>.rejected` so it is never loaded, and said so in the log. **Nothing was deleted.**

Where downloads are allowed, C5 fetches the right file in its place by itself. If
automatic downloads are switched off with a `GROWTHER_*_NO_AUTO_DOWNLOAD` variable, run
`growther qmd-run pull` (memory search) or `growther voice pull` (voice). If the egress
posture is **Offline**, place the right file by hand — the
[memory search](/c5/tools/memory-search#placing-the-models-by-hand) and
[voice](/c5/using-c5/voice#placing-it-by-hand) pages give each file's address, size and
sha256. Once the feature works, delete the `.rejected` file to get the space back.

If the log says C5 **could not** set a file aside, stop C5, move the file away yourself, and
start C5 again. On Windows this happens when another program has the file open.

The local classifier works differently: a wrong file at its model's name is left where it
is and never loaded, and the next download — automatic, or `growther classifier pull` —
replaces it with the right one. **Settings › Classifier** says so: _The file at the model's
path is not the model (…), so C5 does not use it._ On an offline install nothing replaces
it, so delete it (an administrator at the machine can press **Delete the file** on the card
while the classifier is off) and copy the right file in; see
[Offline and air-gapped installs](/c5/tools/local-classifier#offline-and-air-gapped-installs).
A symbolic link at the model's name is never downloaded over: point it at the model, or
remove it.

### The local classifier says this machine cannot run it

**Settings › Classifier** shows **Unsupported** for its
**Built-in model** and a reason, `growther doctor` shows the same reason in its **Local
classifier** row, and C5 downloads nothing. This is not a fault: C5 works exactly as it did
before the classifier existed, and an administrator can still choose a
[model from your providers](/c5/tools/local-classifier#a-model-from-your-providers) to answer
the classifier's questions instead. The reasons you may see:

| Reason | What to do |
| --- | --- |
| No local classifier build ships for your platform, or C5's release for it is experimental (Linux on ARM) | Nothing; the classifier is not offered there |
| This machine has less than 8 GB of memory (C5 counts the memory the system can use, rounded to a whole gigabyte: 7.5 GB or more passes. Most 8 GB machines qualify; one that keeps more for built-in graphics, such as one showing _8 GB memory (7.4 GB usable)_, does not) | Nothing, unless you can add memory |
| The classifier's runtime needs a newer macOS, or a newer glibc on Linux, than this machine has | Update the operating system, then restart C5 |
| The classifier's runtime needs a libstdc++ with a newer `GLIBCXX_` version (Linux) | Update the system's C++ runtime (usually by updating the distribution), then restart C5 |
| The classifier's runtime needs the Microsoft Visual C++ 2015-2022 Redistributable (Windows) | Install it from the link in the message, then restart C5 |

Run `growther classifier status` to see the same verdict in a terminal. More on each
reason is in
[Machines it cannot run on](/c5/tools/local-classifier#machines-it-cannot-run-on).

### The local classifier is on but has no model

The card shows **No model** or explains why the model is not being downloaded on this
machine. The usual causes:

- **The egress posture is Offline.** Nothing is downloaded. Place the model by hand: the
  card and `growther doctor` give its download address, exact path and sha256, and
  [Offline and air-gapped installs](/c5/tools/local-classifier#offline-and-air-gapped-installs)
  walks through it.
- **C5 runs with `GROWTHER_CLASSIFIER_NO_AUTO_DOWNLOAD=1`.** Run `growther classifier
  pull`.
- **There is not enough free disk space.** C5 needs room for the remaining download plus
  64 MB to spare. Free some space, then restart C5 or turn the classifier off and on.
- **The model's path is a symbolic link whose file cannot be reached.** The card says
  _The model's path is a link whose file cannot be reached (a share that is not mounted?).
  C5 uses the model once that file can be reached, and never downloads over the link._
  Mount the share or restore the file, or remove the link to have C5 fetch the model.

After `growther classifier pull` or placing the file by hand, you do not need to restart
C5: open **Settings › Classifier**, and C5 checks the new file and starts the classifier.
(C5 looks for a new model file whenever that page asks for the classifier's status.)
Otherwise it picks the file up at its next start.

### Model downloads or updates fail behind a corporate proxy

C5 sends update checks, update downloads, Mothership calls, the Remote Control tunnel
program and every model download through the proxy and certificate authorities your
organisation configured under **Settings › Enterprise › Network**.

**Updates.** When `growther update` fails, the message says why. In your terminal, a proxy
that refuses reads like this:

```text
the proxy http://proxy.example:3128 refused to open a tunnel to api.growther.si:443: it answered CONNECT with 403 Forbidden; its policy does not allow this host — ask for it to be allowed
```

| The proxy answered | What to do |
| --- | --- |
| `407 Proxy Authentication Required` | Put the credentials in the proxy URL (`http://user:password@host:port`). C5 supports Basic proxy authentication only |
| `403 Forbidden` | Ask for the host named in the message to be allowed |
| `502`, `503` or `504` | The proxy could not reach the host itself; try again later or ask your network team |

C5's own background check writes the same reason to its error log, and an update started
from the app shows it — there, the line says *the proxy* without its address. To see which
proxy C5 uses, run `growther doctor` (its **Proxy reachability** row) or, as an
administrator, open **Settings › Enterprise › Network**. See
[The proxy address stays out of logs and alerts](/c5/configuration/network#the-proxy-address-stays-out-of-logs-and-alerts).

**Model downloads.** A model download that fails on the network says why in the same
way: what the proxy answered, or the certificate C5 does not trust. Memory search and voice
give it after `fetch failed:`; the local classifier gives it straight after
`Could not download the classifier model:`. Memory search's line in C5's own output names
the proxy, and so do `growther qmd-run pull`, `growther voice pull` and
`growther classifier pull` in a terminal:

```text
[mcp] QMD model download did not complete (embedding: fetch failed: the proxy http://proxy.example:3128 refused to open a tunnel to huggingface.co:443: it answered CONNECT with 403 Forbidden; …). …
```

The card in **Settings › Classifier** leaves the proxy's address out, and says what starts
the download again once the proxy is fixed:

```text
The download failed: Could not download the classifier model: the proxy refused to open a tunnel to huggingface.co:443: it answered CONNECT with 403 Forbidden; its policy does not allow this host — ask for it to be allowed. Once that is fixed, turn the classifier off and on, restart C5 or run `growther classifier pull` to download it; or fetch … on a connected machine and place it at … (sha256 …).
```

If the reason says *C5 refused to connect … the configured proxy … cannot be used*, the
proxy setting itself is broken: the **Network** card under **Settings › Enterprise** reads
**Proxy unusable — connections refused**. Fix or remove the proxy URL; see
[Corporate proxy](/c5/configuration/network#corporate-proxy).

Check that the proxy allows `huggingface.co` **and** its download hosts — see
[Hugging Face redirects to a download network](/c5/configuration/network#hugging-face-redirects-to-a-download-network).
An administrator can press **Test connectivity** under **Settings › Enterprise ›
Network** to ask each host C5 contacts, those included, through the proxy and see which
answered.

A certificate error behind a proxy that inspects TLS means C5 has not been given the
proxy's root certificate. See
[Behind a TLS-inspecting proxy](/c5/configuration/network#behind-a-tls-inspecting-proxy).

## Tasks

### A task is stuck as "Blocked"

The card says why.

- **It is waiting for your decision.** The card shows what it is asking, with a note box,
  **Reject** and **Approve**. Write a note, then choose; see
  [A decision will not submit](#a-decision-will-not-submit). Answer it rather than dragging
  the card.
- **It stopped.** The reason is in a box under the card's title. If it is cut short, hover
  or tap it to read the rest; the task window shows all of it under **Why this is
  blocked**. Many reasons also say what to do next. Otherwise, once you have dealt with the
  cause, drag the card to **In Progress** to pick the work up now, or to **To Do** to send
  it back through the queue.

If the card says nothing — one you dragged there yourself, for example — open it and read its latest comments. Work that passed C5's review and is
waiting for your approval goes to **Review** instead, with **Human Review Required** inside
it.

**If its comments end with a 🩺 note**, C5 found the run stuck for good: _🩺 Run `run_…`
cancelled: nothing in it could ever run again._, followed by why — for example, review steps
waiting on steps that were never created. C5 checks for such runs every minute, once they
are an hour old, and cancels them. A task that was still in progress is then **Blocked** for
a person to decide; a task waiting to start is picked up again with a fresh run, when it is
one C5 runs on its own. The reason is also under
**Latest Error** in the job's details in **Monitor › Queueing**, and **Ops › Audit** lists
what C5 did, under **Stuck-run recoveries** in its **Source** column.

### A task stopped because a provider failed in the middle of an answer

When a provider fails, C5 goes on with the next one, which is told what was already done. Sometimes
that is not possible: the work ran in Hermes Agent or PicoClaw, for example, or the connection broke
between a change and its result. C5 then stops and says _C5 did not start this answer again, because
it had already used_, followed by the names of the tools. Check whether those things were done. Then
approve a retry, or move the card.

### "This run waits for an answer to an autonomy conflict"

An agent was not allowed to do a step, and **Conflict Mode** in **Settings › Autonomy** stops the
whole run then. **Retry**, **Allow Overage & Continue**, **Approve** and **Reject** cannot start it.
Open the task and answer the question under **Run stopped** first: see [When an agent may not do a
step](/c5/using-c5/productivity#when-an-agent-may-not-do-a-step).

### A step is refused because it says something untrue

**Halt on Hallucinations** is on in **Settings › Guardrails**. An agent said it did something, and
C5's records say otherwise. The step is tried again, twice at most, and then the task is blocked.
Read the finding on the task, and the refused text in its comments. Either the work is missing, or
the agent should say plainly that it was not done. A schedule's answer arrives as **Scheduled
Request Stopped** instead: see [If a run fails](/c5/using-c5/schedules#if-a-run-fails).

### A change to my tasks or notes waits for approval

**Require approval for DB writes** is on in **Settings › General**. Open the **HITL** window, tab
**Tasks**, and look under **Changes to C5's data**. Answering needs **Edit** on **Sidebar: HITL
Button & Modal** in **Settings › Access**; if the tool itself is also set to ask, an administrator
has to answer. See [When an agent changes C5's
data](/c5/using-c5/chat#when-an-agent-changes-c5s-data).

### I am asked about the same file again

You approve a file as it was when you were asked. If it changes before C5 attaches it, C5 asks again
and says so. Open the file, check it, and answer the new request while it is on the screen. If it
keeps happening, the agent is probably making the file again each time its step restarts.

### Another person cannot see a request that I can see

A request shows what the agent would do, which can be private. So only the person whose work it is,
and administrators, see it. Ask an administrator to answer it.

### C5 says that my answer was not applied

Somebody else answered the request a moment before you, its time ran out, or its run ended. The
first answer counts. If the agent still needs the tool, it asks again.

### C5 restarted while a request was waiting

Open requests come back after the restart. If you had already answered, your answer normally counts
and the work goes on. You are asked again if an attached file has changed since, or if C5 could not
go on with your answer.

You do not need to reload the page. When it is connected again, it shows every request that still
waits for you. One that ended meanwhile can stay on the page until you answer it. C5 then says that it
is no longer waiting, and your answer changes nothing.

### A task asks me what an agent had changed before a restart

C5 continues interrupted work by itself after a restart, with one exception. If the agent had already
used a tool that can change something, such as writing a file, running a command or sending a message,
C5 does not begin that step again, because it might do the same thing twice. The step stops, the task
waits for your decision, and the sign-off names the tools that were used.

1. Look whether the change was made: is the file there, was the message sent?
2. Start the step again if it still needs doing.

C5 cannot always know whether the last tool finished, so it may also ask about something that was
never done. Steps that only read or searched continue without asking.

### A decision will not submit

Approving or rejecting a task needs a reason. A sentence saying why is enough. Until you
write one:

- On a blocked card, in the task window and on the **Tasks** tab of the
  [HITL window](/c5/using-c5/hitl), **Reject** and **Approve** stay greyed out, and
  pointing at **Approve** says _Enter a review note before approving_. **Approve All (N)**
  waits for a note on every task.
- For a task in **Review**, the card's **Review…** menu keeps **Deny** and **Approve**
  greyed out the same way, and **Human Review Required** in the task window answers
  _Reasoning required — please enter your reasoning before submitting._
- In chat, put the reason after the decision:
  `/c5 review 2 approve It covers every point we asked for.`

Without permission to decide, the HITL window's note box and **Human Review Required** say
so instead: _Needs HITL edit permission to approve or reject tasks._ In the task window, a
task someone else owns may say _Only this task's owner or an administrator can approve or
reject it._ See [Who can use it](/c5/using-c5/hitl#who-can-use-it).

### A task keeps failing

Open it and read the error. The usual causes:

- A file it needed moved or was renamed
- An expired key
- A budget limit reached. The task then says so: see
  [the next entry](#cost-limit-exceeded-task-paused)
- A website or service it needed is down

Fix the cause, then click **Retry**.

### "Cost Limit Exceeded — Task Paused"

The title can also start with _Token Limit_, _Time Limit_, _Budget Limit_ or _Hard Budget Cap_. The
task used up its budget, so C5 paused it after a step had finished. It waits for a person to decide.

- **At one of the task's own limits**, click **Allow Overage & Continue**. The task gets the same
  budget once more, counted from now.
- **At the Hard Budget Cap**, first raise the cap in **Settings › Budget** or wait for the next
  period. Then click **Continue**. While the cap is reached, the task pauses again after its next
  step.
- **If there is no button**, a line gives the reason: you need edit permission for Orchestration and
  for HITL (the human reviews), and the task must be yours. An administrator can always do it.

See [Budgets & costs](/c5/using-c5/ops#setting-a-budget).

### "Max Rework Cycles Exhausted"

The work was sent back as often as **Task Max Rework Attempts** in **Settings › General** allows
and still did not pass review. Open the task and choose **Retry Rework**: it gives the agent at
least one more attempt, with stricter instructions. If retrying does not help, say more exactly in
the task what you expect, or give the work to a stronger model.

_This run has already gone on, so there is nothing to retry_ means somebody else retried it just
before you. Nothing was changed. If a retry cannot start, the task stays **Blocked** and you can
try again.

### A recipe bundle will not save

- _Only the bundle's owner or an administrator can change it._ Save your version as a new bundle,
  or ask the owner. A bundle without an owner can be changed only by an administrator.
- _This workspace has as many bundles as it can hold. Delete one, then save again._ A workspace
  holds up to 50.
- _You do not have permission to save bundles._ An administrator gives you **Edit** for
  Productivity in **Settings › Access**.

### Regenerate says "Not regenerated"

**Regenerate**, beside a file that is missing or whose signature does not check out, writes
the file again from the finished steps of the task that made it. It writes the way the
agent would, so it needs the approval the agent's own write would need, and it never asks
you for one. When the file is not rewritten, the button turns red and C5 says why, in a
message and in the button's tooltip, which starts _Not regenerated:_. Most often, writing
the file needs an approval the agent does not have: give that agent the approval (see
[Permissions](/c5/security/permissions)) and press **Regenerate** again.
**Regenerate all missing files** says how many files it could not rewrite, for the same
reason. It also leaves alone a source file in a task's Code Directory that differs from what the
step produced, because yours may be newer: _the project's file differs from this step's output and
may be newer. Regenerate this file on its own to replace it._ Regenerating that one file replaces
it, your changes included.

_No completed step output contains a file named …_ means no finished step of the task still
has that file in its answer, because an agent renamed it or the step was redone, so there is
nothing to write it from. Only the task's owner or an administrator can regenerate its
files. See [Files listed with an item](/c5/using-c5/library#files-listed-with-an-item).

### The code went into the task folder

Coding work puts its source in your first **Development Folder**, but C5 keeps it in the task's own
folder in some cases. Open the task and look for **Code Directory** in its details:

- **It is not there.** The task had no Code Directory. Either none is set on **Settings ›
  Locations**, someone switched **Code Directory** or **Write to repo** off, or C5 held the default
  back: the task includes untrusted content, an agent created it without saying what kind of work
  it is, it was made with `/c5 orch -i`, it is a scheduled task whose folder is not a permitted
  write directory, or an earlier run had already worked in the task's folder.
- **It is there, but the code is not in it.** Usually, writing there needed an approval the agent
  did not have, and the task notes say _It was kept in the task folder instead: …_ Give the agent
  the approval (see [Permissions](/c5/security/permissions)) and press **Regenerate**, or copy the
  files. If the task has read untrusted content (a document found by memory search counts), an
  approval does not help here: **Regenerate** still leaves the code in the task's folder, so copy
  the files. The other reason is that C5 has stopped using the folder: an administrator has taken it off
  the list, or a link now leads somewhere else. Then the details say _C5 does not use this folder
  now. New source goes to the task folder._, and the task notes give the reason and what to do.
- **The task notes say the folder does not exist.** It was moved or renamed, or its disk is not
  connected. Create it or connect the disk, and C5 writes there again from the next file. A note
  that names _the first Development Folder_ means the default: correct the list on **Settings ›
  Locations** for later tasks. A disk that is full or a folder C5 may not write to gives a note
  too.
- **The folder is, or was chosen through, a link** (a symbolic link). C5 stops using it when the
  link leads somewhere else than when you chose it, or when you chose it before an update and it is
  not on the **Development Folder** list. Edit the task or schedule: under **Code Directory** you see
  _C5 does not use this folder until you confirm it_ and where it leads now. If that is right, press
  **Use this folder again** and save. If there is no button, the line says why: usually you need an
  administrator, or the task has already started, so create a new one. For a schedule, the change
  counts from its next run.
- **It is a note, a report or a data file.** Those stay in the task's folder on purpose.

To choose the folder yourself, set it under **Code Directory** when you create the task or before
its work starts; it cannot be changed afterwards. For a schedule, an administrator adds the folder
to the **Write** list of **Permitted Directory Paths** in **Settings › Extensions**. The folder also
has to be the **Agent Working Folder** or a **Development Folder** in **Settings › Locations**, or
inside one of them. See
[Where a task's code goes](/c5/using-c5/productivity#where-a-tasks-code-goes).

### "Only an administrator can use a code directory outside the Development Folders …"

The task or schedule named a Code Directory that is not one of your **Development Folders**, the
**Agent Working Folder**, or a folder inside one of them. Pick one from the list, or ask an
administrator to add the folder on **Settings › Locations**. A paired phone gets the same answer,
even when it is signed in as an administrator: do it at the machine running C5. In chat the card
says _Task not created._ with the reason, and comes back so you can change the folder.

### "The code directory … does not exist"

A folder you name must already be there, so that a mistyped path does not make a new one. Check
the spelling, connect the disk it is on, or create the folder first. _… is a file, not a folder_
means the path leads to a file: give the folder it is in.

### "The code directory cannot be changed once the task's run has started"

A task keeps the folder it started with, so that its files do not end up in two places. To use
another folder, create a new task.

### My document is not found

Agents find your own documents only in the folders listed under **QMD Data Folders** on
**Settings › Locations**. Check, in order:

1. **The folder's status.** The card shows a badge for each folder (see
   [below](#a-folder-on-settings-locations-shows-a-problem)).
2. **The file.** C5 reads text files, PDF, Word, Excel, PowerPoint, and the text in pictures and
   scans. It skips very large files, hidden files, and most files named like a password or key.
3. **The last sync.** A file added since then is not in the search yet: an administrator can press
   **Sync Now**. If **Auto Sync** is at **Never**, nothing new is read until someone does.
4. **The task.** **QMD Enabled** must be on. Its activity log says what the search found.
5. **The words.** The search before a step looks for the words of the task's title, goal and
   description. Name the thing the document is about.

The full list is in
[When a document is not found](/c5/tools/memory-search#when-a-document-is-not-found).

### The text in an image or scan is not found

Look at the note under the folder on **Settings › Locations**, and check:

- **The format.** C5 reads PNG, JPG, WebP, GIF and scanned PDFs, not HEIC or TIFF. Export the
  picture as JPG or PNG.
- **The language and the picture.** C5 recognises English, and printed text far better than
  handwriting. A straight, sharp scan helps.
- **The switch.** **Read text in images and scans** must be on.
- **The computer.** On Windows, and on Linux without a working sandbox, C5 cannot read pictures.

See [When an image or scan is not
found](/c5/tools/memory-search#when-an-image-or-scan-is-not-found).

### My images are not described

The line under **Describe images with your vision model** on **Settings › Locations** says why.
Most often no vision model is set up, the app that runs it is not open, the model is not on this
computer, or it is a cloud model other than the one that was allowed. [Reading the status](/c5/tools/memory-search#reading-the-status) explains each line, and
[Set up a model to describe images](/c5/tools/memory-search#set-up-a-model-to-describe-images) has
the steps.

### A folder says "still to be read"

C5 reads large files, scans and images in the background, one at a time, and that can take many
hours in a big folder. Leave C5 running and the number goes down. What failed for a reason that may
pass is tried again by itself. If the number does not change for a day, press **Sync Now** and read
the folder's note again.

### An image was left out

_… left out: they look like they hold passwords or keys_ means C5 found something like a password,
a WiFi key or a PIN in the picture. It cannot be found by search. If it holds nothing secret, write
the words you need in a text file next to it.

_… not opened: their names say that they hold passwords or keys_ goes by the file's name, or by a
folder named `secret`, `secrets` or `credentials`. If that is wrong, rename the file or move it. See
[Passwords in pictures](/c5/tools/memory-search#passwords-in-pictures).

### A folder on Settings › Locations shows a problem

Under **QMD Data Folders**, each saved folder has a badge with the reason below it:

- **Not found**: the folder was moved or renamed, its drive is not connected, or it is now empty,
  which looks the same as an unplugged drive. Connect the drive and C5 picks it up at the next
  sync. What it had read before is kept meanwhile. To drop what was read from a folder you emptied,
  take it off the list.
- **Not allowed**: C5 does not read from there, for example the top of the startup disk (on Windows,
  of any drive), your home folder itself, a hidden folder or a system folder. The reason says which.
  List a folder of documents instead.
- **Failed**: read the reason. On a Mac, _C5 is not allowed to read this folder_ usually means
  macOS is holding it back: allow C5 under **System Settings › Privacy & Security › Files and
  Folders**, then press **Sync Now**.
- **No files**: nothing in a format C5 reads was found there.
- _PDF and Office files and images are not read on this computer_: there is no operating-system
  sandbox to open them in, or the program that reads them does not start. The rest of the note says
  which. In the second case press **Sync Now**; if that does not help, restart C5, and then install
  the newest version. Text files in the folder are read either way.

On the **Development Folder** card, _C5 cannot use this folder now: it does not exist_ means the
folder was moved or renamed, or its disk is not connected. Create it, connect the disk or correct
the line; the warning goes away when you come back to the window. Until then new code stays in each
task's own folder. The warning can also name a file or a broken link in the folder's place: do what
it says. Administrators see it, at the machine running C5.

If that card says C5 uses fewer folders than you listed, the others are not ones C5 allows (see
[Locations](/c5/configuration/settings#locations)) or are listed twice. All the badges are in
[Reading the status](/c5/tools/memory-search#reading-the-status).

### "Task created, but its pipeline hand-off failed …"

You may see this after **Create Task**: _Task created, but its pipeline hand-off failed.
The pipeline will start on its own within a few minutes._ The task was saved; only the
request that starts its work did not get through. You do not need to do anything. If you
created the task in another column, its work already started when you created it. If you
created it in **To Do**, C5 starts the work itself within a few minutes.

Leave the task in **To Do** until then. C5 starts it only while it is in **To Do** with
**AI Enabled** on: if you move it, turn AI off, archive it or delete it, C5 leaves it to
you.

If it is still in **To Do** after ten minutes, see
[Everything is queued and nothing starts](#everything-is-queued-and-nothing-starts).

### A sub-task never starts

A sub-task — a card with a yellow id badge — never starts on its own:

- **It is still in the Pending sub-tasks block** at the bottom of **To Do**. Nothing there
  runs. Drag it up into **To Do** to approve it.
- **It is approved, but AI is off.** Sub-tasks are created with **AI Enabled** off, and an
  approved one with AI off waits in **To Do** for people. Open it, turn **AI Enabled** on,
  and click **Save**; it is then picked up in the normal task order.

See [Sub-tasks](/c5/using-c5/productivity#sub-tasks).

### No sub-tasks appear

Orchestration only creates sub-tasks while **Create Sub-Tasks** is on in **Settings ›
General › Tasks**, and it is off by default. See
[the Tasks panel](/c5/configuration/settings#general-the-tasks-panel).

### "That task is not available …"

You followed a link to a task — for example the **Parent task** link on a sub-task's id
badge — that you cannot open: _That task is not available. It may have been removed, or you
may not have access to it._ The task was removed, or it is one you are not allowed to see:
out of the box, a member sees only the tasks they own, and a task with no owner is seen
only by administrators. Nothing else changes; ask its owner or an administrator if you need
it. See [Whose work you see](/c5/configuration/workspaces#whose-work-you-see).

### Everything is queued and nothing starts

Open [Monitor](/c5/using-c5/monitor) → **Queueing**.

If nothing is moving, check that you have a working model provider, that you have not hit
a budget limit, and that no task is waiting on your approval.

**Hermes Agent or PicoClaw is your only coordinator.** By default C5 sends them chat only,
never task steps or scheduled work, because C5 cannot check their own tools. If one of them
is the only coordinator under **Task Priority** (**Settings › Integrations › Coordinator
Priority**), tasks cannot run until you add another, such as an OpenClaw agent or a cloud or
local model. Their steps do not sit in the queue: each one fails, is tried again and again,
and its error says _C5 did not send this task to Hermes Agent_ (or _to PicoClaw_). The
administrators also get _C5 did not send work to Hermes Agent_ (or _to
PicoClaw_). See
[Hermes Agent and PicoClaw are used for chat only](/c5/configuration/agent-gateways#hermes-agent-and-picoclaw-are-used-for-chat-only).

**System Jobs shows only Expired.** That is normal after an update: a background job still
waiting 7 days after it was queued expires without running, and stays in the list. Expired
jobs never run. See [When work seems stuck](/c5/using-c5/monitor#when-work-seems-stuck).

**You cannot retry or delete a job.** Only an administrator can, on the machine running C5.

### Only one task step runs at a time

Open **Settings › General › Adaptive Parallel Agents**. **Concurrent Agents** is how many
steps may run at once on local models and gateways; **Cloud Concurrent Agents** adds steps
on paid providers, but only while a paid provider is **first** in **Task Priority**
(**Settings › Integrations › Coordinator Priority**). If a paid provider is connected but
not first, the cloud slider's card says so and it adds nothing. Hermes Agent and PicoClaw ahead
of it do not count, because by default C5 uses them for chat only. A cloud slider set to **Off** adds nothing either.

The **LLM Queue** badge on [Productivity](/c5/using-c5/productivity#the-llm-queue-badge)
shows what is in use: one pair behind a server icon for local models and gateways, and,
once a paid provider is first, a second pair behind a cloud icon. If the badge shows
**1/1** with a slider set higher, the slider is in automatic mode and C5 has backed off
— the card shows the live value — or a paid provider is not first.

### A schedule did not run

Schedules need C5 running. If your computer was asleep or off, the run was missed — C5
catches up when it wakes.

If C5 was running and it still did not fire, open the schedule's history for the error.

**A schedule with no owner never runs.** Every schedule, and every task it makes, belongs to
a person. Each time one with no owner comes due, C5 skips it and tells the workspace's
administrators, with **Schedule Failed:** and its title, and _Error executing schedule: This
schedule has no owner, so it did not run._ An administrator takes it over by editing or
resuming it. A schedule you cannot find at all may belong to someone else: out of the box, a
member's Schedules page lists only their own. See
[Who a schedule belongs to](/c5/using-c5/schedules#who-a-schedule-belongs-to).

## After untrusted content

Web pages, search results, files and pictures from the web and the answers of extensions
(MCP servers) can carry text written to steer an agent. Once a chat, task or schedule has
read some, C5 checks or skips the riskier things it does next, and a task's details show
**Read untrusted content: N sources**. For a news or research schedule that is the usual
case. **After untrusted content**, in **Settings › Extensions**, sets how strict this is,
and only an administrator using C5 on the machine itself can change it. The entries below
describe its default, **On (recommended)**. See
[After untrusted content](/c5/security/guardrails#6-after-untrusted-content).

### "Not run after untrusted content"

A scheduled run that had read untrusted content came to an action that needs a person's
approval. Scheduled work never waits for one, so the run skipped it, finished without it and
said what was not done. The run's owner gets one notification for the run, in **Tool
Activity**, with two buttons:

- **Allow for this run** first lists every action the run skipped, with its full details
  and secrets hidden, then lets exactly those run, each once, in that run only, within a
  day.
- **Re-run step** puts those steps back in the queue so they run again with what you
  allowed.

The run's owner or an administrator can use them. A task you start yourself waits for your
answer instead. If an action should run every time, give the agent an **Always** for that
exact file, address or command (see [Permissions](/c5/security/permissions)): it still
applies after untrusted content, except for a file that runs as code or a hidden file, or
after a safety scan flagged what the run read. See
[Skipped, not stopped](/c5/using-c5/schedules#skipped-not-stopped).

### A task or schedule could not search

After untrusted content, every search is checked before it is sent:

- **The Guardian checks each search first**, and a search it blocks is not sent.
- **A search may be at most 256 characters**, counting every query in it, and about 1,000
  characters in all. A longer one is refused, and the agent searches again with fewer words.
- **A secret** in a search, a web address or an extension call is blocked, whatever the
  data-loss setting. Personal information such as an email address in a search follows
  your data-loss setting, which by default blocks it in tasks and schedules and masks it in
  chat.
- **With Guardian Vetting off** (**Settings › Budget**, administrators only), tasks and
  schedules still search with C5's own web search: C5 checks each search itself and skips
  one that carries a web address in any form (a plain site name such as `bbc.co.uk` is fine),
  a code-like string, an unusually long number, a secret, or personal information such as an
  email address or a phone number. The run is told to search again with a few plain words,
  so news and research usually carry on. Several model names run together in one search,
  such as `8Gen3 A18Pro M4Max`, can trip this check. After content a safety scan flagged
  as a likely injection, every search is skipped instead.
- **Those searches go only to Brave Search or Keyless (DuckDuckGo)**, never to **xAI Grok
  Web Search**, which hands a search to a model that can open pages. If xAI is your only
  search provider, they report that search is unavailable: an administrator can turn on
  another in **Settings › Extensions**, or turn **Guardian Vetting** back on.
- **A search tool from an extension**, such as a SearXNG or Brave MCP server, is skipped
  in tasks and schedules while Guardian Vetting is off, because its server could be
  anyone's.
- **Under Strict**, scheduled work skips every such search, so news and research schedules
  may produce less.

In chat, with Guardian Vetting off, you are asked before each such search instead. See
[When Guardian Vetting is off](/c5/security/guardrails#when-guardian-vetting-is-off).

### A task or schedule skipped a command or a web address

After untrusted content:

- **A command** still runs on its grant, but only after the Guardian checks it, and with no
  network at all (see
  [A command an agent runs cannot connect](#a-command-an-agent-runs-cannot-connect)). As
  always, it changes files only in the task's folder, or in the task's Code Directory when
  it has one.
- **An address the work was not given** — one the agent guessed or built, rather than one a
  search returned, a page linked to, or a person wrote in the task — is checked by the
  Guardian before it is opened. After content a safety scan flagged as a likely injection,
  it is not opened at all, and the agent is told to follow a link it was given.
- **With Guardian Vetting off**, tasks and schedules skip both, and chat asks you instead.
- **On a computer with no operating-system sandbox** (Windows, Linux without a working
  bubblewrap, or the **Shell sandbox** setting switched off), tasks and schedules never run a
  command, and after untrusted content chat does not run one either. See
  [Without an operating-system sandbox](/c5/security/egress-gateway#without-an-operating-system-sandbox).

**Tool Activity** shows what was refused, under the tool's name. See
[What changes once work has read it](/c5/security/guardrails#what-changes-once-work-has-read-it).

### A page was withheld

**Prevent Prompt Injection** is on in **Settings › Guardrails**, as it is from the start. The page
or answer holds text that looks like an attempt to give your agents orders, so C5 left out the
passage, or all of it, and told you. If you trust the page, tell the agent, in a chat or in a task
you started, to read it again. C5 asks you, and after your approval the agent gets the page, marked
as suspicious. Scheduled work cannot ask, so the page stays withheld there. See [Prevent Prompt
Injection](/c5/security/guardrails#prevent-prompt-injection).

## Performance

### Everything is slow

Check [Monitor](/c5/using-c5/monitor) → **Health**. If your fleet is large, your computer
may be overloaded — try running fewer agents. See [Your agent fleet](/c5/agents/fleet).

### "3D office paused" or "3D office not available"

The **Virtual Office** needs your browser's 3D graphics (WebGL). Everything else in C5 works
without them; the **Agent Network** and the memory graph are then drawn flat.

- **3D office paused.** Your browser draws 3D without the graphics card, which would freeze C5
  for seconds at a time. **Render it anyway** shows the office all the same, until you close the
  tab.
- **3D office not available.** The browser gave the office no 3D graphics, or took them back.
  Select **Try again** if the card offers it. Otherwise reload the page.

If the card keeps coming back, turn on hardware acceleration (some browsers call it graphics
acceleration) in your browser's settings and restart the browser. In a virtual machine or over a
remote desktop there may be no graphics card for it to use.

### Running out of disk space

**Open Monitor → Database only if you suspect the databases.** They are usually not what
filled the disk. The bulk is almost always downloaded models and caches. They sit in five
folders under your C5 folder (`~/.growther` by default), outside the databases entirely:

| Folder | What it holds | Typically | If you delete it |
| --- | --- | --- | --- |
| `qmd/` | The memory-search engine, its three models (in `qmd/cache/qmd/models/`), its search index of your folders with a daily copy of it (`index.sqlite.bak`), and C5's own checked copies of the models (in `qmd/model-view/checked/`) | about 2.3 GB, and up to about 2.3 GB more for the checked copies on a disk that cannot clone files. `growther cache show` does not count the copies | To free model space, delete only `qmd/cache/qmd/models/`: C5 downloads the models again at its next start, unless downloads are off. Deleting all of `qmd/` also deletes the search index: C5 reads your folders again in the background at its next start, and memory search finds nothing in them until then. See [What is safe to delete](/c5/configuration/data-location#what-is-safe-to-delete) |
| `classifier/` | The local classifier's model | about 812 MB | Downloaded again while the classifier is on. Delete it from **Settings › Classifier** instead — see below |
| `speech/` | The offline speech model | about 60 MB | Downloaded again at the next start while **Built-in (on-device)** voice is on |
| `cache/` | Working files | varies | Recreated as needed |
| `lib/` | Unpacked runtime libraries | varies | Unpacked again at the next start |

Delete these folders only while C5 is stopped. "Unless downloads are off" means the egress
posture is **Offline**, or C5 was started with one of the `GROWTHER_*_NO_AUTO_DOWNLOAD`
switches; on such an install a deleted model stays gone until you place it again.

**To remove the local classifier's model, use Settings › Classifier.** An administrator,
signed in at the machine itself (not from a paired phone), can press
**Delete the model (… MB)** on the card while the classifier is off, or
**Turn off and delete the model** in the question that turning it off asks. (For an
unfinished download the button reads **Delete the partly downloaded model**, and for a
model placed as a link to a file elsewhere, **Remove the link to the model**.) Turning it off first is what keeps C5 from downloading it again.
If your organisation's policy keeps the classifier on, the delete is refused, because C5
would only download the model again. See
[Delete the model](/c5/tools/local-classifier#delete-the-model) for who can delete it and
what is removed.

`growther cache show` reports what each folder is using, and
`growther cache relocate --to <path>` moves all five to another disk without touching your
work. If the databases really are the problem, shortening how long history is kept is the
biggest lever — see [Backups and recovery](/c5/security/backups).

## Costs

### I spent more than expected

Open [Ops](/c5/using-c5/ops) and look at spending by task and by model.

The usual culprits are a frequent schedule, a large fleet, or an expensive model doing
simple work. Set a budget so it cannot happen again.

### Sparring Mode or a rewritten prompt does nothing

Both are tried with a model provider that gives its model no tools. OpenClaw, Hermes Agent and
command-line agents have tools of their own, so they are not used. Add a cloud provider or a local
model server. For **Sparring Mode**, also check in **Settings › Budget** that it is on and how much
of its monthly limit is used, and that **Auto-Propose Variants** is on in **Settings › Learning**.
See [Sparring Mode and its limit](/c5/using-c5/ops#sparring-mode-and-its-limit).

## Email and backups

### C5 sends no email

**Settings › Alerts** says what is missing.

- _C5 cannot send email yet: no mail server is set up._ Follow
  [Set up email](/c5/cli/environment#set-up-email).
- **Nothing says so, but no mail arrives.** Check the address under **Notification Email**, then
  press **Send test email**. If the test says _Sent_, look in the spam folder. If it says _Not
  sent_, the reason follows, and [Set up email](/c5/cli/environment#if-the-test-email-is-not-sent)
  says what to do about each.
- **Some notifications come only in C5.** Mail is for warnings and errors about C5 itself, at most
  one of each in five minutes. A task or schedule that failed is not mailed.

### "Database Backup Failed" or "Hourly Backup Failed"

C5 could not write a backup of one of its databases. The notification gives the reason: most often
the disk is full, or C5 may not write to the backup folder. Free some space, or choose another
folder in **Settings › Storage**. C5 tries the nightly backup again every minute and tells you at
most once an hour, so when the notifications stop, a backup has worked. See
[Backup settings](/c5/security/backups#backup-settings).

### "Backup Location Fallback"

C5 could not reach the backup folder you chose, for example because its disk or network share is
not connected, and wrote the backup to its own default folder instead. Connect the disk, or choose
another folder in **Settings › Storage**. C5 looks for backups in both places when it needs one.
See [Choose where backups go](/c5/security/backups#choose-where-backups-go).

### GitHub: "Backups are paused", "Backup refused" or "Backup not complete"

_Backups are paused_ means the GitHub account is not fully set up; the box names what is missing.
_Backup refused_ means C5 held the whole backup back, and gives the reason. The usual ones are a
repository that others can read, or a file that looks like a secret. _Backup not complete_ means a
part did not get there, and says which. See
[Backing up to GitHub](/c5/security/backups#backing-up-to-github).

_Something other than this C5 added, changed or deleted this on GitHub_ means that another C5 or a
person wrote to the repository. Undo that change on GitHub, or use **Change Remote** to give this C5
an empty repository of its own.

_Everything but the databases was backed up_ and _Nothing was backed up_ are followed by the reason,
most often that **git-lfs** is not installed. See
[Sync Databases](/c5/security/backups#sync-databases).

### "Only the install owner (an administrator of the Default workspace) can do this"

Your C5 has several workspaces, and what you pressed copies the data of all of them: a backup to
GitHub, the second place for backups under **Settings › Enterprise › Enterprise storage**, or the
import of Claude, Codex or Antigravity sessions. An administrator of another workspace cannot do it.
Ask an administrator whose account is in the **Default** workspace.

## Serious problems

### Document search found less after C5 repaired its index

The search index of your documents can be damaged, for example by a power cut. C5 checks it
at every start, about once a day while it runs, and when an agent's search meets the damage, and
repairs it by itself. Your own files are never changed.

If C5 could repair the index where it is, nothing is missing. If it had to put a new index in its
place, it then reads your **QMD Data Folders** again, also when **Auto Sync** is at **Never**. Until that has
finished, some documents may not be found, and search by meaning can take longer to be complete than
search by word. If a folder is on a disk that is not connected, connect it, so that it can be read
again.

C5 keeps the damaged index beside the new one, in `~/.growther/qmd/cache/qmd/`, as
`index_corrupt_` and a number, and tidies up older copies by itself. If you need the space, you can
delete these files once search works again. They hold the text of your documents as it was then.

**If searches keep failing**, for example with _database disk image is malformed_, the repair may
still be waiting for the search engine to finish other work, such as reading a large folder. Or it
could not be finished. Check your free disk space first: C5 needs about as much as the index takes,
because it makes the new one before it lets go of the old one. Free some space and restart C5, which
tries again at once. Without a restart it tries again after an hour, then after six hours, then once a
day.

### C5 says the .git folder of a backup is damaged

C5 keeps each GitHub backup in a hidden `.git` folder. If a power cut or a full disk damaged it, C5
sends nothing and names the folder in the message. Your files are not affected. Rename the `.git`
folder that the message names, then connect the backup again with an empty repository, or with the one
it used before.

### C5 says a database is damaged

C5 checks its databases every night and repairs a damaged one at the next start. These notifications go
to administrators.

**"Database Index Auto-Repaired"** — nothing is missing, and there is nothing to do.

**"Database damaged: restart C5"** — restart C5 soon, with **Settings › System › Restart C5**. C5 repairs
the database during that start. With a large database this can take some minutes: do not stop it. If the
message says that the disk is too full, free some space first. In most cases what you do until the
restart is kept. If the message says that the file can no longer be read, new work may be lost: do what
the message asks, and then restart at once.

**"Database damaged: C5 is restarting"** — C5 can no longer read the file, and restarts by itself to put
a copy in its place. Wait until C5 is back, then read the next notification.

**"Database damaged"** — C5 could not prepare the repair, and changed nothing. The message gives the
reason. Free some disk space if that is the cause. C5 checks again the next night.

**"Database Salvaged"** — C5 copied what it could read of the damaged database into a new file and uses
that now. If something is missing, the message says how much and from which tables. You can go on
working. You do not need to restart C5 again.

**"Database Restored from Backup"** — C5 put the backup that the message names in the place of the
damaged database. You can go on working. You do not need to restart C5 again. What was added after that
backup may be missing: look at your latest tasks and settings.

With v2026.12.31 or earlier, restart C5 after either of these two messages, before you go on working.

After both, C5 keeps the damaged file in a folder whose name begins with `.pre-restore-`, beside your
databases. The notification names it. Keep it until you are sure nothing is missing.

**"Database Repair Not Done"** — C5 changed nothing, and the database is still damaged. The message gives
the reason. Often the disk has no room: the repair needs free space of about twice the size of the
database. If your backups are on another disk or a share, connect it. Then restart C5, and it tries again.

**"Database Corruption — No Backup"** — C5 can no longer read the database, and found no good backup. Do
not stop C5 yet, because it may not start again with this file. Copy out what you still need. If the
message lists folders that were _Not searched_, connect that disk or share: your backups may be there.
Then stop C5 and put the newest one back with `growther restore`, as in
[Restore one of C5's own backups](/c5/security/backups#restore-one-of-c5s-own-backups), or restore a
copy of your own.

**C5 does not start, and its output says "FATAL: repository.db is corrupt and auto-heal could not
restore a verified backup"** — the message can name any of C5's four databases. Nothing was
deleted. C5 kept the damaged file next to the database. Put a backup in its place with
`growther restore`, as in
[Restore one of C5's own backups](/c5/security/backups#restore-one-of-c5s-own-backups).

**Your work is gone after a restart, and nothing told you** — C5 may have found a database it could
not open and put a backup in its place, or started with an empty one. Look in the data folder for a
file with `.corrupt.` in its name: that is the damaged database. Keep it, and see
[When C5 restores a database by itself](/c5/security/backups#when-c5-restores-a-database-by-itself).

A damaged database often means a failing disk or a disk that was full. Check it before you go on.

### Encryption stopped, or C5 names a copy of your data

These messages follow turning **Encrypt Repository Database** on or off in **Settings › Storage**.

**"Encryption toggle failed: …"** — the change was not made, and your database is as it was before.
The message gives the reason. Free some disk space if that is the cause, restart C5, and try again.
If it says that _not every row could be carried over_, run `growther doctor` and send its output to
[support](/c5/troubleshooting/getting-help).

**"A copy of your data holds more than C5 shows"** — C5 may have been stopped in the middle of the
change, or you deleted something since. A copy from before it holds entries that the database in use
does not have. The notification names the copy. Look whether tasks or documents are missing. If
nothing is missing, or only what you deleted yourself, delete the copy. Otherwise put the copy in place:

1. Stop C5: `growther stop`.
2. Open the folder the copy is in. Move `repository.db` out of it and keep it. If
   `repository.db-wal` and `repository.db-shm` are there, move them with it.
3. Rename the copy to `repository.db`. If there are files with the name of the copy and `-wal` or
   `-shm` at the end, rename them to `repository.db-wal` and `repository.db-shm`.
4. Start C5: `growther start`.

What you added since the change is only in the files you moved away, so keep them.

**"C5 cannot read a copy of your data"** — there is a copy from such a change, and C5 cannot tell
what is in it. It may be damaged, so do not put it in the place of `repository.db`. If no tasks or
documents are missing, delete it; otherwise keep it and ask [support](/c5/troubleshooting/getting-help).

C5 never deletes these copies by itself. A copy from before the encryption can be read by anybody
who has the file.

### "Integrity check failed"

> **Danger**
> The program on disk is not the one Growther.si signed. Stop using it, reinstall from
> the official installer, and if it fails again ask for help before running it. See
> [Verifying releases](/c5/security/verifying-releases).

### "C5 could not finish updating its database"

After an update, C5 brings its databases up to date. This notification, which administrators get,
means one step did not work. Your data is kept and C5 goes on running, but that step and the ones
after it are missing, and some of them make C5 more secure, so do not leave it like this. C5 tries
again at every start.

1. Do what the notification says. Usually that is to install the newest version and restart C5. If
   the disk is full, free some space on it (see [Running out of disk
   space](#running-out-of-disk-space)) and restart C5.
2. When it works, the notification closes by itself.
3. If it does not, run `growther doctor` on the computer C5 runs on, and send
   [support](/c5/troubleshooting/getting-help) the line that starts with **Schema**.

For two of its databases C5 does not start when this happens, so there is no notification. Run
`growther doctor` then: its **Schema** line says which one it is and what to do.

### An update broke something

Go back to the previous version:

```bash
growther rollback
```

If you are going straight back to v319 from v320 or v322, also switch off **Local
classifier** under **Settings › Extensions** in v319. After any rollback, the older version
may warn that a database is newer than it knows. That is expected. See
[Go back to the older version](/c5/getting-started/updating#go-back-to-the-older-version).

Then tell us what happened. If C5 crashed, [send the crash
report](/c5/troubleshooting/crash-reports); otherwise see [Getting
help](/c5/troubleshooting/getting-help). To see what an update changes on purpose, read [What
happens on the first start after an
update](/c5/getting-started/updating#what-happens-on-the-first-start-after-an-update).

### I think I lost data

Do not keep working in that install — that can overwrite what is recoverable.

C5 keeps automatic backups. Stop C5 and put one back with `growther restore`: see
[Restoring](/c5/security/backups#restoring) for the steps. The command keeps the databases you have
now, so you can go back to them.
