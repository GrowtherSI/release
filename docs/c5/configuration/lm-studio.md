---
title: LM Studio
description: Keep your local LM Studio model loaded between turns, and where LM Studio keeps its settings.
order: 10
---

# LM Studio

LM Studio runs SI models on your own computer. C5 talks to it like any other provider. This
page covers connecting it, the LM Studio settings that matter most for C5, and how C5 can check
and change them for you.

## Connecting LM Studio

1. In LM Studio, download a model, open the **Developer** tab and start the server.
2. In **Settings › Integrations**, turn on the switch on the **LM Studio** card.

C5 looks for LM Studio at `http://127.0.0.1:1234/v1`. If yours uses another port or runs on
another computer, enter its address in **Base URL**, starting with `http://` or `https://`, and click
**Save** first. The `/v1` at the end is optional. **Auto-Start
Gateway** starts LM Studio's server together with C5; it is off until an administrator turns it
on. The card's other options are in
[Options on a local provider's card](/c5/configuration/model-providers#options-on-a-local-providers-card).

### If LM Studio asks for a token

LM Studio 0.4 and newer can require an API token. You need to be an administrator, at the computer
that runs C5. If LM Studio asks for none, leave the field empty.

1. In LM Studio, create a token under **Developer › Server Settings › Manage Tokens** and copy it.
2. In **Settings › Integrations**, on the **LM Studio** card, paste it into **API Token**.
3. Click **Store token**. It counts at once, without **Save**.

C5 then asks LM Studio whether it takes the token, and says so under the field:

| Message | What to do |
| --- | --- |
| _Token stored. LM Studio answers._ | Nothing. It works |
| _Token stored, but LM Studio refuses it. …_ | Copy the whole token again, and check that it is still under **Manage Tokens** |
| _Token stored. LM Studio did not answer, so C5 could not check it._ | Start LM Studio's server. The token is kept |

The token is never shown again; the field then reads _A token is stored_. To use another one, paste it
and click **Store token** again. **Remove token** deletes it. You can store and remove a token while
the provider is off, too.

- **Where it is kept.** In `c5.yaml`, on the line `LMSTUDIO_API_KEY`. That file is plain text; see
  [Secrets and keys](/c5/security/secrets-and-keys). If the token comes from your organisation's
  policy, from the environment C5 is started with, or from a secret store, the card says so instead of
  showing the field. Change it there.
- **Who gets it.** C5 sends it only to the address the card names, and gives it to Hermes Agent and
  OpenClaw when they use the same LM Studio.

> **Warning**
> If the address is on another computer and starts with `http://`, the token and your prompts cross
> the network unencrypted. The card says so. Use an `https://` address, or only a network you trust.

### Opening LM Studio from C5

**Open LM Studio** on the card opens LM Studio's app on the computer that C5 runs on. Only an
administrator can use it. It opens the app and nothing more: LM Studio's server starts from its
**Developer** page, or with **Auto-Start Gateway**. When C5 uses LM Studio on another computer, the
button is not there; open the app on that computer.

If C5 cannot find the app, open it yourself. C5 looks in the Applications folder on a Mac, where LM
Studio's own installer puts it on Windows, and on Linux for an installed app or for its AppImage in
`~/Applications`, `~/.local/bin` or `/opt`.

## Why your model keeps unloading

LM Studio loads a model when a request asks for it, and unloads it again after it has sat
idle for a while. That idle time is LM Studio's own setting, and it can be as short as a
minute. C5's turns are often further apart than that, so the next request finds the model
gone: it fails with _Model is unloaded._ or waits while the whole model loads again.

C5 already retries that error on its own, so a turn usually still succeeds. But every reload
costs time, and on a busy day it happens hundreds of times. The fix is to let the model stay
loaded longer.

## C5's checks on the LM Studio Config tab

While LM Studio is turned on in **Settings › Integrations**, Settings has a tab for it,
labelled **Config** with LM Studio's icon; hover it to read _LM Studio Config_. Four buttons at
the top check LM Studio's own settings. A number on a button is how many suggestions it has.

| Button | Suggestion | When you see it |
| --- | --- | --- |
| **Harden** | **LM Studio's API is open to your local network without a token** | LM Studio answers other computers and does not ask for a token |
| **Harden** | **Turn off CORS on LM Studio's API** | Any web page open in your browser may call LM Studio |
| **Performance** | **Raise the idle unload time from … to 15 minutes** | LM Studio unloads a model after less than 15 minutes without a request |
| **Performance** | **Unload the previous model when another one loads** | This LM Studio option is off, so each model C5 uses stays in memory until its idle time ends. LM Studio's own default is on |
| **Performance** | **Raise C5's keep-loaded time from … to 15 minutes**, or **Keep C5's LM Studio models loaded for 15 minutes** | C5's own time, [below](#keeping-c5s-own-requests-loaded), is shorter than that; or it is blank and C5 cannot read LM Studio's settings |
| **Reliability** | **Turn on Just-in-Time model loading** | LM Studio does not load a model when C5 asks for one that is not loaded |
| **Quality** | **Send a reasoning model's thinking separately** | LM Studio puts a model's thinking inside its reply |

The **Harden** and **Reliability** suggestions say _⚠ Manual action required_: C5 explains what to
change in LM Studio, under **Developer › Server Settings**, and does not change it itself.

You see no idle-time suggestion when LM Studio never unloads an idle model, when that setting has
never been changed (LM Studio's default is 60 minutes), or when it is already 15 minutes or more.

### Saving the change

1. **Quit LM Studio completely.** LM Studio keeps its settings in memory and writes them
   back to the file itself, so a change saved while it is running can be overwritten with
   the old value.
2. Click the button with a number, such as **Performance**. Leave the suggestions you want
   ticked and click **Apply**.
3. Click **Save to LM Studio**. C5 changes only those settings and leaves everything else in
   the file as it was. It keeps a backup copy of the file beside it (the last five).
4. **Reopen LM Studio.** The toast says _LM Studio settings saved. Reopen LM Studio to use
   them._

If you leave the tab with an applied change you have not saved, C5 asks whether to save it,
like any other unsaved setting. **Discard** beside **Save to LM Studio** drops it.

The two suggestions about C5's own keep-loaded time change a C5 setting, not LM Studio's file:
after **Apply**, click the tab's own **Save**. LM Studio can stay open for those.

**Who can use it.** The buttons are for administrators, and LM Studio's own settings can be read and
changed only by an administrator at the machine running C5. On a paired phone or tablet, the opened
button says that the checks did not run.

## Where LM Studio keeps its settings

The file is `settings.json` in LM Studio's home folder:

| System | Usual location |
| --- | --- |
| **macOS** | `~/.lmstudio/settings.json` (that is, `/Users/<you>/.lmstudio/settings.json`) |
| **Windows** | `%USERPROFILE%\.lmstudio\settings.json` (that is, `C:\Users\<you>\.lmstudio\settings.json`) |
| **Linux** | `~/.lmstudio/settings.json`, or `~/.cache/lm-studio/settings.json` on some older installs |

If you moved LM Studio's home folder, LM Studio leaves a small file named
`.lmstudio-home-pointer` in your home folder that says where it went; C5 follows it the same
way LM Studio does, and never creates or changes it. When the file is not where C5 looks, the
opened **Performance** or **Quality** button names the path; hover **Save to LM Studio** to read
it before you save.

You can also change the same settings in LM Studio itself: **Developer** tab › **Server
Settings**, the options for unloading unused on-demand models.

## Keeping C5's own requests loaded

There is also a per-request option. On the same tab, under **Advanced (LM Studio)**, **Keep
loaded (idle TTL, seconds)** asks LM Studio to keep a model that one of C5's requests loaded
for that many seconds after its last request. It is blank by default, which sends nothing and
leaves LM Studio's own setting in charge. Values run from 1 second to 7 days.

It covers only requests C5 sends to LM Studio directly. It does not cover requests that
reach LM Studio through OpenClaw or another gateway, or models you load yourself with
`lms load`. For those, raise LM Studio's own idle time as above.

## If something goes wrong

**The card says that LM Studio refuses the token.** Copy the whole token again: one part of it is
before the colon, and one after it. If it is no longer under **Developer › Server Settings › Manage
Tokens** in LM Studio, create a new one. Then paste it into **API Token** and click **Store token**.

**A button says that its checks did not run.** The message names the reason. If LM Studio's
settings file was not found, check that LM Studio has been opened at least once on this machine
(it creates the file), and look for the file at the paths above. If the file does not parse, LM
Studio may have been writing it at that moment: open the tab again.

**The suggestion comes back after saving.** LM Studio was still running and wrote its old
value back. Quit it completely, save again, then reopen it.

**"LM Studio's settings changed since they were loaded, so nothing was saved."** LM Studio
(or something else) changed the file after C5 read it. C5 reads it again; check
the suggestion and save once more.

**"LM Studio's settings.json is read-only, so nothing was saved."** C5 will not replace a
settings file that has been made read-only. Make the file writable again (or change the
setting in LM Studio itself), then save.

**"LM Studio's settings.json does not parse as JSON, so nothing was saved."** The file is
damaged or was being written. Open LM Studio once so it rewrites it, quit it, and try again.

**A model fails to load.** When LM Studio says it does not have the memory or resources for a
model, C5 does not keep retrying it; it moves on to your next provider. Choose a smaller
model, or close other apps that use a lot of memory.

## Where to go next

- [Model providers](/c5/configuration/model-providers) — connecting LM Studio and other providers.
- [OpenClaw and Hermes](/c5/configuration/agent-gateways) — when your agents run through a gateway.
- [Agent-S](/c5/tools/agent-s) — use a model in LM Studio to find places on your screen.
- [Common issues](/c5/troubleshooting/common-issues#gateways-and-local-models)
