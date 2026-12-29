---
title: Data protection
description: What C5 checks for before anything leaves your machine.
order: 6
---

# Data protection

C5 agents use tools — searching the web, calling an API, posting to a service.
Every one of those is a moment where something could leave your machine that you
did not mean to send.

Before any tool runs, C5 reads what it is about to send and looks for things that
should not be going anywhere. It is on for everyone from the start; only an administrator
can change how it responds.

## What it looks for

**Credentials.** API keys and tokens for the services people actually use —
OpenAI, Anthropic, AWS, GitHub, Stripe, Slack, Telegram, Google, and others — plus private
keys, JWTs and `Authorization: Bearer` headers. It also catches the common shape
of a secret written into a config line, like `api_key = "..."`. For Slack that includes
app-level tokens, which begin with `xapp-`. The tokens of Slack and Telegram bots are also looked for
in skills when C5 checks them, and in the lessons it would share through Mothership: a lesson that
holds one is not sent.

**Personal information.** Email addresses, payment card numbers, IBANs, US Social
Security numbers and internationally formatted phone numbers. C5 looks for these while
**Block PII Exfiltration** is on in **Settings › Guardrails**, as it is from the start, or
while **Scan PII** is on in the card described below. Credentials are looked for whenever C5
checks at all.

A web address that names a high-resolution picture, such as `photo@2x.jpg` or
`logo@3x.png`, is not an email address, so unattended work can read and fetch it, and chat
does not mask it into a broken link. A real email address is still caught, even with a file
ending added after it: `jane.doe@example.com.jpg` is still `jane.doe@example.com`.

Card numbers, SSNs and IBANs are **checked, not guessed at**. C5 runs the real
validation rules — the checksum on a card, the mod-97 check on an IBAN, the
number ranges the SSA has never issued — so an order number or a record ID does
not get flagged as a credit card just because it is the right length.

## What happens when it finds something

