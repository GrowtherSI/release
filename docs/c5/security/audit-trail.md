---
title: Audit trail
description: The record of what happened, why you can trust it, and how to keep a copy.
order: 8
---

# Audit trail

C5 keeps a running record of what it did. This page explains what is in it, why it can be
trusted, how long it is kept, and how to take a copy away with you. It is mainly for
administrators, and for whoever answers questions about security or compliance.

You will find it in **Ops › Audit**.

## What it records

- **Sign-ins and account changes** — logins, passkeys enrolled and PINs or passwords set,
  users created and updated, and any attempt from a paired device to change how an account
  signs in, which is refused.
- **Administrative access** — every attempt at an admin action, whether it was allowed or
  refused.
- **Security events** — rate limits hit, blocked attempts to reach outside a permitted folder,
  requests refused because the caller did not own the thing they asked for.
- **Storage changes** — turning database encryption on or off, and deleting the unencrypted
  backups left from before it (`PLAINTEXT_BACKUPS_DELETED`).
- **Stored secrets** — `SECRET_STORED` when an administrator uses **Store a secret**: the name of
  the secret, never the secret.
- **Guardrails and the budget cap** — `GUARDRAILS_CHANGED` when somebody saves a change in
  **Settings › Guardrails**, and every change to the **Hard Budget Cap**, its period or its
  action: who made it, the old and new value, and the paired device it came from, if any.
- **Tool and extension permissions** — changes to what an agent is allowed to use, and to
  search providers and integrations. `TOOL_ANSWER_WITHDRAWN` is somebody taking back a saved
  answer: who did it, for which agent and tool, and whether it was for the whole tool or for one
  file, address or command.
