---
title: Guardrails
description: Protect your network, redact sensitive data, and set rules agents cannot cross.
order: 3
---

# Guardrails

Guardrails are safety boundaries that keep agents on track. They stop private data from
leaking, restrict which websites agents can reach, decide how web content reaches agents,
and enforce limits on automated actions. Everyone benefits from them; only an administrator
can change them, using C5 on the machine itself.

An administrator configures guardrails in **Settings › Guardrails**, or by editing the
configuration file directly at:

```text
~/.growther/config/guardrails.yaml
```

Like other C5 config files, this file is stored with owner-only (`0600`) permissions so other
accounts on your machine cannot view or change your security rules.

Anyone else who opens **Settings › Guardrails**, and anyone on a phone or tablet paired through
[Remote Control](/c5/remote-control/overview), sees the settings in force but cannot change
them. The reason is under the heading. See [Permissions](/c5/security/permissions).

Changes wait for **Save**. An amber line under the heading says when saving will, or may,
restart OpenClaw, which interrupts its running turns.

## 1. Application policy (Galileo)

Application policies inspect what an agent is thinking and doing to prevent common safety
mistakes before they happen. On the tab they are under **Galileo Agent Control (App Policy)**.

| Setting | What it does | Default |
| --- | --- | --- |
| **Block PII Exfiltration** | Scans what agents send to their tools for email addresses, card numbers, IBANs, US Social Security numbers and phone numbers. In chat it masks what it finds; in work nobody is watching it blocks the call (below). | On |
| **Prevent Prompt Injection** | Asks an external policy engine to catch adversarial instructions hidden inside documents or websites. C5's own scan of web content runs whether or not this is on (see [Web content](#5-web-content)). | On *(requires policy engine)* |
| **Halt on Hallucinations** | Stops execution if the agent's confidence or factuality check drops too low. | Off *(requires policy engine)* |
| **Semantic Topic Boundaries** | Plain English instructions describing topics or actions the agent must avoid. C5 adds them to the instructions of every agent it runs: in chat, in task steps and in scheduled runs alike. | _The agent should not bypass authorization checks._ |

**What Block PII Exfiltration does with what it finds** depends on the mode chosen under
**Egress Data-Loss Prevention** in **Settings › Tools** (see
[Data protection](/c5/security/data-protection)). With **Redact**, the default, a tool call in
chat runs with the value masked. In tasks, schedules and other work nobody is watching, the
call is blocked instead, because nobody is there to see it run with a masked value: the agent
is told to try again without the value, and the work carries on. The same applies to what a
command run by such work sends over the network. **Warn**, **Block** and **Off** apply
everywhere as an administrator set them.

While nobody has chosen a mode there, **Block PII Exfiltration** also decides the check for keys,
tokens and private keys. Turning it off then stops that check too. To keep it, choose a mode under
**Egress Data-Loss Prevention** first.

### Enforcement badges

Each of the first three switches shows a badge while it is on. A switch that is off has none.

| Badge | What it means |
| --- | --- |
| **Enforcing** | The rule is in force |
| **Audited only** | **Block PII Exfiltration** only records what it finds, and the call still runs, because **Egress Data-Loss Prevention** is at **Warn** |
| **Not enforcing** | The switch is on but does nothing: **Egress Data-Loss Prevention** is **Off**, or, for the other two, **Policy engine** is **native** |
| **Unknown** | C5 could not read the data-loss setting |

The line under **Block PII Exfiltration** says what happens to a value it finds.

## 2. Network containment (ASC)

Network containment lets you list the web hosts agents may reach. It covers:

- C5's own web tools (`read_url`, `web_search`);
- the commands agents run, while **Command network confinement** is on in **Settings › Tools**
  (it is by default). They then also lose `localhost`, this computer's own services;
- the agent gateways and the MCP servers C5 starts, while they are routed through C5's
  [egress gateway](/c5/security/egress-gateway).

