---
title: Local encryption
description: How your data is protected on your own computer, how to turn encryption on or off, and what to do with unencrypted copies.
order: 1
---

# Local encryption

C5 encrypts the databases it stores your work in. This page explains what that protects
you from — and, just as importantly, what it does not. It applies to everyone who runs C5.

## What encrypted means here

Your data lives in a folder on your computer — by default `~/.growther`. The database files
there are scrambled. Opening one without the key shows nothing useful.

This covers:

- Chats and their whole history
- Tasks, plans, and results
- Files your agents made
- Integration settings
- Your context and settings

**Some API keys are also kept outside the databases.** Keys in `config/c5.yaml` — any you put
there yourself, and the keys for local model servers and OpenRouter, which C5 copies there —
are plain values in a file only your user account can read but which is not encrypted. To get
them out of that file, move them into your operating system's keystore or your organisation's
vault: see [Secrets and keys](/c5/security/secrets-and-keys).

**So is the text of documents you list for memory search.** When you list
[QMD Data Folders](/c5/tools/memory-search#your-own-folders-qmd-data-folders), C5 keeps the text
of the PDF, Word, Excel and PowerPoint files, images and scans in them as plain text in the same C5
folder. On macOS and Linux only your user account can read it, but it is not encrypted. See
[Text copies of your documents](/c5/configuration/data-location#text-copies-of-your-documents).
Memory search's own index, in the `qmd/` folder, holds the text of everything it has read and is
not encrypted either. Nor are the copies of it that C5 keeps in the same folder: one made each day,
and a damaged index put aside after a repair.

### Checking it is on

New installs are encrypted from the start. The database that holds your tasks, projects, notes,
documents and deliverables has a switch of its own, so it can be off: on an older install, or
because someone turned it off.

Open **Settings › Storage** and look at **Encrypt Repository Database**. The card reads the file
itself and says what it is now:

- **Encrypted:** the data is protected with AES-256.
- **Plaintext:** the data is stored as a standard database, and anybody who has the file can
  read it.

If the card says C5 is converting the file or could not read it, open the page again in a moment.

### Turn it on or off

Only an administrator at the machine that runs C5 can change it, because this database holds
everyone's data. Every change is recorded in the [audit trail](/c5/security/audit-trail).

1. In **Settings › Storage**, flip **Encrypt Repository Database**, then click **Save**.
2. Read the window that opens. To turn encryption off, also tick the box that says you
   understand your work will be stored unencrypted.
3. Click **Save and Proceed**. Do not close C5 or shut the computer down until it has finished.
   A large database takes longer.
4. Click **Done**.

**After you turn it on**, no readable copy is kept. C5 checks the encrypted database, then
overwrites and deletes the unencrypted one. If it cannot, the window names the file that is left.
That file holds all your data in readable form: delete it once C5 works as before.

**After you turn it off**, C5 keeps the encrypted copy beside the database, named
`repository.db.encrypted.bak.` followed by the time. You may delete it when you no longer need
it.

**If the power fails or C5 is stopped meanwhile**, nothing is lost. The next start uses either
the database as it was, and you start the change again, or the finished new one. A file ending in
`.shredding` is a readable copy C5 was in the middle of deleting; the next start finishes that.

If the change stops with _Repository encryption failed_ or a notification names a copy of your
data, see [Common issues](/c5/troubleshooting/common-issues#encryption-stopped-or-c5-names-a-copy-of-your-data).

### Unencrypted backups

Backups made before you turned encryption on are still readable by anybody who has the file. When
there are any, **Settings › Storage** says how many and how large they are, to an administrator at
the machine.

1. Wait until C5 has made a backup of the encrypted database. It does so every night, and the
   button stays off until then.
2. Click **Remove unencrypted backups…**, then **Delete unencrypted backups**.

C5 first opens the newer encrypted backup and checks it. If it does not open, nothing is deleted.
You can go on using C5 meanwhile. The days those backups covered cannot be restored afterwards.
This covers the backup folders you used before as well. C5 deletes only its own backups that lie in
those folders. It leaves alone what is behind a link, and a database of another program that has
the name of a backup.

The button also stays off while a
[legal hold](/c5/security/audit-shipping#retention-and-legal-hold) is on, and while one of the
files may hold more than C5 shows now. In that case a notification names the file and says what
to do.

## Where the key lives

This is the most important thing on the page, so it comes first.

Your key is a file on your computer:

```text
~/.growther/config/device-master-key
```

It sits **inside the same folder as your data**. Only your user account can read it, but
it is not locked in a keychain and it is not protected by a password you type. (An
administrator can move it into the operating system's keystore — see
[Secrets and keys](/c5/security/secrets-and-keys#then-if-you-want-wrap-the-device-key-itself).
Until someone does, everything below applies as written.)

If somebody else may have seen the key, you can replace it: see
[Replace the device key](/c5/security/secrets-and-keys#replace-the-device-key).

That one fact decides everything below. **Whoever has the folder has the key.**

## What it protects against

- **Another account on the same computer.** Other users cannot read the key file, so they
  cannot open your data.
- **Moving the databases somewhere else.** The data files on their own are unreadable.
  Copying just the database out of your folder gets an attacker nothing.
- **Deleting your data for good.** Destroy the key and the data is gone, even if a copy
  of the database survives somewhere.

## What it does not protect against

Be clear about the limits. These are the ones people get wrong:

- **A lost or stolen laptop.** The key is on the same drive as the data. Someone with
  the drive has both. If you want protection here, turn on full-disk encryption —
  FileVault on macOS, BitLocker on Windows, LUKS on Linux. That is the tool for this job,
  and C5's own encryption is not a substitute for it.
- **A copy of your data folder.** A backup that includes `config/` includes the key.
  Treat any such copy as if it were unencrypted.
- **Anything running as you.** Any program logged in as your user can read the key file,
  the same as it could read your documents.
- **Data you send out.** Anything an agent sends to a model provider or an integration
  goes to that service under their terms, not yours.

Encryption here protects data sitting still, from other accounts and other machines. It
is not a safe you can lock and walk away from.

> **Danger**
> Do not put a copy of `~/.growther` in cloud storage or on a shared drive and assume it
> is protected because C5 encrypts its databases. The key is in that copy. Either keep
> the backup somewhere you would be willing to keep unencrypted files, or store
> `config/device-master-key` separately from the rest.

> **Warning**
> Lose the key and your data cannot be recovered. Not by you, not by Growther.si. There
> is no master key and no back door. See
> [Backups and recovery](/c5/security/backups).

## Getting your data out

Encryption is not a lock-in. There is no single export button, but everything can be taken out
while C5 runs:

- **Files**: download them from the Library.
- **The audit trail**: an administrator exports it from **Ops › Audit**. See
  [Audit trail](/c5/security/audit-trail).
- **Your whole work as a standard database**: turn **Encrypt Repository Database** off, as
  above. `repository.db` in the data folder can then be opened by any program that reads SQLite.

What you take out is plain and readable, so put it somewhere sensible. An unencrypted copy in
your Downloads folder undoes the protection.

## Where your data lives

By default in `~/.growther`. On newer Windows installs the databases and the key are in a second
folder, under `%LOCALAPPDATA%\Growther\C5`. `growther home show` prints every folder your install
uses: back them all up and you have backed up everything. See
[Where your data lives](/c5/configuration/data-location).

## Where to go next

- [Backups and recovery](/c5/security/backups) — do not skip this one.
- [Privacy](/c5/mothership/privacy) — what leaves your machine, if anything.
- [Remote Control](/c5/remote-control/overview) — reaching C5 from a phone, and who can see what on each path.
