---
title: Crash reports
description: Send Growther.si a report when C5 breaks, see exactly what is in it, and read support's answer.
order: 4
---

# Crash reports

When a page of C5 stops working, or C5 itself hits an error it did not expect, C5 writes the crash
down on your computer and can offer you a report. You read the whole report first, and it goes to
Growther.si only when you press **Send**. Support can then answer you, in C5 and by email.

You decide whether C5 does this at all: see [Choose what C5 does](#choose-what-c5-does).

## Send a report

**When a page stops working**, C5 shows _Something Went Wrong_ in its place.

1. Select **Send crash report**. A form opens. Nothing is sent yet.
2. Under **What were you doing? (optional)**, write what you did just before, up to 4,000
   characters. This helps support more than anything else in the report.
3. Under **Email address for the answer (optional)**, enter an address, or leave it empty. If your
   C5 account has an address, it is filled in for you. Without one, no email is sent; the answer
   still comes to C5.
4. Leave **Include the last warnings and errors of C5's log** ticked, or untick it. It adds up to 50
   recent lines. Only people who may open [Monitor](/c5/using-c5/monitor) are offered the log.
5. Read the text of the report. It is everything that would be sent; C5 only adds the time, a random
   number and its signature.
6. Select **Send**.

C5 then shows your ticket number, such as _Sent. Your ticket is CR-XXXX-XXXX._ Keep it if you want
to mention the crash elsewhere.

**Copy** and **Save** keep the report for yourself. **Save** writes a file named
`c5-crash-report.json`. Neither sends anything.

**When the whole page is blank after an error**, C5 shows _This page stopped working_, with
**Reload** and the same report.

**When C5 itself had the error**, for example while no page was open, administrators get a
notification such as _C5 met an error it did not expect_ or _C5 could not start the last time_. The
report waits under [Help › Crash reports](#the-crash-reports-page).

If C5 does not start at all, use [the command line](#when-c5-does-not-start).

### If Send does not work

| What you see | What it means |
| --- | --- |
| The connection broke while sending | Select **Send** again. The report arrives only once. |
| The text of the report changed since you read it | Look at it again, then select **Send**. |
| _This report was sent already, without what you changed here._ | C5 or somebody else has sent the same crash. The message gives its ticket: write there. |
| The button reads **Show crash report** | Reports cannot be sent from here, and the form says why. You can still copy or save the report. |
| _C5 does not answer, so a crash report cannot be sent from here._ | C5 has stopped. Copy or save the report, and use [the command line](#when-c5-does-not-start). |

Other error screens offer no report, for example _Page Not Found_, _Access Denied_, or _Connecting to
C5…_ while C5 is offline. If the system ends C5 at once, for example because the computer ran out of memory, there is
no report either.

## What a report contains

| Part | What is in it |
| --- | --- |
| The crash | When and where it happened, the error's name, message and technical trace, how often it happened |
| C5 | Its version and the one before, how long it had been running, the versions of its databases, and an identifier of this installation |
| The computer | Operating system, processor type and number, memory, free disk space, whether C5 runs in a container |
| The browser | Its name and version, window size, language, light or dark, touch, and whether it is a paired device |
| The last steps | Up to 20: which pages and buttons, and which requests failed or changed something. Not what was on the page or what you typed |
| C5's state | The names of the coordinators you set up, the type of licence, whether some features are on or off, how many tasks are running and waiting |
| The log | Up to 50 recent warnings and errors, if you leave the box ticked |
| From you | Your note and your email address, if you give them |

A report is never larger than 256 KB.

**What C5 never puts in:** your prompts, chats, tasks, results, documents and files or their names,
your agents' memory, the values of your settings, your keys, the addresses of your models, or a
picture of your screen.

Before you see the report, C5 takes out the passwords, keys, names, addresses, phone numbers and
home folders it recognizes. The service that receives the report does the same a second time.

> **Warning**
> An error message can quote something C5 does not recognize, such as a word from a file. That is why
> you see the whole text first. Read it, and do not send it if something in it should stay with you.

See [Privacy](/c5/mothership/privacy#crash-reports) for who can read a report and how long it is
kept.

## Choose what C5 does

An administrator at the machine running C5 sets this under **Settings › System**, in **Crash
Reports**. It takes effect at once, without **Save**.

| Choice | What it does |
| --- | --- |
| **Ask each time** (the default) | After a crash, C5 offers a report. You see all of it, and nothing is sent until you press **Send**. |
| **Send without asking** | C5 sends each crash by itself, without a note and without lines of the log. It sends the same crash at most once a day, and at most 30 different crashes a day; the rest wait for the next day. |
| **Off** | C5 never offers or sends a report. Errors stay in C5's own log. |

Everybody else sees the choice greyed out, with the reason.

**When you change to Send without asking**, C5 also sends the crashes it has already written down
and that nobody sent or deleted. Look through **Not sent** on [the page](#the-crash-reports-page)
first if you do not want that.

**When you change to Off**, crashes nobody has decided about are removed, and so are reports C5 was
sending by itself. Reports that somebody sent and that were still on their way stay on your computer;
you can copy or save them. C5 also stops looking for support's answers
and sends no replies. Read and answer on [your Growther account
page](#on-your-growther-account-page) instead.

### When reports are off whatever you choose

- **This C5 is offline.** With the egress posture at **Offline**, or an offline or air-gapped
  licence, crash reports are always off.
- **Your organisation decides.** The policy key `crashReports` can hold the setting at `off`, `ask`
  or `always`. The setting then shows **Managed**. A policy that keeps the older key
  `anonymousErrorReporting` off keeps crash reports off too. See [Enterprise
  policy](/c5/configuration/enterprise-policy).
- **C5 is not connected to an account.** You can look at a report, copy it and save it, but not send
  it. See [Connecting](/c5/mothership/connecting).

## The Crash reports page

Open the **Options** menu (`⋮`) at the bottom of the sidebar and choose **Crash reports**, under
**Help**. A number beside it means new answers are waiting.

- **Not sent** lists crashes nobody has decided about. **Look at the report** opens the same form as
  on the error screen. **Delete without sending** removes the crash.
- **On their way** lists reports that could not be delivered yet, with the reason. C5 tries again by
  itself for 7 days, then keeps the report for 30 more. **Try again now** does it at once.
- **Your tickets** lists what was sent, with the conversation. C5 keeps the latest 200: open tickets
  and those with an unread answer first. All others are still on [your Growther account
  page](#on-your-growther-account-page).

| Status | Meaning |
| --- | --- |
| **Received** | The report has arrived. |
| **Being worked on** | Support is looking at it. |
| **Waiting for your answer** | Support asked you something. |
| **Fixed**, or **Fixed in** and a version | The problem is solved. If a version is named, update to that version or a newer one. See [Updating C5](/c5/getting-started/updating). |
| **Closed** | Nothing more is planned. Answering opens the ticket again. |

**Who sees what.** You see your own crashes and tickets. An administrator at the machine running C5
also sees those of C5 itself and of the people in their workspace. On a phone or tablet paired
through [Remote Control](/c5/remote-control/overview), everybody sees only their own. A paired
device that may only read can copy and save a report, but not send one or reply.

C5 keeps up to 10 crashes per person and 30 of its own that were not sent, for 30 days. When there
are more, the oldest go first.

## When support answers

**In C5**, a window opens: _Support answered your crash report_. It shows the whole conversation,
with the new answer marked **New**. Write under **Your answer** and select **Reply**, or select
**Close**. **All my crash reports** opens the page above.

The window opens for the person who sent the report. If C5 sent it by itself, it opens for
administrators at the machine. It waits while another window or an approval is open, and while you
are typing; a notification and the number in the **Options** menu tell you meanwhile. Closing the
window marks the answer as read on all your devices. A reply you have written but not sent is kept
until you reload or close the page.

C5 looks for answers when you open the page, together with its regular licence check, and every 10
minutes while a ticket is open and somebody is using C5. **Check for answers** looks now. Support's
answers are shown as plain text, and C5's agents do not read them.

**By email**, if you gave an address:

- _We received your crash report_, with the ticket number, confirms that it arrived.
- _An answer to your ticket_ has support's answer in it.
- _Your ticket … is closed_ tells you how it ended.

These emails come from `no-reply@growther.si`. **Do not answer them: nobody reads that mailbox.**
Use **Open the ticket** in the email, or answer in C5. An email never repeats what you wrote. If you
get one and sent no report, you can ignore it.

At most 5 confirmations a day go to one mailbox, and to at most 3 different addresses from one
installation. Beyond that the report still arrives and support can still write to you, but no
confirmation comes, and possibly no email when the crash is closed.

### On your Growther account page

Sign in at [license.growther.si](https://license.growther.si) and open **Account**. The **Crash
reports** panel lists every report your computers sent, newest first, with its status. Open one to
read the conversation, write under **Your answer** and select **Send**. This also works while C5
does not start.

If a ticket _is not in your account_, sign in with the account the computer was connected to when it
sent the report. A computer you move to another account leaves its earlier reports behind.

## When C5 ended unexpectedly

If C5 stopped without being told to, for example because the computer lost power, memory ran out or
the program was ended by force, it notices this at its next start. Administrators get a notification:
_C5 ended unexpectedly the last time_. Open **Options** (`⋮`) › **Crash reports** to read the report,
and to send it if you want.

The report does not guess. It says that the reason is not known and gives what is known: the version,
how long C5 had been running, how much memory it used when it was last seen, whether the computer was
started again since, and the last lines of C5's own log with secrets removed. You can leave the log
lines out. C5 looks once a minute, so the time in the report is when C5 was last seen working, not the
exact moment it ended.

If C5 ends again and again in the same way, you get one report that counts, not one for each time.

**Not reported:** stopping C5 with **Quit**, `Ctrl+C` or `growther stop`, restarting it, and updating it.
On a Mac or on Linux, shutting the computer down in the usual way is not reported either; a power cut
is. On Windows, C5 cannot tell a sign-out or a shutdown from a crash, so it reports nothing when
Windows was started again, when you signed in again since, or when C5 cannot find out when you signed
in.

**If it happens repeatedly** and the report says that C5 was close to its memory limit: close other
programs, use smaller local models, or give C5's container more memory.

## When C5 does not start

Run this in a terminal on the computer C5 runs on:

```bash
growther crash-report
```

It asks whether to include the log, what you were doing, and for an email address; press **Enter** to
leave the last two out. Then it shows the report of the newest crash in full and asks _Send this
report to Growther?_ Only `y` or `yes` sends it.

- `growther crash-report 2` picks another crash. When there are several, the command lists them.
- `growther crash-report --save report.json` writes the report to a new file and sends nothing. It
  never overwrites a file.

If the report cannot be delivered, C5 keeps it and sends it when it runs again. The command sends
nothing while crash reports are off or this C5 is not connected to an account; it then shows the
report and says why. See [C5 will not
start](/c5/troubleshooting/common-issues#c5-will-not-start) for what to do about the start itself.

## Limits

- 10 reports an hour and 30 a day from one installation.
- 20 answers a day, counting C5 and the account page together. After that your text stays in the
  box; send it the next day.
- 4,000 characters for a note or an answer.
- The service also limits what arrives from all installations together. C5 then says that nothing more
  is taken _for now_: a report goes out later by itself, and an answer stays in its box, so that you
  can send it again later.

## Delete a report

**Before it is sent**, select **Delete without sending**. It is gone from your computer.

**After it is sent**, the report, your address and the conversation are erased 365 days after the
last message. To have them erased earlier, [ask support](/c5/troubleshooting/getting-help) and give
the ticket number; you cannot erase a report on the account page yourself. What stays, and what does
not, is under [Privacy](/c5/mothership/privacy#crash-reports).

C5 then removes its own copy too. **Your tickets** still shows the number, when it was sent and that
it was **Erased**; nothing more can be written about it. If support deletes your whole
deployment, C5 on that computer can no longer ask, so the copy there stays until you remove it.

## Where to go next

- [Getting help](/c5/troubleshooting/getting-help): for a problem that is not a crash.
- [Common issues](/c5/troubleshooting/common-issues): problems you can solve yourself.
- [Privacy](/c5/mothership/privacy): everything Growther.si can receive.