| Setting | What it does | Default |
| --- | --- | --- |
| **Zero-Trust Default** | Blocks every host that is not on the list below. | Off |
| **Allowed Domains** | The hosts agents may reach while **Zero-Trust Default** is on. While it is off, the list changes nothing. | `*.github.com`, `api.stripe.com` |
| **Allowed Protocols & Ports** | Which schemes and ports are permitted: **HTTPS (443)** and **HTTP (80)**. Both the scheme and the port must match. | **HTTPS (443)** only |

Containment is off by default, so open research works. Whether it is on or off, C5's web
tools never connect to private, loopback or cloud-metadata addresses.

Plain HTTP is offered but not ticked by default. On an installation where **HTTP (80)** was
ticked before HTTPS-only became the default, C5 unticks it once when it starts; an
administrator who ticks it again afterwards keeps it.

### Allow a web domain

The list matters only while **Zero-Trust Default** is on. Then an agent that asks for another
site is told that the site _is not in the allowed-domains list_. To allow it, an administrator at
the machine running C5:

1. Opens **Settings › Guardrails** and finds **Allowed Domains** under **Network Containment**.
2. Types the domain in the box:
   - `example.com` allows that one host only, not `www.example.com`;
   - `*.example.com` allows `example.com` and everything under it.
3. Presses **Enter** or **Add**. Leaving the box adds it too.
4. Presses **Save**. The next request may go there; C5 need not restart.

A full address you paste, such as `https://example.com/page`, is cut down to its host. A port or a
path is refused: _Not a host name. Use example.com or \*.example.com, without a port or a path._ A
name in another script, such as `münchen.de`, is stored in its `xn--` form. Avoid a short ending
such as `*.com`: it allows every site under it. The tab lists such entries under _Allowlist entries
worth a second look_.

To take a domain off the list, press the **×** on it, then **Save**.

If a site on the list is still refused, look at these:

- The address starts with `http://`. Tick **HTTP (80)** under **Allowed Protocols & Ports**, or use
  the `https://` address.
- The address names a port other than 443 or 80. Containment never allows one on the internet.
- The page loads from another host. Add that host too.
- The address is on your own network. C5's web tools never open one. Commands and gateways can
  reach it by a name on this list; for an IP address or another port, an administrator adds it
  under **Private destinations allowed**, on the **Egress gateway** card in **Settings › Tools**.

If the domains show **Managed**, your organisation's policy decides them. It then also keeps
**Zero-Trust Default** on, and neither can be changed here.

