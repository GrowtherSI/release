---
title: Managing devices
description: The paired-devices list, revoking, changing a lease, idle sign-out, what an administrator at the machine can see, devices of accounts that are not administrators, Disconnect everything, and what turning off does.
order: 3
---

# Managing devices

This page is for anyone who has paired a phone or tablet, and for the administrators who
look after an install's devices. Every control on it lives in C5 on the machine, under
**Settings › Remote Control**, or in the sidebar's **Remote Control** window.
A paired device can see the list but cannot change it — not even when it is signed in as an
administrator. The one thing a paired device may do for itself is sign out.

## The paired-devices list

**Paired devices** lists the devices that have been paired and not yet revoked — your own,
or, for an administrator at the machine, everyone's in their workspace (below). For each one:

- its name, as given when it was paired;
- **Lease** — how long each sign-in from it lasts, and how much of the current one is left.
  _(default)_ means it follows the **Default sign-in lease** on the tab;
- **Last seen** — when it last reached the machine, accurate to a few minutes, or
  **Not seen yet** for a device that has not connected since it was paired;
- a pencil to change the lease, and **Revoke**.

An administrator at the machine sees the devices of **everyone** in their
[workspace](/c5/configuration/workspaces), and can revoke any of them or change its lease. A
device that belongs to someone else shows that person's account picture beside its name;
hover over it, or tap it, for their name. Everyone else sees their own.

