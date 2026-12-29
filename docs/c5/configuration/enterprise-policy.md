---
title: Managed configuration
description: Push C5 settings from Intune, Jamf, Group Policy or a signed policy file; what users see when a setting is locked; keeping Remote Control off; keeping the local classifier on or off, and where a classifier model from your providers may run; the growther policy commands.
order: 7
---

# Managed configuration

C5 can take its settings from your organisation instead of from each user. Push a
policy from the tools you already run, and every setting it locks shows *Managed by
your organization* on the user's screen.

This page is for IT administrators. Users need to do nothing.

## What you can manage

Every key an organisation may set is listed in the generated templates (below) and
under **Settings › Enterprise › Policy** on any C5. In short:

- **Where things live**: the configuration, data, secrets and cache folders (device
  policy only).
- **Network**: port, bind address, allowed hosts, whether credential-less sign-in is
  allowed from the network, the proxy and the certificate authority. The proxy and
  certificate keys come from device policy only, never from a signed document, and
  only when the policy **locks** them — see
  [How a policy sets the proxy](#how-a-policy-sets-the-proxy) below.
- **Offline mode**: `networkPosture` (`online` or `offline`), the one switch that
  stops the outbound connections C5 starts on its own (not the audit shipping or off-site
  backups you configure), for air-gapped fleets — see
  [Turn off every outbound connection](network.md#turn-off-every-outbound-connection).
  Lock it through device policy: a device-policy lock is honoured by every `growther`
  command, even on a machine whose Settings once said **Online**, while a lock that
  arrives only in a signed document is not read by `growther voice pull`,
  `growther qmd-run pull` or `growther doctor` (see
  [Details worth knowing](network.md#details-worth-knowing)).
- **What leaves the machine**: sharing improvements with the Mothership, crash reports
  ([below](#crash-reports)), GitHub backups, automatic updates and the release channel.
- **Models**: which providers and models C5 may send anything to
  ([below](#allowed-providers-and-models)), whether C5 runs its local classifier
  (`classifier_enabled`), how far away a classifier model from your providers may run
  (`classifier_external_allowed`), whether the built-in model answers in its place when it cannot
  be reached (`classifier_builtin_fallback`), and whether
  images in the QMD Data Folders may go to a cloud vision model (`qmdCloudVision`). The three
  classifier keys are described below.
- **Security**: workspace-only edits, System Control, the shell sandbox, the egress data-loss
  prevention mode, the egress gateway, the autonomy level needed to change files without asking,
  whether a person approves each change agents make to C5's data, allowed domains. See
  [Security keys](#security-keys).
- **Spending**: the global cost cap (`globalCostCapUsd`), the voice spending limit
  (`globalVoiceCapUsd`), the maximum price for one request (`maxRequestPriceUsd`) and the limit of
  Sparring Mode (`globalSparringCapUsd`). See [Spending keys](#spending-keys).
- **Retention and audit**: audit retention (`auditRetentionDays`, 30 to 3,650 days; in C5
  itself the most is 365), event retention (`systemEventsRetentionDays`, 31 to 365 days), legal
  hold, the audit shipping endpoint.
- **Backups**: the backup folder, the second destination and its credential reference, and the
  allowed network roots.
- **Identity**: the sign-in provider, the administrator role or group, whether a person
  gets an account the first time they sign in, and whether single sign-on is required.

A policy can keep Remote Control off ([below](#keep-remote-control-off)). No key turns it on or
sets its restrictions.

Secrets are never part of a policy. API keys and tokens live in the keystore; a policy
refers to them, it never carries them.

## Four ways to deliver a policy

### First: get the templates

C5 writes them itself. Every install puts the current set in `<home>/enterprise` at
startup — `%USERPROFILE%\.growther\enterprise` on Windows, `~/.growther/enterprise`
elsewhere — and you can write them anywhere on demand:

```bash
growther policy templates --out ./c5-mdm
```

| File | For |
| --- | --- |
| `Growther-C5.admx` + `en-US/Growther-C5.adml` | Group Policy and Intune |
| `ai.growther.c5.mobileconfig` | Jamf, Intune and any macOS MDM |
| `samples/policy.d/10-baseline.yaml` | Linux drop-in, ready to edit |
| `samples/policy.example.yaml` | A signed policy document to start from |
| `growther-c5-policy.schema.json` | Validate a document in your editor or CI |
| `README.md` | Every key, its type and what it locks |

**Use the templates from the version you are deploying.** They are generated from that
build's own key list, so they can never offer a key the server does not understand — which
is the failure they exist to prevent: a policy an administrator sets and the server silently
ignores. C5 refreshes them on every start, and leaves any file you have edited alone.
Templates written by a build from before the local classifier do not carry
`classifier_enabled` ([below](#keep-the-local-classifier-on-or-off)), and those from
before C5 v327 (Terms of Service v1.9) do not carry `classifier_external_allowed`
([below](#classifier-models-from-your-providers)), and those from before Terms of Service
v1.10 do not carry `classifier_builtin_fallback` ([below](#classifier_builtin_fallback));
write them again from the version you deploy. The same goes for `crashReports`,
`remoteControlEnabled`, `requireDbWriteApproval`, `maxRequestPriceUsd` and `globalSparringCapUsd`:
if your templates do not list them, they are from an earlier version, which does not know these keys.

### Windows: Intune or Group Policy

Import `Growther-C5.admx` and `en-US/Growther-C5.adml` into the Intune Settings Catalog
(imported ADMX) or your central store. The policies are under **Administrative Templates ›
Growther › C5**, in both Computer Configuration and User Configuration:

- **Computer Configuration locks.** The value lands in `HKLM\SOFTWARE\Policies\Growther\C5`,
  and users see the setting disabled with a lock; a change made in C5 is ignored and
  audited.
- **The Recommended twins**, under **C5 (Recommended: values that do not lock)**, do not
  lock. Their values land in `…\C5\Recommended`. Templates written by earlier versions
  titled this folder _C5 (Recommended: defaults the user may change)_, which was not true of
  the keys below that apply only when locked.
- **User Configuration never locks.** A policy set there lands under `HKCU`, and C5 reads it
  as it reads a Recommended value.
- **Disabled** on a policy that holds a value (a folder, a port, a choice from a list) works
  like **Not Configured**: nothing is written, so C5 behaves as if the policy were not set.
  On an on/off policy, **Enabled** sets it to true and **Disabled** to false.

A value that does not lock — Recommended, or under User Configuration — is for most keys a
default: C5 uses it while the setting has no value of its own in C5. Nine keys apply only
when locked, and a value that does not lock does nothing for them: `GROWTHER_HOME`,
`GROWTHER_DATA_DIR`, `GROWTHER_SECRETS_DIR`, `GROWTHER_CACHE_DIR`, `PORT`,
`GROWTHER_BIND_HOST`, `GROWTHER_ALLOW_REMOTE_NONE_LOGIN`, `GROWTHER_ALLOWED_HOSTS` and
`remoteControlEnabled`. The
proxy and certificate keys have rules of their own; see [How a policy sets the proxy](#how-a-policy-sets-the-proxy).
Each policy's explanation in the templates says which applies to it.

### macOS: Jamf or Intune

Deploy a configuration profile for the preference domain `ai.growther.c5`. Top-level
keys are locked; keys inside a `Recommended` dictionary are defaults, except the keys the
profile marks _lock only_ (the nine above), which a Recommended value does not set. A
top-level key in a profile for one user still locks, but for that user only, and it never
lifts a lock on `classifier_enabled` (see
[With `classifier_enabled` locked off](#with-classifier_enabled-locked-off)). Use the
`ai.growther.c5.mobileconfig` written above as your starting point.

### Linux

Drop one or more YAML files in `/etc/growther/policy.d/`. They are merged in name order
and use the same document shape as a signed policy file. Start from
`samples/policy.d/10-baseline.yaml`.

That directory is **root-owned on purpose**, and so is the signing keyring
(`/etc/growther/policy-keys` on Linux, `%ProgramData%\Growther\C5\policy-keys` on Windows,
`/Library/Application Support/Growther/policy-keys` on macOS). C5 never reads policy from the
user's home folder: if it did, the person the policy governs could write one. The templates
in `<home>/enterprise` are copies to export — nothing there influences what C5 believes.

### A signed policy file (any platform)

Publish a policy document on a share or at an https address and point devices at it
through the platform policy (`PolicySource`), or through `/etc/growther/policy-source.yaml`
on Linux. File and https sources must be signed with a key you pin on each device:

```bash
growther policy keygen --out ./policy-keys          # once, on an admin workstation
growther policy sign policy.yaml --key ./policy-keys/policy-signing.key --out policy.signed.yaml
sudo growther policy pin ./policy-keys/policy-signing.pub   # on each device, or through your MDM
```

A policy document looks like this:

```yaml
schemaVersion: 1
policyId: contoso-c5-baseline
version: 12
managed: true
maxOfflineHours: 336
keys:
  shareImprovements: { value: false, locked: true }
  allowedProviders: { value: ["anthropic", "azure-openai"], locked: true }
  auditRetentionDays: { value: 730 }
```

Azure App Configuration and AWS AppConfig are also accepted as sources; their identity
stands in for the signature, and a signature is verified when present.

## How a policy is applied

1. C5 reads the device policy, then the signed document, at start and every fifteen
   minutes (or on demand).
2. The signature is checked against the pinned key, and the version must be higher
   than the last one applied. An older document is refused as a replay.
3. Every key is checked on its own. An unknown key, a secret, or a value of the wrong
   type is reported and skipped. A locked key with a bad value stays locked at a safe value
   and raises a critical audit event. One typo never unlocks a fleet. See
   [When a locked value cannot be used](#when-a-locked-value-cannot-be-used). A key that C5 no
   longer uses is skipped and is not a mistake; see
   [Keys that are no longer used](#keys-that-are-no-longer-used).
4. Locked keys shadow whatever the user had set. Lifting the policy restores the
   user's value. A save that changes a locked setting is refused from anyone C5 does not
   count as an [administrator](/c5/security/permissions#who-counts-as-an-administrator) — a
   teammate, an administrator account that has no sign-in method yet, or a phone or tablet
   paired through Remote Control. Nothing in it is stored, and the message names the
   setting as the policy templates do, for example
   _Forbidden: Share improvements with the Mothership is managed by your organisation's
   policy._ An administrator's save goes through without the locked settings, and on
   **Settings › Budget** and **Settings › Remote Control** a message names the ones left out
   as the tab does: _Not saved — managed by your organisation's policy: Hard Budget Cap spend
   limit._ On the other tabs it reads _Not saved: Allowed Domains. A policy or C5's own
   configuration decides this._, with _Your other changes were saved._ when there were any. The
   fields it names keep what was typed and stay unsaved: **Discard** shows the values in force.
5. If the source becomes unreachable, the last verified policy holds for the grace
   window (default fourteen days). After that, every locked key stays locked, at your value or at a
   safe one ([which](#when-a-locked-value-cannot-be-used)), and C5 says so. It never quietly runs
   unmanaged.
6. To stop managing on purpose, publish a signed document with `managed: false`.

### When a locked value cannot be used

Two things can go wrong with a locked key: its value cannot be read (a typo, a number out of
range), or the source has been away for longer than the grace window. The key stays locked in both
cases.

| Key | A value C5 cannot read becomes | After the grace window |
| --- | --- | --- |
| `networkPosture` | `offline` | Your value stays |
| `allowedProviders`, `allowedModels` | Nothing is allowed | Your value stays |
| `tool_dlp_mode` | `block` | Your value stays |
| `egress_gateway_mode` | `on` | Your value stays |
| `globalCostCapUsd` | 1 dollar | Your value stays |
| `globalVoiceCapUsd` | 0 dollars | Your value stays |
| `maxRequestPriceUsd` | 1 dollar | Your value stays |
| `globalSparringCapUsd` | 0 dollars | Your value stays |
| `auditRetentionDays` | 3,650 days | Your value stays |
| `systemEventsRetentionDays` | 365 days | Your value stays |
| `legal_hold` | On | Your value stays |
| `auditSinkUrl` | Empty | Your value stays |
| Every other key | Its safe default | Its safe default |

The safe default of `crashReports` is `off`, that of `requireDbWriteApproval` is on, and a lock on
`remoteControlEnabled` always means off.

### Keys that are no longer used

The templates still know the key `enable_root_terminal`, so a policy that names it stays valid. It
has no effect: C5 never runs an agent's command as root, whatever the policy says.
`growther policy validate` tells you when a policy still names it.

To take it out of your policy:

- **Group Policy or Intune**: it is in a category of its own, **C5 (no longer used, no effect)**.
  Choose **Not Configured**.
- **A macOS profile, `policy.d` or a signed policy file**: delete the entry.

An older version of C5 on another device still reads the key. Take it out once every device runs
this version or a later one. In the schema the key is marked as deprecated.

### How a policy sets the proxy

`proxyUrl` behaves differently from most keys, because a proxy decides where every
connection C5 makes is sent:

| What the device policy says | What C5 does |
| --- | --- |
| Locked to a usable `http://` or `https://` URL | Uses that proxy |
| Locked to an empty value (`proxyUrl: { value: "", locked: true }` in `policy.d`, an empty `<string>` in the profile, an empty registry value) | No proxy: connects directly, and nobody on the device can set one |
| Locked to a value C5 cannot use (`socks5://…`, a malformed URL, a list of several blank entries) | Refuses every connection the proxy would carry, and never connects directly instead. The **Network** card reads **Proxy unusable — connections refused** |
| **Recommended** (not locked), well-formed or not | Not applied. The proxy in C5's environment or `c5.yaml` decides. A malformed recommended value is only listed among the rejected keys, so a typo in it cannot take a machine offline |

C5 reads the same answer when it starts, before your whole policy has loaded, as it
does afterwards. See [Corporate proxy](network.md#corporate-proxy).

## What users see

A locked control is disabled, shows the value your policy set, and carries a small lock
that names the source when hovered. Administrators who save a page that includes a
locked setting see which settings were set aside; nothing else on the page is lost.

**Settings › Enterprise › Policy** shows the source, the policy id and version, the
signature state, when it was fetched and applied, the locked settings, the defaults it
applied, and any keys it rejected with the reason. Only an administrator at the machine running C5
can change anything on **Settings › Enterprise**; for anyone else, and on a paired phone, the tab is
read-only and says why.

## Allowed providers and models

`allowedProviders` and `allowedModels` are lists. C5 sends nothing to a provider or model that is
not on them, also when it was chosen before the policy arrived. That covers chats, tasks and
schedules, runs handed to OpenClaw's own multi-agent mode (the
[recovery team](/c5/agents/how-it-works#the-recovery-team)), generated images, cloud transcription
and read-aloud, and web search through Grok. An empty or missing list means no restriction.

- **Providers** are named by their id, for example `anthropic`, `openai`, `xai` or `ollama`.
  ElevenLabs is `elevenlabs`.
- **Models** are named by their id, by provider and model (`anthropic/claude-sonnet-5`), or with a
  star for all of a provider's models (`anthropic/*`).
- Speech made on the computer itself, and the browser's own voice, are not limited.
- **OpenClaw, Hermes and PicoClaw choose their model themselves.** C5 checks the model it reads in
  their configuration, and cannot check one it does not find there.

When the policy stops something, C5 names it, for example _The policy on this computer does not
allow the model gpt-5 on openai: it is not in Allowed models. C5 did not send the request._ If the
list names models and C5 cannot tell which one an agent would use, it refuses as well and asks for
a model to be chosen for that agent.

**If you use `allowedModels`, list the speech models too**, or cloud speech stops:

| Provider | Transcription | Read-aloud |
| --- | --- | --- |
| `openai` | `gpt-4o-mini-transcribe` | `gpt-4o-mini-tts` |
| `groq` | `whisper-large-v3-turbo` | `canopylabs/orpheus-v1-english`, or the model set in `GROQ_TTS_MODEL` |
| `openrouter` | `openai/whisper-large-v3-turbo` | `hexgrad/kokoro-82m` |
| `elevenlabs` | `scribe_v1` | `eleven_flash_v2_5` |
| `xai` | `xai/stt` | `xai/tts` |

Web search through Grok uses `grok-4.5`: list that as well if your people use it.

## Security keys

These can be delivered through Group Policy or Intune, macOS managed preferences,
`/etc/growther/policy.d`, or a signed policy document. They apply live, with no restart.

| Key | In C5 | Values |
| --- | --- | --- |
| `enable_computer_use` | **System Control**, in **Settings › Tools** | `true` or `false`. A change starts or stops the System Control servers on the running C5 |
| `terminal_sandbox_enabled` | The shell sandbox, which confines the commands agents run. No screen has a switch for it | `true` or `false` |
| `tool_dlp_mode` | **Egress Data-Loss Prevention**, in **Settings › Tools** | `off`, `warn`, `redact` or `block` |
| `egress_gateway_mode` | The egress gateway, in **Settings › Tools** | `off`, `auto` or `on` |
| `filesystemAutonomyLevel` | The lowest autonomy level at which agents may change files in their task's own folder without asking | `0` to `5`. A higher number is stricter: `0` lets every run do it, `5` only the most autonomous ones |
| `requireDbWriteApproval` | **Require approval for DB writes**, in **Settings › General** ([what it does](/c5/security/permissions#changes-to-c5s-data)). In the templates: **Approval for changes to C5's data** | `true` or `false` |
| `qmdCloudVision` | **Allow a cloud vision model**, in **Settings › Locations** | `true` or `false` |

`qmdCloudVision` set to `true` does not choose a model. An administrator confirms one in C5 first;
lock the key after that. `requireDbWriteApproval` cannot come from the Mothership.

## Spending keys

All four take whole US dollars, are lockable and apply live.

| Key | In C5 | Values |
| --- | --- | --- |
| `globalCostCapUsd` | **Hard Budget Cap**, in **Settings › Budget** | The spending limit for everything |
| `globalVoiceCapUsd` | **Voice Spending Limit**, in **Settings › Budget** | The limit for cloud speech |
| `maxRequestPriceUsd` | **Maximum price for a request**, in **Settings › Budget** | `0` to `10000`. `0` is no limit. Before each request to a paid model C5 works out the most it could cost, and does not send one above this amount |
| `globalSparringCapUsd` | The spending limit of **Sparring Mode**, in **Settings › Budget** | `0` to `1000000` for each calendar month. 5 when nothing sets it. At `0`, only models on the same computer are used |

Three things to know when you lock them:

- With `maxRequestPriceUsd` locked above `0`, C5 also refuses a model it knows no price for.
- `globalSparringCapUsd` sets the amount only. Whether Sparring Mode is on stays a choice in C5.
- While a policy holds a limit, a price entered under **Model prices** counts only when it is higher
  than the one C5 knows.

## Crash reports

`crashReports` decides whether C5 offers to send a [crash report](/c5/troubleshooting/crash-reports)
to Growther support. In C5 it is **Crash Reports**, in **Settings › System**.

| | |
| --- | --- |
| Values | `off` (C5 never offers or sends one), `ask` (it offers one after a crash, and a person presses **Send**), `always` (it sends one by itself, without log lines) |
| Lockable | Yes |
| Delivered by | Group Policy or Intune, macOS managed preferences, `/etc/growther/policy.d`, or a signed policy document. Not by the Mothership |
| Applies | Live, with no restart |
| When no policy sets it | An administrator at the machine chooses it in C5. A new installation starts with `ask` |
| If a locked value is malformed, or the policy expires | `off` |

To switch crash reports off everywhere:

```yaml
keys:
  crashReports: { value: "off", locked: true }
```

`anonymousErrorReporting` is the older name. Locked to `false`, it also keeps crash reports off.
`true` has no effect: use `crashReports`. An offline or air-gapped installation sends no crash
report, whatever the policy says.

## Keep Remote Control off

[Remote Control](/c5/remote-control/overview) lets people reach C5 from a phone or another device. A
policy can switch it off and hold it off. It cannot switch it on, because a person at the machine has
to accept its terms first.

| Where | What to set |
| --- | --- |
| Group Policy or Intune | **Switch off Remote Control**: **Enabled** |
| macOS profile, as a top-level key | `<key>remoteControlEnabled</key><false/>` |
| `policy.d` or a signed policy file | `remoteControlEnabled: { value: false, locked: true }` |

The key works only when it locks: a **Recommended** value, or one set under User Configuration, does
nothing. C5 reads the policy when it starts and every fifteen minutes. To apply it at once, select
**Reload policy** in **Settings › Enterprise › Policy** or run `growther policy reload`.

**What happens then.** Paired devices are signed out, the port and the tunnel close, and the
computer's address is withdrawn. Nobody can turn Remote Control on or pair a device while the lock is
there: the switch shows **Managed**. A locked value C5 cannot read keeps it off too.

**When you lift the lock**, Remote Control stays off until an administrator turns it on at that
computer, and devices have to be paired again.

`growther connect`, which reaches C5 through your own SSH connection, is not Remote Control and is
not affected.

## Keep the local classifier on or off

C5's local classifier is a small model (about 812 MB, downloaded once from Hugging
Face) that answers some of C5's routine questions on the machine itself. It is **on by
default**: the first time a version of C5 with the classifier starts, it turns the
switch on wherever nothing has set it, and then downloads the model. While it is on,
every kind of decision starts in Shadow, where it only records its answers. Passing its
measurement changes nothing by itself: only Task categories can be raised to act, and only
when an administrator chooses to. No policy key does it. On a
machine where it runs on the CPU, Step quality records one question in four; every other
kind is recorded every time.
What it does, and what users see, is described in [Classifier](../tools/local-classifier.md) and
under [Settings › Classifier](settings.md#classifier), where its switch is
**Built-in model**. One policy key decides it for a fleet:

| | |
| --- | --- |
| Key | `classifier_enabled` |
| Type | Boolean: `true` keeps it on, `false` keeps it off |
| Lockable | Yes |
| Delivered by | Group Policy or Intune, macOS managed preferences, `/etc/growther/policy.d`, or a signed policy document. Not by the Mothership |
| Applies | Live, with no restart |
| If a locked value is malformed, or the policy expires | Off |

In the generated templates it is the **Classifier** policy in
`Growther-C5.admx` (enabled is `1`, disabled is `0`, under the registry value
`classifier_enabled`), and a commented-out `classifier_enabled` line in
`ai.growther.c5.mobileconfig` and in the YAML samples — uncomment it and set the value.
To keep it off everywhere:

```yaml
keys:
  classifier_enabled: { value: false, locked: true }
```

### Set it before the first start if you never want the download

A policy value counts as an answer. If `classifier_enabled` arrives before the first
start of a C5 version with the classifier, C5 never turns the switch on itself, so a fleet that sets `false` never downloads
the model at all. The notice C5 normally gives administrators — *The local classifier
is on* — is not sent either.

A **Recommended** (unlocked) value is only a default. It decides machines where nobody
has set the switch yet; on a machine that has already started such a version, C5 has
already set it on, and that setting outranks a recommended `false`. To turn it off on machines that
are already running, **lock** it.

### What a lock does

A change takes effect at the next policy reload — at most fifteen minutes,
`growther policy reload`, or **Reload policy** in **Settings › Enterprise › Policy** — with no
restart:

**Locked off.** A running classifier is stopped, and a download in progress is stopped
too (the part already downloaded stays, so it can resume if the policy changes). Nothing
is downloaded afterwards: not at start, not from Settings, and not by
`growther classifier pull`, which answers *Your organisation's policy keeps the local
classifier off, so its model is not downloaded.* and exits with code 1. While the model
is not on the machine, `growther classifier status` says so too, rather than suggesting a
pull: *model not downloaded: your organisation's policy keeps the local classifier off*.
Both read a lock in a signed policy document as well as one in the device's own policy. A
model already on the machine stays there until an administrator deletes it; the
**Delete the model** button in **Settings › Classifier** still works while the classifier is
off.

A lock to `false` also keeps off every classifier model from your providers, unless your
policy names `classifier_external_allowed` at the right level — see
[With `classifier_enabled` locked off](#with-classifier_enabled-locked-off).

**Locked on.** Nobody on the device can turn it off or delete its model, because C5
would only download it again. A request to turn it off is refused with *Locked by your
organisation's policy: classifier_enabled.*, and a delete with *Your organisation's
policy keeps the local classifier on, so its model was not deleted: C5 would download it
again.* The offline posture and the `GROWTHER_CLASSIFIER_NO_AUTO_DOWNLOAD` variable
still stop the download itself — see [Network and egress](network.md). If the file at
the model's path is not the model, the card says so and that *Your organisation's policy
keeps the classifier on, so the file cannot be deleted here.* An administrator at the
machine can put the model in its place by hand.

**In Settings › Classifier**, either way, the **Built-in model** switch is shown disabled
with the managed badge, and the card says why in words a phone user can read without
hovering: *Your organisation's policy keeps the local classifier off, so it cannot be
turned on here. The policy is set by* … followed by where the policy came from. Where the
lock keeps every model off, the line reads instead: *Your organisation's policy keeps the
local classifier off, so no model answers these questions here, built-in or from your
providers.* The Terms dialog does not offer **Turn off the local classifier…**, and under
a lock that keeps it on, no delete button is shown.

Lifting the lock gives the switch back to the device: it returns to whatever was set
there, and the classifier starts or stops to match. On a machine where nothing was ever
set (the policy arrived before the first start), it stays off until C5 next starts, and
C5 then turns it on as it would on a new install.

## Classifier models from your providers

An administrator can also choose a model that one of your model providers serves to answer
the classifier's questions — see
[A model from your providers](../tools/local-classifier.md#a-model-from-your-providers).
None is chosen by default. One key decides how far away such a model may run:

| | |
| --- | --- |
| Key | `classifier_external_allowed` |
| Values | `off` (never), `loopback` (only a model C5 can show runs on this machine), `lan` (this machine or your network), `any` (anywhere, a provider's cloud included) |
| Lockable | Yes |
| Delivered by | Group Policy or Intune, macOS managed preferences, `/etc/growther/policy.d`, or a signed policy document. Not by the Mothership |
| Applies | Live, with no restart |
| When no policy sets it | An administrator at the machine chooses it in C5. Until they do, `loopback` |
| If a locked value is malformed, or the policy expires | `off` |

In C5 this is **Models allowed from**, in **Settings › Classifier**: **This machine** (`loopback`), **Your network** (`lan`) or **Anywhere** (`any`).
Only an administrator at the machine can change it there — never from a device paired
through Remote Control.

### Who decides

Highest first:

1. **A policy that locks the key.** The card shows **Models allowed from** locked, with
   the reason and where the policy is set (for `off`, the choice reads **Off — set by your
   organisation**). Nobody in C5 can change it.
2. **What an administrator at the machine chose** on the card.
3. **A value that does not lock**: a **Recommended** value, or one set under User
   Configuration. It is a default the administrator may change on the card. A recommended
   `off` also shows **Off — set by your organisation**, but there it can be changed:
   choosing **This machine**, **Your network** or **Anywhere** replaces it. Nobody can
   choose `off` on the card itself.
4. **Nothing set**: `loopback`, shown as **This machine**.

### What each value lets through

Where a model runs is what C5 can show, not what its address suggests:

- **`loopback` (This machine)**: a llama.cpp server or an Ollama model on this machine,
  when that program itself tells C5 it runs the model here. An address on this machine
  is not enough on its own: a program there can pass the questions on to another computer.
  A llama.cpp server that hands part of its model to RPC servers on other computers can
  still say it runs here: a single-model server started with `--rpc`, or a router's model
  given `LLAMA_ARG_RPC`, shows it nowhere C5 can read (see
  [Who answers](../tools/local-classifier.md#who-answers)).
- **`lan` (Your network)**: also a model on another computer on your network, and LM
  Studio or a vLLM server on this machine. Neither can show C5 where its model runs; LM
  Studio, for one, can serve a model that runs on another device. So C5 counts them as
  your network even at this machine's address.
- **`any` (Anywhere)**: also the cloud providers' models (OpenAI, MS Azure, OpenRouter,
  DeepSeek, xAI Grok, Alibaba Cloud Qwen, Moonshot Kimi, Meta and Google Gemini). Those
  providers bill your account for each question.

Whatever the value, two things hold:

- **A model off this machine still needs an administrator's confirmation.** C5 sends a
  model on your network or online none of your work until an administrator at the machine
  has seen where it runs and what C5 would send it, and confirmed. Widening the limit does
  not skip that.
- **Tool-call safety questions are asked only of a model C5 can show runs here.** The one
  gap is the llama.cpp `--rpc` offload above: such a model counts as this machine and is
  asked them too. Do not let a model that is offloaded that way be chosen, or keep its RPC
  servers on the same machine.

`allowedProviders` and `allowedModels` apply too: a provider or model they do not allow
cannot be chosen for the classifier either.

**Narrowing it takes effect at the next policy reload.** A model chosen earlier that now
falls outside the limit stops being asked. Its panel on the card reads *Not used.*,
followed by the reason, and the built-in model answers in its place while it is switched on
and **Use as fallback** is on ([below](#classifier_builtin_fallback)).

In the generated templates it is the **Classifier models from your providers** policy in
`Growther-C5.admx`, a drop-down of `off`, `loopback`, `lan` and `any` (the string registry
value `classifier_external_allowed`), with a **(recommended)** twin. Set to **Disabled**,
it behaves as if it were not configured. It is also a commented-out line in
`ai.growther.c5.mobileconfig` and in the YAML samples. To forbid every model from your
providers:

```yaml
keys:
  classifier_external_allowed: { value: "off", locked: true }
```

### `classifier_builtin_fallback`

While a model from your providers is chosen, the built-in model normally answers in its
place whenever that model cannot be reached. This key can stop that. In C5 it is **Use as
fallback**, under the built-in model's switch on the **Classifier** card (see
[Use as fallback](../tools/local-classifier.md#use-as-fallback)).

| | |
| --- | --- |
| Key | `classifier_builtin_fallback` |
| Values | `true` (the built-in model answers in the chosen model's place) or `false` (nothing does, and C5 uses its usual checks) |
| Lockable | Yes |
| Delivered by | Group Policy or Intune, macOS managed preferences, `/etc/growther/policy.d`, or a signed policy document. Not by the Mothership |
| Applies | Live, with no restart |
| When no policy sets it | What was chosen on the card. Until someone does, `true` |
| A **Recommended** value, or one set under User Configuration | A default, which someone allowed to change it on the card may change |
| If a locked value is malformed | `false` |

`false` keeps the built-in model out of the chosen model's place only. It still answers
what the chosen model is not asked, such as Tool-call safety beside a model off this
machine, and still acts where it has a promotion record of its own and the chosen model has
none. To keep the built-in model from answering anything, lock `classifier_enabled` to
`false` as well.

The key matters only while a model from your providers is chosen and turned on, and the
built-in model is on. Builds that ship Terms of Service earlier than v1.10 ignore it, and
the built-in model answers in the chosen model's place there.

Without a policy, an administrator can turn **Use as fallback** off, from a paired device too unless Remote Control keeps that device read-only (see
[The other switches](/c5/remote-control/setup#the-other-switches)); turning it back on is
possible only at the machine itself. Locked, the switch is greyed out, with *Your
organisation's policy sets this. The policy is set by …* under it.

In the generated templates it is the **Classifier built-in model as fallback** policy in
`Growther-C5.admx`: **Enabled** writes `1` (on) and **Disabled** writes `0` (off). It has a
**(recommended)** twin, and is a commented-out line in `ai.growther.c5.mobileconfig`
(`<key>classifier_builtin_fallback</key><false/>`) and in the YAML samples. To keep the
built-in model out of a chosen model's place on every machine:

```yaml
keys:
  classifier_builtin_fallback: { value: false, locked: true }
```

### With `classifier_enabled` locked off

Locked to `false`, `classifier_enabled` keeps **every** classifier model off: the built-in
one and any from your providers. The one exception is a policy that also sets
`classifier_external_allowed`, locked or only recommended:

- **at the same level as the lock, or a higher one.** Device policy (Group Policy or
  Intune, macOS managed preferences, `/etc/growther/policy.d`) is a higher level than a
  signed policy document;
- **and for the computer.** A value set for a user — under User Configuration, or in a
  configuration profile for one user — never lifts the lock.

What an administrator chooses on the card never lifts it either. Set like that, models from
your providers may answer within the limit while the built-in model stays off and is never
downloaded. For example, to allow only models that run on each machine:

```yaml
keys:
  classifier_enabled: { value: false, locked: true }
  classifier_external_allowed: { value: "loopback", locked: true }
```

While the lock keeps every model off, the card says so once for both panels: *Your
organisation's policy keeps the local classifier off, so no model answers these questions
here, built-in or from your providers.*, followed by where the policy is set.

## Validate before you ship

```bash
growther policy validate policy.signed.yaml
growther policy show
growther policy reload
```

`validate` prints one row per key and exits non-zero if anything would be rejected. A key that is
[no longer used](#keys-that-are-no-longer-used) is a warning, not a rejection.

`reload` asks the running C5 to read its policy again now. On Windows it cannot reach a
running C5: select **Reload policy** in **Settings › Enterprise › Policy** instead, or wait
for the next fifteen-minute read.

## Unattended installs

To push C5 itself, use the Windows or macOS installer package — see
[Deploying across an organisation](/c5/configuration/deploying).

Add `--policy-expected` to the install script, or run `growther policy expect` after
installing. C5 then treats the absence of a policy as a fault rather than a choice, and
disables the anonymous first-user setup so nobody can claim the administrator seat before
your policy arrives. The first administrator comes from the device or through your identity
provider instead and, like every administrator, needs a sign-in method of its own: a
passkey, a password or a PIN (any one), or sign-in through your identity provider (see
[Who counts as an administrator](/c5/security/permissions#who-counts-as-an-administrator)).

**From the device.** On the machine that hosts C5, as the account that runs it:

```bash
growther user bootstrap-admin --name "IT Admin"
```

The account starts with no sign-in method. The person opens C5 on that machine, and profile
setup asks them to choose a **Passkey**, a **Password** or a **Pin**. Until they have, the
account cannot act as an administrator, and it can be opened only on that machine (and from
the network as well, if credential-less sign-in from the network is allowed).

**Through your identity provider.** Add `--external-id <issuer>|<subject>` to the same
command to tie the account to the person's identity at your provider. It then has no local
sign-in and nothing to choose: the person signs in through your provider, and can act as an
administrator as soon as they have, provided your provider gives them the administrator role
or group (without it, that first sign-in makes them a teammate). If your policy turns on
**Require single sign-on**, use this form: local sign-in is off, so an account made without
`--external-id` never reaches profile setup. With **Create users on first sign-in** turned
on, you can skip the command altogether: a person your provider places in the administrator
role or group gets an administrator account the first time they sign in.

See [`growther user`](/c5/cli/commands#growther-user) for the rest of the command, including
adding an administrator to a machine that already has accounts.

`growther doctor --json` reports *Managed install* with the marker and the number of
administrator accounts, which is what an Intune detection script or a Jamf extension
attribute should read. It warns while there are none. An account made with
`bootstrap-admin` counts as soon as the command has run, before the person has chosen a
sign-in method.
