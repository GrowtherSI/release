---
title: Backups & recovery
description: Where C5 keeps its own backups, how to set them up, how to push a copy to GitHub, and how to get your work back.
order: 4
---

# Backups & recovery

C5 backs itself up. You should still keep your own copy. This page is for everyone who
runs C5 on their own machine; on a shared install, for whoever looks after it.

## What C5 does on its own

C5 looks after its own storage:

- **Automatic backups** of its four databases, every night shortly after midnight. If the
  computer was off or asleep then, C5 makes the backup the next time it runs. If a backup
  fails, C5 tries again every minute and tells you
- **Self-repair.** C5 checks its databases every night before the backup, and when it opens
  them at start. It repairs a damaged one or puts back the newest backup that passes its check,
  and keeps the damaged file (see
  [When C5 restores a database by itself](#when-c5-restores-a-database-by-itself))
- **Self-recovery** after most crashes and power cuts

If your computer loses power mid-task, C5 comes back knowing what it was doing and picks
up from there. You do not lose your place.

## Why you still need your own copy

By default, C5's backups live in the same folder as your data. That protects you from
software problems. It does **not** protect you from:

- A failed hard drive
- A lost or stolen laptop
- Deleting the folder by accident

For those, you need a copy somewhere else. Pointing **Custom Backup Location** (below) at
another drive helps with the first, but a copy you keep yourself covers all three.

## Backing up

On macOS and Linux everything is in one folder — by default `~/.growther`. Copy that folder
and you have copied your entire C5.

**On Windows it is two folders.** Every install created since C5 2026.9 keeps your settings
under `%USERPROFILE%\.growther` but puts the databases and the keys under
`%LOCALAPPDATA%\Growther\C5`, deliberately: `%LOCALAPPDATA%` never travels with a roaming
profile, so signing in on another machine cannot carry an encrypted database away from the key
that opens it. Copying only `.growther` would back up your settings and none of your work —
and none of the key needed to read it.

Run `growther home show` and back up **every path it prints**. That is the reliable answer on
any platform, because it reports where your install actually keeps things rather than where
the default would be.

The simplest approach is to include it in whatever backup you already run. Time Machine,
a cloud backup service, or a copy to an external drive all work.

> **Danger**
> A copy of `~/.growther` contains your encryption key, at
> `config/device-master-key`. That means a backup of the folder is **not** protected
> by C5's encryption — anyone who gets the copy can open it.
>
> Either put the backup somewhere you would be willing to keep unencrypted files, or
> encrypt the backup itself. See [Local encryption](/c5/security/encryption).

Best practice is to back up while C5 is stopped, so nothing is mid-write:

```bash
growther stop
# run your backup
growther
```

A backup taken while C5 is running is usually fine, but stopping first removes all doubt.

## Backing up to GitHub

The **GitHub** card in **Settings › Integrations** can push your C5 folder to a GitHub
repository on a schedule. Its **C5 Data** panel does that. Two more panels, **Hermes Backup**
and **OpenClaw Backup**, do the same for the folders of those agent programs, each to a
repository of its own.

> **Note**
> Your tasks, chats and projects are in C5's databases, and the databases are **not** pushed
> unless you turn on **Sync Databases**. The key that opens them is not pushed either, unless you
> turn on **Back up secret files**. Without the key, databases from GitHub cannot be opened on
> another computer. Keep a copy of the whole folder as well, as described above.

### Set it up

Do this on the machine that runs C5, as an administrator. A device paired through Remote Control
cannot change these settings. If your C5 has several workspaces, only an administrator of the
**Default** workspace can connect a repository, push to it, change **Back Up C5 Data** or
**Auto Backup**, or disconnect GitHub, because the backup holds the data of every workspace. For everybody else these buttons are
greyed out, with the reason beside them.

1. On GitHub, create a **private** repository. Leave it empty: no README.
2. Create a GitHub token that can write to that repository, and to no others.
3. In **Settings › Integrations**, click **Open Config** and put the token in `c5.yaml`:

   ```yaml
   GROWTHER_C5_GITHUB_TOKEN: "github_pat_..."
   ```

   The name matters. `GITHUB_PERSONAL_ACCESS_TOKEN` in the same file is for the GitHub
   extension, and backups do not read it.
4. Save the file and restart C5: it reads this token only when it starts. C5 then connects by
   itself. If **GitHub Account** on the **GitHub** card still shows **Integrate**, click it. C5
   fills in the **Username** the token belongs to. It stores the account name, never the token.
5. If the panel says **Backups are paused**, C5 does not know who writes the backups. Either
   set a name and email in git on this machine, or set **Commit author** to **fields**, fill in
   **Email** and **Display Name**, and click **Save**. Until then the panels below cannot be used.
6. In the **C5 Data** panel, enter the address under **Remote Repo URL**, for example
   `https://github.com/you/c5-data`. C5 says whether it found the repository, whether it is
   private, and whether it can write to it.
   With GitHub Enterprise it can also be **internal**: everybody in your company can read it, so
   choose a private one.
7. Click **Wire Remote**. C5 makes the first backup and pushes it right away.
8. Choose how often to push under **Auto Backup**, then click **Save**.

| Control | What it does | Default |
| --- | --- | --- |
| **Back Up C5 Data** | Switches this backup off or on. Off: the schedule stops, **Push Now** is greyed out, and a push that is running stops within a few seconds. The repository and the schedule stay as they are, so you can switch it on again and go on. What GitHub has already received stays there. Takes effect after **Save** | On |
| **Auto Backup** | How often C5 pushes: **Never**, **1×**, **2×**, **4×** or **8×** a day. Point at a choice to see the times. The line **Auto Backups Running** at the top of the card lists what is switched on, with the nightly database backup on this machine first | **Never** for **C5 Data** and **Hermes Backup**, **4×** for **OpenClaw Backup** |
| **Push Now** | Pushes at once. It is greyed out when nothing has changed and nothing waits to be sent | |
| **Sync Databases** | Also pushes C5's databases, whole, to a private repository only. The **git-lfs** program must be installed on the machine, because GitHub refuses large files without it. Takes effect after **Save**. See [Sync Databases](#sync-databases) | Off |
| **Commit author** | Whose name the backups carry: **git config** uses the name set in git on this machine, **fields** uses the name and email on the card | **git config** |
| **Back up secret files** | Also pushes your keys, to a private repository only. C5 asks before it turns on. See [Back up secret files](#back-up-secret-files) | Off |

**Who can change Back Up C5 Data.** Only the install owner, an administrator of the **Default**
workspace, at the machine that runs C5. If your organisation decides it, the switch shows its value
with **Managed** and cannot be moved.

**What it covers.** The C5 folder. The databases go along only with **Sync Databases**, and your keys
only with **Back up secret files**. Logs, downloaded models and the backups on this machine are never
in it.

**Visibility** in each panel shows who can read the repository. C5 asks GitHub, and asks again after
each push you start there.

| It shows | What it means |
| --- | --- |
| **Private** | Only the people you gave access |
| **Internal** | Everybody in your company, on GitHub Enterprise. C5 sends no databases, no secret files and no OpenClaw or Hermes backup there |
| **Public** | Everybody. The same goes for a public repository |
| **Unverified** | GitHub gave no answer |

**When a backup has not reached GitHub.** The panel then shows **Saved here, not on GitHub yet**
with a number of commits. C5 made those backups on this computer, and GitHub refused them or could
not be reached. They go with the next push, and **Push Now** stays available for them.

**If git cannot make the backup.** The message says _Nothing was sent, because git could not commit
the changes_ and gives git's reason. If git signs your commits, the signing key has to work without
a passphrase, because C5 cannot enter one.

**Change the repository.** Type the new address and click **Change Remote**. C5 names the
repository, says whether it is private, and asks; **Change and Push** confirms. The new
repository must be empty, or already hold this backup. Otherwise nothing changes, and C5 says
_That repository already has commits this backup does not have, so nothing was changed. Use an
empty repository, created without a README._ If the push fails, the backup stays with the old
repository. The old repository keeps what it has. While **Sync Databases** is off, the new
repository gets no databases, also not those from earlier backups. **Back up secret files** goes off
with the change, and the question says so.

**One repository for each C5.** Do not use the same repository for two installs, and do not change
its files on GitHub. If something else added, changed or deleted a file that C5
uses, C5 takes nothing from there and sends nothing. The message names the files: _Something other
than this C5 added, changed or deleted this on GitHub: …_ Undo that change on GitHub. If another C5
uses the repository, give each its own: click **Change Remote** and use an empty one. Do the same
if C5 says that commits on GitHub that did not come from this C5 have secret files in them, because
what was in a commit stays in the history.

**Stop it.** Turn **Back Up C5 Data** off and click **Save**: C5 then sends nothing, not even with
**Push Now**. To stop only the schedule, set **Auto Backup** to **Never** and click **Save**. To
disconnect GitHub altogether, click **Integrated › Disconnect**. Only the install owner can. A backup that is running
stops. Disconnecting clears the name and email and sets all three schedules to **Never**, and changes you had not saved in those fields are dropped. Remove the token
from `c5.yaml` as well, because C5 connects again at its next start while it is there.

**When the panel says the backup is switched off.** _This backup is switched off. C5 pushes nothing
from here._ means **Back Up C5 Data** is off. Turn it on and click **Save**. _Your organization has
switched this backup off. C5 pushes nothing from here._ means your
[organisation's policy](/c5/configuration/enterprise-policy) decides it. If the line goes on with _You
can switch it on again below._, the policy is only a default: turn **Back Up C5 Data** on and click
**Save**. If the panel shows **Managed**, only the organisation can change it. The schedule, **Push Now** and the repository cannot be used. **Sync Databases**
can still be turned off, not on. A backup that is being sent when the policy arrives stops within a
few seconds. What GitHub has already received stays there.

**When the token expires.** The card shows the expiry date of a token that has one, and warns
from 14 days before. After that date every push to GitHub fails until you put a new token
in `c5.yaml` and restart C5.

### Sync Databases

Only the install owner, an administrator of the **Default** workspace, can turn this on or off,
because it copies the data of every workspace. C5 applies the change right after **Save**.

- An encrypted database opens only with this computer's key, and this switch does not back up the
  key. Keep the [escrow file](/c5/security/secrets-and-keys#escrow-the-device-key) or a copy of the
  whole folder.
- The databases go to a private repository only, also when they are encrypted. If the repository is
  public or internal, or C5 cannot find out, the rest is backed up and the message says why the databases were
  not. The switch cannot be turned on for such a repository, and a backup that has it on cannot be
  moved to one.
- A database without encryption can be read by anyone who can read the repository.
- With **Back up secret files** on as well, whoever can read the repository can also open the
  databases. The same goes when the device key is only in the repository's history. C5 says so
  under the switch.
- Turning it off takes the databases out of the backup. If C5 is sending them at that moment, it stops,
  and the backup goes on without them. Copies already on GitHub stay in its history. You can turn it
  off when **git-lfs** is no longer installed.

C5 tells you when the switch and the backup do not agree:

| What you read | What to do |
| --- | --- |
| _The databases are not in the backup yet._ or _Not all databases are in the backup yet._ | Wait for the next backup. If the line stays, turn **Sync Databases** off, save, and turn it on again |
| _git-lfs does not answer on this machine, and the databases are too large without it._ | Install **git-lfs**, or turn **Sync Databases** off |
| _Everything but the databases was backed up._ with a reason | Your other files are on GitHub, the databases are not. The message says why. This counts as a failed backup, so C5 tells you when it happens to a scheduled one |
| _The databases are still in the backup. The next backup takes them out._ | Nothing. You see this after turning the switch off |
| _GitHub still has the databases. The next backup that is sent takes them out._ | Nothing, or click **Push Now** |
| _The databases could not be taken out of the backup (…)._ | In the file `.gitignore` in your C5 folder, look for a line with `!` that keeps them in, and remove it |
| _On this computer the databases are not in the C5 folder, so this backup cannot take them._ | You see this on a [Windows install with two folders](#backing-up). The switch cannot be turned on there. If it is still on from before, turn it off. The backups on **Settings › Storage** hold the databases |

### What is not pushed

**Text copies of your documents stay out.** The text C5 keeps of the PDF and Office files and
images in your [QMD Data Folders](/c5/tools/memory-search#your-own-folders-qmd-data-folders) is
not pushed, and neither are those folders themselves: back them up as you do your other files.

**Backups, logs and downloaded models stay out** too.

**Secret files stay out unless you turn them on.** The folder holds your device master key, your
providers' API keys and, on some computers, a licence signing key. C5 leaves those files out of the
backup. If one is in an earlier commit that GitHub does not have yet, C5 refuses to push it.

So with that switch off, a backup on GitHub alone does not bring your databases back on another
computer. Keep the [escrow file](/c5/security/secrets-and-keys#escrow-the-device-key), or a copy of
the whole folder, somewhere safe as well.

### Back up secret files

With this on, the C5 Data backup also has the files a new computer needs to open your data: the
device master key, `.env` and `c5.yaml` with your providers' keys, and C5's other settings and
identity files. It is off until you turn it on, and works with a **private** repository only.

> **Warning**
> Everybody who can read the repository, now or later, can read these files. They stay in its
> history, even after you turn the switch off. With **Sync Databases** on, the same people can open
> your databases too. Key escrow is the safer way to keep a copy of the device key: see
> [Escrow the device key](/c5/security/secrets-and-keys#escrow-the-device-key).

Only the install owner, an administrator of the **Default** workspace, can turn it on or off, on the
machine that runs C5.

1. In the **C5 Data** panel, connect a private repository.
2. Press **Back up secret files**. C5 asks first. The question names the repository, lists the files
   and says who can read them.
3. Click **Yes, back up my secrets**, or **Cancel**. Nothing is sent at that moment.
4. Click **Push Now**, or wait for the next scheduled backup.

The line under the switch then says _Your secret files are in the backup on GitHub._ You see it only
once they have arrived. If a key is kept in this computer's keystore, or outside the C5 folder, it is
not among the files. The question and the line say which one is missing.

**Your yes is for one repository.** C5 asks GitHub before each backup, and again right before it
sends. It sends the files only while the repository is private and is still the one you confirmed.

| What changed | What C5 does |
| --- | --- |
| The repository is public now | It sends nothing that has these files in it. New backups leave them out |
| Everybody in your company can read it (**Internal** on GitHub Enterprise) | The same. **Internal** does not count as private |
| GitHub gives no answer | The backup waits on this computer. Click **Ask GitHub again**, or wait for the next backup |
| You connected another repository, or this one was renamed, transferred or made again | The switch goes off, and the backup goes on without these files. C5 says so in the answer to that backup, or in a notification when it was a scheduled one. Turn it on again if you want them there. After a rename or a transfer, click **Change Remote** and enter the new address first |

**If the repository became public with these files in it.** Somebody may have read them.

1. Make the repository private again, or delete it on GitHub and connect a new private one. A new
   repository gets a new history, without the old files.
2. Replace every provider key: make a new one at the provider, delete the old one there, and put the
   new one in C5.
3. Replace the device key: stop C5 and run `growther key replace`. See
   [Replace the device key](/c5/security/secrets-and-keys#replace-the-device-key). Copies of your
   databases from before still open with the old key, so delete the ones others can reach, first of
   all those in that repository.

Before the next backup, turn **Back up secret files** off or connect an empty private repository.
Otherwise the new key goes to the same place.

**Turn it off.** Press the switch. C5 does not ask, and the next backup takes the files out. Copies
already on GitHub stay in the repository's history until you delete the repository.

**After an update.** If the switch was on in an earlier version, C5 had not sent these files yet. It
now shows off and asks you once more. Click **Leave it off** if you do not want it.

### The OpenClaw and Hermes backups

**Hermes Backup** and **OpenClaw Backup** push the folders `~/.hermes` and `~/.openclaw`: the agents,
their memory, workspaces and settings. They work like the C5 Data panel, with these differences.

**A private repository only.** C5 asks GitHub who can read the repository before you connect one, and
before every push. If everybody can read it, or everybody in your company, C5 sends nothing and says so: make it private on GitHub,
or use another one. If C5 cannot find out, it keeps the backup on this computer and sends it with the
next push. You can also try again with **Push Now**.

**Sign-ins and keys stay on this computer.** That covers the files in which the two programs keep
them: `.env` files, provider sign-ins, device identity, the sessions of chat channels, and folders
such as OpenClaw's `secrets/`.

- After you put such a backup back on another computer, sign in to those services again and enter
  your keys again.
- `openclaw.json` and Hermes's `config.yaml` are in the backup as long as they hold no key
  themselves. If one does, or cannot be read, C5 leaves that file out and names it: _Not in the
  backup, because of a key or password in plain text: …_ Put the key in an environment variable and
  refer to it in the file. The next backup then takes the file.
- C5 cannot recognise a key that somebody wrote into a file of their own, such as a note.
- If earlier backups already have such files, C5 names them once. It does not change past commits. If
  anybody else can read the repository, renew those keys.

## Backup settings

These are in **Settings › Storage**. Change them, then click **Save**. They count from the next
backup on.

| Setting | What it does | Default |
| --- | --- | --- |
| **Custom Backup Location** | The folder the backups are written to. See [Choose where backups go](#choose-where-backups-go) | `data/backups` in your C5 folder |
| **Rolling Daily Backups** | How many days back to keep a nightly backup, from 2 to 365. Today's backup is kept as well, so 2 means three copies | 2 days |
| **Hourly Backups**, under **Extended Backup Scheduling** | An extra backup every hour, for busy installs | Off |
| **Hourly Retention**, shown while **Hourly Backups** is on | How many hours back to keep the hourly backups, from 1 to 72 | 24 hours |
| **Grandfather-Father-Sons (GFS)** | Also keeps every Saturday's and every 1st-of-the-month backup, with no end date | Off |

Only an administrator at the machine that runs C5 can change them, because the backups hold
everyone's data. Other people see them greyed out with _Only an administrator can change this:
the backups hold everyone's data._ On a paired phone or tablet they say _This can be changed
only on the machine running C5._

The retention sliders on the same tab, such as **Audit Trail Retention**, decide how long
history is kept before old records are trimmed. If disk space is tight, shortening them is
the biggest lever.

While [legal hold](/c5/security/audit-shipping#retention-and-legal-hold) is on, no backup is
deleted for its age.

### Choose where backups go

A folder on another drive keeps your backups when the first drive breaks.

1. Open **Settings › Storage** and find **Custom Backup Location**.
2. Type the full path of the folder, or click **Browse** to choose it on macOS or Linux. On
   Linux, **Browse** needs the program zenity. On Windows, type the path. The folder window
   closes by itself after 10 minutes.
3. Read the line under the field. _This folder can be used._ and _C5 will make this folder with
   the first backup._ are both fine. _This folder cannot be used:_ is followed by the reason.
4. Click **Save**.

To go back, click **Use the default folder**, then **Save**.

These folders are refused:

- one that a cloud service such as Dropbox, iCloud or OneDrive keeps in sync, or that travels
  with a Windows roaming profile
- your home folder itself, a folder above it, or a whole drive. Use a folder inside it
- one that holds keys, such as `.ssh`, or the data of an agent gateway
- C5's own folders, apart from the backup folder in its data folder

A folder on a network drive works only after an administrator has allowed it under **Allowed
enterprise roots** in **Settings › Enterprise › Enterprise storage** (see
[Backups and network storage](/c5/configuration/data-location#backups-and-network-storage)).

**When the folder cannot be used.** If a disk is not connected, for example, C5 writes the
backups to its default folder instead. The Storage tab says so, and the notification **Backup
Location Fallback** tells you, at most once every 12 hours. C5 goes back to your folder when it
can be used again.

**After you change the folder.** C5 still looks for backups in the folders you chose before
when it needs one for a repair. It leaves the backups there where they are, however old: remove
them yourself when you no longer need them. Only deleting
[unencrypted backups](#backups-from-before-the-encryption) reaches those folders as well. In its
default folder C5 clears old ones, and always keeps the newest good backup of each database.

### Backups from before the encryption

If you turn on [Encrypt Repository Database](/c5/security/encryption), older backups of that
database stay readable by anybody who has the file. The Storage tab counts them, and an
administrator can delete them there. See
[Unencrypted backups](/c5/security/encryption#unencrypted-backups).

## Restoring

There are two ways back:

- You have your own copy of the whole folder:
  [Restore your own copy of the folder](#restore-your-own-copy-of-the-folder).
- You want to go back a day or two, or you have only C5's own backups:
  [Restore one of C5's own backups](#restore-one-of-c5s-own-backups), with one command.

### Restore your own copy of the folder

These commands are for macOS and Linux. On Windows, do the same with **every** folder
`growther home show` prints.

1. Stop C5: `growther stop`
2. **Move your current data folder aside — do not delete it:**

   ```bash
   mv ~/.growther ~/.growther.before-restore
   ```

3. Copy your backup into place as `~/.growther`.
4. Start C5: `growther` — and check that your work is actually there.
5. Only once you are satisfied, delete `~/.growther.before-restore`.

> **Danger**
> Do not overwrite your live data folder with a backup you have not opened yet. If the
> backup turns out to be incomplete or corrupted, moving the old folder aside is the
> only thing standing between you and losing both copies.

### Restore one of C5's own backups

The command `growther restore` puts the databases of a backup back. C5 has no restore button, so
you run it in a terminal on the computer C5 runs on, while C5 is stopped. Everything done after the
backup was made is missing afterwards, for everyone who uses this C5.

```bash
growther stop
growther restore --from ~/.growther/data/backups
growther
```

After `--from`, put the place of the backups you want to use.

**1. Find the backups.** `--from` takes any of these:

- **The backup folder on this computer.** **Settings › Storage** shows it under **Custom Backup
  Location**. If you never changed it, it is `backups` in the folder that `growther home show`
  prints after `Data:`.
- **A copy in a second place**, if an administrator has
  [set one up](/c5/configuration/data-location#copy-backups-to-a-second-place). It holds one folder
  for each C5, and in that one folder for each date, with a file called `manifest.json`. Give the
  folder of the date. If the copies are in Azure Blob or S3, download that folder first. If
  **Encrypt Repository Database** was off, C5 did not copy `repository.db` off the machine, so only
  the backup folder has it.
- **One backup file.** C5 then puts back that database only, and the others stay as they are. Leave
  the name of the file as it is.

The backup folder has one file for each database and each day:

| Backup file | Database it belongs to |
| --- | --- |
| `growther.backup.2026-12-26.db` | `growther.db` |
| `repository.backup.2026-12-26.db` | `repository.db` |
| `orchestration.backup.2026-12-26.db` | `orchestration.db` |
| `telemetry.backup.2026-12-26.db` | `telemetry.db` |

Hourly backups have the hour at the end of the date, for example `2026-12-26-14`.

**2. Choose the date.** C5 takes the newest date that has all four databases. To take another one,
add `--set`:

```bash
growther restore --from ~/.growther/data/backups --set 2026-12-24
growther restore --from ~/.growther/data/backups --set 2026-12-26-14
```

If there are newer backups of only some of the databases, C5 names their dates, so you can choose
one of those. If no date has them all, C5 lists the dates and you choose one with `--set`.

**3. Stop C5** with `growther stop`. The command refuses while C5 is running, and C5 does not start
while the command runs.

**4. Run the command and read what it lists.** It names the backup, its date and each database. For
one that the backup does not have, it says that your current one stays as it is, or that C5 will
start with an empty one. In that case another date may have it. Then it asks _Restore these into …?_
Type `y` to go on. With any other answer the databases stay as they are.

**5. Start C5** when you read _Restore complete._ Run `growther`, and check that your work is there.

**What C5 checks first.** Every file has to be unchanged where the backup has a `manifest.json`, has
to open with your key, and has to hold a whole database. If one of them fails, C5 replaces nothing.
Try another date with `--set`, or another place with `--from`.

**What is kept.** Before C5 replaces a database, it copies yours to a new folder in the data folder.
The name of that folder starts with `.pre-restore-`, and the command prints the full path at the end.
C5 never deletes the folder, and it holds a copy of your data, so delete it yourself once you are
sure.

**Go back to before a restore.** Stop C5 and give the command that folder. The restore printed the
whole line for you, for example:

```bash
growther restore --from ~/.growther/data/.pre-restore-2026-12-26T10-15-00-000Z
```

- What you have now is kept in a new folder first, so you can undo this too.
- If that restore replaced your keys with `--force`, add `--force` here as well. C5 then puts the
  keys back together with the databases. They are in a folder with the same name beside your keys, so
  keep both folders.
- If you restored more than once and the keys were replaced in between, C5 may refuse and print the
  command to run first. Run that one, then the one you wanted.
- A database that the restore had added stays. One that was an empty file before is left out, and C5
  says so.

**If it is interrupted**, by a power cut for example, start C5 or run `growther restore` again.
Either C5 finishes the restore, or you have the databases from before it: never a mix of both. C5
also puts them back if it cannot replace one of the files, for example because another program has
it open.

Only the databases are put back. Your settings file `c5.yaml`, your keys and your QMD Data Folders
stay as they are.

- A `repository` backup from before you encrypted that database is not encrypted. The command says
  so, and your data is then stored unencrypted until you turn **Encrypt Repository Database** on
  again.
- In a script, add `--yes` to skip the question. C5 then refuses a backup that would leave it
  without `growther.db` or `repository.db`, unless you also add `--partial`.
- A database that is a link to another disk, or that is mounted on its own in Docker, is put back in
  that place. If the disk is not connected, C5 refuses.
- The command does not read a [GitHub backup](#backing-up-to-github).
- **A backup from before you
  [replaced the device key](/c5/security/secrets-and-keys#replace-the-device-key)** opens with the old
  key that C5 kept. The command finds that key by itself, says so, and encrypts the restored databases
  with the key in use. If you deleted the old key, such a backup can no longer be opened: the command
  says so and changes nothing. On another computer, use the old escrow file, which is in the folder
  whose name ends in `-old-key`.

### On another or a rebuilt computer

The backups open only with the key of the C5 that made them. On another computer the command can put
that key back as well, from the [escrow file](/c5/security/secrets-and-keys#escrow-the-device-key) and
its private key:

1. Install C5 on the new computer, then stop it: `growther stop`
2. Copy the backups and the escrow file `key-escrow.blob` to it, and have the private key at hand.
3. Run the command with all three:

   ```bash
   growther restore --from ./2026-12-26 \
     --escrow ./key-escrow.blob --private-key ./c5-escrow/escrow-kek.key
   ```

   If the private key is in Azure Key Vault, use `--keyvault <vault>/<key>` instead of
   `--private-key`.
4. If C5 has already started on this computer, it made a key of its own, and the command says that
   the keys differ. Add `--force` to replace that key. A database that the backup does not have
   stays, and C5 encrypts it again so that it opens with the new key. If that is not possible, the
   command stops and changes nothing. C5 keeps the replaced key in a folder whose name starts with
   `.pre-restore-`. Keep that folder as safe as a key: earlier backups of this computer open only
   with the key in it. A key in your system's keystore stays there, and the command names the entry.
   Do not remove that entry while you may still need those backups.
5. If you read _Not in order: the identity of this installation_ instead of _Restore complete._, the
   databases and keys are in place, but C5 does not start until its identity is put right. The text
   beside it says what to do. You do not have to restore the backup again.
6. Start C5: `growther`. If it says that this computer has no license, run `growther activate`.

Use only one of the two computers from then on: two copies cannot share one identity.

Without the escrow file, or a copy of the whole folder with the key in it, nobody can open the
backups on another computer. Set up
[escrow](/c5/security/secrets-and-keys#escrow-the-device-key) while the old one still works.

### When C5 restores a database by itself

C5 checks its databases every night, before the backup. It repairs a damaged index at once. Any other
damage is repaired **at the next start**, before anything uses the database.

**When the check finds damage**, administrators get one of these notifications:

- **Database Index Auto-Repaired**: nothing is missing, and there is nothing to do.
- **Database damaged: restart C5**: restart C5 soon, with **Settings › System › Restart C5**. In most
  cases C5 can still read the database, and what you do until the restart is kept. If the message says
  that the file can no longer be read, do what it says first: it may ask you to free some disk space or
  to copy something out.
- **Database damaged: C5 is restarting**: the file can no longer be read, so C5 does not wait. It makes
  a last copy of the database if it still can, and restarts. It does this at most once in 24 hours.
- **Database damaged**: C5 could not prepare the repair, often because the disk is full. Nothing was
  changed. Free some disk space. C5 checks again the next night.
- **Database Corruption — No Backup**: the file can no longer be read, and C5 found no good backup. Do
  not stop C5 yet. See [Common issues](/c5/troubleshooting/common-issues#c5-says-a-database-is-damaged).

Until the repair is done, C5 removes no backup of that database from before the damage was found.

**At the next start** C5 does one of two things:

- If the database can be opened, C5 copies everything it can read into a new file and uses that.
- If it cannot be opened, C5 puts the last copy or its newest good backup in its place. C5 looks in the
  current backup folder, the default one and the folders you chose before.

With a large database this start can take some minutes. Do not stop it. The repair needs free disk space
of about twice the size of the database.

Afterwards administrators get one of these notifications:

- **Database Salvaged**: C5 copied what it could read. If something is missing, the message says how
  much and from which tables.
- **Database Restored from Backup**: the message names the backup. What was written after it may be
  missing.
- **Database Repair Not Done**: nothing was changed. The message gives the reason, and C5 tries again at
  the next start.

After **Database Salvaged** and **Database Restored from Backup** you can go on working. You do not need
to restart C5 again. (With v2026.12.31 or earlier, restart C5 first.) C5 keeps the damaged file in a folder whose name begins with `.pre-restore-`, beside
your databases, and the message names it. Delete that folder only when you are sure that nothing is
missing.

**If C5 cannot open a database while it starts**, and no repair was waiting, it puts the newest good
backup in its place. It keeps the damaged file beside the database, with `.corrupt.` and a number in its
name. No notification tells you, only the lines C5 prints in its terminal window. If there is no good
backup, C5 does not start. Only a small database, under 10 MB, is replaced by a new, empty one. If the
disk has no room for the backup, C5 does not start either: it says why, changes nothing, and puts the
backup back at the first start with enough free space.

See [Common issues](/c5/troubleshooting/common-issues#c5-says-a-database-is-damaged) for what
to do next.

## Moving to a new computer

1. On the old computer, stop C5 (`growther stop`) and copy your C5 folder. On Windows, copy every
   folder `growther home show` prints.
2. On the new one, install C5 — see [Installation](/c5/getting-started/installation).
3. Stop it: `growther stop`
4. Copy your backup into place as the data folder.
5. Start it: `growther`
6. If C5 says that this computer has no license, run `growther activate`. C5 finds the identity
   of the old computer in the copied folder and asks for its license again.

Use only one of the two computers from then on: two copies cannot share one identity.

If the old computer is gone and you have only C5's backups, follow
[On another or a rebuilt computer](#on-another-or-a-rebuilt-computer).

Your projects, files, history, and settings come with you. Your **Custom Backup Location** and
**Development Folders** come along too, so check them if the new computer has other folders.

## Checking your backup works

An untested backup is a guess. Test it by restoring the copy into a spare folder and
starting C5 there. Stop your real C5 first, because both would use the same port:

```bash
growther stop
mkdir -m 700 -p ~/c5-restore-test
cp -R /path/to/your/backup/. ~/c5-restore-test/
GROWTHER_HOME=~/c5-restore-test growther
```

`GROWTHER_HOME` tells C5 to use that folder instead of your real one, so this cannot
disturb your working setup. Open the app and look for your projects and chats. If they
are there, your backup is good.

Stop it, then delete the test folder and start your real C5 again:

```bash
rm -rf ~/c5-restore-test
growther
```

> **Warning**
> Restore into a folder only you can read — that is what `mkdir -m 700` above is for —
> and put it in your home folder, not in `/tmp`. A restored copy contains your key, and
> `/tmp` is shared with every other user and program on the machine.

> **Note**
> Pointing `GROWTHER_HOME` at an empty folder does not test anything. C5 will simply set
> up a brand-new, empty install there. You have to copy the backup in first.

## If something is badly wrong

Run the checkup first:

```bash
growther doctor
```

It will tell you whether the problem is your install, your license, or your data. See
[Running doctor](/c5/cli/doctor) and
[Common issues](/c5/troubleshooting/common-issues).
