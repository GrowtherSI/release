---
title: Privacy
description: Exactly what stays on your machine and what does not, when you connect.
order: 3
---

# Privacy

This page is deliberately plain. You should be able to decide about Mothership without
reading between any lines.

## What never leaves your computer

Connected or not, these stay on your machine:

- **Your files.** Anything you upload or your agents create.
- **Your API keys.** Passwords and keys for other services.
- **Your chats.** Whole conversations and their history.
- **What the classifier does.** Its answers, what it learns from them, and how often it is
  used. (If an administrator chooses a classifier model from your providers, the questions
  it is asked go to that provider, like any other work you send it, never to Growther.si.)

Growther.si cannot read them, because Growther.si never receives them. Your chats and tasks are in
encrypted databases in your data folder. Keys in `c5.yaml` and the files your agents make are
ordinary files: see [Local encryption](/c5/security/encryption).

**Crash reports are not sent either.** Errors stay in C5's own log on your machine.

## What is shared when you connect

Connecting shares a limited set of operational information:

- **Which version you run**, so updates can be managed.
- **Your license state**, so your plan works.
- **Measurements of how well things worked** — how often work succeeded, how long it
  took, how often something failed.
- **Instructions that worked well**: the wording of the instructions C5 gives its agents, when your
  results show that a version does better, and review rules that proved right when people here
  confirmed or rejected what they found.
- **How the models you use behave**: the name of each model your agents work with, its technical
  details, and what C5 learned about how to call it.
- **Mistakes a person confirmed**: when somebody confirms in C5 that a review was wrong, the text of
  that review and of the corrected one.

Instructions, rules and reviews are text, not only numbers. C5 checks each of them before it is
sent, and holds back one in which it finds a password or key, an email address, the path of a home
folder, or an IP address. The same goes for models: one that is loaded from a file in a home folder
is not shared. A check like that can miss something: C5 cannot recognize names or what a text is
about. The text of a review can say what the work was about, and quote it. If you do not want that,
turn sharing off.

### Turn sharing off

Sharing is on when your licence includes Mothership, until somebody turns it off.

1. Open **Settings › System** and find **Share Improvements**.
2. Before you decide, an administrator at the machine running C5 can press **Preview**: it lists
   what would be sent, and sends nothing.
3. Turn the switch off and confirm. It takes effect at once, without **Save**. C5 then neither
   sends improvements nor receives them.

If C5 cannot read a switch for sharing or for the Mothership connection, it treats it as off.

Your licence keeps working. An organisation can lock the switch, or turn the whole connection off,
with a [policy](/c5/configuration/enterprise-policy).

## An example

Say you ask C5 to summarize a confidential contract.

**Stays on your machine:** the contract, your request, the summary, the file name, every
word of the conversation.

**May be shared:** that a set of instructions for summarizing was used, how well it scored, and the
wording of those instructions.

If a person then confirms that C5's review of the summary was wrong, the text of that review
may be shared too, after the check above.

## Models C5 downloads

[Memory search](/c5/tools/memory-search), [offline voice](/c5/using-c5/voice) and the
[local classifier](/c5/tools/local-classifier) use models that run on your machine. C5
downloads each one once, from Hugging Face, when the feature that needs it is on, and
checks it against a size and fingerprint recorded in C5 before using it. That download is
a request from your machine to Hugging Face. Growther.si is not part of it, and C5 sends
Growther.si nothing about these models — not whether you have them — and nothing the
classifier keeps: the questions it was asked, its answers, or how often it ran. This is
true whether or not you connect to Mothership.

An administrator can also choose a model from your providers to answer the classifier's
questions ([A model from your providers](/c5/tools/local-classifier#a-model-from-your-providers)).
C5 does not download that model. Its questions go from your machine to that provider like
any other work you send it, under your agreement with the provider, and never to
Growther.si.

The models, their sizes and their licences are listed in C5 under **About › Copyright &
Legal** and in
[Open-source licences and downloaded models](/c5/security/open-source-and-models#check-which-models-c5-downloads).
The Terms section that covers them is
[Models C5 downloads and runs on your machine](https://growther.si/t=models).

## What C5 shows without signing in

C5's health check, `/health`, answers without asking who you are, because supervisors and
installers use it to see that C5 is running. To a caller that is not signed
in — including someone reaching your machine through Remote Control without a paired
device — it says whether C5 is running and serving, the time, and a random number that
changes every time C5 starts (`growther connect` uses it to tell two machines apart; it
identifies nothing), and how many AI requests C5 is running and how many are waiting, with
the limits it sets on them. How often the local classifier is used, how fast it answers, and which
agents those requests belong to are shown only to a signed-in session that is not a paired
device, or to a check made directly on the machine itself. A phone or tablet paired through
Remote Control gets the same short answer as anyone else.

## Fully offline

If you never connect to Mothership, Growther.si receives nothing about your work. C5 is
complete this way. Some people run it with no network access at all, and that is a
supported way to use it: set the egress posture to **Offline** so C5 makes no downloads
or check-ins of its own, and place any models you want by hand. Offline also stops licence
renewals, so your licence runs on its offline grace period; for a machine that will stay
offline for a long time, ask us for an air-gapped licence — see
[C5 needs internet just to stay licensed?](/c5/troubleshooting/faq#c5-needs-internet-just-to-stay-licensed).
See
[Network and egress](/c5/configuration/network) for everything C5 contacts and how to turn
it off.

## Your data is yours

Whatever you decide:

- You can [take your data out](/c5/security/encryption#getting-your-data-out) while C5 runs.
- You can **decrypt your data** yourself.
- You can **delete it**, and it is gone.
- You can **stop sharing**, and keep everything.

There is no version of C5 where your work is held somewhere you cannot reach.

## Storage and encryption

Your work is stored in encrypted databases in your data folder. See
[Local encryption](/c5/security/encryption) for how that works and what to back up.

## Questions this page does not answer

For the plain-words version of what stays on your machine and what can leave, see
[what a private AI agent means](https://growther.si/private-ai-agent) on growther.si.

For formal terms — the legal agreement, the data processing agreement, and the privacy
policy — see the links in the footer of [growther.si](https://growther.si).

If something here is unclear, ask before you connect. See
[Getting help](/c5/troubleshooting/getting-help).
