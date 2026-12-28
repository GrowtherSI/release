---
title: Quickstart
description: Run your first C5 task in about five minutes.
order: 3
---

# Quickstart

This page walks you through your first real task. It takes about five minutes.

Before you start, make sure you have [installed C5](/c5/getting-started/installation).

## Step 1 — Start C5

```bash
growther
```

C5 prints the address it is running on. Open `http://localhost:4299` in your browser to
use the app.

> **Tip — Controlling C5 from your browser**
> Once running, you rarely need to return to your terminal. Click the **Options** menu (`⋮`) at the bottom of the left sidebar to **Restart** or **Quit** C5 anytime. If the server is ever stopped or offline, that same menu (and the offline recovery screen) gives you a green **Start C5** button to wake or launch C5 back up in one click.

## Step 2 — Set up your profile

The first time you open C5, it greets you with **Welcome to Growther.si C5**. A short
video, **Quick Tutorials Overview**, opens on top of it to show you how C5's video
tutorials work (see [Video tutorials](#video-tutorials) below). Watch it, or close it and
pick **Remind me next visit** or **Dismiss**.

1. Click **Setup Profile**, or click anywhere on the welcome screen.
2. Enter your name and choose an icon.
3. Under **Authentication**, choose how you sign in — **Passkey**, **Password** or **Pin** —
   and set it up. For a passkey, your browser asks to create one; for a password or a PIN,
   C5 opens a small window to type it in.
4. Click **Save**. It stays greyed out until the sign-in method you chose is set up.

This first account is C5's administrator, and every administrator needs a sign-in method of
their own. For this account that is a passkey, a password or a PIN — any one of them — so
**None** is not offered here. If you try to close the **Profile** window before one is set
up, C5 asks you to choose one and set it up first. If you cancel the passkey your browser
offers, you can pick **Password** or **Pin** instead and save as usual. See
[Who counts as an administrator](/c5/security/permissions#who-counts-as-an-administrator).

Next, the **Growther.si C5 Onboarding** window walks you through the rest, one step at a
time: **Introduction**, **LLM Integration** (Step 3 below), **Agent** (name your main agent
and set its rules), and **Review Settings**. If you choose OpenClaw or Hermes Agent, there is
one more step, **Provisioning Workspaces**. Click **Next** to move on, and **Finish** at the
end. If C5 cannot save your setup, it says why and stays on the last step.

## Step 3 — Connect a model

C5 needs a **model** to think with. A model is the SI brain behind your agents. C5 does
not lock you into one — you choose. You connect the first one on the **LLM Integration**
step: **Next** stays greyed out there until C5 finds at least one of the providers you
ticked.

**With an API key** — a cloud provider such as OpenAI, Anthropic Claude or OpenRouter:

1. Get an API key from the provider's website. It is usually on a page called **API keys**.
2. On the **LLM Integration** step, tick the provider. Its card says _No active LLM
   detected_, because C5 has no key for it yet.
3. Click **Open Config** on the card. Your key file, `c5.yaml`, opens in a text editor:
   **TextEdit** on macOS, **Notepad** on Windows, and `nano` in a terminal window on most
   Linux desktops.
4. Find the line with your provider's name, such as `OPENAI_API_KEY: ""`. Paste your key
   between the two quotation marks:

   ```yaml
   OPENAI_API_KEY: "paste-your-key-here"
   ```

5. Save the file. On macOS press **Cmd+S**, on Windows **Ctrl+S**. In `nano`, press
   **Ctrl+O**, then **Enter**, then **Ctrl+X**.
6. Go back to C5. Within a few seconds the card says _Key found, not tested_, and **Next**
   works.

**With a model on your own computer** — LM Studio, Ollama or llama.cpp: start that program
first, then tick it. No key is needed. See
[Running models on your own computer](/c5/configuration/model-providers#running-models-on-your-own-computer).

The LLM Integration step only looks whether a key is there. **Finish** brings you to
**Settings › Integrations**, where C5 tries it. **Connection Failed** on your provider's card
means that something is wrong, and gives the reason. **Connection Validated** means that the
provider has not refused your key. To add another provider later, or to change a key, see
[Adding a provider](/c5/configuration/model-providers#adding-a-provider).

> **Note**
> `c5.yaml` is a plain text file on your own computer that only your user account can read. It
> is not encrypted, so treat it like a password. C5 sends a key only to the provider it
> belongs to.

## Step 4 — Ask for something

Go to **Chat** and type a task in plain words. Try something small and real, like:

> Read the notes in my Documents folder and write me a one-page summary.

Press **Enter**. A **Create Task** card appears in the chat with your request and its
options.

1. Click **Skip** to use your words as they are. (Or click **Intent Wizard** to let C5 help
   you sharpen the request first — see
   [The Intent Wizard](/c5/using-c5/chat#sharpening-a-request-with-the-intent-wizard).)
2. Click **Auto Create**.

C5 will then:

1. Read what you asked for.
2. Make a plan and break it into steps.
3. Do the steps, asking you before it does anything risky.
4. Hand you the finished result.

You will see it working as it goes. Nothing is hidden.

## Step 5 — Watch the work happen

Open **Productivity** in the left menu while your task runs. You will see your task as a
card on the **Kanban** board, moving from column to column as it goes: waiting, working,
done.

Click any task to open it. You can see the steps, the tools used, and how much it cost.

## Step 6 — Pick up your results

Finished work lands in the **Library**. Open it and you will find your summary saved
there, along with any files that were made along the way.

## What just happened

You gave C5 one sentence. It turned that into a plan, did the work with a team of
agents, showed you every step, and saved the result. That is the basic loop. Everything
else in C5 builds on it.

## Video tutorials

C5 has short videos that show you around. The first time you open a page or window that
has one, a small box appears in the bottom-right corner — _Chat tutorial available_, for
example, with a **Watch Chat Tutorial** button.

- **Watch** plays the video in a large window, with notes under it. When the video ends,
  click **Complete**.
- **Not now?** Click the **×** on the box and choose **Remind me next visit** to see it
  the next time you come to that page, or **Dismiss** to stop it appearing.
- **Closing a video early** asks _Close tutorial?_ Choose **Remind me next visit** or
  **Dismiss**.

To watch one again, or one you dismissed:

1. Open the **Options** menu (`⋮`) at the bottom of the left sidebar.
2. Click **Tutorials**. The window lists the tutorials for the pages you can use, and how
   many you have completed.
3. Click a title to play it.

Click a tutorial's status icon to reset it, so its box appears again on your next visit,
or use **Reset all tutorials** to start over. C5 keeps track for each user separately.
Finish them all and a teal star appears in the sidebar; click it to open **Tutorials**
again.

## Try these next

- **Schedule it.** Want that summary every Monday morning? See
  [Schedules](/c5/using-c5/schedules).
- **Set your limits.** Put a cap on spending in [Budgets & costs](/c5/using-c5/ops).
- **Tighten the rules.** Decide what agents may do on their own in
  [Permissions](/c5/security/permissions).
- **Take the tour.** See what every part of the app does in
  [Tour of C5](/c5/using-c5/overview).
