---
title: Model providers
description: Connect the SI models your agents think with, including local ones, and tune OpenClaw and Hermes Agent from their Config tabs.
order: 2
---

# Model providers

A **provider** is a source of SI models. C5 needs at least one before it can do anything.

You are not locked into a single company. You can connect several and use them for
different jobs.

## Adding a provider

1. Go to **Settings**.
2. Open the **Integrations** tab.
3. Pick the provider you want.
4. Paste in your API key.
5. Click **Save**.

C5 checks the key immediately and tells you if it does not work.

**OpenRouter is set up differently.** Its card in Integrations has no key field: C5 reads
its key from your `.env` file. The card shows whether the connection works, and the
account's credits and usage. Its routing settings have a tab of their own; see
[OpenRouter routing settings](#openrouter-routing-settings).

**Which models a provider lists.** A cloud provider lists the models its own listing named
the last time C5 asked it. Before the first answer, after a failed one, or without a key,
the model pickers fall back to C5's built-in list. MS Azure lists only the deployment you
configured. For your agents, OpenRouter lists the models you picked under **Model
Selection** on its **Config** tab. The classifier's model list is the exception: it offers
every model OpenRouter itself lists (see
[What the classifier's questions carry](#what-the-classifiers-questions-carry)).

## Where keys come from

An **API key** is a long password that lets a program use a service on your behalf. You
get one from the provider's website, usually in a section called API keys or Developers.

> **Warning**
> Treat an API key like a password. Anyone who has it can spend money on your account.
> Never paste one into a chat message or an email.

Your keys are stored encrypted on your own computer and are only ever sent to the
provider they belong to. See [Local encryption](/c5/security/encryption).

## Using many providers at once

Connecting more than one is a good idea:

- **Different strengths.** Some models are better at some things.
- **Different prices.** Cheap models for easy work, strong models for hard work.
- **A backup.** If one provider goes down, C5 can use another.

See [Choosing models](/c5/agents/model-routing) for how to match jobs to models.

## Running models on your own computer

You can run models locally with no outside service at all. This means:

- **No cost per use**
- **Nothing leaves your machine**
- **It keeps working with no internet**

The trade-off is that local models are usually less capable than the best paid ones, and
they need a reasonably powerful computer.

To connect one, choose the local option under **Integrations** and point C5 at where your local
model is running. C5 checks the connection and lists the models it finds. Using LM Studio?
See [LM Studio](/c5/configuration/lm-studio) to keep its model loaded between turns.

## Gateways

A gateway is a service that gives you many models through a single key. If you use one,
connect it like any other provider and C5 will list everything it offers.

This is a simple way to try lots of models without signing up everywhere.

## What needs a cloud or local model

OpenClaw, Hermes Agent and PicoClaw are agent gateways, not model providers: they run agents
that keep tools of their own (see [OpenClaw and Hermes](/c5/configuration/agent-gateways)).
Some of C5's work goes only to a model with no tools of its own (a cloud provider, OpenRouter
included, or a local model), and some of it never to Hermes Agent or PicoClaw. If you use only
agent gateways, add at least one cloud or local model as well; with OpenClaw alone, part of
this work still runs, as below. A cloud or local model is needed for:

- **Reading web pages.** While the quarantined reader is on (the default), an agent that reads
  a web page gets a summary written by a separate model with no tools (see
  [The quarantined reader](/c5/security/guardrails#the-quarantined-reader)). C5 uses the first
  cloud or local model in **Coordinator Priority**, looking first in the column for the work
  at hand. With none, it can use OpenClaw's tool-free reader agent, which an administrator
  adds from the OpenClaw **Config** tab: **Harden**, then **Add C5's Tool-Free Web Reader
  Agent**. C5 reads a page with that agent only after OpenClaw confirms, for every page, that
  it has no tools at all. Hermes Agent and PicoClaw never read web pages. With neither, agents
  get no text from a web page they read (the result says why), and scheduled news and
  research finish from search results alone.
- **Pictures from the web.** An image from the web, or any image looked at in work that has
  read untrusted content, is shown only to a cloud or local model that can see images, never
  to a gateway agent. Without one, an agent's request to look at it is refused with the
  reason, and a picture you attach or analyse gets a note of its type and size made without
  AI instead (or is refused, when an administrator has turned
  [**Summarise Untrusted Files Without AI**](/c5/configuration/settings#tools) off).
- **Tasks and C5's background work.** By default C5 sends Hermes Agent and PicoClaw only
  chat, because it can neither turn off nor check their own shell, code and web tools. A task
  step, including one of a schedule, goes to the next coordinator under **Task Priority**
  instead, and C5's own background work (checking new skills, reviews, quality evaluations,
  practice runs) to the next under **System Priority**. If the only coordinators in one of
  those columns are Hermes Agent, PicoClaw or both, that work cannot run until a cloud or
  local model, or OpenClaw, is turned on. See
  [Hermes Agent and PicoClaw are used for chat only](/c5/configuration/agent-gateways#hermes-agent-and-picoclaw-are-used-for-chat-only).

**Coordinator Priority** is in **Settings › Integrations**, with columns for **Chat
Priority**, **Task Priority** and **System Priority**. Every provider and gateway that is
turned on appears in each column. Only an administrator can turn one on or off, or change the
order.

## Config tabs and optimizers

Each gateway or model provider you turn on in **Settings › Integrations** adds a **Config**
tab at the end of the Settings tab bar, marked with that provider's icon. Hover the icon to
read its name, such as _OpenClaw Config_, _Hermes Config_ or _LM Studio Config_. A Config tab
holds that provider's own settings. The OpenClaw, Hermes and PicoClaw Config tabs open only
for an administrator, and not from a device paired through Remote Control; anyone else sees a
note saying so.

On the OpenClaw and Hermes Agent tabs, a row of **optimizer** buttons sits above the
settings: **Harden**, **Performance**, **Reliability** and **Quality**. Each one checks the
gateway's configuration for one kind of problem. A number on a button is how many
suggestions it has; a green tick means every check passes. Hover a button to see what it
looks for.

To use a suggestion:

1. Open the provider's **Config** tab.
2. Select an optimizer button that shows a number. Its suggestions open below the buttons.
3. Every fix starts ticked. Untick any you do not want; **Deselect all** clears them all.
4. Select **Apply**. The fixes go into the form, but nothing is written yet.
5. Select **Save** to write the configuration.

Some suggestions have no tick box and say _⚠ Manual action required_: they explain
something for you to change, and **Apply** never changes it. A few carry a button of their
own, such as **Archive & Clean**, which acts as soon as you select it. While the raw text
on the tab does not parse, **Apply** is refused and says why. On the Hermes tab it is also
refused while the raw text holds edits you have not saved.

### Which models look at pictures

A provider's Config tab lists its models under **Vision Capabilities** (on the OpenClaw, Hermes and
PicoClaw tabs, its agents). A tick means that C5 may show that model pictures. Models the provider
itself reports as able to see images are ticked already, with a small sparkle beside them. Change a
tick yourself and **override** shows beside the name; the arrow next to it, _Reset to auto_, takes
your change back. Click **Save** when you are done.

When a picture has to be looked at and the model at work cannot see it, C5 picks another:

1. A model **you ticked** comes first.
2. Otherwise C5 uses a detected one, but only if the app that runs it has just shown that it runs on
   this computer.
3. A detected model in the cloud, on your network, or that C5 cannot confirm gets only the pictures
   of a chat or task that already runs on it. To let C5 pick it for others too, press **Use for
   images** beside it and click **Save**.

A model you untick is not used for pictures. The pictures in your **QMD Data Folders** follow the
same order, and there a model that is not on this computer also needs **Allow a cloud vision
model**; see [Images and scans](/c5/tools/memory-search#images-and-scans).

### OpenClaw

OpenClaw's suggestions tune the gateway itself, such as its web search caches, model
fallbacks and session upkeep.

Some suggestions are about how OpenClaw works with C5, such as the lean health-ping agent and
the tool-free web reader agent; see
[OpenClaw and Hermes](/c5/configuration/agent-gateways#suggestions-on-the-openclaw-config-tab).
C5 can also hand its own tools to OpenClaw agents; see
[Tools for gateway agents](/c5/tools/what-tools-do#tools-for-gateway-agents).

### Hermes Agent

The **Hermes Config** tab's optimizers look for what most often goes wrong when one Hermes
gateway serves several profiles: watchdog limits that stop the gateway while it starts up,
sessions that are never pruned, caches with no limit, and missing fallback providers,
secret redaction or stall guards.

The tab also looks inside Hermes's own folder and adds what it finds:

| Suggestion | What it means |
| --- | --- |
| **Archive & Clean Native-Inputs Media Cache** (**Performance**) | Cached media files that Hermes reads through at every start, which can freeze the gateway and trap it in a restart loop. Its **Archive & Clean** button copies them to the `backups` folder in the Hermes home, then removes them |
| **Remove Stale Gateway & Update Lock Files** (**Reliability**) | Lock and restart markers left behind. **Remove Stale Files** clears them |
| **Prune & Compact Oversized Profile Databases** (**Performance**, advice only) | Profile databases over 500 MB, with the `hermes` commands that shrink them |
| **Recent Watchdog Crash-Loop Fires Detected** (**Reliability**, advice only) | Hermes's watchdog stopped the gateway recently. Apply the watchdog fix and clean the media cache, then restart the Hermes gateway |

Like the rest of the tab, the two buttons work only for an administrator.

## OpenRouter routing settings

While OpenRouter is turned on in **Settings › Integrations**, Settings has a tab for its
routing settings. The tab is labelled **Config**, with OpenRouter's icon; hover it to read
_OpenRouter Config_. (Each provider and gateway you turn on can add a **Config** tab of its
own, so look for the icon.) The settings are grouped as **Auto-Router & Models**,
**Complexity Routing**, **Provider Preferences**, **Hardware & Data** and **Plugins**, and
**Raw JSON** shows the whole file, `openrouter_config.json`. Nothing applies until you
press **Save**, which needs permission to edit settings.

### Price caps

**Max Prompt Price** and **Max Completion Price**, under **Provider Preferences**, are in US
dollars per million tokens. They are hard limits: OpenRouter uses only providers at or
below them, and a request fails when no provider is that cheap. **0** means free providers
only. A negative or non-numeric entry is saved as no limit.

**A stored 0 waits for you.** An earlier version of this tab showed a stored 0 as blank, so
a 0 could be saved without anyone seeing it. Until you confirm such a 0, C5 leaves it out
of chat and task requests, and **Provider Preferences** says so: _Not applied to chats and
tasks: Max Prompt Price is 0, which allows free providers only. …_ Choose **Keep 0 as the
limit** or **Clear the 0**, then **Save**. Saving another setting does not confirm it.
Questions the classifier sends to an OpenRouter model apply a stored 0 either way, so they
use free providers only.

### Other settings

- **Model Selection**: the models to use, in order. _A request carries at most three: the
  agent's own model first, then the next ones in this order._ The models you pick here are
  also the OpenRouter models your agents can choose from. They are not the classifier's
  choice: its list offers the models OpenRouter lists that it could choose, and choosing
  one there never adds it here or changes the order a chat or task tries.
- **Allow Fallbacks**: whether OpenRouter may use a backup _provider_ for the same model
  when the first is unavailable (true by default). It is not about fallback models; those
  are the Model Selection list.
- **Sort Strategy**: **Price**, **Throughput** or **Latency**, or **-- (Balanced)**.
  **Global Sort Partition** ranks the providers of every model in the list together, and
  needs a sort strategy: while Balanced it is off and nothing is sent for it.
- **Data Collection**: **deny** routes only to providers that do not collect your data. It
  is not Zero Data Retention, a stricter OpenRouter filter you set in **Raw JSON** as
  `"zdr": true`.
- **Response Healing**: OpenRouter repairs malformed JSON in a reply, only for replies that
  are not streamed and were asked for as JSON.
- **Middle-out compression** has no control on the tab: set `"middle_out_compression": true`
  in **Raw JSON**, and chat and task requests carry OpenRouter's context compression.

**A reply is asked for as JSON only where the work needs one**, for every agent, whether or
not this tab was ever saved. Up to v329, once the tab had been saved, a request from an agent
whose name contains `planner` was always asked for JSON, which broke the plans and routing
answers C5 reads line by line; such plans now work as with every other provider.

### Provider lists and plugins

- **Provider Order**, **Allowed Providers** and **Ignored Providers** take OpenRouter
  _provider_ slugs — who serves a model, such as `deepinfra` or `together` — not who made
  it. The tab shows them; set them in **Raw JSON** as `"order"`, `"only"` and `"ignore"`.
- **Plugins**: the switches under **Plugins** turn a plugin on or off by its name (`"web"`,
  `"response_healing"`, `"context-compression"`). To give a plugin options, write it in
  **Raw JSON** as an entry with an `id`, such as `{"id": "web", "max_results": 3}`; to keep
  one off, give it `"enabled": false`. A save from the tab keeps such an entry with its
  options. Its switch shows whether the entry is on: on, unless it says `"enabled": false`.
  Flipping that switch changes only `enabled`, and keeps the options.
- **Web Search** (the `web` plugin), like an `:online` model, would search the web at
  OpenRouter, outside C5's allowlist and data-loss checks. So, by default, C5 takes both out
  of every request, whatever the switch shows: the model answers without searching, and
  agents can still search with C5's own web search. A model that only searches the web, such
  as Perplexity Sonar, is skipped, and the next model in line answers. Only an administrator
  can change this, with the same setting that keeps OpenClaw's own network tools off; see
  [Native network tools](/c5/configuration/agent-gateways#native-network-tools). Once it is
  changed, OpenRouter searches as configured, and the offline setting does not stop it; see
  [What offline does not cover](/c5/configuration/network#what-offline-does-not-cover).

### When a save is refused

If a value cannot be used, nothing is saved, and the message names the first problem, for
example _OpenRouter settings were not saved: sort must be one of price, throughput, latency,
exacto (got "fastest")._ While **Raw JSON** holds something that does not parse, the tab
says so and keeps the last valid settings.

### If C5 cannot read these settings

Your price caps and provider limits travel with every chat and task request to OpenRouter.
If C5 cannot read them at the moment of a request — the database did not answer, or what is
stored is not a settings object — it never sends that request without them:

- **It sends the limits it last read** since C5 started, so a passing fault changes nothing
  you would notice.
- **If it has not read them once since starting**, it refuses the request instead: _C5
  cannot read your OpenRouter routing limits (OpenRouter's Config tab in Settings), so it did
  not send this request: it never sends one without your price caps and provider limits.
  Check them in OpenRouter's Config tab in Settings._ The request is not retried on its own.

(That is the **Config** tab with OpenRouter's icon, the same place the classifier's notes
name.) C5 writes this to its log once per start, not once per request. If the refusal
persists, open the **Config** tab: if the tab cannot show your settings either, run
`growther doctor`.

**Fleet › Assignment** never erases these settings either. Giving agents an OpenRouter
model there saves it with the rest of OpenRouter's settings, so when C5 cannot read them
first, it changes nothing and says so: _Could not set M for OpenRouter: C5 could not read
its current settings, so it changed nothing._ The same holds for the local model pool.
Try again once the settings can be read.

### What the classifier's questions carry

The classifier's model list for OpenRouter (see
[A model from your providers](/c5/tools/local-classifier#a-model-from-your-providers)) offers
the models OpenRouter lists, read from OpenRouter's public list of models, with your key,
through your proxy if you set one. C5 reads it only where a classifier model from OpenRouter
could be chosen — **Models allowed from** at **Anywhere**, OpenRouter turned on, and your
organisation's policy allowing it — and offers only the models that policy's
`allowedModels` allows. C5 keeps the list for ten minutes. If it cannot read it, the list
shows only your **Model Selection** models and says so: _C5 could not read the models
OpenRouter lists, so this shows only those under Model Selection on its Config tab.
Choosing one here never changes that list._ Choosing or testing a classifier model never
changes these settings, and never changes which models a chat or task tries.

A classifier model chosen from OpenRouter is asked with your data collection, Zero Data
Retention and distillable-text settings, the provider order and the allowed and ignored
providers, quantizations, the sort, the price caps (a stored 0 included), and **Allow
Fallbacks** when it is false. It is never sent the fallback models or the plugins, and C5
asks OpenRouter to use only providers that support every part of the question. If C5 cannot
read these settings, it asks OpenRouter nothing they might rule out.

### If OpenRouter requests fail after an update

Up to C5 v326, the price caps and the sort were sent under names OpenRouter does not read,
so they had no effect. From v327 they work, so a cap below the price of the model a request
is routed to now makes that request fail. Check **Max Prompt Price** and **Max Completion
Price** on the **Config** tab, and confirm or clear a stored 0 there.

## When a provider fails

The usual causes:

- **The key is wrong.** Copy it again — trailing spaces are a classic.
- **The key expired or was revoked.** Make a new one.
- **You are out of credit.** Check your account with the provider.
- **The provider is down.** Check their status page.
- **You hit a rate limit.** C5 slows down and retries by itself.

To re-check a provider's key, open **Settings → Integrations** and save it again. C5 tests
the key as you save and tells you straight away if it does not work.

**A coordinator that keeps failing is tried last.** When 3 of its last 5 answers come back
as an error or empty, or 3 of its last 5 attempts get a server error, a refused connection
or a dead gateway, C5 moves it to the end of the order for a while: a minute at first,
doubling each time it fails again, up to 15 minutes. Saving the provider again does not end
that; a good answer, the time running out, or restarting C5 does. Hover a chip for why and
for how long:

- **Skipped — repeated failed generations**: its answers came back empty or broken.
- **Tried last — repeated gateway errors**, in amber beside its status: its gateway answered
  with server errors, refused the connection, or was down. Its status check can still
  answer, so the card may read **Online** at the same time. It is still tried, after every
  other coordinator.

When both apply, only **Skipped** is shown. See
[Choosing models](/c5/agents/model-routing#when-a-model-is-unavailable).

## Where to go next

- [Choosing models](/c5/agents/model-routing) — match the model to the job.
- [OpenClaw and Hermes](/c5/configuration/agent-gateways) — agent gateways, and what C5
  sends them.
- [Budgets](/c5/using-c5/ops) — keep spending under control.
