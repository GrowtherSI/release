---
title: Agent-S
description: Let C5 use Agent-S to plan longer jobs on your screen - what it needs, how to install it, and what is sent where.
order: 5
---

# Agent-S

**Agent-S** is a second way for C5 to work on your screen. It helps with goals that take several
steps, such as "open the report, export it as a PDF and close the program". It is optional: without
it, your agents use C5's own driver, described in [Computer use](/c5/tools/computer-use).

Agent-S is a free, open source program by Simular
([simular-ai/Agent-S](https://github.com/simular-ai/Agent-S), Apache 2.0). It does not come with
C5. You install it yourself, in a folder of its own.

## What it adds

With C5's own driver, the agent itself looks at the screen and decides on every click. With
Agent-S, the agent hands over a whole goal, and two models of your choice do the work:

- **The main model** looks at a picture of the screen and plans the next step.
- **The grounding model** finds the place on the picture where that step has to happen, such as
  the middle of the **Export** button.

Agent-S only plans. **C5 carries out every step itself**, with the permissions of the agent that
asked. Then it takes a new picture, and Agent-S plans the next step.

C5 carries out only these actions: click, double-click, right-click, move the pointer, drag,
scroll, type, press keys, and wait. The code that Agent-S writes is never run.

## What it needs

- **A Mac with [System Control](/c5/tools/computer-use) on and working.** C5 has System Control on
  macOS only, so Agent-S cannot be used on Windows or Linux. The card says so there.
- **Python 3.9 to 3.11.** Use 3.11. Agent-S cannot be installed with newer versions.
- **Tesseract**, a free program that reads the text on a picture.
- **Agent-S itself**: the Python package `gui-agents`, version 0.3.
- **A main model that reads pictures**, from one of these: Anthropic, OpenAI, Gemini, OpenRouter,
  Azure OpenAI, LM Studio, Ollama, llama.cpp or Inferencer. A cloud provider needs its key first;
  see [Model providers](/c5/configuration/model-providers#adding-a-provider).
- **A grounding model** that is made for finding places on a screen, on a server that works like
  OpenAI's, such as LM Studio. **UI-TARS-1.5-7B** is the recommended one.

## Set it up

You need to be an administrator, at the Mac that runs C5.

1. **Install Python 3.11 and Tesseract.** In **Terminal**, with [Homebrew](https://brew.sh):

   ```bash
   brew install python@3.11 tesseract
   ```

2. **Install Agent-S** in the folder `agent-s` of your home folder, where C5 looks first:

   ```bash
   python3.11 -m venv ~/agent-s && ~/agent-s/bin/python -m pip install "gui-agents==0.3.2"
   ```

3. **Start the grounding model.** In LM Studio, download UI-TARS-1.5-7B, load it, and start the
   server (see [LM Studio](/c5/configuration/lm-studio#connecting-lm-studio)). Another server that
   works like OpenAI's is fine too.
4. **Choose the two models.** Open **Settings › Guardrails**, go to **Computer Use (System
   Control)** and find the **Agent-S** card. Fill in the fields [below](#the-fields-on-the-card).
5. Press **Save**. C5 then checks everything Agent-S needs and shows the result on the card.
6. **Turn on System Control** in **Settings › Tools**, if it is not on yet.

When every line of the list on the card has a tick, C5 uses Agent-S by itself. The **ⓘ** beside the
card's name holds these steps in short, with a button to copy each command.

### The fields on the card

| Field | What to enter | Default |
| --- | --- | --- |
| **Use Agent-S** | **Automatic: when it has all it needs**, or **Off: only C5's own driver**. While it is off, the other fields are hidden | Automatic |
| **Main model's provider** | Where the main model runs | Not chosen |
| **Main model** | The name of a model that reads pictures, as the provider writes it. For Azure OpenAI, the name of your deployment | Empty |
| **Grounding address** | The address of the server with the grounding model, such as `http://127.0.0.1:1234/v1`. Not a key, a user name or a question mark in it | Empty |
| **Grounding model** | The name of the grounding model, as that server lists it, such as `ui-tars-1.5-7b` | Empty |
| **Grounding VLM** | A list of the models that read pictures on the local servers C5 found. Choosing one fills in the two fields above | |
| **Grounding width** and **Grounding height** | The size the grounding model answers in, see [below](#the-grounding-size). Whole numbers from 100 to 10000 | 1920 and 1080 |
| **Python with Agent-S (empty: C5 looks for it)** | Only when you installed Agent-S somewhere else: the full path of its Python or of its folder, starting with `/` or `~/` | Empty |

Only an administrator can change these, and not from a paired phone or tablet. A change counts from
**Save** on, without a restart.

### A key for the grounding server

If the server of your grounding model asks for a key, store it on the card:

1. Enter the **Grounding address** and press **Save**.
2. Paste the key into **Key for the grounding server** and press **Store key**.
3. C5 checks the list on the card again and says whether the server answers.

The key is used from the next run on, without a restart, and is never shown again. **Remove key**
deletes it. Only an administrator can do either, and not from a paired device.

C5 sends the key only to the address it was stored for: the same scheme, name and port. If you enter
another address, the key stays with the old one and the card says so; store the key of the new server.
There is one key, for one address. If the address is the one of a provider you have set up, for example
LM Studio, C5 uses that provider's key and the card says so instead of showing a field.

The server must take the key as a bearer token (`Authorization: Bearer`), as servers that work like
OpenAI's do. If the address starts with `http` and is on another computer, the card warns that the key
and the pictures of your screen cross the network unencrypted: use `https` there.

| The card says | What to do |
| --- | --- |
| **The server asks for a key** | Store one |
| **The server refuses the stored key** | Store the right one |
| **C5 could not read the key of this server** | The key is in a secret store that does not answer. Unlock or repair it |
| **The saved address is … now** | Somebody saved another address meanwhile. Check it and store the key again |

In a secret store, the key moves with your provider keys; see
[Secrets and keys](/c5/security/secrets-and-keys#the-key-of-an-agent-s-grounding-server).

### The grounding size

This is the size **the model** answers in, not the size of your screen. You enter it once for the
model; the shape of your screen does not matter.

- **UI-TARS-1.5-7B**: 1920 and 1080. C5 shows it each picture in a frame of that size.
- **UI-TARS-72B**: 1000 and 1000. It answers on a scale of 1000, whatever the picture's size.
- **Another model**: look in its own description.

With a wrong size, clicks miss: they land beside the button they were meant for.

## What the card says

Under the fields, the card says in one sentence how Agent-S stands:

- _Agent-S has everything it needs and plans the steps._
- _Agent-S is not set up. C5's own driver is used._ No model is chosen yet.
- _Agent-S is waiting for one thing: …_, or for several, with their names. _Until then C5's own
  driver is used._
- _Agent-S is turned off._

Below it is a list with a tick or a cross on each line. A line with a cross says what to do, with a
command to copy where one helps.

| Line | What C5 looks at |
| --- | --- |
| **System Control on this Mac** | System Control is on, running, and has the tools Agent-S needs |
| **Agent-S installed** | The package `gui-agents` is there, in version 0.3 |
| **Python 3.9 to 3.11** | The Python it is installed in is one Agent-S works with |
| **Tesseract installed** | The program is there |
| **Main model** | A provider and a model are chosen, and the provider has a key. C5 does not check here whether the model reads pictures |
| **Grounding server answers** | The address answers |
| **Grounding model** | That server lists the model, and the model reads pictures |

Press **Check again** after you change something outside C5, such as an installation or a server you
started.

**Where C5 looks for Agent-S.** First in `~/agent-s`, then in the Python 3.9 to 3.12 it finds on
your `PATH` and in the usual folders of Homebrew and MacPorts. If yours is elsewhere, enter it under
**Python with Agent-S**. C5 looks at nothing while Agent-S is off, and, unless an administrator has
the card open, not before both models are chosen. After that it looks at most once a minute, so the
panel in **Settings › Tools**, which names the driver in use, can be up to a minute behind.

## Try it

In a chat, ask for something harmless that takes a few steps:

> Open the Calculator and work out 12 times 7.

C5 asks before it acts, and you can watch each step on the screen. **Stop** in the chat ends it.

When all is in place, agents that may use System Control are told to prefer Agent-S for a goal of
more than one or two actions. For a single click they use C5's own driver. Only one goal runs at a
time on a computer.

## Approvals

Agent-S has no permission of its own. C5 asks for the goal first, and then for every picture and
every action as if the agent did it itself, with the same rules as in
[Staying in control](/c5/tools/computer-use#staying-in-control):

- Each picture and each action uses up one use of an **Always Allow** limited to **10 uses**.
- An address it types needs its host on **System Control allowed hosts**.
- If you deny an action, or C5 refuses one, Agent-S stops there.

A picture of the screen counts as untrusted content, because anything can be on it. What happens
next depends on **After untrusted content** in **Settings › Extensions**:

| Choice | In a chat | In tasks and schedules |
| --- | --- | --- |
| **On** (the default) or **Strict** | C5 asks you before each step after the first picture, even with an **Always Allow** | Agent-S is not used. C5's own driver is held to the same rule: it can do no more once it has looked at the screen |
| **Observe only** or **Off** | An **Always Allow** counts as it does elsewhere | Agent-S can be used, with an **Always Allow** limited to **1 hour** or **10 uses** |

> **Warning**
> Leave **After untrusted content** on. With **Observe only** or **Off**, text on a web page or in an
> email that is open on your screen can steer the work with nobody asked, and not only for Agent-S.

## What is sent where

- **Pictures of your whole screen**, and the goal, go to the two models you chose, and nowhere else.
  Close what those models should not see.
- **If both models run on this computer, nothing leaves it.**
- **With a cloud model as the main model**, that provider gets a picture for every step.
- **Your provider keys never reach Agent-S.** It can connect only to C5, which passes its questions on
  to the chosen model and adds the key. C5 sends a provider's key only to that provider's
  address, and the key stored on the card only to the address it was stored for; see
  [A key for the grounding server](#a-key-for-the-grounding-server).
- **Agent-S runs closed off** from the rest of the computer: it cannot read your home folder, apart
  from its own installation, and it cannot start other programs, apart from its Python and Tesseract.
- **While C5 is offline**, a model that is not on this computer is not asked.
- **Your organisation's policy** applies: a provider or model it does not allow is not used.

> **Warning**
> Agent-S also has a command of its own, `agent_s`. If you start that yourself, it runs the code its
> model writes, and none of C5's protections apply to it. C5 never uses that command.

## What it costs

Each step usually asks the main model twice and the grounding model once for each place it has to
find, with pictures each time. A goal of ten steps is then about twenty requests to the main model.

The cost is part of the provider's spend, such as **Today's Spend** on its card in **Settings ›
Integrations**. It counts toward your spending limit, and Agent-S stops when a limit that blocks is
reached. In a task it also counts toward the task's own limits, which C5 checks after each step of
the task. A grounding server that is not one of C5's providers has no price in C5.

## When it ends

Agent-S ends when it says that the goal is reached or cannot be reached. It also ends:

- after 25 steps. The agent can ask for more, up to 50;
- after 15 minutes of planning. The time it waits for your answer does not count;
- when its model gives three plans in a row that C5 cannot use;
- when you press **Stop**, stop the task, or turn System Control off;
- when you give the task another goal;
- when the spending limit is reached, or an action is refused.

If it ends before the goal is reached, the agent is told why and can go on with C5's own driver. In a
task, the log says which driver was used, such as _System Control: C5's own driver is used._ In a
chat, the answer says it.

## Turn it off

Choose **Off: only C5's own driver** under **Use Agent-S** and press **Save**. System Control goes on
with C5's own driver. To remove the program as well, delete the folder `~/agent-s`.

## If something goes wrong

**The list says that Python is not one gui-agents works with.** Install Python 3.11 and do step 2 of
[Set it up](#set-it-up) again. If the folder `~/agent-s` is already there, delete it first.

**Installing `gui-agents` fails.** This is usually a Python that is too new. Check with
`~/agent-s/bin/python --version`: it must say 3.9, 3.10 or 3.11.

**"The server does not answer."** Start the server, and compare its address with **Grounding
address**. LM Studio's server is started on its **Developer** page.

**"The server does not list …"** Load the grounding model on that server, or enter its name as the
server writes it.

**"The server asks for a key."** Store it under **Key for the grounding server** on the card; see
[A key for the grounding server](#a-key-for-the-grounding-server). For LM Studio, store its token in
**Settings › Integrations** instead; see
[If LM Studio asks for a token](/c5/configuration/lm-studio#if-lm-studio-asks-for-a-token).

**"… does not read pictures."** Choose a grounding model that does. If you are sure that it does, tick
it under **Vision Capabilities** on the provider's Config tab; see
[Which models look at pictures](/c5/configuration/model-providers#which-models-look-at-pictures).

**"… did not take the request. It may not read pictures."** The main model or the grounding model
refused what C5 sent. Choose a model that reads pictures.

**"… refused the key."** or **"… is not on …"** The provider does not accept the key in `c5.yaml`, or
does not have a model of that name. Correct the key, or the name on the card.

**Clicks land beside things.** Check **Grounding width** and **Grounding height**, and that the
grounding model is one made for finding places on a screen.

**It is never used in a task or a schedule.** That is the default. See [Approvals](#approvals).

**"Agent-S reached its limit of … steps."** or **"Agent-S reached its time limit."** Give it a smaller
goal, or split the work into parts.

**"Agent-S asked for something C5 does not do."** The step was not one of the actions
[above](#what-it-adds). The agent goes on with C5's own driver.

**"Another task is using Agent-S on this computer now."** Wait for that work to end, or stop it.

## Where to go next

- [Computer use](/c5/tools/computer-use) — turning System Control on, and staying in control.
- [Guardrails](/c5/security/guardrails#3-system-control-guardrails) — System Control's safeguards.
- [LM Studio](/c5/configuration/lm-studio) — running the grounding model on your own computer.
- [Model providers](/c5/configuration/model-providers) — keys for the main model.
