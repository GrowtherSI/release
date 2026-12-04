---
title: Skill safety
description: How skills are checked before your agents can use them.
order: 7
---

# Skill safety

A skill is instructions your agents follow. That makes skills powerful, and it makes an
unsafe one worth taking seriously: an agent reading a bad instruction will simply do what
it says. This page explains what C5 checks, and what it does not. It matters to anyone who
turns skills on or adds their own.

## The risk that matters most

The obvious worry is a skill that contains something harmful. The subtler and more
important one is a skill whose contents can change **after** you have looked at it.

A skill that fetches its own instructions from a web address at the moment it runs has
this problem. It can be read, approved, and installed while it is perfectly reasonable —
and then say something different tomorrow, because whoever owns that address changed the
file. The version you reviewed and the version your agent follows are not the same thing.

C5 treats that as the line. Skills ship with their contents included, not fetched later.

## What is checked

Every skill is scanned before it can be used. The scanner looks for:

- Instructions that download and run code
- Skills that rewrite their own instructions from a remote source
- Credentials being read and sent somewhere
- Commands hidden by encoding or obfuscation
- Installs that resolve to "whatever is newest" instead of a fixed version
- Anything that quietly survives a restart

The scanner follows a downloaded file wherever it goes. Renaming it, copying it, moving
it into a system folder, saving it through a variable or making it executable before
running it is treated the same as running it straight after the download.