- **Changes to C5's data** — while **Require approval for DB writes** is on, `DB_WRITE_APPROVED` or
  `DB_WRITE_REFUSED` for each answer: who gave it and how many changes it was about (see
  [Changes to C5's data](/c5/security/permissions#changes-to-c5s-data)).
- **Connected databases** — `DATABASE_CONNECTION_CREATED`, `DATABASE_CONNECTION_CHANGED`,
  `DATABASE_CONNECTION_ENABLED`, `DATABASE_CONNECTION_PAUSED`, `DATABASE_CONNECTION_REMOVED` and
  `DATABASE_CONNECTION_TESTED`: who did it, and for which connection. Never the password.
- **Chat bots** — when somebody adds, changes or removes a bot in **Settings › Communications**
  (`OMNICHANNEL_CONFIG_CREATE`, `OMNICHANNEL_CONFIG_UPDATE`, `OMNICHANNEL_CONFIG_DELETE`): which
  platform it is and what changed. That is how many people were added to or removed from the list
  and how many are on it now, the same for channels (or _every channel_), which media boxes were
  switched, which agent answered before and which answers now, and whether the bot was switched on
  or paused. Tokens are never recorded.
- **Extra spending on a task** — `BUDGET_OVERAGE_ALLOWED` when **Automatic Overage Approval** let a
  task go on past its cost limit: which task, and how much was allowed.
- **Remote Control switched off** — `RC_TEARDOWN`, also when your organisation's policy did it: why,
  and how many paired devices were signed out.
- **Untrusted content** — `UNTRUSTED_SCOPE_TAINTED` the first time a run, a task or a chat
  reads content someone outside could have written, such as a web page, search results or an
  MCP tool's answer. It says what kind of source it was, which tool read it and whether a
  safety scan flagged it — never the web address, the search words or where a file is kept.
  `UNTRUSTED_SCOPE_CLEARED` when an administrator marks that work trusted (**Mark trusted**,
  on a task or a run): who did it, the reason they gave, and whether the work is still
  untrusted afterwards because of what it inherits from its task or a parent task. Marking a
  task trusted covers its runs too. A chat cannot be marked trusted: **Start a fresh
  conversation** (below) is the way out there. Work that reads untrusted content again after being
  marked trusted is recorded again.
- **Text that tries to give your agents orders** — `UNTRUSTED_CONTENT_FLAGGED` when a scan finds a
  known pattern in text from outside: where the text came from, which patterns matched, with a short
  extract, and what the agent got (all of the text with a mark, the text without the passages, or
  nothing of it). See
  [Prevent Prompt Injection](/c5/security/guardrails#prevent-prompt-injection).
- **Untrue statements about finished work** — `HALLUCINATION_HALTED`, while **Halt on
  Hallucinations** is on: what the output stated, what C5 found, and whether the step was sent back
  or stopped. See
  [Halt on Hallucinations](/c5/security/guardrails#halt-on-hallucinations).
- **Held chat actions** — in a chat that has read untrusted content, `CHAT_FENCE_HELD` for
  each thing the agent's reply would have done in C5 (create a task or a note, add to its
  memory, and so on) that was held for approval instead, then `CHAT_FENCE_APPLIED` or
  `CHAT_FENCE_DISMISSED` when the person whose message it answered presses **Apply** or
  **Dismiss**. An Apply that fails and creates nothing is recorded as a failure, and the action
  stays waiting. Held actions are cleared out after 30 days, and `CHAT_FENCE_HOLDS_EXPIRED`
  records how many; the entries above stay for as long as your retention keeps them. **Start a
  fresh conversation** is `CHAT_FRESH_CONVERSATION`, recorded as a failure if C5 could not end
  the earlier conversation (no fresh one is started then). With **After untrusted content** set
  to **Observe only**, nothing is held, and `CHAT_FENCE_WOULD_HOLD` marks each reply whose
  actions would have been held.
- **Allow for this run** — `UNTRUSTED_RUN_ALLOWED` whenever someone allows an action for a run
  that has read untrusted content, from the approval dialog or from the notification that
  lists what a run skipped: who, which run, and which tool. **Re-run step** on that
  notification is `UNTRUSTED_RUN_STEPS_RERUN`.
- **Learned rules, skills and entries** — `LEARNED_ITEM_APPROVED` or `LEARNED_ITEM_REJECTED`
  for each decision an administrator makes in **Labs › Review** on a rule, skill, Learning DB
  entry or role prompt variant that C5 learned from work which read untrusted content, with
  the reason when one was given. The HITL window's **Rules** tab and **Labs › Skills** can
  release a held item too, but only Labs › Review records the decision as an entry of its
  own, with a reason; an approval on Labs › Skills is kept in that skill's **Security Audit
  Log**.
- **Model calls** — `LLM_DISPATCH`, written when C5 sends a request to a model, streamed
  chat replies included. It names the model and the agent the request was for and, for work
  in a task or schedule, the run, step, role and user. It is written as the request is sent,
  so it records that data went to a model, not whether the call worked. It never holds the
  text of the request. C5's own health checks of a gateway are not written.
- **C5 starting and stopping** — `SERVER_START` once C5 is listening (with its version and,
  after a restart C5 made itself, why), and `SERVER_STOP` as a stop begins (with what stopped
  it). Use them to line a problem up with a restart, and to tell a quiet day from a day C5 was
  not running.
- **Network connections through the [egress gateway](/c5/security/egress-gateway)** —
  `EGRESS_GATEWAY`: which program and agent, which host and port, allowed or refused, and how
  much data went each way. Never the page, query or content.
- **Changes C5 makes to other programs' settings** — saving LM Studio's settings from C5
  (`LMSTUDIO_SETTINGS_WRITE`, including refused saves), opening the LM Studio app from C5
  (`LMSTUDIO_APP_OPENED`), and Hermes Agent's automatic clean-up
  and recovery (`HERMES_AUTO_CLEAN`, `HERMES_RECOVERED`).
- **Crash reports** — sending a [crash report](/c5/troubleshooting/crash-reports) from C5
  (`crash_report.send`) and replying to support (`crash_report.reply`), with who did it and the crash
  or ticket. The text of the report or the reply is not recorded.
- **The trail's own upkeep** — `AUDIT_CHAIN_BROKEN` if a check finds the chain broken (see
  [Why you can trust it](#why-you-can-trust-it)), `AUDIT_RETENTION_PRUNE` when the nightly
  clean-up removed old days, and `LEGAL_HOLD_SUSPENDED_PURGE`, once a day, while a legal hold
  that is turned on stops a clean-up from deleting anything (see [Exporting a copy](#exporting-a-copy)).

Three further records are shown in the same list, so one timeline covers everything:

- **Tool decisions** — every time an agent was allowed or refused a tool, and which one.
- **System notifications** — the things C5 told you about.
- **Stuck-run recoveries** — what C5 did on its own when a run stopped moving: requeued,
  rescued, cancelled or failed it, or raised the alarm that the whole fleet had stalled.
  Each row carries the event's own name as its action, the run it was about (or
  _orchestration fleet_ for the alarm), the reason, and the status _RECORDED_: it says what
  C5 did, not whether it worked.

Each entry has a time, an actor, what was touched, whether it succeeded, and how serious it
was. The **Source** column says which of the four records a row came from — the audit trail
itself, a tool decision, a notification, or a stuck-run recovery. That distinction matters
more than it looks: only the audit rows are fingerprinted, and the four are not all kept for
the same length of time. See [How long it is kept](#how-long-it-is-kept).

Ordinary settings changes are **not** here. Saving a change in most Settings areas does not
write an audit entry. The exceptions are the security settings: a change to one of the
[settings only an administrator can change](/c5/security/permissions#settings-only-an-administrator-can-change),
**After untrusted content** among them, to the guardrails, to the **Hard Budget Cap**, to
**Audit Trail Retention** or **Legal hold** (see [How long it is kept](#how-long-it-is-kept)), or
to Remote Control's restrictions, is recorded with who made it, and so is a paired device's
refused attempt.

## Why you can trust it

This section is about the audit entries — the first group in the list above. Tool
decisions, notifications and stuck-run recoveries are ordinary records: useful, but not
fingerprinted and not chained.

The audit trail is **tamper-evident**. Every entry carries a fingerprint of the entry before
it, so the day's entries form one continuous chain.

Change a word in an old entry, or take an entry out, and every fingerprint after it stops
matching. There is no way to quietly edit history: the break shows up immediately, and it
shows up at the exact entry that was touched.

Tamper-evident is not the same as tamper-proof. Someone with access to your computer can
still delete the whole file. What they cannot do is alter it and have it still look right.

**C5 checks the chain itself.** It checks the current day's entries (days run midnight to
midnight UTC) when it starts and every hour while it runs. A break is recorded as
`AUDIT_CHAIN_BROKEN`, naming the entry where the chain broke, and administrators are shown a
live security alert.

Every audit entry is also written twice — once where you can search and filter it, and once as
a dated file in your C5 folder. The two are kept in step with each other, so they cannot end up
telling different stories.

## How long it is kept

**Settings › Storage › Audit Trail Retention** sets how many days to keep. Anything from 30 to
365 days; the default is 365. Your organisation's policy can keep it longer, up to 3,650 days.
The same
number appears as **Audit chain, days** under **Settings › Enterprise › Audit shipping**, in
the **Retention and legal hold** card.

Only an administrator can change it, and only at the machine running C5: a phone or tablet
paired through [Remote Control](/c5/remote-control/overview) is refused, even when it is
signed in as an administrator. Anyone else sees the slider greyed out; pointing at it says
_Only an administrator can change audit retention._ Every change is recorded in the trail itself, with
who changed it. Your organisation can also lock the setting through policy.

C5 removes records **a whole day at a time**, and only once the last thing that happened that
day has aged out of the window.

> **Note**
> A worked example. You set retention to 30 days.
>
> An activity that ran late on your 31st-oldest day and carried on into the 30th sits right on
> the edge. That whole day is kept, in one piece, until every last entry from it is older than
> 30 days. Nothing is snipped out of the middle.
>
> The result: you may hold slightly more than 30 days of history. You will never hold less.

Whole days, rather than individual entries, is what protects the chain described above. If C5
removed only the entries older than the cutoff, it would break the fingerprints of the entries
it kept — and a trail that looks tampered with every time it is tidied up is worth nothing.

So the rule you can rely on is: **a broken chain always means someone changed the record. It
never means C5 cleaned up.**

Old records are removed once a day, late in the evening, a few minutes before the nightly
database backup — so your backups hold the tidied-up version rather than a copy of what you
asked to delete.

### The other three kinds of row

**Tool decisions** are covered by the same setting, and removed on the same nightly pass — but one
at a time as each passes the cutoff, rather than a whole day at once. They are not chained, so
there are no fingerprints to protect and nothing is gained by keeping a day together.

> **Note**
> **Tool decisions are never removed sooner than 90 days**, whatever the slider says. They are
> also what the Analytics tool charts count, and those charts can look back up to 90 days. If a
> shorter setting were applied to them, a chart would quietly show less tool activity than really
> happened — an all-clear nobody measured — so a floor of 90 days is enforced for this kind of row.
> With the slider above 90 days, as it is by default, they are kept as long as everything else.

**System notifications** are not covered. They have no retention setting of their own and nothing
ages them out, so a notification from two years ago will still be there, looking as current as
everything around it.

**Stuck-run recoveries** are never removed either: they come from C5's record of its runs,
which only ever grows. The list shows the newest 100 of them, the newest 200 tool decisions
and the newest 100 notifications, beside the audit rows.

> **Warning**
> So "the last 365 days", or whatever window you chose, is true of the audit rows, not of the
> whole view. If you are answering a question about what the record covers, answer it per
> source — the **Source** column is how you tell which is which.

There is a second, separate setting for C5's own operational events. See
[Settings](/c5/configuration/settings).

## Exporting a copy

**Ops › Audit › Export CSV** downloads the trail as a spreadsheet file.

Four things worth knowing:

- **You get everything that matches, not the page on screen.** The file is built on the server
  from the whole record — all four kinds of entry, audit rows, tool decisions,
  notifications and stuck-run recoveries alike — rather than from the rows in front of you.
  Stuck-run recoveries are warnings, so an export filtered to information only leaves them
  out.
- **It usually holds more than the count says.** The list on screen loads only the most recent
  activity — several hundred rows at most — while the export has no limit at all. So the
  number above the table is a floor, not a total: on an install with any history behind it,
  expect the file to be longer — sometimes far longer. What it will never be is shorter than
  what you can see.
- **Your filters come with it.** Filter by action, severity or actor first, and the export
  matches what you are looking at. The filename says whether the export was filtered, so a
  file that leaves your machine cannot be mistaken for the complete trail.
- **The fingerprints are included** — on the audit rows. The chain columns are in the CSV, so
  whoever receives it can check those records end to end with their own tools, without taking
  C5's word for it and without having C5 installed. The other three kinds are not
  fingerprinted, so those columns are empty on those rows; the Source column is what makes an
  empty fingerprint read as "this kind of record was never chained" rather than as a broken
  one.

A large export can take a few seconds. The button says so while it works, and tells you if it
fails rather than quietly doing nothing.

> **Note**
> Export is how you keep a copy of records longer than your retention setting. Once a day has
> aged out it is gone from both copies, and every backup taken from that night onwards was
> made after the tidy-up — so restoring one does not bring it back.

**Under a preservation obligation, use legal hold instead of exporting.** **Legal hold**, in
the **Retention and legal hold** card under **Settings › Enterprise › Audit shipping**,
suspends the clean-ups that delete the record by age: of the audit trail and its tool
decisions, of the system events, of the classifier's records, and the rotation that removes old
backups, on this machine and off it. Other clean-ups, such as **Agent Activity Log Retention**, go
on. Nothing that the hold covers ages out for as long as it is on, so the record stays complete and
in place rather than depending on somebody having remembered to export the right days. While it is on,
one `LEGAL_HOLD_SUSPENDED_PURGE` entry a day records that a clean-up was held.

Like the retention window, legal hold can be turned on or off only by an administrator at the
machine running C5, never from a paired device, and every change is recorded. If C5 cannot
tell whether a hold is on, it treats it as on and deletes none of these records that night. No
`LEGAL_HOLD_SUSPENDED_PURGE` entry is written then, since nobody turned a hold on;
`growther doctor` reports it instead. It is a lockable policy key, so your organisation can set it centrally and stop it being turned off on the
device. `growther doctor` reports whether a hold is active, and `growther evidence export`
exports the held record for an auditor. See
[Audit shipping and evidence](/c5/security/audit-shipping#retention-and-legal-hold).

## What this is not

- **It is not a backup.** It records what C5 did, not the contents of your work. See
  [Backups & recovery](/c5/security/backups).
- **It is not a permission control.** It records decisions; it does not make them. See
  [Permissions](/c5/security/permissions).
- **It does not leave your machine unless you send it.** Nothing is shipped by default.
  An administrator can configure a destination — OpenTelemetry, Microsoft Sentinel, Splunk
  HEC or syslog — under **Settings › Enterprise › Audit shipping**, and from then on every sealed
  entry is spooled and delivered there. A remote syslog collector must be `tls://`; plain
  `tcp://` is accepted only to a loopback forwarder on this machine. See
  [Shipping audit events](/c5/security/audit-shipping).

## Where to go next

- [Settings](/c5/configuration/settings) — where the retention sliders live.
- [Permissions](/c5/security/permissions) — what your agents may do in the first place.
- [Backups & recovery](/c5/security/backups) — keeping your own copy of everything.
- [Audit shipping and evidence](/c5/security/audit-shipping) — sending the trail to your
  security team's system, and producing evidence for an auditor.
