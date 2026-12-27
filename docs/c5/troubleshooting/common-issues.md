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

## Models

### "No model configured"

You have not connected a provider yet. Go to **Settings → Integrations** and add one. See
[Model providers](/c5/configuration/model-providers).

### "Invalid API key"

Nearly always a copy-paste problem. Copy the key again, watching for a trailing space.
If it still fails, make a new key with the provider.

### "Rate limit reached"

You are asking your provider for more than your plan allows. C5 slows down and retries by
itself, so this usually resolves.

If it keeps happening, raise your limit with the provider or route some work to a
different model.

### OpenRouter requests fail after updating

From v327, OpenRouter's price caps and routing settings take effect; before, C5 sent the
caps under names OpenRouter does not read. A **Max Prompt Price** or **Max Completion
Price** below the price of the model a request is routed to now makes it fail, and **0**
allows free providers only. Check them on OpenRouter's **Config** tab in Settings, and keep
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

### LM Studio replies are slow to start, or say "Model is unloaded."

LM Studio unloads a model that has been idle for a while, and its idle time can be as short as
a minute. C5 retries the error by itself, but every reload costs time. Raise LM Studio's idle
unload time to 15 minutes from the **LM Studio app settings** card on LM Studio's **Config**
tab, with LM Studio quit while you save. See [LM Studio](/c5/configuration/lm-studio).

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
keeps running on the old settings or will not start. Earlier versions of some optimizer
suggestions wrote settings that newer OpenClaw no longer accepts. Run:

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

If the card says nothing — one blocked before v340, for example, or one you dragged there
yourself — open it and read its latest comments. Work that passed C5's review and is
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
- A budget limit reached
- A website or service it needed is down

Fix the cause, then click **Retry**.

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
to the **Write** list of **Permitted Directory Paths** in **Settings › Extensions**. See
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

### Only one task step runs at a time

Open **Settings › General › Adaptive Parallel Agents**. **Concurrent Agents** is how many
steps may run at once on local models and gateways; **Cloud Concurrent Agents** adds steps
on paid providers, but only while a paid provider is **first** in **Task Priority**
(**Settings › Integrations › Coordinator Priority**). If a paid provider is connected but
not first, the cloud slider's card says so and it adds nothing.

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

### A "Use Recipe" schedule never did anything

In v341 and earlier, a **Use Recipe** schedule did nothing when it was due: it created no
task and reported no error. Later versions fix this. Each time it is due, it creates a task
on the board, as **Create Task** does, and that task follows the recipe chosen in the
schedule. Your existing repeating **Use Recipe** schedules need no change: each starts
working at its next run after you update. A one-off that already ran will not run again; see
[What each action does](/c5/using-c5/schedules#what-each-action-does).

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

## Performance

### Everything is slow

Check [Monitor](/c5/using-c5/monitor) → **Health**. If your fleet is large, your computer
may be overloaded — try running fewer agents. See [Your agent fleet](/c5/agents/fleet).

### Running out of disk space

**Open Monitor → Database only if you suspect the databases.** They are usually not what
filled the disk. The bulk is almost always downloaded models and caches. They sit in five
folders under your C5 folder (`~/.growther` by default), outside the databases entirely:

| Folder | What it holds | Typically | If you delete it |
| --- | --- | --- | --- |
| `qmd/` | The memory-search engine, its three models (in `qmd/cache/qmd/models/`), its search index of your folders, and C5's own checked copies of the models (in `qmd/model-view/checked/`) | about 2.3 GB, and up to about 2.3 GB more for the checked copies on a disk that cannot clone files. `growther cache show` does not count the copies | To free model space, delete only `qmd/cache/qmd/models/`: C5 downloads the models again at its next start, unless downloads are off. Deleting all of `qmd/` also deletes the search index: C5 reads your folders again in the background at its next start, and memory search finds nothing in them until then. See [What is safe to delete](/c5/configuration/data-location#what-is-safe-to-delete) |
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

## Serious problems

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

Then tell us what happened — see [Getting help](/c5/troubleshooting/getting-help).

### I think I lost data

Do not keep working in that install — that can overwrite what is recoverable.

C5 keeps automatic backups. See [Backups and recovery](/c5/security/backups) for how to
restore, and test the restore into a separate folder first.
