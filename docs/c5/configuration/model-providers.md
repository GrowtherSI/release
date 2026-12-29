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

These steps are for a provider that needs an API key. For a model on your own computer, see
[Running models on your own computer](#running-models-on-your-own-computer).

Keys go in one text file, `c5.yaml`. Settings has no field for them; only LM Studio's token has one,
on its card. Put the key in the file first, then turn the provider on: a provider whose key is missing
cannot be turned on.

1. Get a key from the provider's website (see [Where keys come from](#where-keys-come-from)).
2. On the computer running C5, go to **Settings › Integrations** and click **Open Config** at
   the top. `c5.yaml` opens in a text editor: **TextEdit** on macOS, **Notepad** on Windows,
   `nano` in a terminal window on most Linux desktops, or another text editor where `nano`
   cannot be started. Only an administrator, at that computer, can use this button. You can also
   [open the file yourself](#opening-the-key-file-yourself).
3. Find the line with your provider's key name (the table below). Paste the key between the
   two quotation marks:

   ```yaml
   ANTHROPIC_API_KEY: "paste-your-key-here"
   ```

   If the line is not there, copy another one, then change its name and its value.
4. Save the file: **Cmd+S** on macOS, **Ctrl+S** on Windows. In `nano`, press **Ctrl+O**, then
   **Enter**, then **Ctrl+X**. C5 reads the key at once; you do not need to restart it.
5. Back in **Settings › Integrations**, turn on the switch on the provider's card. It takes
   effect at once, without **Save**. If the key is missing, the switch stays off and a message
   names the key.
6. Read the card. **Connection Validated** means that C5 has your key and the provider has not
   refused it. **Connection Failed** gives the reason. The card updates by itself, usually within
   a minute.

| Provider | Key names in `c5.yaml` |
| --- | --- |
| **Alibaba Cloud Qwen** | `ALIBABA_API_KEY` (or `DASHSCOPE_API_KEY`) |
| **Amazon Bedrock** | `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` |
| **Anthropic Claude** | `ANTHROPIC_API_KEY` |
| **Cohere** | `COHERE_API_KEY` |
| **DeepSeek** | `DEEPSEEK_API_KEY` |
| **Google Gemini** | `GEMINI_API_KEY` |
| **Groq** | `GROQ_API_KEY` |
| **Meta** | `META_API_KEY` |
| **Mistral** | `MISTRAL_API_KEY` |
| **Moonshot Kimi** | `KIMI_API_KEY` (or `MOONSHOT_API_KEY`) |
| **MS Azure** | `AZURE_OPENAI_KEY`, `AZURE_OPENAI_RESOURCE` and `AZURE_OPENAI_DEPLOYMENT` |
| **OpenAI** | `OPENAI_API_KEY` |
| **OpenRouter** | `OPENROUTER_API_KEY` |
| **xAI Grok** | `XAI_API_KEY` |

**MS Azure needs three lines.** `AZURE_OPENAI_RESOURCE` is only the first part of your Azure
address: for `https://my-company.openai.azure.com`, write `my-company`. `AZURE_OPENAI_DEPLOYMENT`
is the name you gave the deployment; it can be any name. Add these two lines yourself. A
project endpoint is not enough on its own.

**Who may do this.** Only an administrator at the computer running C5 can turn a provider on or
off. The last one that is on cannot be turned off. If agents or settings still use the one you turn
off, C5 names them and asks first: **Keep enabled** or **Disable anyway**. Your organisation can limit which providers
are allowed; one it leaves out cannot be turned on.

**If C5 starts with the same key in its environment**, that value is used instead of the one in
the file. See [Environment variables](/c5/cli/environment).

### If C5 uses a key stored in its database

A provider's card can say that C5 uses a key from its own database, for example _C5 uses an API key
for OpenAI that is stored in its database, not the one in c5.yaml._ No page of C5 stores a key there,
but a script can. The card shows the note only when there is such a key, and never shows the key.

For a cloud provider the stored key counts first, so a new key in `c5.yaml` has no effect while it is
there. For LM Studio, Ollama, llama.cpp and Inferencer it is the other way round: the environment and
`c5.yaml` count first.

To use the key in `c5.yaml` instead:

1. Put the right key in `c5.yaml` first. C5 cannot bring back what it removes.
2. On the card, choose **Remove it** (**Remove them** when there are several).
3. Read the question. It says what C5 uses afterwards. Choose **Remove**.

The provider stays on, and a request that is already running finishes with the old key. With no other
key, a cloud provider answers with an error until you add one. Only an administrator at the computer
running C5 can remove a stored key. See
[Secrets and keys](/c5/security/secrets-and-keys).

### Opening the key file yourself

The file is in the `config` folder of your C5 folder. C5 creates it the first time it starts.

| System | How to open it |
| --- | --- |
| **macOS** | In **Terminal**: `open -e ~/.growther/config/c5.yaml`. In Finder, choose **Go › Go to Folder…** and enter `~/.growther/config` |
| **Windows** | Press **Windows+R** and enter `notepad %USERPROFILE%\.growther\config\c5.yaml` |
| **Linux** | In a terminal: `nano ~/.growther/config/c5.yaml` |

If you moved your C5 folder, `growther home show` says where it is. See
[Config files](/c5/configuration/config-files) for what else is in the file.

### What the card shows

A cloud provider's card shows **Today's Spend**, **Month's Spend** and **Latency**. While the
provider is on, **Configure** opens its **Config** tab, and **Documentation** opens the
provider's own website. OpenRouter's card shows your account's credits and usage as well; its
routing settings are on its Config tab, see
[OpenRouter routing settings](#openrouter-routing-settings).

While a provider is on, C5 checks its connection every few seconds, and the card shows the
result. After you change a key in `c5.yaml`, wait a moment and read the card again.

**Which models a provider lists.** A cloud provider lists the models its own listing named
the last time C5 asked it. Before the first answer, after a failed one, or without a key,
the model pickers fall back to C5's built-in list. MS Azure lists only the deployment you
configured. For your agents, OpenRouter lists the models you picked under **Model
Selection** on its **Config** tab. The classifier's model list is the exception: it offers
every model OpenRouter itself lists (see
[What the classifier's questions carry](#what-the-classifiers-questions-carry)).

### Searching your Claude Code, Codex or Antigravity sessions

Three cards have a second part with a switch of its own: **Claude Code** on **Anthropic Claude**,
**ChatGPT Codex** on **OpenAI**, and **Google Antigravity** on **Google Gemini**. It has nothing to do
with the API key above. While it is on, C5 copies that program's past sessions on this computer
into its [memory search](/c5/tools/memory-search), and looks for new ones every 24 hours.

- It is off by default, and acts at once, without **Save**.
- C5 also copies that program's sign-in token, if it finds one, into `c5.yaml`. It never uses it to
  send requests to a model.
- Turning it off empties that line in `c5.yaml` and stops the search in those sessions. The copies
  already made stay in the `imports` folder of your C5 folder; delete them there if you do not want
  them.
- Only an administrator of the **Default Workspace** can switch it, at the computer running C5.

## Where keys come from

An **API key** is a long password that lets a program use a service on your behalf. You
get one from the provider's website, usually in a section called API keys or Developers.

> **Warning**
> Treat an API key like a password. Anyone who has it can spend money on your account.
> Never paste one into a chat message or an email.

Your keys stay on your own computer, and C5 sends each one only to the provider it belongs to.
`c5.yaml` is a plain text file that only your user account can read. It is not encrypted, so
keep it out of shared folders. To keep a key in your operating system's keystore instead, see
[Secrets and keys](/c5/security/secrets-and-keys).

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

C5 works with **LM Studio**, **Ollama** and **llama.cpp**, and with your own Hugging Face
text-generation server on the **Hugging Face | Inferencer** card. To connect one:

1. Start the program, and load or download a model in it.
2. In **Settings › Integrations**, find its card.
3. If the program runs at its usual address, leave **Base URL** as it is. If not, enter the
   address and click **Save**. You can do this while the provider is off.
4. Turn on the card's switch. If C5 has no address, no key and no answer at the usual address,
   the switch stays off and a message asks for the **Base URL**.

| Program | Usual address | Key, only if the program asks for one |
| --- | --- | --- |
| **LM Studio** | `http://127.0.0.1:1234/v1` | `LMSTUDIO_API_KEY` |
| **Ollama** | `http://127.0.0.1:11434/v1` | `OLLAMA_API_KEY` |
| **llama.cpp** | `http://127.0.0.1:8080/v1` | `LLAMACPP_API_KEY` |
| **Hugging Face \| Inferencer** | Hugging Face's cloud. For your own server, enter its **Base URL** | `INFERENCER_API_KEY` |

These keys go in `c5.yaml` as well. For LM Studio, paste the token on its card instead; see
[If LM Studio asks for a token](/c5/configuration/lm-studio#if-lm-studio-asks-for-a-token).

Not sure what is running? At the bottom of the tab, **Check
addresses** under **Local Providers** asks each of these addresses, or the ones you saved, and
shows which ones answer and with which models. It does not look at other ports. The addresses
themselves are shown only to people who may open **Settings**, here and in the first-run setup.

**How to write the address.** For LM Studio, Ollama and llama.cpp, the plain address is enough:
`http://127.0.0.1:11434` and `http://127.0.0.1:11434/v1` both work. For an Inferencer server of your
own, enter the address exactly as the server needs it: C5 uses it as written. An address must start
with `http://` or `https://`. Otherwise nothing is saved, and C5 says what is wrong.

Using LM Studio? See [LM Studio](/c5/configuration/lm-studio) to store its token, open its app from C5
and keep its model loaded between turns.

### Options on a local provider's card

Change what you need, then click **Save** at the top of the tab. **Base URL** can be changed at any
time, the other options only while the provider is on.

| Option | Default | What it does |
| --- | --- | --- |
| **Base URL** | The usual address | Where C5 reaches the program. It must start with `http://` or `https://`. A new address is used at once. C5 refuses link-local addresses and those of cloud metadata services |
| **Auto-Start Gateway** | Off | Starts the program when C5 starts, unless it is already running |
| **Model Arguments (Auto-Start)** | Empty | llama.cpp and Inferencer only: what to start the program with, such as `-m models/model.gguf -c 4096`. New arguments apply the next time the program starts |
| **Timeout** | Empty | How long C5 waits, in whole seconds, at least 1. Empty means up to 9 minutes for a reply to begin, 9 minutes between its parts and 30 minutes for the whole reply. A number replaces all three. On the Inferencer card it limits only the whole reply |
| **Agent Profiles** | On | Adds the agent's profile to its instructions, so that the model answers as your agent |

**Launch** opens the program's own web page. llama.cpp has one, and so does an Inferencer server
of your own; it shows while the provider is connected.

**About Auto-Start.** It applies from the next start of C5, while the provider is on. C5 starts
the program on this computer only, at the port in **Base URL**, and starts nothing for an
`https` address. C5 does not stop a program it started: it keeps running when you turn
Auto-Start off, and usually after C5 itself stops. When C5 cannot find the program,
administrators get the notification _Auto-Start did not find_ with its name. If the program is
installed, add a line to `c5.yaml` with its full path, under the name `LMSTUDIO_BIN`,
`OLLAMA_BIN`, `LLAMACPP_BIN` or `INFERENCER_BIN`, and restart C5.

**Who may change them.** The address, the model arguments and Auto-Start can be changed only by
an administrator at the computer running C5. Everyone else, and a phone paired through Remote
Control, sees them read-only with the reason. The other options are an administrator's too. Anyone
else who can open the tab sees them read-only.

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
- **Work without tools.** While **Tool Use** is off, PicoClaw gets no work at all, chats included. If
  it is the only coordinator you turned on, nothing answers until you turn on another or turn **Tool
  Use** on. See [PicoClaw and Tool Use](/c5/configuration/agent-gateways#picoclaw-and-tool-use).

## The order C5 tries them in

**Coordinator Priority** is in **Settings › Integrations**, with columns for **Chat
Priority**, **Task Priority** and **System Priority**. Every provider and gateway that is
turned on appears in each column. C5 uses the first one, and moves down the list when it
cannot answer. For tasks your order is the starting point: C5 also moves a kind of work to a
lower one when that one keeps giving better results. In a chat, a coordinator you pick in the chat
panel's header goes first for that chat.

To change an order, drag a provider or use its arrows, then click **Save**. Saving changes only
the order; each provider's own card turns it on or off. Only an administrator at the computer
running C5 can do either.

**Fast Failover**, under the three columns, sets how long C5 keeps trying one coordinator before
it uses the next. It is on by default, at 15 minutes; you can choose **6m**, **15m**, **1h** or
**2h**. It works between any two coordinators, so it needs a second one turned on, and it covers
tasks, background work and chat replies that C5 has to try again. It does not stop a call that is
running. With it off, C5 still moves on, but only after every retry has failed.

## Config tabs and optimizers

Each gateway or model provider you turn on in **Settings › Integrations** adds a **Config**
tab at the end of the Settings tab bar, marked with that provider's icon. Hover the icon to
read its name, such as _OpenClaw Config_, _Hermes Config_ or _LM Studio Config_. A Config tab
holds that provider's own settings. The OpenClaw, Hermes and PicoClaw Config tabs open only
for an administrator, and not from a device paired through Remote Control; anyone else sees a
note saying so. The others are saved by an administrator. Anyone else who can open one can look at
the settings, but not change them.

**Save** stores only what you changed on the tab. If a tab cannot load what is stored, it says so
and **Save** stays off; press **Retry**.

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

A tick box that is greyed out has no known model behind it; the note beside it says what to set
first. A model you untick is not used for pictures. The pictures in your **QMD Data Folders** follow the
same order, and there a model that is not on this computer also needs **Allow a cloud vision
model**; see [Images and scans](/c5/tools/memory-search#images-and-scans).

### Models and reply settings

The Config tab of a cloud or local provider holds these. OpenRouter's tab is laid out
differently; see [OpenRouter routing settings](#openrouter-routing-settings).

- **Complexity Routing**: a model for each level of task difficulty. A blank level uses the
  default model.
- **Fast / Cheap Requests**: a model for short, frequent work such as task titles and
  categories. Blank changes nothing.
- **Default model** (cloud providers): used for every request that the two above do not cover.
  **Let … pick** leaves the choice to the provider. Local providers have the **Preferred Model
  Pool** instead: one list for all of them, in order, of which C5 uses the first model that is
  loaded.
- **Sampling** fields, such as **Temperature**, **Top P** and the longest reply. A blank field uses
  the provider's own value. A change applies from the next request.

**How long a reply may be** when you leave the field blank:

| Provider | Limit in tokens |
| --- | --- |
| OpenAI, Groq, xAI Grok, DeepSeek, Moonshot Kimi, Meta, Alibaba Cloud Qwen, Mistral | 4,096 |
| Anthropic Claude | 16,000, or 64,000 for a reply shown as it is written |
| MS Azure, Cohere, Google Gemini, Amazon Bedrock | The provider's own |

**Some models refuse some options.** C5 then leaves the option out instead of letting the request
fail; the help text of each field names the rule. Reasoning models, for example, usually take no
temperature.

- **MS Azure**: a deployment's name does not say which model it runs. If Azure refuses an option,
  C5 repeats the request without it and remembers that.
- **Amazon Bedrock**: the ARN of an application inference profile does not name its model either. C5
  asks AWS which model is behind it; see [below](#amazon-bedrock-inference-profiles).

### Amazon Bedrock inference profiles

You can use an application inference profile that you made in AWS: enter its ARN as **Default model** or
under **Complexity Routing**. C5 asks AWS once which model is behind it, and then applies that model's
rules, so that **Temperature**, **Top P** and **Top K** are sent where the model takes them.

For this the AWS key needs the permission `bedrock:GetInferenceProfile`. Without it, requests still
work, but those three fields are not sent.

After you press **Save**, **Models behind your inference profiles** on the Amazon Bedrock Config tab
lists each profile with _runs_ and the name of its model. It is there only when you use such a
profile. If C5 does not know the model, it says why:

| Message | What to do |
| --- | --- |
| _The AWS key may not read it: it needs the permission bedrock:GetInferenceProfile._ | Add the permission to the key's user or role in AWS |
| _AWS refused the key itself: …_ | Correct `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` in `c5.yaml` |
| _AWS does not know this profile in the region set for Amazon Bedrock._ | Check the ARN and the region |
| _AWS did not name one model for it._ | Nothing. C5 goes on without the three fields |
| _AWS did not answer. C5 asks again within a minute._ | Wait. If a firewall limits what this computer can reach, allow `bedrock.<region>.amazonaws.com`, with your own region |

For the ARN of a provisioned or imported model, C5 cannot look up the model. It then sends the longest
reply you set and no other sampling field.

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

**Blank numbers and hidden values.** A blank number field means that Hermes uses its own default:
the setting is not in Hermes's file. A field you clear stays on the form until you leave the tab;
after that, add it back under **YAML**. Values whose name says they are secret, such as a key,
token or password, are hidden until you show them. **YAML** shows the whole file as it is.

## OpenRouter routing settings

While OpenRouter is turned on in **Settings › Integrations**, Settings has a tab for its
routing settings. The tab is labelled **Config**, with OpenRouter's icon; hover it to read
_OpenRouter Config_. (Each provider and gateway you turn on can add a **Config** tab of its
own, so look for the icon.) The settings are grouped as **Auto-Router & Models**,
**Complexity Routing**, **Provider Preferences**, **Hardware & Data** and **Plugins**, and
**Raw JSON** shows the whole file, `openrouter_config.json`. Nothing applies until you
press **Save**, which is for administrators.

### Price caps

**Max Prompt Price** and **Max Completion Price**, under **Provider Preferences**, are in US
dollars per million tokens. They are hard limits: OpenRouter uses only providers at or
below them, and a request fails when no provider is that cheap. **0** means free providers
only. A negative or non-numeric entry is saved as no limit.

**A stored 0 that nobody has confirmed waits for you.** C5 leaves it out of chat and task
requests, and **Provider Preferences** says so: _Not applied to chats and tasks: Max Prompt
Price is 0, which allows free providers only. …_ Choose **Keep 0 as the limit** or **Clear the
0**, then **Save**. Saving another setting does not confirm it.
Questions the classifier sends to an OpenRouter model apply a stored 0 either way, so they
use free providers only.

### Other settings

- **Model Selection**: the models to use, in order. _A request carries at most three: the
  agent's own model first, then the next ones in this order._ The models you pick here are
  also the OpenRouter models your agents can choose from. They are not the classifier's
  choice: its list offers the models OpenRouter lists that it could choose, and choosing
  one there never adds it here or changes the order a chat or task tries. A chosen model that
  OpenRouter no longer lists is marked **Not in the catalog**, a withdrawn `:free` version
  included. A note above the list offers to remove such models.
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
not this tab was ever saved.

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

### If OpenRouter requests fail

A price cap below the price of the model a request is routed to makes that request fail. Check
**Max Prompt Price** and **Max Completion Price** on the **Config** tab, and confirm or clear a
stored 0 there.

## When a provider fails

The usual causes:

- **The key is wrong.** Copy it again — trailing spaces are a classic. If a new key in `c5.yaml`
  changes nothing, see [If C5 uses a key stored in its database](#if-c5-uses-a-key-stored-in-its-database).
- **The key expired or was revoked.** Make a new one.
- **You are out of credit.** Check your account with the provider.
- **The provider is down.** Check their status page.
- **You hit a rate limit.** C5 slows down and retries by itself.

To check a key again, open **Settings › Integrations** and read the provider's card:
**Connection Validated**, or **Connection Failed** with the reason. If the key needs changing,
click **Open Config**, change it in `c5.yaml` and save the file. C5 checks the new key by itself,
usually within a minute. See [Adding a provider](#adding-a-provider).

**A coordinator that keeps failing is tried last.** When 3 of its last 5 answers come back
as an error or empty, or 3 of its last 5 attempts get a server error, a refused connection
or a dead gateway, C5 moves it to the end of the order for a while: a minute at first,
doubling each time it fails again, up to 15 minutes. A good answer, the time running out, or
restarting C5 ends that. Hover a chip for why and
for how long:

- **Skipped — repeated failed generations**: its answers came back empty or broken.
- **Tried last — repeated gateway errors**, in amber beside its status: its gateway answered
  with server errors, refused the connection, or was down. Its status check can still
  answer, so the card may read **Online** at the same time. It is still tried, after every
  other coordinator.

When both apply, only **Skipped** is shown. See
[Choosing models](/c5/agents/model-routing#when-a-model-is-unavailable).

### When a provider fails in the middle of an answer

An answer that uses tools asks the model several times. If the provider fails on the way, C5 goes on
at the next one in your list. When the agent has already changed something with a tool, such as a file
or a message sent, the next provider is given what was done, so that nothing is done twice.

Sometimes that is not possible: when the work ran in Hermes Agent or PicoClaw, when an agent that was
asked for help had changed something, or when the connection was cut between a change and its result.
C5 then does not start the answer again. It names the tools that were used, and a task waits for you.
Look at what was done, then approve a retry or move the card.

If C5 itself is restarted in the middle of a step, the step begins again. What OpenClaw does with its
own tools, C5 does not see.

## Where to go next

- [Choosing models](/c5/agents/model-routing) — match the model to the job.
- [OpenClaw and Hermes](/c5/configuration/agent-gateways) — agent gateways, and what C5
  sends them.
- [Budgets](/c5/using-c5/ops) — keep spending under control.
