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
| **OpenTelemetry** (OTLP over HTTP) | The collector endpoint |
| Microsoft Sentinel (**Azure Monitor**) | The ingestion endpoint, the **Data collection rule id** and the **Stream name**. With a client secret, also the **Tenant id** and **Client id** it belongs to. Leave the credential and both ids empty to use this machine's managed identity |
| **Splunk HEC** | The HTTP Event Collector URL and a token, plus the **Index** and **Sourcetype** you want |
| **Syslog CEF** | A `tls://host:port` collector. Plain `tcp://` is accepted only to a loopback forwarder on this machine, where the cleartext hop never reaches a wire. Records are written in CEF. **Facility** is _Log audit (13, the default)_ or one of local0 to local7. **CA bundle path** is only for a certificate the system does not already trust |

The token or key is a keystore reference, never a value typed into a settings field.

To set up a destination:

1. If the destination needs a token, make a reference for it: in **Settings › Enterprise ›
   Secrets custody**, use **Store a secret** and copy the **Reference**. See
   [Store one secret](/c5/security/secrets-and-keys#store-one-secret).
2. In **Audit shipping**, choose the destination under **Ship to** and fill in its fields,
   with the reference in **Credential reference**.
3. Press **Test**. It sends one synthetic record so you can confirm it arrives.
4. Press **Save**.

To stop shipping, press **Remove**. If you leave the tab with changes you have not saved, C5 asks
what to do with them.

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
**Settings › Storage**, so changing one place changes the other. Each saves as you leave the
field. A number outside the range is not saved, and C5 says which numbers it takes. Your
organisation's policy can keep the audit trail longer, up to 3,650 days. See [How long C5 keeps things](/c5/configuration/settings#how-long-c5-keeps-things).

Only an administrator can change the audit window or legal hold, and only at the machine
running C5: a paired phone or tablet cannot, even when it is signed in as an administrator.
Anyone else sees the card greyed out. Every change to either is recorded in
the audit trail, with who made it, and is shipped like any other entry. Your organisation
can also lock all three through
[policy](/c5/configuration/enterprise-policy#what-you-can-manage).

**Legal hold** keeps these records until you turn it off, whatever the day counts say:

- the audit trail and its tool decisions
- the system events
- the classifier's records
- the backups, on this machine and off it, the unencrypted ones included

Disk use grows until the hold is lifted. Other clean-ups go on, among them **Durable Queue
Retention**, **Hardware Telemetry Retention**, **Signal Retention** and **Agent Activity Log
Retention**. If you must keep those records too, set those to a longer time in **Settings**: see
[How long C5 keeps things](/c5/configuration/settings#how-long-c5-keeps-things).

Turning the hold off asks first, **Lift the legal hold?**, and names the day counts that apply
again: the next clean-up deletes what is older, and that cannot be undone. One
`LEGAL_HOLD_SUSPENDED_PURGE` entry a day records that a clean-up was held. Turn it on the moment you are told to
preserve, not after.

Legal hold is on or off, nothing in between. If C5 cannot tell which — it cannot read the
setting, or finds a value that is neither — it treats the hold as on and deletes none of the
records listed above that night. No `LEGAL_HOLD_SUSPENDED_PURGE` entry is written then, since nobody declared a
hold, so look to [`growther doctor`](/c5/cli/doctor): its **Legal hold** check fails,
saying that audit retention, system-events retention and the backup rotation are suspended until
the setting can be read. A script that sets legal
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