An administrator chooses, in **Settings › Tools**, under *Egress Data-Loss Prevention*, at
the machine running C5 (see
[Settings only an administrator can change](/c5/security/permissions#settings-only-an-administrator-can-change)):

| Setting    | What C5 does                                                                                                                  |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **Redact** | Masks the value, then lets the tool run. In work nobody is watching, it blocks the call instead (below). This is the default. |
| **Warn**   | Records what it found and lets the call through unchanged.                                                                    |
| **Block**  | Stops the call. The tool never runs.                                                                                          |
| **Off**    | No checking, apart from the check after untrusted content (below).                                                            |

In chat, with redaction, the agent's request still goes out and still works — the
sensitive value is replaced with a marker like `«REDACTED:credit_card»` before it
leaves.

**Scan PII**, on the same card, also looks for personal information. While **Block PII
Exfiltration** is on it is switched on and cannot be changed there; the card says _Set by
Guardrails > Block PII_. If your organisation's policy sets the mode, the card shows it greyed
out with **Managed by your organization**.

**The card shows the mode C5 enforces.** Until an administrator chooses one, that is
**Redact** while **Block PII Exfiltration** is on in **Settings › Guardrails**, and **Off**
otherwise. A stored mode C5 does not recognise is enforced, and shown, as **Block**. **Save**
on **Settings › Tools** stores only the settings you changed there, so saving another switch
never changes this one.

### In work nobody is watching

Task runs (a task you started included), schedules, and the calls Hermes Agent or PicoClaw
make through **C5 tools over MCP** run with nobody watching each call. A masked value changes what a call does, and nobody would
see it run that way. So there, where **Redact** would mask a value, C5 blocks the call
instead. That covers every tool, including the ones that only write inside C5, such as a
note or a deliverable, and what a command run by that work sends over the network, wherever
the [egress gateway](/c5/security/egress-gateway) can read it. **Warn**, **Block** and **Off**
apply as an administrator set them. In chat, **Redact** masks the value and lets the call
run.

Blocking a call there instead of masking it does not stop the work. The agent is told that
the value was not sent, not even masked, and to call the tool again without it: leave it out,
or describe it in words, such as _the council's press office_ instead of its email address.
It is also told that nothing else needs to change and that the setting cannot be changed from
there, so it does not spend its turns asking. A news schedule whose article quotes an email
address, for example, can write the article without the address, and the run carries on.
The refused call is listed in **Tool Activity**, denied by DLP. Whenever C5 blocks a call
for a secret or personal information, in **Block** mode too, the agent is told the same: try
again without the value, and the policy cannot be changed from there. It is never told to
ask for the policy to be lowered.

### After work reads untrusted content

Once a task, schedule or chat has read content from outside C5 — a web page, a search
result, a file from the web, an extension's answer — some of what it sends is checked
whatever the mode, **Off** included:

- A secret in a web address it opens or downloads from, or in a call to an extension (MCP
  server) that reads, is blocked. So is personal information there, while C5 is looking for
  it (above).
- A secret in a search is blocked. Personal information in a search follows the mode, as it
  would otherwise: masked in chat by default, blocked in work nobody is watching. The
  Guardian is also told what kind of personal information the search carried.

This applies while **After untrusted content**, in **Settings › Extensions**, is **On
(recommended)**, as it is from the start, or **Strict**. Only an administrator can change
that setting. For what counts as untrusted content and what else changes, see
[Guardrails](/c5/security/guardrails#6-after-untrusted-content).

## Turning it on

It is already on. **Block PII Exfiltration** in **Settings › Guardrails** ships
enabled, and that is all that is needed: with no mode chosen, C5 masks in chat and blocks in
work nobody is watching. An administrator uses **Egress Data-Loss Prevention** in
**Settings › Tools** only to choose **Warn** or **Block** instead, or to keep checking with
Block PII Exfiltration switched off. With that switch off and no mode chosen, C5 checks
nothing apart from the check after untrusted content, so choose a mode, and switch on
**Scan PII** to keep looking for personal information too.

## Questions to a database

When an agent uses a [database connection](/c5/tools/databases), C5 checks the statement like any
other call, with one difference: a statement is not masked, because it would then ask something
else. While **Block PII Exfiltration** is on, a statement that holds a secret or personal
information, such as an email address, is not run. Let the agent look for something else instead,
such as a customer number or a date.

## Crash reports

A [crash report](/c5/troubleshooting/crash-reports) goes to Growther.si only if your **Crash
Reports** setting allows it, and by default only when you press **Send**. C5 builds it from a fixed
list of facts about the crash and takes out the passwords, keys, names, addresses and phone numbers
it recognizes. Like the checks on this page, it cannot recognize everything, so read the report
first.

## Pictures that load from other sites

A picture in formatted text is fetched by your browser from wherever it lives, the moment
the text is shown, and its web address can carry information to that site. No tool runs, so
the checks above would never see it. C5 closes that route in two places:

- **Wherever C5 shows formatted text** — the Library, a task's details, chat replies,
  notifications — it never loads a picture from another website: pictures stored in C5 as
  attachments, and pictures embedded in the text itself, show as usual. A picture on another
  website shows as its name followed by _(image on example.com: not loaded)_, and C5 never
  fetches it, whoever wrote the text.
- **In what untrusted work writes** — a note, document, deliverable, project or task written
  after the work read untrusted content, or filed by an outside agent through C5's agent
  API — every picture except one stored in C5 as an attachment or embedded in the text is
  replaced by a short note naming where it pointed, such as _[image removed: chart from
  example.com — written after reading untrusted content]_.

See [Pictures from other websites](/c5/using-c5/library#pictures-from-other-websites).

## What this does not cover

Worth being straight about:

- It checks what agents **send to tools**. It does not look for secrets or personal information in
  what tools send back, or in the agent's own written replies (though a picture in a reply is never
  fetched from another site, as above). What comes back from outside is checked for something else,
  text that tries to give your agents orders: that is **Prevent Prompt Injection**, in
  [Guardrails](/c5/security/guardrails).
- It checks every tool call C5 carries out. What commands send, and the agent gateways' own
  connections while they are routed through C5 (by default, whenever these checks are on),
  are checked only where the [egress gateway](/c5/security/egress-gateway) can read them.
  Tools that run inside an agent gateway are not checked call by call, and a model
  provider's own web search runs outside C5 entirely. That is why, by default, C5 switches
  off OpenClaw's own shell and web tools, leaves a provider's own web search out of its
  requests, and uses Hermes Agent and PicoClaw for chat only; in a chat with Hermes Agent or
  PicoClaw, their own tools still run, checked only as far as the egress gateway can read
  what they send. Only an administrator can turn this off. See
  [Native network tools](/c5/configuration/agent-gateways#native-network-tools).
- It looks for recognisable formats. A secret with no distinctive shape — a
  password in a sentence, say — will not be spotted.
- **Logs are plain text**, outside the encrypted databases. See
  [Where your data lives](/c5/configuration/data-location#the-four-kinds-of-files).
- **Prevent Prompt Injection** and **Halt on Hallucinations** in **Settings › Guardrails** are
  separate checks with limits of their own. The first compares phrases, so a disguised instruction
  can pass. The second compares what an agent says it did with what C5 recorded; it does not check
  facts about the world. Neither looks for private information.

The checks themselves never contact the internet. All checking happens on your machine,
which means it works the same in an air-gapped install as anywhere else.

## Where to go next

- [Permissions](/c5/security/permissions) — decide what agents may do at all.
- [Encryption](/c5/security/encryption) — how your data is stored at rest.
- [Guardrails](/c5/security/guardrails) — where **Block PII Exfiltration** and the web
  allowlist live, and what changes after untrusted content.
- [Egress gateway](/c5/security/egress-gateway) — the same checks on what commands and the
  agent gateways send.
