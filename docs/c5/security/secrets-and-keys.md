---
title: Secrets and keys
description: Move API keys out of the config file into your keystore or vault, store one secret and get its reference, and escrow the device key so a rebuilt machine can be recovered.
order: 9
---

# Secrets and keys

C5 holds two kinds of secret. Understanding the difference is most of what you need. This
page is for whoever looks after the machine C5 runs on — on a managed fleet, the IT
administrator.

**Your API keys and tokens** let C5 talk to model providers, GitHub, Slack and the rest.
By default they sit in `config/c5.yaml`, readable by anyone who can read your files.

**The device key** is different. It is 32 random bytes that encrypt your four databases,
sign your session tokens, and back the break-glass recovery path. Lose it and the
databases are unreadable, even by you. Nothing can rebuild it.

## Move your API keys into a keystore

C5 can keep each key in your operating system's own keystore, or in your organisation's
vault, and leave only a reference behind in the config file.

Open **Settings › Enterprise › Secrets custody**, or run:

```bash
growther secrets status
growther secrets migrate --to keychain     # macOS
growther secrets migrate --to dpapi        # Windows
growther secrets migrate --to secret-service   # Linux
```

Vault backends work the same way:

```bash
growther secrets migrate --to keyvault     # Azure Key Vault
growther secrets migrate --to aws-sm       # AWS Secrets Manager
growther secrets migrate --to vault        # HashiCorp Vault
```

Afterwards `c5.yaml` holds a reference rather than a value:

```yaml
OPENAI_API_KEY: "ref:keychain:c5/OPENAI_API_KEY"
```

