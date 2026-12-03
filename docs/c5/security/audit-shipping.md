---
title: Audit shipping and evidence
description: Send the audit trail to Sentinel, Splunk, OpenTelemetry or syslog; hold records for legal hold; export a signed evidence bundle.
order: 10
---

# Audit shipping and evidence

C5 already keeps a tamper-evident [audit trail](/c5/security/audit-trail) on the machine.
This page is about getting a copy into the system your security team already watches, and
producing evidence when somebody asks for it. It is for administrators: only an
administrator, at the machine running C5, can set up, test, backfill or remove a
destination. A phone or tablet paired through [Remote Control](/c5/remote-control/overview)
is refused, even when it is signed in as an administrator. Anyone else who can open Settings
sees the destination and its status, greyed out.

Set it up under **Settings › Enterprise › Audit shipping**.

## Where it can go

| Destination | What to provide |
| --- | --- |
| OpenTelemetry (OTLP over HTTP) | The collector endpoint |
| Microsoft Sentinel / Azure Monitor | The ingestion endpoint, the rule id and the stream name |
| Splunk | The HTTP Event Collector URL, plus the index and sourcetype you want |
| Syslog | A `tls://host:port` collector. Plain `tcp://` is accepted only to a loopback forwarder on this machine, where the cleartext hop never reaches a wire. Records are written in CEF |

The token or key is a keystore reference, never a value typed into a settings field.

To set up a destination:

1. Put the token or key in a keystore and copy its reference, a value beginning `ref:`. One
   way: add it to `config/c5.yaml` under a name ending in `_TOKEN`, then move it into the
   keystore under **Settings › Enterprise › Secrets custody**. C5 leaves the reference in the
   file in its place, for example `ref:keychain:c5/SPLUNK_TOKEN`. See
   [Secrets and keys](/c5/security/secrets-and-keys).
2. In **Audit shipping**, choose the destination under **Ship to** and fill in its fields,
   with the reference in **Credential reference**.
3. Press **Test**. It sends one synthetic record so you can confirm it arrives.
4. Press **Save**.

## What happens when the destination is down

Nothing is lost and nothing is delayed. Records are written to the local chain first, then
queued on disk. The queue position only advances when your system has actually accepted a
batch, so an outage produces a growing backlog and a red status line rather than a gap you
discover months later.

The queue is capped at 256 MB. If a destination stays down long enough to fill it, C5 drops
the oldest records and writes a marker in their place, so the gap is visible in your own
system with a count and a time span, rather than being silent.

The status row shows the queue depth, the last successful delivery and the last error.

## Backfilling

Choose a date under **Backfill since** and press **Backfill**. C5 walks the existing chain
from that date and ships it in order. It resumes if it is interrupted. Use it after first setting a destination up, or after a
long outage that overflowed the queue.

## Retention and legal hold

The **Retention and legal hold** card, at the foot of **Audit shipping**, decides how long
records stay on this machine. A copy you have already shipped is kept for as long as your
own system keeps it.

| Field | What it keeps | Range | Default |
| --- | --- | --- | --- |
| **Audit chain, days** | The audit trail | 30–365 days | 365 days |
| **System events, days** | C5's operational event log | 31–365 days | 90 days |

They are the same numbers as **Audit Trail Retention** and **System Events Retention** under
**Settings › Storage**, so changing one place changes the other. A number outside the range
is saved as the nearer end of it, and an audit window shorter than 30 days saved earlier is
treated as 30. See [How long C5 keeps things](/c5/configuration/settings#how-long-c5-keeps-things).

Only an administrator can change the audit window or legal hold, and only at the machine
running C5: a paired phone or tablet is refused, even when it is signed in as an
administrator. Anyone else sees the card greyed out. Every change to either is recorded in
the audit trail, with who made it, and is shipped like any other entry. Your organisation
can also lock all three through
[policy](/c5/configuration/enterprise-policy#what-you-can-manage).

**Legal hold** suspends every clean-up that deletes records by age, until you turn it off:
the audit trail and its tool decisions, the system events, and the rotation that removes old
backups, on this machine and off it. While it is on, nothing is deleted by age, whatever the
day counts say, so disk use grows until the hold is lifted. One `LEGAL_HOLD_SUSPENDED_PURGE`
entry a day records that a clean-up was held. Turn it on the moment you are told to
preserve, not after.

Legal hold is on or off, nothing in between. If C5 cannot tell which — it cannot read the
setting, or finds a value that is neither — it treats the hold as on and deletes nothing
that night. No `LEGAL_HOLD_SUSPENDED_PURGE` entry is written then, since nobody declared a
hold, so look to [`growther doctor`](/c5/cli/doctor): its **Legal hold** check fails,
saying every clean-up is suspended until the setting can be read. A script that sets legal
hold must send on or off (true or false); anything else is refused rather than read as off.

## Evidence bundles

When someone asks you to produce the record:

```bash
growther evidence export --from 2026-01-01 --to 2026-06-30 --out ./evidence.tar.gz
```

The bundle contains the audit files for that range, a verification result for each day's
hash chain, the diagnostic report, and a manifest with a SHA-256 for every file. Add
`--sign-key` to sign the manifest so a recipient can prove it has not been altered since
you produced it.

A day whose chain does not verify is still included, and the verification result says so.
That is deliberate: an evidence bundle that quietly omitted a bad day would be worse than
useless.

Settings has no button for this: use the command above. (A script signed in as an
administrator can also ask a running C5 for a bundle through its API; that one is written
under `logs/audit/evidence` in your C5 folder.)

## What is in a record

Who did what, to which resource, when, whether it succeeded, and a severity, plus a few
details that depend on the action. A model call, for example, names the model and the agent
it was for. The list of actions is in
[What it records](/c5/security/audit-trail#what-it-records).

C5 does not put document contents, conversation text or credentials in the audit trail, so a
copy sent to your security system carries the fact of an action, never its payload.