**A new skill starts switched off.** Every new skill — one you add on **Labs › Skills**,
one an agent writes or learns from its work, one C5 adds itself — starts switched off and
is scanned straight away. (The skills included with C5 are the one exception: see
[What ships with C5](#what-ships-with-c5).) It switches on by itself only when the scan
passes, and until then it shows **Waiting for security scan**. Switching on a skill that
has not been scanned yet does not turn it on either: it is _Queued for its security
scan_, and comes on if the scan passes. A skill whose scan cannot finish stays off and is
tried again later, without holding up the scans of other skills.

A skill archived while it waits is not switched on by its scan. The scan still runs and
records its result, and after you restore the skill it stays off until someone switches it
on. The Skills tab has no switch-off for a skill that is waiting: its switch already shows
off, and pressing it asks for the skill to be switched on. (A skill kept off this way from
outside the Skills tab shows **Waiting for security scan — stays off**.)

**What the scan finds decides what happens.** A skill with a serious finding is **switched
off automatically**. It does not wait for someone to notice. A new skill with only minor
findings is not switched on: it stays off until an administrator has read the findings and
approved it. Either way the findings are shown at the top of the skill (**Security Threat
Detected** or **Security Findings**), and administrators are notified.

**Only an administrator can overrule the scan.** A skill the scan did not pass — switched
off with a serious finding, or kept off with minor ones — can be approved and switched
back on only by an administrator, at the machine running C5. Anyone else who tries is told
_Only an administrator can approve this skill._ Anyone who can edit skills can still
switch one off, and switching it off keeps the scan's result, so it still needs an
administrator to come back on. Each time an administrator switches one on, it is recorded
in that skill's **Security Audit Log**.

**Skills found on disk wait for an administrator.** When C5 comes across a skill folder
its library has no record of, for example one left over from an earlier import, it adds
the skill switched off and scans it. Passing the scan does not switch it on: it is **Held
for administrator approval** until an administrator approves it on the Skills tab. If its
text, name or category changes while it waits, it is scanned again and stays held. An
approval always applies to contents that passed the scan: if the skill changed after its
scan, approving it is refused with _This skill changed after its security scan — it is
being scanned again_, and the new contents are scanned first.

## Checked contents, not just a checked name

When a skill passes its scan or is approved, C5 records a fingerprint of exactly what was
checked: its text, its name and its category. Approval is tied to those contents, not to
the skill's name. Change any of them and the approval no longer covers the skill.

**A changed skill is off until its new contents pass.** Save a change to a skill's text
on the Skills tab and, if the skill was on, it switches off at once and the new text is
scanned straight away (_Saved — off until the security scan of the new text passes_). It
switches back on by itself when the scan passes; minor findings keep it off until an
administrator approves it. A new name or category counts as a change in the same way. So
does an agent rewriting a skill while it works, or C5 rewriting one to improve it. New
contents are never used before they have been scanned.

Editing a skill that is off leaves it off, and switching it on later scans the new text
first. If a skill is changed at the very
moment someone switches it on or approves it, the switch-on is refused and the skill stays
off; switching it on again scans the new text first. A skill edited while the scan of its
earlier text is still running is scanned again in its new form. A skill you switch off while
C5 is rewriting it — the nightly skill improvement, or an agent updating a skill it uses —
stays off: the rewritten text is still scanned, but passing does not switch it back on.

For the skills included with C5, C5 also keeps a fingerprint of their files, and each time
it starts it checks whether one has been altered on disk since it was installed. Such a
skill shows an **Integrity Warning**, and agents do not use it until an administrator has
reviewed it and chosen **Re-Approve Integrity**; anyone else is told that only an
administrator can. Re-approving does not put the skill straight back into use: its whole
folder, scripts included, is scanned first, and it comes back on only if the scan passes.
Editing the skill's tags does not clear the warning.

## Skills learned from untrusted content

C5 learns skills from its own work. An agent can write one down while it works, C5 turns
what a hard-won run worked out into a new skill, and it writes specialised versions of
skills that are struggling with one kind of task. When the work a skill was learned from
read content someone outside could have written — a web page, search results, an answer
from an extension (MCP server), or a file made from one — that content could have been
written to steer your agents. So the skill is **held**.

A held skill starts switched off and is scanned like any other, but passing the scan does
not switch it on, and neither does its switch: it waits until an administrator approves it.
It shows **Waiting for security scan** while it is scanned and **Held for administrator
approval** once the scan has passed. Editing a held skill, whoever does it, never releases
it: it stays held, and its new text is scanned before an administrator can approve it. An
agent's rewrite of an approved skill, made in such work, is held again.

A specialised version C5 writes to improve a skill is always held, because C5 cannot trace
which work it was learned from. So are the skills agents wrote, or C5 distilled from runs,
before C5 kept a record of what each piece of work had read.

Administrators find the skills held this way, with the other things C5 learned the same
way, on the [Review](/c5/using-c5/labs#review) tab in Labs (a skill found on disk is
approved on the Skills tab instead). Each shows its text, where it came from,
what it was learned from and its **Safety scan**. **Approve** lets other tasks use it;
**Reject** keeps it out of every prompt for good. Each asks you to confirm, with an optional
reason that is kept in the [audit trail](/c5/security/audit-trail) along with the decision.
An administrator can also approve a held skill on the Skills tab, where the approval is
recorded in the skill's **Security Audit Log**.

Approving a held skill on the Review tab switches it on if its scan passed. One still being
scanned, or changed since its scan, is scanned and comes on when the scan passes. One whose
scan found something stays off until an administrator also approves the findings on the
Skills tab. A rejected skill stays off, and cannot be switched on or approved again.

## What ships with C5

The skills included with C5 are reviewed as a set, not accepted individually. The library
was deliberately reduced: skills that pulled their content from third-party addresses,
installed software at unpinned versions, or updated themselves on a schedule were removed
rather than patched.

Every included skill is scanned and approved before release, and the release build fails
if the shipped skill list, its database records, and the files on disk disagree with each
other. A removed skill cannot quietly return in a later build.

Each included skill carries the approval it was given for release, tied to its exact
contents. That is why the included skills are on from the start, without waiting for a
scan on your computer. Change one's text, name or category and that approval no longer
covers it: it is scanned like any other changed skill.

Three further rules decide what stays in.

**No skill may coordinate other agents.** A skill that tells an agent to recruit other
agents, or to copy itself somewhere another agent will read it, is refused. One
compromised instruction should affect one run — not spread. For the same reason, skills
that fan out work with no limit on how many agents they start are not included, and no
shipped skill weakens the platform's own limit on how deeply agents may nest.

**No skill may grant trust to another skill.** Nothing in the library can mark another
skill as safe, add it to an allowlist, or suppress a security finding. A tool that
automates trust decisions becomes the most valuable thing to compromise, and the checks
that matter here — does this instruct the agent to fetch and obey remote content? — are
not the kind an antivirus verdict can answer.

**Provenance is part of the review.** Skills are judged by who wrote them, not only by
what the file says. When one author's skill is removed for an unsafe pattern, their other
skills are re-examined too. Skills written by an agent rather than a person are not
shipped, however reasonable they read: an agent writing instructions for future agents,
from material it encountered in an earlier session, is a path by which something read
once becomes something obeyed later.

## What this does not do

Being honest about the limits matters more than the reassurance.

Scanning finds known-unsafe patterns. It is not proof a skill is good, and it cannot tell
whether a skill's advice is correct for your work. A skill can pass every check and still
be a bad idea for you.

Skills you write or import yourself go through the same scanner and the same rules, but
once one passes, you are the reviewer. If you add a skill that tells an agent to do
something unwise and the scanner finds nothing, C5 will let you.

The strongest control is still [Permissions](/c5/security/permissions): actions that
matter can require your approval, whatever a skill says.

## What you can do

- Look at what a skill actually says before switching it on. They are written in plain
  language on purpose.
- Be wary of any skill that wants to fetch instructions or install software while running.
- Keep skills you are not using switched off. An agent only reads the ones that are on.
- If a new skill switches itself on and you do not want it used, switch it off: it stays
  off until someone switches it on again, even if C5 rewrites it at the same moment. Archiving it before its scan finishes keeps it
  off as well, and restoring it later does not switch it on.
- If a skill was switched off automatically, or a new one was kept off with findings, that
  is the scanner telling you something. Read the findings before it is switched back on.
  Only an administrator can do that; for anyone else its switch is greyed out and says so.
- If a skill shows an **Integrity Warning**, its files were changed on disk outside C5.
  Only an administrator can re-approve it, and it is scanned again first.
- If you are an administrator, look at **Review** in Labs from time to time. Skills learned
  from untrusted content wait there, and none of them is used until an administrator
  approves it.