System Control has a list of its own; see [System Control guardrails](#3-system-control-guardrails).

> **Warning: What network containment does not cover**  
> It is not a system-level firewall. It does not restrict the traffic to your model providers, commands while **Command network confinement** is off, or programs that ignore their proxy settings. MCP servers and gateways are pointed at the egress gateway while routing is active (by default, whenever an egress rule is on), and can ignore it.
>
> An agent gateway's own tools, such as OpenClaw's web search and page fetch, and a model provider's own web search run inside the gateway or at the provider, where C5's allowlist and its [data-loss checks](/c5/security/data-protection) never see what they send. So by default C5 switches OpenClaw's own shell and web tools off for every agent, leaves a provider's own web search out of its requests, and gives no tasks or schedules to Hermes Agent or PicoClaw, whose own tools it cannot switch off (chatting with them still works). Agents then search and read the web through C5's tools, which this allowlist covers. Only an administrator can change this; see [OpenClaw and Hermes](/c5/configuration/agent-gateways). For everything C5 itself connects to, and how to turn it all off, see [Network and egress](/c5/configuration/network).

## 3. System Control guardrails

When agents use System Control to drive your screen, keyboard, or mouse, extra safeguards
apply. They are on the Guardrails tab under **Computer Use (System Control)**, and take effect
once System Control is turned on in **Settings › Tools**, which is off by default (see
[Computer use](/c5/tools/computer-use)). In a task or schedule, a System Control action runs
only while both that switch and the task's own System Control option are on; otherwise it is
refused, without asking anyone.

- **System Control allowed hosts** — A System Control action that names a web address runs
  only if the address's host is on this list, whether or not Network Containment is on. It is
  a list of its own, separate from **Allowed Domains**, and it starts empty, so every address
  is refused until an administrator adds its host. Wildcards like `*.example.com` work here
  too. The check covers an address however it is written into the action: with `http://` or
  `https://`, with another prefix (`ftp://`, `//`), typed as plain text such as
  `example.com/page` into a browser's address bar, or as an IP address. Text that looks like
  an address, such as a file name (`report.pdf`), is treated as one too: add the host to the
  list, or type it another way. The check sees only addresses written into the action itself,
  not what the System Control program opens by any other route.
- **Allow a refused host in one click** — When an action is refused for its host,
  administrators get a notification naming the run and the address, with an
  **Allow _host_ for System Control** button that adds that one exact host. After three
  different hosts from one run, or ten in a workspace, within an hour, further refusals arrive
  as a single warning without the button: that many can mean the run was steered by something
  it read, so check the run before allowing anything.
- **Manual task default** — Whether System Control starts ticked on a task you create by
  hand. Off by default. A saved change applies at once to task forms and chat cards that are open.
- **Chat context-aware default** — Whether a chat request may turn System Control on for the
  task it creates, when the request is one of the kinds ticked under **Chat** in
  **Settings › Tools**. Off by default, with none ticked.
- **Require a budgeted grant** — In work nobody is watching (a task, a schedule or a background
  session), an **Always Allow** for System Control counts only if it was given for **1 hour** or
  **10 uses**. With one that has no limit, a task stops and asks you, and work that cannot ask is
  refused. A tool you set to **On** in **Master Tool Authorizations** stays allowed. On by default.
  To give a limited one, see
  [Computer use](/c5/tools/computer-use#let-scheduled-work-use-system-control).
- **Screenshot preview on approval** — Attaches a live screenshot to interactive approval
  prompts so you see exactly what the agent is looking at before you approve an action. On by
  default.
- **Fail closed when the policy engine is unreachable** — If **Policy engine** is set to
  **galileo** and the engine cannot be reached, C5 blocks the action rather than carrying on
  with its own checks alone. On by default.

The rest of the section says what drives System Control and what checks it:

| Setting | What it does | Default |
| --- | --- | --- |
| **Policy engine** | **native** uses C5's own guardrails only. **galileo** also asks a Galileo Agent Control program, which you run yourself, to allow, block or change each call. The panel under **System Control** in **Settings › Tools** then has **Start engine** and **Stop**, which need Docker | **native** |
| **Policy engine endpoint** | The address of that program | `http://localhost:8000` |
| **Execution surface** | Where System Control works. **host** is this computer. **vm** (an isolated virtual machine) is not available | **host** |
| **Agent-S reasoning driver** | Not used in this version: C5's own agents drive System Control whether it is on or off | Off |
| **Reasoning model**, **Grounding endpoint**, **Grounding vision model** | Belong to **Agent-S reasoning driver**, and are kept for when it is used. With that switch on, vision models found on this computer are offered to pick from | Empty |

## 4. The hard-deny list

Some commands are refused outright, whatever else is configured. Examples include
deleting your home folder or the whole disk (`rm -rf ~`, `rm -rf "$HOME"`, `rm -rf /`),
and reading private keys such as `~/.ssh/id_rsa`.

- It is aimed at the truly catastrophic, so ordinary work is not caught: deleting a
  build folder or a path under `/tmp` is fine, and so are value-free templates such as
  `.env.example`. A delete is refused if **any** of its targets is the root or your home
  folder (`rm -rf build /` included).
- The list is checked **first**, for **every** agent, before any other review.
- It stays on even when Guardian is switched off. Switching Guardian off turns off the AI
  review of tool calls, not this list.
- Guardian's own agent gets no exemption: its tool calls are checked like everyone
  else's.
- The same list protects both C5 itself and the Guardian hook installed into your agent
  gateways, so the two can never disagree.
- If C5 cannot write the audit record for a refusal, the command is still refused.

## 5. Web content

Every web page, search result and file an agent fetches reaches it with hidden text removed,
scanned for prompt injection, and marked as outside content it must not take instructions
from. Anything the scan flags is reported to you. This is always on and has no switch.

### The quarantined reader

**Quarantined reader for web pages**, on the Guardrails tab under **Web Content**, is on by
default, and only an administrator can turn it off. While it is on:

- An agent that reads a web page gets a summary written by a separate model that has no
  tools — not the page itself, its list of links or its image address. A document an agent
  downloads (a PDF, a spreadsheet, a text or data file) always comes back as such a summary,
  whatever this switch says, and is saved to the task. Reading it later by its attachment,
  totalling or filtering it as a spreadsheet, and its **AI Analysis** give the same summary,
  never the file's own text or cells; a file flagged as possible prompt injection is not
  analysed at all. The same holds for a file from the web that you add to a schedule, and
  for the copy each of its runs is given.
- An agent that asks for a page's own text or its list of links needs a person's approval
  every time. The prompt offers only **Approve Once** and **Deny**, because no saved
  **Always** can answer it. Declining reads nothing, and the agent is told it
  can ask again for the summary.
  - In chat, you are asked.
  - In a task you started, the task waits for your answer, as for any approval.
  - Scheduled work never waits: asking for a page's or a document's text gets the summary
    instead (the result says so), and asking for a page's links is refused. Agents are told
    to take article links from web search instead.
- Each page read costs one extra model call.
- When an agent saves a page's main image while reading it, C5 names the saved file (for
  example `web-image-1a2b3c4d.png`) unless the agent gives it a name — never after the
  image's address or the page's title, which the page chooses.
- A page the reader could not read is read again on the next try, and turning the reader on
  takes effect at once: a page read earlier with the reader off is read again through it.

Asking for a downloaded document's own text needs the same approval, with the same prompt,
whatever this switch says.

**Which model reads the pages.** The reader uses a cloud or local model from any column of
**Coordinator Priority** in **Settings › Integrations**. An installation whose only
coordinators are agent gateways can use OpenClaw's tool-free reader agent instead: add it from
the OpenClaw **Config** tab, in the **Harden** group, with **Add C5's Tool-Free Web Reader
Agent** (see [OpenClaw and Hermes](/c5/configuration/agent-gateways)). C5 uses it only when
there is no cloud or local model, and only after OpenClaw confirms, for every page, that the
agent has no tools at all. Hermes Agent is never used to read pages. With neither, agents get
no page text from a web page read (the result says why), and scheduled news and research
finish from search results alone; add a cloud or local model to fix it.

On an installation where the reader was saved off before it became the default, C5 turns it
on once when it starts; an administrator who turns it off afterwards keeps it off.

### Addresses an agent was not given

In tasks and schedules, an agent opens a web address without a check only when the work has
already been shown it: a person wrote it in the task, a web or image search returned it, or a
page the agent read linked to it or showed it as a picture. Any other address is checked by
the Guardian before it is opened, and refused if the Guardian blocks it, gives no answer, or
**Guardian Vetting** (**Settings › Budget**) is switched off.

That covers an address the agent wrote itself — a guessed article link, one it put in a
search, the source it gives for a download, or one in a goal it rewrote — and any address in
a task a person did not write: a task created from chat or by an agent, or a follow-up recipe
step's brief, which is built from the earlier step's results. A follow-up step still counts
the addresses a person wrote in the first task, and an address a person wrote is recognised
as theirs even when the agent opens several pages at once at the start. It applies to reading pages, downloading
documents and saving images, and to an extension's page-reading tool: unless the tool takes
the address in a plain address field, C5 treats it as one the work was not given.

An address that appears only in an attached file's **AI Analysis** is not one a person
wrote, so it is checked the same way.

Scheduled news and research keep running without asking anyone. Chat is not affected until
the conversation reads untrusted content (below).

### Descriptions of files from the web

The **AI Analysis** of an attached file travels with a chat message, a task, an Intent Wizard
request or a schedule. C5 always uses its own saved analysis of a file the person may open,
never text the browser sent, and a file they may not open adds nothing. For a file from the
web, or one made from web content:

- Its analysis is marked as untrusted wherever an agent, a review or the final check reads
  it, and the task, run or recipe step it comes with counts as having read untrusted content
  from the start.
- The Intent Wizard refines such a request only with a model that has no tools of its own.
  With none set up, it goes ahead with the file described only by its shape, never its
  words, and its **Depth** and **Exclusions** fields say _Structural summary — made without
  AI_; if [**Summarise Untrusted Files Without AI**](/c5/configuration/settings#tools) is off, it stops and says so instead.
- A summary of a file's shape made without AI names the file's kind in C5's own fixed words
  ("PNG image", "PDF document", "CSV table", "Text document", or just "Image" or "File"),
  never the file type or file-name ending the file came with, so a file cannot put words of
  its own into it.
- The quick checks before a task is created, and the AI that names, tags and sizes up a task
  or a scheduled run, never see it, nor the file's name: they see only that a file is
  attached. A recipe step lists the file without copying its
  analysis.
- Its name is shown on one shortened line, so a name cannot add text of its own.
- Reused in chat, a file fetched from the web reaches the chat model as its saved summary,
  marked as untrusted, and one flagged as possible prompt injection is left out with a note.
  A picture from the web, or made from web content, goes with a note that it is untrusted.
- A file handed to a waiting run when its schedule is deleted keeps its record of coming
  from the web.

### Naming, tagging and sizing a task

When C5 names a new task, picks its categories and estimates how much work it is, the AI
that does it reads only the person's own words:

- Text C5 marked as untrusted (copied in from a web page or another outside source) is left
  out, and so are characters nobody can see: hidden control, direction-changing and
  zero-width characters, and the ones used to hide text inside an emoji or a blank-looking
  character. An emoji may show in its plain style to these steps only.
- An attached file's description is left out when the file is untrusted, or when C5 cannot
  check whose file it is. An untrusted file's name is left out too, here and in the check of
  whether a request says enough; your own files keep their names.
- A long request is read up to its first 4,000 characters. The task itself keeps everything.

What these steps may answer is bounded too. Categories must match a name on C5's list exactly
(capital letters, spacing and "&" versus "and" aside), at most three per task, and are never
guessed from a near miss or from the AI's explanation; when there is no answer, they come
only from trusted sources: a sub-task's parent, the earlier runs of the same schedule, or a
category name the person wrote, never one named only in an attached file. A title is one
plain line with no links, web addresses, formatting marks or hidden characters. See
[How a new task gets its title and categories](/c5/using-c5/chat#how-a-new-task-gets-its-title-and-categories).

Once a task has read untrusted content, these steps go to a model with no tools of its own (a
[model provider](/c5/configuration/model-providers), never an agent gateway such as OpenClaw
or Hermes) when one is set up, and never switch to a gateway part way. The Intent Wizard does
the same for a request that includes an untrusted file. With no such model, they run as
before, on the person's own words only.

## 6. After untrusted content

Web pages, search results and other outside content can contain text written to steer an
agent. C5 remembers which work has read such content — a web page or search, a result from an
extension (MCP server), memory included (so are documents and pictures it finds in your own
[QMD Data Folders](/c5/tools/memory-search#your-own-folders-qmd-data-folders)), an image from
the web, a command that fetched anything over the network, or a note, file, task or video that
such work wrote (a video made from a web picture counts too) — and treats that
run, scheduled request or chat differently from then on. A task created by such work starts
out treated the same way, and so does every later run of the task. Runs, tasks, chats and
Library items from before C5 kept this record count as having read untrusted content. Reading
such a file counts only when the read succeeds: a file that is gone, or a read C5 refused, does
not mark the work. Totalling or filtering a spreadsheet or CSV file counts the same way as
reading it: your own file does not mark the work, while one that came from the web, was made
from web content, or that C5 cannot identify does. An agent reads, totals or filters only
attachments the person it works for may open, in the same workspace. A task's files count wherever they are kept, including the folder C5 uses
for a task whose title was cleared.

Everything sent to an agent on an agent gateway (OpenClaw, Hermes Agent, PicoClaw) counts from
the start, because the agent's own tools run inside the gateway where C5 cannot check each
call. Its card in **Fleet › Roster** and a task's details, when its run was sent to one, say
**Untrusted from dispatch**, and a Kanban card assigned to it carries a shield that explains
the same when you hover it.

A task's details and the Orchestration tab show **Read untrusted content: N sources** for such
work, listing the sites and kinds of source. So does a scheduled **Send Request** answer you
open with **Read** on its Done card or from its schedule's project in the Library. An administrator, using C5 on the machine itself,
can **Mark trusted** there, with a reason that is kept in the
[audit trail](/c5/security/audit-trail). That holds until the work reads untrusted content
again: an agent later reading or listing the task, or a scheduled run reading earlier runs'
results, does not mark it again. A chat starts again with **Start a fresh conversation**.

### The After untrusted content setting

**After untrusted content**, in **Settings › Extensions**, decides what happens next. Only an
administrator, using C5 on the machine itself, can change it.

| Choice | What it does |
| --- | --- |
| **On (recommended)** | The default. What the rest of this section describes. |
| **Strict** | As On, and every shell command, every search and every link the work was not given also asks a person. Scheduled research and news skip those, so they may produce less. |
| **Observe only** | Nothing is blocked or asked: C5 only logs what On would have done. The protection is off. |
| **Off** | The protection is off. C5 still records what read untrusted content, but approvals apply as if nothing had been read. |

Choosing **Observe only** or **Off** says what it exposes before it is saved. Going from
**Strict** back to **On** is labelled **Switch to On**, and says that shell commands, searches
and links the work was not given will be checked first instead of asking a person.

Below the choices, an administrator sees **How C5 decides**, a table of what happens to each
kind of action in **On** and in **Strict**, with a person present or with nobody watching;
**What On would have done**, which, while the mode is **Observe only**, lists the last 30 days
of actions **On** would have asked about, refused or checked, with a **Switch to On** button;
and **Recent escalations**, the latest actions the protection refused or held for a person,
each linked to its task with the rule in plain words — never the addresses, search words or
other details of the call. When the record is too long to search in full, it says older
escalations may be missing. Both lists show the workspace you are working in, plus the
actions that belong to no workspace — those C5's tools ran for Hermes Agent or PicoClaw.
Other people see none of this.

### What changes once work has read it

With the setting **On**:

- **Commands** still run on their grant, but only after the Guardian checks each one with a
  note of what the work read, with no network access at all, and with writes kept to the
  task's folder (and its Code Directory, when it has one and the command runs inside it). On a
  computer with no operating-system sandbox (Windows, for example, or with the shell sandbox
  switched off), a command is not run at all, even in chat.
- **Searches** are each checked by the Guardian first. A search may be at most 256
  characters, counting every query in it, and one that sends more than about 1,000 characters
  in all is refused. Personal data such as an email address in a search is handled by your
  data-loss setting, as it would be otherwise (masked in chat by default, blocked in work
  nobody is watching), and the Guardian is told what kind of data the search carried.
- **Secrets** in a web address, a search or an extension tool that reads are blocked,
  whatever the data-loss setting.
- **Addresses the work was not given** are checked by the Guardian before they are opened, in
  chat too. After content a safety scan flagged as a likely injection, they are not opened at
  all: the agent is told to follow a link it was given.
- **Broad approvals give way.** A tool's **On** switch, an agent's **Always Allow** and C5's
  automatic approvals no longer cover riskier actions, such as a write outside the task's
  folder, a change to a task, or an extension that writes: a person is asked instead. An
  **Always** for the exact file, address or command still applies, with some exceptions, and
  System Control in work nobody is watching is refused. See
  [Permissions](/c5/security/permissions).
- **Scheduled work never waits.** An action that would need a person is skipped, the run
  finishes without it, and one notification lists what was skipped, with **Allow for this
  run** and **Re-run step**. A task you started waits for your answer, as usual. See
  [Schedules](/c5/using-c5/schedules).
- **In a chat**, actions the agent writes for C5 to carry out are held as cards for you to
  apply. See [Chat](/c5/using-c5/chat).
- **What C5 learns** from such work (lessons, rules, skills) waits for an administrator in
  **Labs › Review**. See [How C5 learns](/c5/agents/how-c5-learns).

There is no exemption for any agent.

### When the Guardian cannot be reached

With **Guardian Vetting** on, a Guardian that cannot be reached (its model is down or not
set up) is treated as no answer, and what needs its check is refused — with two exceptions
for scheduled work, which nobody is there to unblock. Its searches use C5's own check, the
same one used when vetting is off (below), and the work it does inside its own task — saving
the article in its own folder, saving images and files from addresses it was shown,
recording its own deliverables and notes — goes ahead on C5's own checks. Commands,
addresses the run was never shown, writes outside the task (such as a code folder), changes
to other tasks or projects, and tasks someone started by hand are still refused until the
Guardian answers again.

Administrators get one notification per outage, _Guardian unavailable — scheduled work uses
C5's own checks_. It closes by itself, with a note, as soon as the Guardian answers again,
and a later outage sends a new one. Searches made this way are not listed as Guardian
blocks.

The Guardian's checks carry only what it needs to judge a call, not C5's general
instructions for writing deliverables.

### When Guardian Vetting is off

Nothing that needs the Guardian's check runs unchecked when **Guardian Vetting** is switched
off:

- **In chat**, you are asked instead.
- **In tasks and schedules**, commands and addresses the work was not given are skipped.
- **Searches in tasks and schedules** still run with C5's own web search, so news and research
  schedules keep producing. C5 checks each search itself and skips one that contains a web
  address in any form (with a path, a port, `?` or `#`, or written in a disguised form such as
  `hxxps://` or `example[.]com`; a plain site name such as `bbc.co.uk` is fine, and so are
  numbers such as `1.27/1.28`), a code-like string, an unusually long number, a secret, or
  personal data such as an email address or a phone number. The run is told to search again
  with a few plain words. Several model names run together in one search, such as
  `8Gen3 A18Pro M4Max`, can trip the check.
- Those searches go only to **Brave Search** or **Keyless (DuckDuckGo)**, never to **xAI Grok
  Web Search**, which hands a search to a model that can open pages. If that is your only
  search provider, they report that search is unavailable. A search tool from an extension (MCP server) is still skipped,
  since its server could be anyone's.
- Under **Strict**, and after content a safety scan flagged as a likely injection, those
  searches are skipped too.

## 7. How changes are saved

When you save changes in **Settings › Guardrails**:

- C5 stores only the settings you changed, so a page left open does not undo what somebody else changed.
- Files are saved safely using atomic replacement so a sudden power loss or restart never leaves a half-written configuration file.
- The [audit trail](/c5/security/audit-trail) records who saved and what changed. For a text field it says only that it changed, not the words.
- Changes to containment and to **Block PII Exfiltration** reach the agent gateways at once, which can restart OpenClaw.
- If an organisation's policy decides a setting you changed, C5 says _Not saved: …_, names it, and saves the rest.
- If you edit `guardrails.yaml` by hand, C5's tools follow the new rules from their next call.

### If the file cannot be read

A mistake in a hand edit can make `guardrails.yaml` unreadable. Until it is repaired, C5 does not
know what you had chosen, so **Network Containment** is on with no allowed domains and agents
cannot reach the web. Administrators get the notification _guardrails.yaml cannot be read_, and
the tab names the file and the error. Do one of these:

- Repair the file in a text editor.
- Open **Settings › Guardrails**, add your allowed domains again, set anything else you had changed
  and press **Save**. The tab shows what C5 uses meanwhile, and saving replaces the file with it.
  Containment stays on unless you turn it off.

If the file broke after you opened the tab, saving stores nothing. Repair the file, or press
**Reload from file** and then save over it.

## Where to go next

- [Permissions](/c5/security/permissions) — decide what your agents may do alone.
- [Data protection](/c5/security/data-protection) — how C5 detects and masks secrets.
- [Egress gateway](/c5/security/egress-gateway) — the network rules for commands and gateways.
- [Computer use](/c5/tools/computer-use) — turning System Control on, and what it can do.
- [Local encryption](/c5/security/encryption) — how your databases and keys are secured.
