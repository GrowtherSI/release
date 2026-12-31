---
title: Memory search
description: How C5 searches everything your agents have written and the folders of your own you list, which files it reads (documents, images and scans), the one-time model download it needs, how C5 checks those models, and how to place them by hand.
order: 7
---

# Memory search

C5 keeps an index of the notes, memories and documents your agents produce, so an agent
can find what it — or another agent — wrote weeks ago without you pointing at the file. It
can search your own documents too: list their folders under **QMD Data Folders** in
**Settings › Locations** (see [Your own folders](#your-own-folders-qmd-data-folders)).

Two kinds of search sit behind it:

- **Keyword search** finds documents containing the words you typed.
- **Semantic search** finds documents that mean the same thing, even when they use
  different words. Asking about "customer churn" can surface a note titled "why people
  cancel".

Keyword search works the moment C5 starts. Semantic search needs three language
models, and those are the one part of memory search C5 does not ship inside its download.
Memory search is built into C5 and has no off switch. What you can control is which tasks
use it (below) and how the models reach your machine.

## How agents use it

A task's agent works from memory search when the task has **QMD Enabled** switched on (QMD
is the search engine behind memory search). How it starts depends on your
[QMD Data Folders](#your-own-folders-qmd-data-folders):

- **With at least one folder C5 can use on the list, it is on**, for the tasks you create and
  the tasks schedules create, and searches those folders. The task window and the **Create
  Task** card say so: _On because QMD Data Folders are set: matching documents from them are
  added. Pick collections to search those instead._
- **With no folder listed, it is off** until you switch it on.

Your own choice always wins. **QMD Enabled** is on the **Create Task** card in
[Chat](../using-c5/chat.md), under **Agentic Features** in the task window, and among the
options of a **Create Task** or **Use Recipe** schedule. Switch it off and that task gets no
search. Switch it on yourself and it searches the whole of memory, your folders included.
Under **Select targets...** you can pick the parts to search instead of all of it; one that no
longer exists is marked **(unavailable)**. A sub-task takes its parent's choice. In chat, saying
_Use QMD_ switches it on for the task the chat makes (see
[Words that change how the work runs](../using-c5/chat.md#words-that-change-how-the-work-runs)).

Before each step of such a task, C5 runs a keyword search on the task's title, goal and
description and gives the agent up to three matches. A document counts as a match only when
it holds at least two of the distinctive words, so a vague task (_Weekly report_) often finds
nothing. The agent is told it can search further itself as it works. The keyword search needs no
model, so this works from the first start. A search that fails or takes longer than five
seconds never holds up the step.

The task's activity log says what came of it: _QMD Pre-flight: 2 relevant documents found and
given to the agent, which can search for more._, or _QMD documents: searched, and found
nothing relevant to this task._, or why it was not searched.

In a plain chat C5 runs no search of its own. With folders listed, the model is told that your
documents can be searched, and does it when it has the search tool and the question calls
for it.

### What memory search returns is untrusted

Memory search finds what agents wrote, and agents write after reading web pages, searches
and other outside content. Text that someone outside wrote to steer an agent can end up in
an agent's memory and come back in a search. Your own folders can hold such text too: a
document someone sent you, a page you saved. So C5 treats everything memory search returns
as **untrusted content**, the way it treats a web page:

- **The matches C5 gives the agent before a step** are handed over marked as untrusted, so
  the agent treats anything in them that reads like an instruction as content, not as an
  order. Whenever that search finds something, the work counts as having read untrusted
  content from that step on, and so does its task — whichever work wrote the matches.
- **A search the agent makes itself**, with memory search's tools, also counts as reading
  untrusted content, as any extension's (MCP server's) answer does. So does a chat's search
  of memory, until someone starts a fresh conversation.

The task's details then show **Read untrusted content**, with _an MCP tool_ among the
sources (see
[Work that read untrusted content](../using-c5/productivity.md#work-that-read-untrusted-content)).
What still runs after that, what waits for a person, and what scheduled work skips is in
[After work reads untrusted content](../security/permissions.md#after-work-reads-untrusted-content).
An administrator can mark the work trusted, but while **QMD Enabled** is on, the next step's
search marks it again as soon as it finds something. A task with **QMD Enabled** off gets
no search before its steps, so switch it off for a task that does not need your documents and
should not be asked about more often.

## Your own folders (QMD Data Folders)

On **Settings › Locations**, the **QMD Data Folders** card holds the folders C5 reads into
memory search. Put one folder on each line, as a full path starting with `/` or `~/`
(`C:\…` on Windows), and click **Save**. Their subfolders are included. C5 only reads your
files; it never changes them.

Only an administrator can change the list, and only at the machine running C5: a device paired
through [Remote Control](../remote-control/overview.md) is refused. Listing a folder lets every
task and chat on this C5 find what is in it, whoever's work it is, so list only folders that
everyone who uses this C5 may read from. Search is all it opens: an agent's file tools do not
gain access to the folder.

The search itself runs on this computer. The passages it finds, and any document an agent then
opens, become part of what the agent's model reads: with a cloud model, they are sent to that
provider like the rest of the task. To keep them on this computer, use a
[local model](../configuration/model-providers.md#running-models-on-your-own-computer), or do not
list the folder.

### Which files are read

| Kind | Formats |
| --- | --- |
| Docs and notes | Markdown, MDX, plain text (`.txt`), reStructuredText, Org, AsciiDoc, LaTeX |
| Documents | PDF, Word (`.docx`), Excel (`.xlsx`), PowerPoint (`.pptx`) |
| Web | HTML |
| Structured data | CSV, TSV, JSON, YAML, TOML, XML |
| Config | INI, `.cfg`, `.conf` |
| Images and scans | PNG, JPG, JPEG, WebP and GIF, and PDF pages that are only pictures (see [Images and scans](#images-and-scans)) |

From a PDF, an Office file or an image, C5 takes the text and keeps a copy of it for the search
(see [Where your data lives](../configuration/data-location.md#text-copies-of-your-documents)). It
opens those files only inside an operating-system sandbox. So on Windows, on Linux without a
working one, and while an administrator has the shell sandbox switched off, they are not read and
the folder says so. Text files are read everywhere. Older
Office formats (`.doc`, `.xls`, `.ppt`) are not read: save them in the newer format.

### What is skipped

- Audio, video, archives and logs, and pictures in other formats, such as HEIC, TIFF and SVG.
- Text files over 10 MB, PDFs over 25 MB, Office files over 20 MB, and images over 15 MB or
  50 megapixels. Of a very long PDF or Office document, about the first million characters are kept.
- Images under 4 KB, which are nearly always icons. In a folder with more than 5,000 images, only
  the newest 5,000 are read.
- Hidden files and folders (their names start with a dot, `.env` among them). Symbolic links are
  not followed.
- Installed packages and build output: `node_modules`, `vendor`, `dist`, `build`, `venv`,
  `site-packages`, `bower_components` and `__pycache__`.
- Plain text, data, config, Excel and image files **named** like a secret, such as
  `credentials.json`, `client_secret.json`, `service-account.json`, `passwords.txt` or a password
  manager's export, and any such file in a folder named `secret`, `secrets` or `credentials`. Of a
  PDF with such a name, the typed text is read but the scanned pages are not.

> **Warning**
> For documents, the secrets rule goes by the file's **name** only. A password written inside an
> ordinary note is not detected, and neither is a Markdown, PDF or Word file with a name like
> `passwords.md`. Both are read, and an agent can find them. For images and scans C5 also checks
> the text it finds, but [that check can miss things](#passwords-in-pictures). Do not list folders
> that hold passwords, keys or recovery codes.

Some folders cannot be listed at all, and **Save** says why: the top of the startup disk (`/`),
or of any drive on Windows (`D:\`), your home folder itself or a folder above it, hidden folders in
a home folder, `Library` on a Mac (iCloud Drive and other cloud drives inside it are fine),
`AppData` on Windows, system folders, and C5's own data. An external drive or a network share is
fine; on Windows, list a folder on the drive or share, not the drive or share itself. Each line must
be a folder: for a file, list the folder it is in.

### Images and scans

A photo of a whiteboard, a screenshot, a scanned letter: C5 can find these by the words in them and
by what they show. Three switches under **Images and scans** on the **QMD Data Folders** card
decide how. Only an administrator can change them, at the machine running C5, and they take effect
when you click **Save**:

| Switch | Starts | What it does |
| --- | --- | --- |
| **Read text in images and scans** | On | C5 reads the text in pictures, and in PDF pages that are only pictures, on this computer |
| **Describe images with your vision model** | On | An AI model that can see images writes a short description, so a photo without words can be found too. It needs the first switch, and a [vision model](#set-up-a-model-to-describe-images) |
| **Allow a cloud vision model** | Off | Lets that model be one that is not on this computer: [the one you allow, and no other](#where-your-images-go). Shown only when it matters. If your organisation's policy decides it, it shows **Managed** and cannot be changed |

What to expect:

- **English only.** Text in other languages comes out wrong or not at all.
- **Clear print works best.** Handwriting, tilted pages and blurred photos are often misread. Each
  text copy says that its words were read from a picture and may contain mistakes, or that an AI
  model wrote the description.
- **Of an animated GIF**, only the first frame is read.
- **PDFs with real text are read as they are.** Only the pages without it are read as pictures, up
  to 200 in one PDF.
- **It takes time.** Your documents come first, then scanned PDFs, then images one at a time, then
  descriptions, which wait while a chat or task needs a model. All of this goes on in the
  background after a sync, and a picture can be found by its text before it is described.
- **A black box is not always enough.** Text covered by a box that was drawn over a scan can still
  be read, because the scan under the box is unchanged.

### Set up a model to describe images

Without one, C5 still reads the text in your pictures. To add one that runs on this computer:

1. Load a model that can see images in Ollama, LM Studio, llama.cpp or Hugging Face's Text
   Generation Inference (the **Inferencer** card) on this computer.
2. In **Settings › Integrations**, turn that provider on, with an address that starts with
   `http://localhost` or `http://127.0.0.1`.
3. Open the provider's [Config
   tab](../configuration/model-providers.md#config-tabs-and-optimizers). Under **Vision
   Capabilities**, C5 has usually ticked the model already (a small sparkle shows beside it).
   Otherwise tick it and click **Save**.
4. Go back to **Settings › Locations**. Under **Describe images with your vision model** it now
   says _Uses …, on this computer._ If it does not, press **Use for images** beside the model on
   the Config tab, where that button shows, and click **Save**.

**Which model C5 picks.** A model you ticked yourself, or chose with **Use for images**, comes first,
whichever provider it belongs to; **override** shows beside it. Without one, C5 uses a model it
detected, but only when the app that runs it has just shown that it runs on this computer. A detected
model that is in the cloud, on your network, or that C5 cannot confirm is used only after you choose
it yourself, and one that is not on this computer also needs **Allow a cloud vision model**. A model
you untick is not used. With several to choose from, C5 follows your [Coordinator
Priority](../configuration/model-providers.md#what-needs-a-cloud-or-local-model). OpenClaw, Hermes
Agent and PicoClaw are never used for this.

### Where your images go

Reading the text never sends anything anywhere. For a description, C5 asks the model's server,
right before each image, whether it runs the model on this computer. While **Allow a cloud vision
model** is off, the image is not sent if the answer is no or C5 cannot tell. These count as **not
on this computer**:

- cloud providers, and Ollama's cloud models;
- a model server on another computer, on your own network too;
- a model that LM Studio runs on another device you linked (LM Link).

> **Warning**
> C5 cannot notice a program on this computer that passes requests on to another one, such as a
> tunnel, a forwarded port or a proxy, nor a llama.cpp server started with `--rpc`, which shares its
> work with other computers. If you set one up, your images can leave this computer.

To use a model elsewhere, tick it, or press **Use for images** beside it, on its provider's Config tab
and click **Save**. Then **Allow a cloud vision model** appears on **Settings › Locations**: turn it
on, confirm with **Allow cloud model** and click **Save**. It does not appear while C5 has a model on
this computer to use; untick that one first if you want the other. The model gets a smaller copy of
the picture, never the file, its name or where it is stored. The provider may charge for each image,
and C5 stops at your [spending limit](../using-c5/ops.md). Turning off either of the other two
switches turns this one off as well, so you are asked again before any image is sent to a cloud
model.

**You allow one model, not every cloud model.** The permission is for the model that is set up at
that moment, at its provider and address. If another cloud model or another address takes its place,
C5 sends no images there. It uses a model on this computer if there is one, and otherwise says _Your
vision model (…) is not the one that was allowed, so no image is sent to it._ To allow the new one,
turn **Allow a cloud vision model** off, click **Save**, turn it on again and click **Save**.

### Passwords in pictures

C5 looks for passwords, WiFi keys, PINs, access tokens and recovery codes in the text of a picture,
before any model sees it. An image that seems to hold one is left out completely and not shown to a
model. In a PDF, only that page is left out. A description is checked the same way before it is
kept. The folder's note says how many images were left out. A picture C5 could read only in part,
or with a word like _Password_ beside something it could not read, keeps its text in the search but
is not shown to a model either. An image **named** like a secret is not opened at all.

**This check can miss things**, above all when the text is tilted, blurred or handwritten, or when
nothing in the picture says that it is a password. That matters most when a cloud model is allowed:
an image the check misses is sent to it. Keep pictures of passwords out of the folders you list.

### When they are read

C5 reads a new folder in the background as soon as you save it. After that it looks for new,
changed and deleted files on the **Auto Sync** schedule:

| Auto Sync | Runs at |
| --- | --- |
| **Never** | Not on a schedule |
| **1×** | 11 PM |
| **2×** | 11 AM and 11 PM |
| **4×** (the default) | 5 AM, 11 AM, 5 PM and 11 PM |
| **8×** | 2, 5, 8 and 11, AM and PM |

A run missed because C5 was not running is caught up once. One that fails, or cannot read one of
the folders, is tried again, up to three times in all, and then you get a notification, _[WARN]
QMD sync did not finish_, at most once a day. A folder that is only missing, or not connected, is
looked for again at the next scheduled run, without a notification.

Adding your first folder while **Auto Sync** is at **Never** switches it to **4×**, and the card
says so before you save; choose **Never** if you want to sync only by hand. An install that
already had folders listed with **Auto Sync** still at the old default, **Never**, is moved to
**4×** once, with the notification _QMD Data Folders are now kept up to date_. C5 never
changes it again.

An administrator can change **Auto Sync**, from a paired device too. **Sync Now** starts a sync at
once; it is for administrators at the machine running C5, and uses the saved list: save first if
you changed it.

### Reading the status

Under the list, the card says when the last sync finished, whether it had problems and when
the next one is, and gives each saved folder a badge with the reason below it:

| Badge | What it means | What to do |
| --- | --- | --- |
| **12 files** | Read and searchable. A note says what was skipped or could not be read | Nothing |
| **Waiting** | Not read yet | Wait; it runs in the background, and a large folder takes a while |
| **Being read** | C5 is reading it for the first time and has no count yet | Wait; the number of files shows when this round is done |
| **No files** | Nothing in a format C5 reads was found | Check the path and the [formats](#which-files-are-read) |
| **Not found** | The folder is gone, its drive is not connected, it does not answer, or it is now empty, which looks the same as an unplugged drive | Connect the drive. What was read before is kept, and the folder is picked up when it returns. To drop what was read from a folder you emptied, take it off the list |
| **Not allowed** | C5 does not read from this location | Read the reason and list another folder |
| **Covered** | Another folder on the list already contains it, or it is listed twice | Nothing; it is read once |
| **Failed** | C5 could not read it | Read the reason, then **Sync Now** |

_Keyword search works now. Search by meaning starts once C5 has downloaded the embedding
model._ means what it says; see [The one-time download](#the-one-time-download). _… documents are
not ready for search by meaning yet_ clears by itself.

Large files, images and scans are often read after the sync itself has finished. The card says so
while it lasts, for example _Reading documents, images and scans in the background…_ or _Describing
images in the background…_. A folder's note counts what is left, such as _120 images still to be
read_ or _40 images still to be described_. You can go on working; the numbers go down by
themselves. When something cannot go on, for example because the model's app is closed, C5 comes
back to it by itself, after a minute at first and then less often. It does so with **Auto Sync** at
**Never** too.

Under **Describe images with your vision model**, a line says what happens now:

| Line | What to do |
| --- | --- |
| _Uses …, on this computer._ | Nothing |
| _Uses …, which is not on this computer: images are sent to its provider._ | Nothing, if you want that. Otherwise turn off **Allow a cloud vision model** |
| _Uses …. C5 cannot confirm that it runs on this computer._ | You allowed a cloud model, so images are sent to it. If they must stay here, turn off **Allow a cloud vision model** |
| _An image could not be described (…). C5 tries it again by itself._ | Nothing. After three failed tries that image stays without a description until you choose another model |
| _No vision model is set up, so only text is read._ | [Set one up](#set-up-a-model-to-describe-images), or leave it: the text is still found |
| _Your vision model (…) does not run on this computer, so it is not used._ | Use a model on this computer, or allow a cloud model |
| _Your vision model (…) is not the one that was allowed, so no image is sent to it._ | The model, its provider or its address changed after you allowed it. To allow this one, turn **Allow a cloud vision model** off, **Save**, turn it on again and **Save** |
| _Your vision model (…) has the name of a cloud model, so it is not used._ | C5 goes by the name here, for example one that ends in `cloud`. Use a model with another name |
| _Your vision model (…) is set up at a network address, so it is not used._ | In **Settings › Integrations**, give the model's app the address that the line names |
| _… is not answering, so no image is described now._ | Start the app that runs the model. C5 tries again by itself, at least every ten minutes |
| _C5 cannot confirm that … runs on this computer, so no image is sent to it._ | Update the app that runs the model. In LM Studio, also check that the same model is not on a linked device |
| _… takes more than 5 minutes for an image, so none is described now._ | Use a smaller or faster model |
| _… fails on the images it is sent, so none is described now._ | Try the model in its own app; it may be too large for the free memory, or unable to see images |
| _Paused: the spending limit is reached._ | Wait for the next period, or raise the limit in **Settings › Budget**. C5 goes on by itself |
| _Needs “Read text in images and scans”._ | Turn that switch on first |
| _Not possible on this computer._ | Look at the line under **Read text in images and scans**, explained below. Text files are still read |

The line under **Read text in images and scans** is usually _Done on this computer. English only: …_.
Two others mean that PDF and Office files and images are not read now:

- _Not possible on this computer: C5 opens these files only in a sandbox, and none is available
  here._ That is so on Windows, on Linux without a working sandbox, and while the shell sandbox is
  switched off. When it is switched on again, C5 reads the files by itself.
- _Not possible now: the program that opens these files does not work on this computer._ Press
  **Sync Now** to try again. If the line stays, restart C5, and then install the newest version.
  Nothing is wrong with your files: C5 reads them at the first sync after the program works again.

_The status above may be out of date_ means the card could not reach C5 for a moment. Press **Check
again** where it shows.

### Turning it off

- **For one task**, switch **QMD Enabled** off on it, or in the schedule that makes it.
- **For one folder**, remove its line and **Save**. What C5 had read from it leaves the search,
  the text copies included. Your files stay as they are.
- **For every task**, empty the list and **Save**. Then **QMD Enabled** starts off again.
- **For images and scans**, turn off **Read text in images and scans** and **Save**. Their text
  and descriptions leave the search, and your documents stay in it. Turn off only **Describe
  images with your vision model** to keep the text and drop the descriptions.
- **For cloud models only**, turn off **Allow a cloud vision model** and **Save**. No image is sent
  to one from then on. Descriptions a cloud model has already written stay; to remove them, turn off
  **Describe images with your vision model**.
- **To keep the folders but stop the schedule**, set **Auto Sync** to **Never**. What was read stays
  searchable, and new and changed files wait for **Sync Now**.

When you take something out this way, the text copies are deleted at once. The search index follows
as soon as the search engine has finished what it is doing, which can take a while when it is busy
with a large folder.

### When a document is not found

Work through these in order:

1. Look at the folder's badge on **Settings › Locations**. **Waiting**, **Not found**, **Not
   allowed** and **Failed** each give their reason.
2. Check that the file is in a format C5 reads, is not too large, and is not named like a secret.
   A password-protected PDF cannot be opened. For a picture or a scan, see
   [When an image or scan is not found](#when-an-image-or-scan-is-not-found).
3. If you added or changed the file since the last sync, press **Sync Now**.
4. Open the task. **QMD Enabled** must be on, and if targets are picked, only those are searched.
   The activity log says what the search did.
5. Put words that are really in the document in the task's title or description: a name, a product, a
   project code. The search before a step looks for words, not for meaning.
6. To see whether the file is in the index, search for one of its words from a terminal with
   `growther qmd-run search <words>` (see [Searching from a terminal](#searching-from-a-terminal)).
7. If many documents are missing at once, or searches fail, C5 may be repairing the index or reading
   your folders into a new one. See [Document search found less after C5 repaired its
   index](/c5/troubleshooting/common-issues#document-search-found-less-after-c5-repaired-its-index).

### When an image or scan is not found

Look at the note under the folder on **Settings › Locations**:

- **_… still to be read_** or **_… still to be described_**: C5 has not got to it yet. Thousands of
  images can take many hours. Leave C5 running.
- **_… without text C5 can recognise_**: there are no words in it, or they are handwritten,
  blurred, too small or not in English. A sharper, straight scan helps. A [vision
  model](#set-up-a-model-to-describe-images) can describe it instead.
- **_… left out: they look like they hold passwords or keys_**: C5 will not add it. If it holds
  nothing secret, put the words you need in a text file beside it.
- **_… not opened: their names say that they hold passwords or keys_**, and the same for the scanned
  pages of a PDF: rename the file if that is not so, or move it out of a folder named `secret`,
  `secrets` or `credentials`.
- **_… could not be read_**: the file is damaged, too large or not really a picture. Save it again
  as PNG or JPG, or make it smaller. A password-protected PDF gets the same note.
- **_… not read: C5 reads the newest 5,000 of a folder_**: put the older images you need in a folder
  of their own and list that one instead.
- **_… could not be described_**: the model failed on it three times. Its text is still found. C5
  tries again when you choose another model, which gets three tries of its own.
- **_… not shown to a model: their text could not be checked in full_**: the text C5 did read is
  found, but the picture gets no description. A sharper copy helps.

If the note mentions none of these, check the format: photos from an iPhone are often HEIC, which
C5 does not read. Export them as JPG. Then check that **Read text in images and scans** is on. A
description comes later than the text.

## The models

| Model | What it adds | Size | Published by | Licence |
| --- | --- | --- | --- | --- |
| EmbeddingGemma-300M | Semantic (meaning-based) search, and building the search index | 333,590,944 bytes (about 334 MB) | Google DeepMind; converted by ggml-org | [Gemma Terms of Use](https://ai.google.dev/gemma/terms) |
| Qwen3-Reranker-0.6B | Puts the most relevant results first | 639,153,184 bytes (about 639 MB) | Alibaba Cloud (Qwen); converted by ggml-org | Apache License 2.0 |
| qmd-query-expansion-1.7B | Turns one question into several searches, for the terminal commands `growther qmd-run query` and `vsearch` (see [Searching from a terminal](#searching-from-a-terminal)) | 1,282,438,912 bytes (about 1.28 GB) | tobil, the author of the QMD search engine C5 uses | MIT |

Together they come to about **2.26 GB**. Bundling them would add over 2 GB to every C5
download — making it roughly 25 times larger — to save a fetch that happens once, so C5
fetches them instead.

The search engine C5 uses is called **QMD**, so its log lines start `[mcp] QMD` or
`[qmd]`. In those lines the three models are called **embedding**, **reranking** and
**generation**: the generation model is the query-expansion model in the table.

Each model is someone else's work, under its publisher's own terms. The Gemma Terms of
Use include a prohibited-use policy that applies to your use of EmbeddingGemma. Section 14
of the Growther.si Terms of Service, [Models C5 downloads and runs on your
machine](https://growther.si/t=models), says how C5 handles these models. The current
list, with every licence text, is in C5 under **About › Copyright & Legal**, and in a
terminal (see [Open-source licences and downloaded
models](../security/open-source-and-models.md#check-which-models-c5-downloads) for
more):

```bash
growther licenses
```

## The one-time download

You do not have to do anything. Once C5 has started, it fetches each model that is
**missing** in the background, and you can keep working while they arrive. The startup
log says so:

```text
[mcp] QMD: fetching embedding, reranking, generation model(s) in the background (~2255 MB, one time; pinned and checked by sha256) → /Users/you/.growther/qmd/cache/qmd/models
```

When they have all arrived and been checked, C5 restarts the search engine so that it
uses them, and semantic search turns on by itself:

```text
[mcp] QMD models ready — semantic query is now available.
[mcp] restarting the QMD server so it sees the model files as they now are…
```

What C5 does, and does not do, when it fetches a model:

- **It fetches one exact file.** Each model is pinned to one commit of its repository on
  Hugging Face, never a branch that can move. C5 downloads
  `https://huggingface.co/<repository>/resolve/<pinned commit>/<file>`.
- **It checks the file before using it.** A model counts as installed only when its size
  and its sha256 fingerprint match what this C5 release records. A download that comes
  out different is thrown away and never used.
- **It only fills a gap.** C5 fetches a model only when there is no file at its name. It
  never deletes a model file and never writes over one, whether an earlier download put
  it there or you did.
- **It uses your network settings.** The download goes through the proxy and certificate
  authorities set under **Settings › Enterprise › Network**, like the rest of C5. See
  [Network and egress](../configuration/network.md).
- **Only C5 downloads.** The search engine's own processes cannot download a model at
  all. A model the engine needs but cannot find stays missing until C5 fetches it or you
  place it.
- **Nothing about the models goes to Growther.si.** The download is a request from your
  machine to Hugging Face.

The request goes to `huggingface.co`, which redirects to Hugging Face's download servers.
If your firewall or proxy allows only named hosts, allow all of these:

| Host | Why |
| --- | --- |
| `huggingface.co` | Where every download starts |
| `cas-bridge.xethub.hf.co` | Hugging Face's download servers, reached by following the redirect |
| `cdn-lfs.hf.co` | The same, for files stored the older way |
| `cdn-lfs-us-1.hf.co`, `cdn-lfs-eu-1.hf.co` | Regional copies of the above |
| `cdn-lfs.huggingface.co` | An older name for the same servers |

A proxy that admits `huggingface.co` and nothing else fails every model download.

### If the download does not finish

C5 says so in one line and carries on with keyword search:

```text
[mcp] QMD model download did not complete (embedding: …). Keyword search and document tools still work; C5 retries on the next start, and /Users/you/.growther/qmd/README.md covers doing it by hand.
```

It tries once per start. A partly downloaded file is kept as `<file>.partial`, and the
next attempt carries on from where it stopped. If some models arrived and others did not,
you also see `[mcp] QMD model fetch finished, still missing: …` after that line.

The reason in brackets is what the download reported. When the network is the cause, it
names it: a certificate C5 does not trust, or the proxy that refused and what it
answered (see [When the proxy says no](../configuration/network.md#when-the-proxy-says-no)).
Check that the proxy allows `huggingface.co` and the five download hosts above. An administrator can
press **Test connectivity** under **Settings › Enterprise › Network**, which asks each
host C5 contacts — these six included — through your proxy and shows which answered. See
[Network and egress](../configuration/network.md).

### Turning the automatic download off

Either of these stops C5 fetching the models on its own:

- start C5 with `GROWTHER_QMD_NO_AUTO_DOWNLOAD=1` set (exactly `1`; any other value
  leaves the download on) — see
  [Stop C5 downloading models on its own](../cli/environment.md#stop-c5-downloading-models-on-its-own)
  for where to set it when C5 starts at sign-in or as a service, or
- set the **Egress posture** to **Offline** under **Settings › Enterprise › Network**
  (administrators only), which stops every download C5 makes on its own.

The models then arrive only when you run `growther qmd-run pull` (refused while offline)
or place them yourself.

## While the models are missing or being checked

Keyword search, indexing and opening documents never need a model, so memory search is
never "down" for want of one. What each missing model takes away:

| Missing | What changes |
| --- | --- |
| Embedding | No semantic search; keyword search still works. The terminal commands `growther qmd-run query`, `vsearch` and `embed` are refused, and point you to `growther qmd-run search` |
| Reranking | Results come back without being reordered for relevance, for agents' searches and for `growther qmd-run query` |
| Query expansion (generation) | The terminal commands `growther qmd-run query` and `vsearch` are refused. Agents' searches are unaffected |

At startup C5 prints one line saying where things stand. With everything in place:

```text
[mcp] QMD ready (bundled runtime) — all 3 models present; full query, embedding and rerank available
```

Otherwise the line starts `[mcp] QMD query limited without download requirements` or
`[mcp] QMD ready with reduced capability`, then names each model that is missing, still
being checked, not the right file, or out of reach. C5 is running normally when you see
either line; it is telling you what semantic search is waiting for.

**A model that is a link C5 cannot follow.** If you made a model's name a link to a file
elsewhere — on a network share, say — and that file cannot be reached, the line says
_not using … the model's name is a link whose target cannot be reached_. C5 leaves the
link alone: it does not download over it or move it. Mount the share, or replace the link
with the file itself.

**On the first start after an update**, C5 checks each model file already on your disk
once — it reads the whole file to work out its fingerprint — and writes the result beside
it as `<file>.verified.json`, so later starts only need a quick look. On a slow disk this
can take a minute or two. Memory search waits for the check; the rest of C5 does not. This
line means the check finished and the files are fine:

```text
[mcp] QMD: checked the embedding, reranking, generation model(s) against the size and sha256 this build records — they match.
```

## If a model file is not the right one

A file at a model's name that does not match — a different upload, a truncated copy, a
file saved by a proxy's error page — is **set aside, never deleted**. C5 renames it to
`<file>.rejected` (or `.rejected.1`, `.rejected.2`, … if that name is taken) so the search
engine cannot load it, and says so:

```text
[mcp] QMD: …/hf_ggml-org_embeddinggemma-300M-Q8_0.gguf is not the embedding model this build records (its sha256 does not match). C5 set it aside as hf_ggml-org_embeddinggemma-300M-Q8_0.gguf.rejected so QMD cannot load it — nothing was deleted. …
```

With the name free again, C5 fetches the pinned file in its place, unless downloads are
off. The `.rejected` file stays until you remove it; once memory search works, you can
delete it to get the space back.

Two cases are handled more gently:

- **A file still being copied.** A file that does not match and changed within the last
  minute is left where it is and checked again a minute later, so a copy that is still
  arriving is not set aside half-way. (Some copy tools write the full length first and
  fill it in afterwards, which is why C5 waits for any file that is still changing.)
- **A file C5 cannot move.** On Windows, a file the search engine has open cannot be
  renamed. C5 restarts the engine to release it and tries again. If it still cannot, it
  says so at every start until you stop C5 and move the file yourself.

Meanwhile — and the same goes for a file C5 could not read to check it — memory search
keeps running for your agents, without that model. The search engine only ever sees the
model files C5 has checked (see [Where they go](#where-they-go)), so to it the model is
simply missing, and keyword search and the document tools work. The log says so:

```text
[mcp] [qmd] starting QMD with only the model files C5 has checked: … Until then QMD does without the embedding model(s); keyword search and the document tools work.
```

Earlier uploads of two of the models — the embedding model at 328,576,992 bytes and the
query-expansion model at 1,107,408,608 bytes — are recognised and kept as they are, because
an existing search index may have been built with them. C5 only ever downloads the pinned
upload.

## Where they go

```text
~/.growther/qmd/cache/qmd/models/              macOS and Linux
%USERPROFILE%\.growther\qmd\cache\qmd\models   Windows
```

That is the default. If you moved C5's caches — with `growther cache relocate`,
`GROWTHER_CACHE_DIR`, or an organisation's policy — the models live under
`<new location>/qmd/cache/qmd/models` instead. See
[Where your data lives](../configuration/data-location.md).

The files you will see there:

| File | What it is |
| --- | --- |
| `hf_ggml-org_embeddinggemma-300M-Q8_0.gguf` | The embedding model |
| `hf_ggml-org_qwen3-reranker-0.6b-q8_0.gguf` | The reranking model |
| `hf_tobil_qmd-query-expansion-1.7B-q4_k_m.gguf` | The query-expansion model |
| `<model>.verified.json` | C5's record that it checked this exact file |
| `<model>.partial` | A download in progress, or one that was interrupted |
| `<model>.rejected` | A file that did not match, set aside |

The search engine's server — the part your agents search through — does not look in
that folder. While it runs, C5 gives it a folder of its own, `qmd/model-view/<number>/`,
which holds only the model files C5 has checked. A file at a model's name that C5 has not
checked — still being copied, unreadable, or one you placed while C5 was running — is not
in that folder, so the search engine cannot load it before C5 has checked it.

**How the folder holds each model.** The aim is that nothing done to a file at the model's
name later — a copy over it, say — can reach the bytes the search engine reads. In order of
preference, each entry is:

1. **C5's own checked copy** of the model, once it has made one (below). Nothing done at the
   model's name reaches it.
2. **A copy-on-write clone** of the checked file, where the disk can make one in an instant
   at no extra space: on macOS an APFS volume, on Linux a file system that supports cloning
   (such as Btrfs, or XFS with reflink), and only on the same disk as the model. Not on
   Windows.
3. **A hard link**, which takes no extra space.
4. **A symbolic link**, where neither is possible (a model on another disk, say).

A hard or symbolic link still sees a file overwritten in place, so C5 watches those entries
every five seconds and takes one out of the search engine's reach as soon as its file's
size, time or identity changes.

**C5's own checked copies.** After it builds the folder, C5 makes — in the background, one
model at a time — its own copy of each model under `qmd/model-view/checked/` (named by the
model's sha256), checks that copy's fingerprint itself, and swaps it in for the link. Later
starts use these copies directly. Where the disk can clone, a copy takes no extra space.
Where it cannot, a copy takes the model's full size again — up to about 2.3 GB for all
three — and C5 makes it only if that would still leave 1 GB free. Otherwise the link stays
(watched, as above), and the log says so:

```text
[mcp] [qmd] not enough free space beside <folder> for C5's own checked copy of <path> (the embedding model, 334 MB); QMD keeps it by a link, which C5 takes out of reach within 5 s if the file changes.
```

The copies stay from one start to the next; ones no model needs any longer are removed, and
so are the temporary files of a copy that was cut short (a copy that fails removes its own;
one left by a C5 that stopped part-way is removed at a later start). On Windows, a swap the
system refuses while the search engine has the file open waits for the next start.

While C5 runs, it notices a model file you place at its name. About half a minute after
the copy stops changing, C5 checks it and restarts the search engine with it, and the log
says so:

```text
[mcp] QMD: <path>, placed while C5 was running, is the embedding model this build records (size and sha256 checked).
```

If C5 is not running, it checks the file at its next start. Either way you do not need to
restart C5. (The terminal commands in
[Searching from a terminal](#searching-from-a-terminal) are checked differently: one that
needs a model C5 has not checked is refused before it starts.)

If a model file C5 had already checked **changes** while the search engine runs — copied
over in place, for example — C5 restarts the search engine at once, without that model,
and checks the file again once it stops changing. Then the search engine is restarted with
it, or the file is set aside if it is not the model. The log says:

```text
[mcp] QMD: <path>, which C5 had checked, changed; QMD is restarted without it until C5 has checked it again.
```

Each of these lines is written to the log once, even though both C5 and the search engine's
own process check the files.

C5 removes the numbered `model-view` folder when the search engine stops, and removes any
left behind at the next start; the `checked` copies stay. `growther cache show` does not
count `model-view` — copies included — and `growther cache relocate` does not move it (C5
rebuilds it at the new location). Only if C5 cannot make that folder at all does
it keep the search engine stopped; the QMD entry under **Settings › Extensions** then shows
a warning. If C5 makes the folder but cannot put one checked model in it, the search
engine starts without that model until its next start, and the log says so:

```text
[mcp] [qmd] <path> (the embedding model) is checked, but C5 could not put it in QMD's folder of checked files (<reason>), so QMD does without it until its next start.
```

In the top `qmd` folder (`~/.growther/qmd/` by default) there is a `README.md` listing each model's
download address, exact size and sha256 for this release, and the exact models folder on
your machine. C5 writes it when it is missing and never overwrites it, so your own notes in
it survive. If yours was written by an older release, delete it and C5 writes a current
one at its next start.

## Placing the models by hand

On a machine that cannot reach Hugging Face — an air-gapped network, or a proxy you cannot
open — fetch the files on a machine that can, and copy them across.

1. Download each model from its pinned address. Use these addresses, not the repository
   pages: a repository's download button follows its latest upload, which may not be the
   file this release checks for.

   | Model | Download from | Save as | Exact size | sha256 |
   | --- | --- | --- | --- | --- |
   | Embedding | `https://huggingface.co/ggml-org/embeddinggemma-300M-GGUF/resolve/0f741b5a6585bd53aeb15cd1372c56f2a0f65e12/embeddinggemma-300M-Q8_0.gguf` | `hf_ggml-org_embeddinggemma-300M-Q8_0.gguf` | 333,590,944 bytes | `b5ce9d77a3fc4b3b39ccb5643c36777911cc4eb46a66962eadfa3f5f60490d63` |
   | Reranking | `https://huggingface.co/ggml-org/Qwen3-Reranker-0.6B-Q8_0-GGUF/resolve/a02f48bb4f057028298c21fa033da2b30d7742d5/qwen3-reranker-0.6b-q8_0.gguf` | `hf_ggml-org_qwen3-reranker-0.6b-q8_0.gguf` | 639,153,184 bytes | `22c9979ce4fbcdc5acdc310c6641c32797eff1aa980b8f7a2db8a8ea23429a48` |
   | Query expansion | `https://huggingface.co/tobil/qmd-query-expansion-1.7B-gguf/resolve/7816de0b72572c6c860ca1eddf97ba9e7fb8cc65/qmd-query-expansion-1.7B-q4_k_m.gguf` | `hf_tobil_qmd-query-expansion-1.7B-q4_k_m.gguf` | 1,282,438,912 bytes | `000dfb1c06efa6a049e9f64ba921c3740e2454f62abab6fa10e77bd30bb2bcc0` |

   The `README.md` in your `qmd` folder lists the same addresses and fingerprints.

2. If you like, check a file before copying it. Its fingerprint must match the table
   exactly:

   ```bash
   shasum -a 256 embeddinggemma-300M-Q8_0.gguf      # macOS
   sha256sum embeddinggemma-300M-Q8_0.gguf          # Linux
   ```

   ```powershell
   Get-FileHash embeddinggemma-300M-Q8_0.gguf -Algorithm SHA256   # Windows
   ```

3. Copy each file into the models folder (see [Where they go](#where-they-go)) under its
   **Save as** name.

   **The name matters.** The search engine finds a model by its file name. The right file
   under any other name is ignored, and the model counts as missing.

4. That is all: you do not need to restart C5. A running C5 checks each file you placed
   about half a minute after the copy stops changing, exactly as it checks its own
   downloads, and starts using it (see [Where they go](#where-they-go)). If C5 is not
   running, it checks the files at its next start and prints the `checked … they match`
   line above. A file that does not match is set aside as `.rejected`; nothing is
   deleted.

You do not have to place all three. Each one adds something on its own — the embedding
model alone turns on semantic search.

## Fetching them from a terminal

To fetch the models on your own schedule — before taking a laptop somewhere without
signal, say — run:

```bash
growther qmd-run pull
```

It runs the same pinned, checked fetch as C5's startup, and prints each step:

```text
✓ embedding present and checked — …/hf_ggml-org_embeddinggemma-300M-Q8_0.gguf
Downloading the reranking model (~639 MB, pinned at a02f48bb, sha256-checked) to …/hf_ggml-org_qwen3-reranker-0.6b-q8_0.gguf…
  10%
  …
✓ reranking downloaded and checked — …
```

- It fetches only what is missing and replaces nothing. It takes no options.
- It works even with `GROWTHER_QMD_NO_AUTO_DOWNLOAD=1` set, because you asked for it.
- It goes through the proxy and certificate authorities C5 is configured with.
- It is refused while the egress posture is **Offline**, and tells you which files to
  place by hand instead.
- A file that does not match is set aside as `.rejected` and the right one fetched, as at
  startup. If that file is still being copied (it changed in the last minute), or could
  not be set aside, `pull` does not download over it. It says so: wait for the copy to
  finish, or stop C5 and move the file away, and run the command again.
- It exits with `0` when every model is on disk and checked afterwards, and `1` otherwise.
  Run it again to resume an interrupted download.

This is C5's own command, not the search engine's built-in `pull`, which C5 never runs:
that one follows each repository's latest upload, and deletes the files already in the
folder before downloading them again, even when it cannot reach Hugging Face.

## Searching from a terminal

Besides `pull` and `doctor`, `growther qmd-run` passes other commands straight to the
search engine. Agents do not need them; they are for searching your memory from a
terminal:

| Command | What it does | Needs |
| --- | --- | --- |
| `growther qmd-run search <words>` | Keyword search | No model |
| `growther qmd-run vsearch <question>` | Semantic search | The embedding and query-expansion models |
| `growther qmd-run query <question>` | Semantic search with query expansion and reranking | The embedding and query-expansion models; without the reranking model it runs without reranking |
| `growther qmd-run embed` | Builds the semantic index | The embedding model |

When a model a command needs is missing or not yet checked, the command is refused before
it starts, says which model it is waiting for, and points you to
`growther qmd-run search` and `growther qmd-run pull`.

## Checking it

```bash
growther qmd-run doctor
```

This reports which models the search engine can see and whether the search index is
healthy.

The search engine also appears as **QMD** under **Settings › Extensions**. It is part of
C5, so it has no on/off switch there. If a file at a model's name is still being copied,
could not be read, or could not be set aside, C5 still starts the search engine, but
leaves that file out of its reach: keyword search and the document tools work, and that
model counts as missing until C5 has checked the file. Only if C5 cannot give the search
engine its folder of checked files (see [Where they go](#where-they-go)) does it keep the
search engine stopped; the QMD entry then shows a warning rather than a failure.

## Changing the models

The three models above are the only ones C5 downloads and the only ones it checks. If you
point the search engine at a different Hugging Face model in its own configuration (a
`models:` block in its config file, or the `QMD_EMBED_MODEL` variable), that model is
never downloaded, because the engine's processes cannot download. If you point it at a
model file on your disk by its path instead, the engine loads that file as it is: C5 does
not check a model you name by path.

If you change the embedding model after the index was built, rebuild the index
with `growther qmd-run embed -f`. Results from different embedding models cannot be
compared, so semantic search returns nothing until the index is rebuilt.

## Windows on ARM

Windows on ARM has no build of the component that stores the semantic search index. On
that platform keyword search, indexing and document access all work normally; semantic
search does not. Every other platform has the full set.

C5 still downloads all three models there (about 2.26 GB). If you do not want the
download, set
`GROWTHER_QMD_NO_AUTO_DOWNLOAD=1` or use the offline posture, as in
[Turning the automatic download off](#turning-the-automatic-download-off).

## Related

- [Network and egress](../configuration/network.md) — the offline switch, the proxy, and
  every host C5 contacts
- [Where your data lives](../configuration/data-location.md) — moving the caches to
  another disk
- [Common issues](../troubleshooting/common-issues.md) — disk space, and a model set aside
  as `.rejected`
- [Permissions](../security/permissions.md#after-work-reads-untrusted-content) — what
  changes once work has read untrusted content, memory search results included
- [Open-source licences and downloaded models](../security/open-source-and-models.md) —
  every model C5 downloads, its licence, and the notices that ship with C5
- [Environment variables](../cli/environment.md) — where to set
  `GROWTHER_QMD_NO_AUTO_DOWNLOAD` when C5 starts at sign-in
- [An AI agent that works with your local data](https://growther.si/ai-agent-local-data) — on
  growther.si: what the agents can read, and how local search fits in.