Each key is written to the keystore, read back, and only then replaced in the file. If the
read-back does not return exactly what was written, that key stays in the file and is listed as
skipped. `growther secrets revert` brings the plaintext values back and removes the entries that
`migrate` made. A secret you stored under [Store a secret](#store-one-secret) stays in the
keystore, because other forms may use it.

In Settings, an administrator at the machine does the same. Under **Store secrets in**, choose **OS
keystore** or **Vault**, click **Migrate secrets to keystore** (or **to vault**), and confirm with
**Migrate**. To go back, choose **File**, click **Revert secrets to c5.yaml** and confirm with
**Revert**. When it has finished, C5 says how many were moved, for example _Secrets: 3 moved, 2
skipped._, and lists the reason for each one it skipped.

**The SCIM token moves too.** When you generate a SCIM token on a machine with no keystore,
C5 keeps it in `c5.yaml` in plain text (the **Provisioning** panel says where it went).
`growther secrets migrate` moves it into the keystore like any other secret, and `revert`
brings it back. Sign-in *settings* are not secrets, so they stay in the file: name one with
`--keys` (an issuer, an administrator role) and it is skipped with *an identity setting, not
a secret: an administrator sets it in Settings › Enterprise › Identity*.

On a locked-down Windows fleet there is a second route to the keystore. See
[Locked-down Windows fleets](#locked-down-windows-fleets).

## Store one secret

Several forms ask for a **reference** to a secret instead of the secret: the sign-in provider's
client secret, the directory password, the audit shipping token, the key of a cloud backup
destination. This is how to make one.

You must be an administrator, at the machine that runs C5.

1. Open **Settings › Enterprise › Secrets custody** and find **Store a secret**.
2. Enter a **Name** for it. It starts with a letter and may hold letters, digits, dots, dashes
   and underscores, 64 at most.
3. Enter the **Secret**, up to 2,048 characters on one line, and click **Store secret**. If the
   name is taken, C5 asks before it replaces the old secret.
4. Copy the **Reference** C5 shows, for example `ref:keychain:c5/stored/NAME` on macOS or
   `ref:dpapi:c5/stored/NAME` on Windows.
5. Paste the reference into the form that needs it.

The secret goes into this machine's own keystore and nowhere else, and C5 does not show it again.
To change it later, store the new one under the same name: whatever uses the reference follows.

**A key or certificate of several lines**, such as the SAML service-provider key, cannot be stored
this way. Keep it in a file only C5's account can read, and use `ref:file:/full/path`.

**With no keystore on the machine**, C5 stores nothing and says so. Use `ref:env:NAME` or
`ref:file:/full/path` instead, as in
[Pointing at a secret you already manage](#pointing-at-a-secret-you-already-manage).

If a form answers that a field _must be a reference_, _never the secret itself_, you pasted the
secret. Store it as above and paste the reference.

## Locked-down Windows fleets

Many managed Windows images run PowerShell in **Constrained Language Mode**, a lockdown that
AppLocker or WDAC switches on to stop scripts reaching most of the .NET framework. It restricts
the scripting engine, not the machine.

It matters here because C5's first route to the Windows keystore goes through PowerShell. Under
Constrained Language Mode that route is closed: the encryption class is unreachable, `Add-Type`
is unavailable, and running PowerShell with a different execution policy does not lift it. The
fleets that most want their keys in a keystore were therefore exactly the ones that had to
leave them in a file.

C5 has a second route: a small signed helper program that sits beside the C5 program and calls
the Windows encryption interface directly. A signed program is not a script, so the lockdown
does not touch it. The secret is handed to it on standard input, never on a command line, for
the same reason as everywhere else in C5 — Windows process auditing records command lines and
sends them to your SIEM.

There is nothing to choose and nothing to configure. C5 tries PowerShell first, because it is
on every Windows machine and needs nothing shipped alongside. If that route is blocked, C5 uses
the helper, and proves it works with a real encrypt-and-decrypt round trip before trusting it
with anything. The helper ships inside the Windows download and the MSI, beside the C5 program,
so there is nothing to install separately.

**Items stored either way are interchangeable.** Both routes write the same protected file, in
the same place, with the same scope. A key stored before your fleet was locked down is readable
afterwards, and a key stored through the helper is readable if the lockdown is later lifted.
Nothing needs migrating in either direction.

**Check rather than assume.** Open **Settings › Enterprise › Secrets custody**, or run
`growther secrets status`. It names which route is doing the work and why the other one is not.
If it says nothing on this machine can reach the keystore, your keys are still in the
configuration file — set up escrow (below), and `growther doctor` will keep reminding you.

## Escrow the device key

Escrow wraps the device key set, sealed to a public key **you** hold, into a file that is
safe to keep with your backups. Growther never has your private half and never sees the
key.

```bash
growther key escrow keygen --out ./c5-escrow      # once, on an admin workstation
growther key escrow enable ./c5-escrow/escrow-kek.pub
growther key status
```

The wrapped file lands at `config/key-escrow.blob`. It is not a secret: without your
private key it is meaningless, so it belongs in your normal backup rotation.

Keep the private key where your organisation keeps root secrets. It is the only way back
in after a machine is wiped.

Three things to know for the life of that key:

```bash
growther key escrow rotate <next-kek.pub>   # re-seal under a new key; the old one still
                                            # opens the blob for one window, so a fleet can
                                            # roll over without a flag day
growther key escrow reseal                  # re-seal under the pinned key — do this after a
                                            # device-key change, and to close a rotation window
growther key escrow disable                 # remove the blob entirely
```

`escrow disable` is **refused while the device key is in a keystore**, because that
combination is the one with no way back: the blob is the only copy that survives a destroyed
keystore entry.

## Pointing at a secret you already manage

If your organisation already delivers secrets to the machine — a Kubernetes projected volume,
a systemd credential, a CI runner's environment — you do not have to copy them into C5. Write
a reference instead of a value, anywhere a key is accepted:

| Form | Reads from | Use it when |
| --- | --- | --- |
| `ref:env:NAME` | The launcher environment | A supervisor or container runtime injects the value |
| `ref:file:/absolute/path` | A file, read at use time | A headless host with secrets mounted on disk |

The file must be **owner-only** on macOS and Linux — mode `0600` or narrower, or C5 refuses
to read it. On Kubernetes set `defaultMode: 0400` on the projected volume, which a default
mount does not do. Windows uses the ACL and is not mode-checked.

Both are read when the secret is needed, not cached at boot, so rotating the underlying value
takes effect without restarting C5. `ref:env:` reads the environment C5 was **launched** with
— not `c5.yaml` — so a value in the config file cannot impersonate one your supervisor set.

## Then, if you want, wrap the device key itself

With escrow verified, C5 can move the device key out of its file and into the keystore:

```bash
growther key wrap
```

The key is written to the keystore, read back, and only then is the plaintext file
overwritten and deleted. `growther key unwrap` reverses it.

C5 refuses to wrap the key while escrow is missing or out of date. That refusal is
deliberate. On Entra-joined Windows machines the keystore blob is tied to the user's
password key: a forced password reset, an Intune "remove user", or a rebuilt profile
destroys it. Escrow is what makes that recoverable rather than fatal.

**Wrapping makes the OS keystore a boot dependency.** Once the device key lives in the
keystore, C5 cannot open its databases without it — so if the keystore is unavailable or the
entry is gone, C5 refuses to start rather than starting into an unreadable state. It exits
with its own code and says which of the two it is. Recover with:

```bash
growther key recover --escrow key-escrow.blob --private-key <kek.pem>
```

That is what the escrow is for, and why C5 will not let you wrap without one.

## Recover a rebuilt machine

You need the escrow file, its private key, and a set of C5's backup files.

1. Install C5 on the new machine, then stop it: `growther stop`
2. Put the device key and the databases back with one command:

   ```bash
   growther restore --from ./2026-12-26 \
     --escrow ./key-escrow.blob --private-key ./c5-escrow/escrow-kek.key
   ```

   `--from` takes the folder of a date that C5 copied to a network folder, Azure Blob or S3, a
   backup folder, or one backup file. If the private key is in Azure Key Vault, use
   `--keyvault <vault>/<key>` instead of `--private-key`. If C5 has already started on this machine,
   it made a key of its own: add `--force` to replace it.
3. Start C5 and check that your work is there: `growther`

[Restore one of C5's own backups](/c5/security/backups#restore-one-of-c5s-own-backups) explains
each step, how to choose a date and what is kept. If you need only the key and not the databases,
use `growther key recover` with the same `--escrow` and `--private-key`.

**When the computer already has other keys**, `growther key recover` refuses and names what differs.
`--force` replaces them. C5 first copies the old ones to a folder in its secrets folder, whose name
starts with `.pre-restore-` and ends with `-keys`. If it cannot copy them, it changes nothing. Stop C5
before you do this.

- Keep that folder as safe as the keys themselves: databases and backups from before open only with
  what is in it.
- A key in your system's keystore stays there, and the command names the entry. Do not remove it while
  you may still need the databases or backups from before.
- `growther key recover` does not touch the databases. To move them to the escrowed keys as well, use
  `growther restore` with `--escrow` and `--force`.
- If C5 cannot open a database afterwards, stop it and do what the command printed: copy the listed
  files back and remove the listed ones.
- If the command stops half-way, give it again. It finishes, and names the folder with the old keys.
- A damaged key file is replaced and kept in the same way, without `--force`.

Generate the escrow pair off the C5 machine: the private key must never sit beside the blob it
opens.

## What `growther doctor` tells you

```bash
growther doctor
```

- **Key custody**: file, keystore, or keystore with escrow.
- **Escrow**: disabled, enabled with its key id, or **stale** when the blob no longer
  matches the current device key. Stale escrow under keystore custody is a failure, not a
  warning: fix it before the machine is rebuilt.
- **Plaintext secrets**: how many API keys are still values rather than references.

## What never happens

- A secret is never passed on a command line. Command lines are recorded by Windows
  process auditing and macOS logging; C5 passes every secret on standard input instead.
- A secret never travels in a policy. Your organisation's policy can say *which* keystore
  to use; it can never carry a key.
- The device key is never written to a network folder, a roaming profile, or a synced
  folder. C5 sends it off the machine only inside an escrow blob sealed to your key.
