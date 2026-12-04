---
title: What Remote Control is
description: Reach your own C5 from a phone, tablet, or another computer. The three ways in, who can use them, and who can see what on each.
order: 1
---

# What Remote Control is

Remote Control lets you use your own C5 from a phone, a tablet, or another computer. It is
**off until an administrator turns it on**, and it is turned on, changed, and turned off only
in C5 on the machine itself — never from a device that reaches it remotely.

This page says what it is, who can use it, and what each party in the path can see. The
other pages in this section cover
[turning it on and pairing a phone](/c5/remote-control/setup),
[managing paired devices](/c5/remote-control/managing-devices),
[privacy and Cloudflare's role](/c5/remote-control/privacy-and-cloudflare), and
[troubleshooting](/c5/remote-control/troubleshooting).

## Three ways to reach your install

| Way in                                                           | How your device gets there                                            | Who is in the path                    |
| ---------------------------------------------------------------- | --------------------------------------------------------------------- | ------------------------------------- |
| **Your own network**, or a name and certificate you supply       | Straight to the machine                                               | Nobody but you and the machine        |
| **Your own SSH connection**, with `growther connect`             | Through a channel your SSH already secures                            | Nobody but you and the machine        |
| **An address Growther.si issues**, like `<label>.rc.growther.si` | Through a Cloudflare Tunnel that Growther.si creates for your install | Cloudflare (encrypted to and from it) |

The first two need nothing from Growther.si and keep working without it. The third is the one
that works from anywhere without touching your router, and it is the one where a third party
is in the path: Cloudflare carries the session, encrypted to and from it, and handles it
within its network on the way through. That is explained plainly in
[Privacy and Cloudflare](/c5/remote-control/privacy-and-cloudflare), and you accept it in C5
before the address is issued.

A tunnel — the issued address, or one of your own — needs Cloudflare's small connector
program, `cloudflared`, running on the machine. C5 does not ship it inside its download.
It fetches one pinned version from Cloudflare's own releases the first time a tunnel
starts, through your proxy settings, and checks it before running it. See
[The connector C5 runs](/c5/remote-control/privacy-and-cloudflare#the-connector-c5-runs).

## Who can see what

| Path                                               | Who else is in the path                                                     | Who can change it without you noticing                        |
| -------------------------------------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------- |
| On the machine itself                              | Nobody                                                                      | Nobody                                                        |
| Your own network, or your own name and certificate | Nobody                                                                      | Nobody                                                        |
| Your own SSH connection                            | Nobody                                                                      | Nobody                                                        |
| The address Growther.si issues                     | **Cloudflare** (the connection is encrypted to and from it, not end to end) | Nobody, for ordinary requests. Streamed content is not signed |
| Signing in at `rc.growther.si`                     | Growther.si sees the sign-in only                                           | Nobody                                                        |

"Streamed content" means chat replies as they arrive, file downloads, audit exports, and live
event feeds. Every path is encrypted in transit. C5 also signs ordinary requests and
responses so that a change made in transit is detected; streams are not signed, and through
the issued address the session is not end-to-end encrypted between your device and your
machine. Nothing here changes what your SI providers see: they receive whatever you send
them, on your own account, with or without Remote Control.

## What Growther.si receives

Your session content never passes through Growther.si's servers. While Remote Control is on,
your install sends the licensing service — signed with the install's own key — your
machine's name and up to four addresses it can be reached at. They are shown only to
someone signed in to your account at `rc.growther.si`, and they are deleted when you turn
Remote Control off. When it is off, your install sends nothing about your network.

## The portal, in one paragraph

`rc.growther.si` signs you in with the same email link as your licence account, lists the
installs on your account with the addresses each one published, and hands you off to your
own machine with a link. After that hand-off the portal is out of the path. It is a
directory, not a relay.

## Who can use it

- **Turning it on is for an administrator.** Only an administrator, at the machine, can
  turn Remote Control on and accept the terms that come with it. Anyone else who may change
  settings finds the switch greyed out while it is off, with _Only an administrator can turn
  Remote Control on._ Anyone who may change settings can turn it off.
- **Other accounts are kept out until an administrator lets them in.** An account that is
  not an administrator cannot pair a device, and a device it already paired is refused,
  until an administrator turns on **Enable Remote Control for non-admin accounts**. Even
  then, its devices can look but not change anything until an administrator also turns off
  **Read-only restriction for non-admin accounts**. Both switches start that way. Anyone who
  may change settings can tighten them again; only an administrator at the machine can
  loosen them. See [The other switches](/c5/remote-control/setup#the-other-switches).
- **An administrator's devices can make changes.** A phone paired to an administrator's
  account can change ordinary preferences in Settings, such as the theme or an option on the
  **General** tab; administrative settings and permissions stay refused from any paired
  device. **Read-only for remote devices** makes
  every device look-only, administrators' included; it is off unless someone turns it on.
  Whatever these switches say, some things are refused to every paired device — see
  [What a paired device can never do](/c5/remote-control/managing-devices#what-a-paired-device-can-never-do).
- **A device follows its account's role.** Whether a device counts as an administrator's is
  read from its account each time it signs in, and changing the account's role ends the
  device's current sign-in. An administrator changed to a member has a phone that is
  treated as a member's from that moment, and a device whose account's role or sign-in
  method changed must sign in again before it can change a PIN, password or passkey.

## When a device sits idle

Each sign-in from a paired device lasts for its lease — 24 hours unless an administrator at
the machine changes it — but it also ends when the device sits idle. After **30 minutes**
with no request from the device reaching the machine, that sign-in stops working. The device signs in again by itself, with
the key it made when it was paired, so a phone you pick up again carries on as before. A
sign-in copied off an idle phone cannot do that: it is refused, and it receives no live
updates either. After C5 restarts, every paired device signs in again this way once.

An administrator at the machine can set this from 5 minutes to 24 hours with **Idle
sign-out for remote devices** on **Settings › Remote Control**, directly under the **Default
sign-in lease**. A page left open in the foreground keeps checking in, so it never counts as idle:
lock the phone or close the tab. Only paired devices are signed out this way; a sign-in at
the machine itself, at its plain network address, or over your own SSH connection is not. See
[Idle sign-out](/c5/remote-control/managing-devices#idle-sign-out).

## What it does not do

- It does not make your install public. While Remote Control is on, every name that faces
  the outside — the issued address, a **Public address** you configured, and the names on a
  certificate you supplied — accepts only a device you have paired; passwords, PINs,
  passkeys, and directory sign-ins are refused there. They still work at the machine itself
  and at its plain network addresses.
- It is not a proxy or a VPN. An issued address may be used only to reach your own C5
  install. Relaying other traffic through it, or giving other people access to your install
  as a service, is not permitted.
- It does not survive being turned off. Turning Remote Control off signs out every paired
  device and deletes the issued address; devices must be paired again if you turn it back
  on. A tunnel of your own is the one thing kept: its token stays saved, and it runs again
  when you turn back on.

## Where to go next

- [Turning it on and pairing a phone](/c5/remote-control/setup)
- [Managing devices](/c5/remote-control/managing-devices) — revoking, leases, and what a
  paired device can never do.
- [Privacy and Cloudflare](/c5/remote-control/privacy-and-cloudflare) — read this before
  you use an issued address for anything sensitive.
- The Terms section you accept: [Section 15, Remote Control](https://growther.si/t=remote-control).
  It was Section 14 until Terms version 1.7 added a new Section 14 before it.
- [Remote control for the AI agent on your own computer](https://growther.si/ai-agent-remote-control) —
  the overview on growther.si, with the three ways in side by side.
