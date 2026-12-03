---
title: Turning it on and pairing a phone
description: Turn Remote Control on, accept the terms, pair a phone by QR code, set leases, and the Advanced options for your own address, certificate, or tunnel.
order: 2
---

# Turning it on and pairing a phone

Everything on this page happens in C5 on the machine, under **Settings › Remote Control**.
A device that is itself paired remotely can look at this tab but cannot change it.

You need permission to change settings. An administrator has it; other accounts have it only
if an administrator granted it under
[Access & user permissions](/c5/configuration/settings#access-user-permissions-rbac). Several
things on the tab are for an administrator at the machine only: turning Remote Control on and
accepting its terms, loosening the restrictions below, the **Default sign-in lease** and
**Idle sign-out for remote devices**, and the **Advanced** options. Anyone else finds those switches
and fields greyed out, and an **Agree** from them in the terms dialog is refused. They can
still turn Remote Control off and save the rest of the tab. Which accounts count as administrators is set out in
[Who counts as an administrator](/c5/security/permissions#who-counts-as-an-administrator).

## Step 1 — Turn Remote Control on

This step is for an administrator at the machine. For anyone else the switch is greyed out
while Remote Control is off, with _Only an administrator can turn Remote Control on._

Flip the switch labelled **Publish this machine's address**.

The first time, the switch does not move: the acceptance dialog opens instead, and Remote
Control turns on only once you have agreed. **Agree** turns it on and saves it in the same
step — there is no Save to press. **Cancel** leaves it off.

You press **Save** only when you change the other fields on the tab, or when you turn
Remote Control on again later, after the terms have already been accepted.

### The acceptance dialog

The dialog is headed **Remote Control — Terms of Service, Section 15**. It shows the Terms
version and its effective date, and the full text of Section 15, Remote Control, of the
[Growther.si Terms of Service](https://growther.si/t=remote-control). (It was Section 14
until Terms version 1.7 added a new Section 14, about the models C5 downloads, before it.) It
also links to [Cloudflare's terms](https://www.cloudflare.com/terms/) and
[Cloudflare's privacy policy](https://www.cloudflare.com/privacypolicy/), because the address
Growther.si issues is carried by Cloudflare under Cloudflare's own agreements.

To accept:

1. Scroll to the end of the text. The checkbox stays disabled until you have.
2. Tick **I have read Section 15 and I accept it, including that Cloudflare carries sessions
   through the address Growther.si issues**.
3. Press **Agree**.

Only an administrator at the machine can agree. Anyone else who presses **Agree** is told
_Forbidden: only an administrator can accept the Remote Control terms and turn it on._ and
nothing is recorded.

**Cancel** leaves the switch off. Only this dialog records an acceptance, under the account
that ticked the box: saving settings any other way cannot record one. Once accepted, the
dialog is not shown again unless C5 brings newer Terms than the ones accepted. The tab shows
a line like _Terms v1.13 accepted by Ana Ruiz on Nov 2, 2026_ — the name of whoever
accepted, your own included — with a **View** link that reopens the text. Only when that
account no longer exists on the install — deleted since — does the line fall back to the
account id.

If you want Remote Control without the issued address — on your own network only, or with a
tunnel or certificate you supply — you still accept the same Section, because it is the one
that describes all three ways in.

### If the Terms changed after you accepted them

An acceptance counts for the version accepted and any older one. When an update brings a
newer version — as the update to version 1.13 does — an install that already had Remote
Control on keeps working: nothing is torn down, no device is signed out, and the address
stays up. What changes is on the tab:

- the _accepted_ line adds _— v1.13 now needs accepting_;
- a warning reads _Remote Control is on, but Terms v1.13 have not been accepted on this
  machine._ with a **Review and accept** link that opens the dialog. Only an administrator
  at the machine can accept there; anyone else who presses **Agree** is refused, as above,
  and on a paired device the link is greyed out.

What changed for Remote Control in the latest versions is summed up in
[The words that bind](/c5/remote-control/privacy-and-cloudflare#the-words-that-bind).

The next time you press **Save** on this tab — whichever field you changed — or turn Remote
Control off and on, the acceptance dialog opens, and the save goes through only once an
administrator has agreed. Until then, a save by anyone else on this tab stops at the same
dialog; turning Remote Control off never waits for the terms. **Cancel** leaves the install
as it was. C5 also notes at each start, in its error log, that Remote Control is on without
the current Terms accepted.

An install that had Remote Control on before C5 recorded acceptances at all is treated the
same way; its tab shows no _accepted_ line until someone agrees.

**After a rollback.** If you go back to a version after v322, an acceptance of newer
Terms still counts there: Remote Control keeps running and the tab asks nothing. If you go
back to v322 or earlier (v319, for example, which carries Terms v1.6), that version wants
its own Terms exactly. Remote Control keeps running, and the tab asks you to accept the
older Terms at the next save. Agreeing there records the older version, so once you update
again, the newer version asks you to accept its Terms once more.

### What happens next

C5 confirms with a brief message — _Remote Control on. This machine will publish its
address shortly._ Behind that:

- the machine starts serving a secure (https) address on your own network;
- unless you supplied your own tunnel under Advanced, C5 asks Growther.si for an address and
  Growther.si creates a Cloudflare Tunnel for this install. **Reach this machine from anywhere**
  shows _Connected_ and the address, of the form `https://<label>.rc.growther.si`, once the
  tunnel is up;
- the first time a tunnel starts, C5 downloads Cloudflare's connector program,
  `cloudflared`, which carries the tunnel. It takes one pinned version (2025.8.1) from
  Cloudflare's releases on GitHub, through the proxy and certificate authorities set under
  **Settings › Enterprise › Network**, and checks its exact size and sha256 before running
  it. While the egress posture is **Offline**, C5 does not download it: with no program on
  the machine yet, no tunnel starts, but a tunnel whose program is already there still
  starts and connects to Cloudflare (turn Remote Control off to stop it). Your own network
  addresses still work. See
  [The connector C5 runs](/c5/remote-control/privacy-and-cloudflare#the-connector-c5-runs);
- the machine reports its name and addresses to your account, so
  [rc.growther.si](https://rc.growther.si) can list it.

Nothing needs configuring on your router.

### The other switches

| Switch                                           | What it does                                                                              | Starts |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------- | ------ |
| **Enable Remote Control for non-admin accounts** | Lets accounts that are not administrators pair devices. Off means only administrators can | Off    |
| **Read-only for remote devices**                 | Every remote device, administrators included, can look but not change anything            | Off    |
| **Read-only restriction for non-admin accounts** | Only non-administrator remote devices are read-only                                       | On     |

Until an administrator changes them, then, Remote Control is for administrators. An account
that is not an administrator cannot pair a device — the pairing code is refused with
_Remote Control is disabled for non-admin accounts._ — and once an administrator lets those
accounts in, their devices can look but not change anything until an administrator also
turns **Read-only restriction for non-admin accounts** off.

**Enable Remote Control for non-admin accounts** can be changed only while Remote Control is
on; while it is off, the switch is greyed out with _Turn Remote Control on first._ Turning it
off does more than stop new pairings: a device a non-administrator already paired is refused
from then on. It takes effect as soon as the tab is saved; nothing needs restarting. The same
switch is kept in step with **Sidebar: Remote Control Button** on the **Access** tab, whoever
turned it off, so a later save of the Access tab does not undo it. When an administrator
turns it off, **Read-only restriction for non-admin accounts** goes off with it, because
refusing those accounts outright goes further. If you let them in again later, turn the
read-only restriction back on unless their devices should be able to make changes.

**Read-only restriction for non-admin accounts** is greyed out, and shown off, while
non-admin accounts are kept out altogether, since there is nothing for it to restrict; what
it is set to shows again once an administrator lets those accounts in. While **Read-only for
remote devices** is on, it is greyed out with _Read-only is enabled for all account types._,
and, once non-admin accounts are let in, shown on.

### Who can change these switches

Only an administrator at the machine can turn Remote Control on, as in
[Step 1](/c5/remote-control/setup#step-1-turn-remote-control-on). If a save from anyone else
turns it on all the same — from a page opened before an update, say — nothing in that save
is stored: _Forbidden: only an administrator can turn on Remote Control. Turning it off is
allowed._ Anyone who may change settings, at the machine, can turn Remote Control off and
save the tab. The three switches above work one way round:

- **Tightening** — turning **Read-only for remote devices** or **Read-only restriction for
  non-admin accounts** on, or **Enable Remote Control for non-admin accounts** off — is open
  to anyone who may change settings.
- **Loosening** them again is for an administrator at the machine. For anyone else, a switch
  saved the restrictive way is greyed out, with _Only an administrator can lift a Remote
  Control restriction._ A switch on the other side stays live, so it can be tightened, and
  put back before saving. If a loosening is refused all the same, nothing in that save is
  stored: _Forbidden: only an administrator can lift these Remote Control restrictions:
  Read-only for remote devices. Turning one on is allowed._

A paired device can change none of them, and cannot turn Remote Control on or off. Every
change to these three, and every time Remote Control itself is turned on or off, is recorded
in the audit log.

The read-only switches limit what a paired phone can change — one that is lost or stolen,
say — and the install enforces them: if C5 cannot read them at the moment a paired device
tries to change something, the change is refused rather than let through. Some things are
refused to every paired device whatever these switches say; they are listed in
[What a paired device can never do](/c5/remote-control/managing-devices#what-a-paired-device-can-never-do).

## Step 2 — Pair your phone

Pairing needs Remote Control on and saved; the tab says so if it is not. The phone you pair
signs in as the account signed in here, and an account that is not an administrator gets a
code only while **Enable Remote Control for non-admin accounts** is on (see
[The other switches](/c5/remote-control/setup#the-other-switches)).

1. Set the **Default sign-in lease** — how long a newly paired device stays signed in each
   time, from one hour to seven days. Twenty-four hours unless an administrator changes it.
   It can be changed per device afterwards. Only an administrator at the machine can change
   the default; anyone else sees the slider read-only, with _Only an administrator can
   change the default sign-in lease._ Under it, **Idle sign-out for remote devices** sets
   how long a paired device may sit idle before it has to sign in again with its own key:
   30 minutes unless an administrator changes it, from 5 minutes to 24 hours, and greyed out
   for anyone else. See [Idle sign-out](/c5/remote-control/managing-devices#idle-sign-out).
2. Press **Show pairing code**. C5 shows the code once this machine's roaming address — the
   issued address, `https://<label>.rc.growther.si` — is proven to reach it, so the phone you
   pair can use it from anywhere. Until then, the square where the code goes shows the
   address and what is happening:
   - _Asking Growther for this machine's roaming address…_
   - _Connecting this machine to Cloudflare. The first time, this can take a minute or two._
     The first time, C5 downloads Cloudflare's connector.
   - _Checking the address reaches this machine…_

   No code exists while it waits — a code lasts three minutes, and a first tunnel can take
   longer — so nothing expires behind the square. If something goes wrong, the reason
   appears under it, and after ninety seconds it also says _This is taking longer than
   usual._ If the address cannot come without someone changing something, the square says
   why and the animation stops. See
   [The pairing code does not appear](/c5/remote-control/troubleshooting#the-pairing-code-does-not-appear).

3. Under the code there is one chip per address it can be paired against: the roaming address
   first, then your network addresses. A **Public address** you configured, or the name on
   your own certificate, comes before them all. Press a chip to point the code at that
   address; pressing it also copies the link, for a device that cannot scan. A chip marked
   _· getting ready_ or _· unavailable_ is the roaming address while it is not ready: it shows
   the waiting square instead of a code, and copies nothing.
4. Open the camera on your phone or tablet and scan the code. It offers to open the link.
5. Follow the pairing screen on the phone.

The code **expires in three minutes and works once**. Press **Generate new code** for a new
one while a code is showing, or **Show pairing code** once it has lapsed. The install keeps
one pairing code per person, so a new code — in this window or another — retires the last
one. In the same browser, a window whose code was replaced in another window says so.

**Pair over this Wi-Fi instead.** While the square waits, you can pair against this machine's
address on your own network instead. That is your call to make, so the screen spells out the
cost first: it works only while the phone is on the same network as the machine, the phone
warns about the certificate (see the note below), and the phone keeps that address — to use
it away from your network later, pair it again. The button appears only when the machine
has a secure address on your network; if the secure port did not open, the screen says that
instead.

Each device creates its own key during pairing. The key never leaves the device; the machine
stores only the matching public half. Treat the code like a key while it is on screen: anyone
who scans it first is the device that gets paired.

> **Note**
> If you pair against a network address rather than the issued one, your phone will warn
> that the certificate is not trusted. That is expected — this machine signed it itself.
> Accept it once per device, and only on a network you trust. Pairing against the issued
> address, or supplying your own certificate, removes the warning.

## Pairing from the sidebar — for every account

A phone signs in as the account that was signed in at the machine when its code was shown,
and it counts as an administrator's only while that account is one: make an administrator a
teammate and their phone is treated as a teammate's from that moment (see
[Devices of accounts that are not administrators](/c5/remote-control/managing-devices#devices-of-accounts-that-are-not-administrators)).
**Settings › Remote Control** is for people who can change settings, so everyone else pairs
from the sidebar: open the **⋮** menu at the bottom of the sidebar and choose
**Remote Control**. The item is there for an administrator, and for anyone an administrator
gave **Sidebar: Remote Control Button** on the **Access** tab, which stays in step with
**Enable Remote Control for non-admin accounts**; it is greyed out while Remote Control is
off.

The **Remote Control** window has three parts:

- **Pair a phone or tablet** — the same **Show pairing code** steps as Step 2 above, with
  the same waiting square, address chips, and **Pair over this Wi-Fi instead**. The device you
  pair signs in as you, so sign in at the machine as the person whose phone it is.
  - An administrator gets a **Sign-in lease for this device** slider. It starts at the
    **Default sign-in lease**; move it and the device you pair now gets that lease of its own.
    Leave it alone and the device follows the default. The lease goes with the code when the
    code is made, so if you move the slider while a code is showing, the window says the code
    still carries the old lease; press **Generate new code** to use the new one.
  - Anyone else is told the lease instead — for example _Devices you pair stay signed in for
    24 hours at a time, as your administrator set._
- **Your paired devices** — the devices paired to your account, each with **Revoke** on the
  right. An administrator also gets the pencil to change a device's lease.
- **Open the portal** — the same link to [rc.growther.si](https://rc.growther.si) the menu
  item used to open.

An account that is not an administrator can pair only while **Enable Remote Control for
non-admin accounts** is on, which it is not until an administrator turns it on; otherwise
the window says _Remote Control is disabled for non-admin accounts._ A paired device cannot
pair another: on a phone, the window says to open it on the machine instead.

## Finding the machine later

Once paired, the phone connects straight to the machine at the address it was paired
against — and a pairing belongs to that address: the phone's key is stored for it alone. A
phone paired with the roaming address reaches the machine from anywhere. A phone paired with
a network address works only on that network; if the machine's network address changes — a
different Wi-Fi network, a new address from your router — or you want to use the phone
elsewhere, pair it again (preferably with the roaming address), then **Revoke** the old entry
under **Paired devices**.

To find an install from a browser, sign in at [rc.growther.si](https://rc.growther.si) with
your licence email. It lists your installs and their current addresses and hands you off to
the right one with a link. **Open the portal** on the tab takes you there.

A portal sign-in lasts seven days. **Sign out everywhere** on the portal ends portal
sign-ins only; it does not touch paired devices.

## Advanced — your own address, certificate, or tunnel

Fold open **Advanced — your own address, your own certificate** when the turnkey path does
not suit you. Each option is independent. These fields are for an administrator at the
machine: anyone else sees them read-only, with _Only an administrator can change Remote
Control's address, certificate or tunnel._, and their save leaves them as they are.

> **Note**
> While Remote Control is on, a Public address you set here, and the names on a certificate
> you supply, accept paired devices only — exactly like the issued address. A password, PIN,
> passkey, or directory sign-in typed at one of those names is refused. Sign in that way at
> the machine itself, or at its plain network address.

**Public address (optional).** An address of your own, origin only — `https://box.example.com`,
no path. C5 offers it first, ahead of the addresses it detected on the machine. Use it when
you already have a tunnel or a name that reaches this machine.

**Run your own tunnel instead.** Create a tunnel in Cloudflare Zero Trust on your own
account and, in the same dashboard, give it a public hostname in a zone you own — that
record is what makes the name reach the tunnel, and only you can create it. Copy the tunnel's
token, paste it here, enter that hostname as the **Public address** above, and Save. C5 runs
the connector and sends the tunnel's traffic to this machine. While a token you pasted is
saved, Growther.si issues nothing for this install and holds no credential for your tunnel. The
token is stored on this machine and never shown again; leave the field blank later to keep
the one already saved. Your tunnel provider is in the path in the same way Cloudflare is for
an issued address, under your agreement with them rather than Growther.si's.

Turning Remote Control off **keeps** the pasted token. Everything else is torn down as usual —
the connector stops and its credential files are removed, every device is signed out, and your
addresses are withdrawn (see
[What turning off does](/c5/remote-control/managing-devices#what-turning-off-does)) — but the
token stays saved on this machine, and Growther.si is not asked to release anything, because it
holds nothing for your tunnel. Only an address Growther.si issued is given back when you turn off.
When you turn it back on, C5 runs your tunnel again from the saved token, with no request to
Growther.si; there is nothing to paste again.

Your tunnel answers for the host of the **Public address** you set above. If you set none, it
answers for the hostname you gave the tunnel in your Cloudflare dashboard, which is then the
only place that knows the name. It never answers for a `<label>.rc.growther.si` address — that
name points at a tunnel on Growther.si's account, not yours.

**Your own certificate (optional).** Give the paths to a certificate chain and its private
key — `/etc/letsencrypt/live/box.example.com/fullchain.pem` and
`/etc/letsencrypt/live/box.example.com/privkey.pem`, for example — and the machine serves
them itself: a trusted address with no certificate warning and no reverse proxy. C5 reads the
files rather than a pasted copy, so your renewal tool can rewrite them on its own schedule. A
pair that does not match, or is past its validity date, is refused and the self-signed
certificate is used instead. The tab shows the name this machine would use if you want to
get a certificate for that.

A name is not a route. A record pointing at a private address only resolves on your own
network, and one pointing at your home connection still needs the port opened on your router.
If you want it to work while you are out, a tunnel is less work than either.

## Over SSH, with no address at all

If you already reach the machine over SSH, you need none of the above:

```bash
growther connect user@host
```

This forwards a local port over your SSH connection and opens C5 in your browser at
`http://localhost:4399`. Nothing is published, no certificate is involved, and no pairing is
needed — you sign in as you would at the machine, over a channel your SSH already secures.

`growther connect` checks that the two ends are different machines and refuses if they are
not. Use `--local-port N` to pick another local port; `--remote-port N` if the far C5 is not
on 4299.

## Where to go next

- [Managing devices](/c5/remote-control/managing-devices) — revoking, leases, turning off.
- [Privacy and Cloudflare](/c5/remote-control/privacy-and-cloudflare) — what the issued
  address means for your data.
- [Voice from a paired phone](/c5/using-c5/voice#voice-from-a-paired-phone) — off until
  you turn it on at the machine, and where the audio goes when you do.