You can also see and revoke your own devices from the **⋮** menu at the bottom of the
sidebar: **Remote Control** opens a window listing the devices paired to your account, each
with **Revoke**. The item is there for an administrator, and for anyone an administrator gave
**Sidebar: Remote Control Button** on the **Access** tab. See
[Pairing from the sidebar](/c5/remote-control/setup#pairing-from-the-sidebar-for-every-account).

## Revoke

Press **Revoke** next to a device and it is cut off at once. Its live connection to the
machine is closed, and the phone is signed out on the spot and shown that it is no longer
paired — in place of the app, so nothing it had on screen stays usable. A phone that is
offline at that moment is refused the next time it reaches the machine. Revocation does not
wait for the lease to run out.

A revoked device cannot get back in with the key it holds. To use it again, pair it again
from the machine.

Revoke a device the moment it is lost, stolen, or no longer yours to trust. A paired phone
holds its own key, and also whatever drafts and unsent messages were on screen.

If the tab shows a notice that a revoked device could not be recorded yet, leave C5 running
until it clears.

## Change or extend a lease

A **lease** is how long one sign-in from a paired device lasts — between one hour and seven
days. The pairing itself does not expire; only the sign-in does. A device that sits unused can
also be signed out before its lease ends; see [Idle sign-out](#idle-sign-out).

- The **Default sign-in lease** on the tab applies to devices that have not been given their
  own. Twenty-four hours unless an administrator at the machine changes it; anyone else sees
  it greyed out, with _Only an administrator can change the default sign-in lease._
- An administrator pairing from the sidebar's **Remote Control** window can give the new
  device its own lease before showing the code, with **Sign-in lease for this device**.
- The pencil next to a device sets a lease for that device alone. Shortening takes effect on
  the current sign-in immediately; you cannot shorten it below the time already used.
- When a device's sign-in has run out, the list says **Expired** and the pencil offers to
  **Extend** it, which starts a fresh lease window from now.

A lease's length is set only from the machine, and only someone at the machine can extend a
lease that has run out. What the phone sees when its lease runs out is
covered in [Troubleshooting](/c5/remote-control/troubleshooting).

## Idle sign-out

A paired device that makes no request to the machine for **30 minutes** is signed out,
whatever its lease says. The machine stops accepting that sign-in: nothing sent with it is
answered, and the live updates it was receiving stop within a minute.

You will rarely notice. The next time you use C5 on the phone, it signs itself in again with
the key it holds and carries on — there is no code to scan and nothing to type. That new
sign-in runs for the device's lease from the moment it starts. A copy of the sign-in taken
off the phone, without that key, cannot do the same, so it is useless once the device has
been idle. After C5 restarts, every paired device signs itself in again this way, once.

Signing in again works only while the device's lease has not run out. Once it has, the phone
stays out until someone at the machine extends the lease, as above.

To change the length, use **Idle sign-out for remote devices**, under the **Default sign-in
lease** on the tab: from 5 minutes to 24 hours. Only an administrator at the machine can
change it; anyone else sees it greyed out, and a paired device cannot change it at all. It
applies to paired devices only: sign-ins at the machine itself are never signed out this
way.

"No request" means nothing reached the machine from the device. A C5 page left open in the
foreground keeps checking in, so it stays signed in; lock the phone or close the page when
you put it down.

## Devices of accounts that are not administrators

Until an administrator at the machine decides otherwise, Remote Control is for
administrators:

- **Non-admin accounts**, under **Turn Remote Control on**, starts off. An account that is not an
  administrator cannot pair a device — the pairing window says _Remote Control is disabled
  for non-admin accounts._ — and a device such an account paired earlier is refused.
- **Read-only restriction for non-admin accounts** starts on. Once an administrator lets
  those accounts in, their devices can look but not change anything, until an administrator
  turns this off too.

Only an administrator at the machine can change these. See
[Who can change these switches](/c5/remote-control/setup#who-can-change-these-switches).
If C5 cannot read these switches at the moment a paired device tries to change something,
the change is refused with _This install could not read its Remote Control restrictions,
so the change was not made. Try again in a moment._ Looking, staying signed in, and signing
out still work.

A device counts as an administrator's only while its account does. Make an administrator a
teammate and their paired phones are treated as a teammate's from that moment — refused, or
read-only, as these switches say — not from the next restart. An administrator account with
no sign-in credential is treated the same way; see
[Who counts as an administrator](/c5/security/permissions#who-counts-as-an-administrator).

## Disconnect everything

**Disconnect everything**, in the paired-devices area, is the one button that does it all.
It asks you to confirm:

> Signs out every paired device, deletes this machine's address and tunnel, ends
> rc.growther.si sign-ins for your account, and turns Remote Control off.

Press **Disconnect** and, in this order, C5 turns the switch off, revokes every pairing —
each phone is signed out immediately and shown that it is no longer paired, before the
address it was reached through goes away — stops serving the secure address, releases the
tunnel and the issued address on Growther.si's side, removes the tunnel connector's credential
files from this machine, withdraws your addresses and machine name from your account, and
then asks the licensing service to end your portal sign-ins. The tab then shows the switch
off and an empty device list.

Ending the portal sign-ins needs the licensing service. If it cannot be reached at that
moment, everything on this machine is still torn down and the tab says the portal sign-ins
could not be confirmed; use **Sign out everywhere** on the portal to end them.

Use it when you are not sure which device to distrust, when a machine changes hands, or
when you simply want a clean slate. An administrator can press it at the machine. It is
not offered on a paired device.

## What turning off does

An administrator can turn Remote Control off at the machine. Before saving,
C5 asks you to confirm:

> Turning Remote Control off signs out every paired device, gives back any address Growther.si
> issued and deletes its tunnel, removes your addresses and machine name from your account,
> and deletes the connector's credential files here. A tunnel token you pasted yourself is
> kept, and your tunnel runs again when you turn back on. Devices must be paired again if
> you turn it back on; you are normally issued the same address again.

**Cancel** keeps it on; **Turn off** proceeds. In this order, C5 then turns the switch off,
revokes every pairing — each phone is signed out immediately and shown that it is no longer
paired — stops serving the secure address, releases the issued address and its tunnel on
Growther.si's side (when you had one), removes the tunnel connector's credential files from
this machine, and withdraws your addresses and machine name from your account.

A tunnel token you pasted under Advanced is **not** cleared. The connector stops and its
credential files go, but the token stays saved for the next time, and Growther.si — which holds
nothing for your tunnel — is not asked to release anything. Only an address Growther.si issued is
given back.

The one thing the switch does not do on its own is end your sign-in at
[rc.growther.si](https://rc.growther.si). That portal sign-in lasts seven days regardless of
the switch; **Disconnect everything** ends it, and so does **Sign out everywhere** on the
portal.

The switch flips even if one of the cleanup steps cannot complete at that moment — if the
licensing service cannot be reached, for example, the tunnel is still stopped and its
credential removed here, and the address is removed on Growther.si's side by its own
housekeeping. The addresses are withdrawn from your account immediately rather than at the
next scheduled check-in.

The same teardown happens on its own when:

- your licence is revoked, cancelled, paused, or shut off for non-payment after the grace
  period;
- the deployment record is deleted from your account;
- your organisation switches Remote Control off through its policy;
- you run `growther uninstall`;
- the install has not checked in with the licensing service for thirty days.

**When your organisation has switched it off**, nobody can turn Remote Control on or pair a device.
After they lift it, it stays off until an administrator turns it on again, and you pair your devices
again. See [Keep Remote Control off](/c5/configuration/enterprise-policy#keep-remote-control-off).

## Turning it back on, and re-pairing

Only an administrator at the machine can turn Remote Control back on. An administrator account without a sign-in credential cannot turn it on either; see
[Who counts as an administrator](/c5/security/permissions#who-counts-as-an-administrator). Turn the
switch on again and press **Save**. The acceptance dialog is not shown again unless C5 now
brings newer terms than the ones accepted; if it is, agreeing — which is also for an
administrator only — turns Remote Control on without a Save. Growther.si normally issues the
same address as before, with a fresh tunnel behind it. If you were running your own tunnel,
the token you pasted is still saved: C5 runs your tunnel again and asks Growther.si for
nothing. Your tunnel answers for the host of your **Public address**, or for the hostname
you gave it in your own dashboard when none is set.

Every device has to be paired again, because turning off revoked every pairing. There is no
way to keep pairings across an off-and-on, by design: "off" has to mean off.

## From the command line

On a machine with no browser, two read-only commands answer the usual questions:

```bash
growther remote status
growther remote devices
```

The first says whether Remote Control is on, the name this machine publishes, and how many
devices are paired. The second lists the devices with when each was added and last seen.
Neither can turn Remote Control on or off or revoke a device — those need the running
server to take effect immediately, which is why they are only in **Settings › Remote
Control**.

## What a paired device can never do

Whatever account it is signed in as, a paired device cannot:

- pair another device;
- revoke a device other than itself;
- set any lease's length, extend a lease that has run out, or change the idle sign-out;
- accept the Remote Control terms;
- change any Remote Control, voice, or security setting (see
  [Settings only an administrator can change](/c5/security/permissions#settings-only-an-administrator-can-change));
- change which folders agents use on **Settings › Locations**: the **Agent Working Folder**, the
  **Development Folder** list and the **QMD Data Folders** list; change the **Images and scans**
  switches or press **Sync Now** there; or give a task a Code Directory outside the Development
  Folders and the Agent Working Folder;
- change where backups go, how often they are made or how long they are kept, turn the encryption
  of the repository on or off, or move C5's data;
- connect or change the GitHub account, or push a backup to GitHub;
- change the address that alerts are mailed to;
- change what teammates may see and do on **Settings › Access**, or anything on **Settings ›
  Enterprise**;
- raise an agent above Level 3 when a step was blocked;
- retry, stop or delete jobs in **Monitor › Queueing**;
- change the address, start options or **Auto-Start** of a local model server, or the host and port
  of a gateway;
- store a secret or move API keys between keystores;
- change where C5's traffic goes: the egress posture (online or offline), the proxy and its
  bypass list, the CA bundle, or the platform certificate pin;
- change how an account signs in (the sign-in provider settings, including which directory
  group becomes an administrator), or administer accounts;
- release the address or the tunnel.

These are refused by the install, not merely hidden in its screens.

**Restart and Quit** work from a paired device only while **Remote Control: Restart, Quit** is given
on the **Access** tab. That holds for administrators too; at the machine itself administrators
always have both. Anyone else also needs **Sidebar: Restart, Quit, Start C5**.

## Where to go next

- [Troubleshooting](/c5/remote-control/troubleshooting) — expired leases, unreachable
  addresses, certificate warnings.
- [Access & user permissions](/c5/configuration/settings#access-user-permissions-rbac) —
  what teammates may see and do.
