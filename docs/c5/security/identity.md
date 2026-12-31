---
title: Sign in with your organisation
description: Entra ID, Okta or any OpenID Connect provider; SAML 2.0; on-prem Active Directory over LDAP; SCIM and group sync.
order: 11
---

# Sign in with your organisation

C5 can hand sign-in to the identity provider your organisation already uses, so people
reach it with the account they use for everything else, under the same multi-factor and
Conditional Access rules.

This page is for IT administrators. Set it up under **Settings › Enterprise › Identity
and sign-in**.

## What works

| Provider | How |
| --- | --- |
| Microsoft Entra ID | OpenID Connect. Tested first-class |
| Okta, Google Workspace, Ping, Keycloak | OpenID Connect, same settings |
| AD FS | OpenID Connect |
| Any provider that speaks SAML 2.0 | SAML sign-in |
| On-prem Active Directory with no cloud tenant | LDAP sign-in |

Choose the protocol at the top of the section. The fields below it change to match; there
is one identity setup, not three.

## Set up Entra ID

Register C5 in your tenant as a desktop application with the redirect URI
`http://localhost:4299/api/v1/auth/oidc/callback` (Entra permits a `localhost` redirect on
any port for desktop apps; use the port C5 actually listens on). Then in **Settings ›
Enterprise › Identity and sign-in**:

1. Under **Protocol**, choose **OpenID Connect**, and under **Provider**, **Entra ID**. Enter your
   **Tenant id or verified domain**. C5 builds the issuer URL
   for you.
2. Enter the application id under **Client id**.
3. If your provider gave you a client secret, store it under **Secrets custody** and paste the
   reference into **Client secret reference (optional)**: see
   [Store one secret](/c5/security/secrets-and-keys#store-one-secret).
4. Under **Admin role or group**, name the app role or group whose members are C5
   administrators.
5. Choose whether an unknown but authenticated person gets an account automatically
   (**Create users on first sign-in**, off until you turn it on). While it is off, somebody
   without a C5 account cannot sign in, and the message says to turn it on here.
6. Press **Test connection**, then **Save**.

People now see **Sign in with Microsoft** on the sign-in card. Only an administrator can
change these settings.

To require it, turn on **Require single sign-on**. First sign in once through your provider with an
administrator's account, so you know that it works. Local passwords, PINs and passkeys then stop
working for everybody, somebody at the machine that runs C5 included, and a new installation has no local first-run setup: its first administrator
arrives through your provider. If your provider then stops letting your administrators in,
see [Getting an administrator account back](#getting-an-administrator-account-back).

### When a save is not accepted

- _Saved, but not in use: the environment C5 was started with sets …_ C5 kept the value, but a
  variable of the same name wins. Remove it where C5 is started, then restart C5.
- _Nothing was saved: C5 could not write its settings file, c5.yaml._ Check that the file and its
  folder can be written, then save again.
- _The save failed halfway: C5's settings file, c5.yaml, already holds the new sign-in and network
  settings._ Load the page again to see what is in force, and correct it there.

If you leave the tab with changes you have not saved, C5 asks what to do with them.

### Two accounts with one email address

If another C5 account already uses the person's email address, the sign-in is refused: _Another C5
account already uses this email address._ Ask whoever looks after your identity provider to change
the address of one of the two accounts, then sign in again. C5 cannot join two accounts, and
disabling the other one does not free the address.

### Remove a provider

Open the provider and press **Remove this provider**, then confirm. Nobody can sign in through it
any more, and its settings are cleared. Accounts stay as they are, but somebody who has no PIN,
password or passkey in C5 needs one, or another provider, to sign in again. **Admin role or group**
is kept, because group sync and SCIM use it too.

The button is off while **Require single sign-on** is on and this is the only provider: turn that
off, or set up another provider, first. It is not shown while your organisation's policy sets part
of the provider.

## Multi-factor

C5 records whether each sign-in through your provider was multi-factor. For OpenID Connect
it reads the token: an `amr` claim, or a Conditional Access authentication-context claim. If
your tenant enforces MFA for everyone through Conditional Access and you would rather not
request the claim, turn on **Trust tenant MFA** and C5 records every sign-in from your
provider as multi-factor. A SAML sign-in counts as multi-factor only with that switch on.
The **Identity and sign-in** card shows which of the two C5 is using.

What C5 records does not decide what anyone may do. Administrative actions do not require
multi-factor: an administrator needs a sign-in method of their own, and any one is enough
(see [Every administrator needs a sign-in method](#every-administrator-needs-a-sign-in-method)).
If your organisation wants administrators to use multi-factor, require it in your provider's
own policy.

## Sign in with SAML

Choose **SAML**. Any provider that speaks SAML 2.0 works — Entra ID, Okta, Ping, ADFS,
Shibboleth, OneLogin.

First give your provider the address it must send assertions to. C5 shows it at the top of
the SAML form, and it must match **byte for byte**:

```text
http://localhost:4299/api/v1/auth/saml/acs
```

Register that as the assertion consumer service, with the HTTP-POST binding. If your provider
would rather read a metadata file than have you type the fields, an administrator can fetch
one from C5 at `/api/v1/auth/saml/metadata`.

Then fill in the form:

| Field | What to put in it |
| --- | --- |
| Sign-on URL | Your provider's SAML 2.0 endpoint, from its metadata |
| Entity id | A name for C5 in your federation. C5 sends it as the Issuer and expects it back as the audience |
| Provider entity id | Your provider's `entityID`. **Set it** — see below |
| Signing certificate | The `<X509Certificate>` value from your provider's metadata, or a PEM block. Paste both during a key rollover |
| Audience | Only if your provider sends something other than the entity id |
| Admin group | The group or role value whose holders are C5 administrators. Empty means nobody is |
| Group attribute | Only if your provider puts groups somewhere unusual. Empty consults the well-known names |
| Service-provider key reference | Only if your provider needs signed requests or sends encrypted assertions. Keep the key in a file only C5's account can read and enter `ref:file:/full/path`, never the key itself |

Press **Test connection**, then **Save**. The test checks the configuration you typed — the
sign-on URL is usable, the certificate is a certificate, the provider entity id is set. It
does not contact your provider, so a green result means "this is coherent", not "the provider
answered".

The signing certificate is **not a secret**. It is the public half of the key your provider
signs with, the same value it publishes in its own metadata, and it is stored as an ordinary
setting. The service-provider private key, if you use one, is the only SAML secret and is held
as a reference, like every other secret.

Leaving **Provider entity id** empty is the one field that quietly weakens things: without it,
an assertion from any issuer holding that certificate would be accepted. C5 warns about it in
the test and in the form.

### What C5 checks in an assertion

Every one of these has a test behind it that refuses a real, wrongly-formed assertion:

- The **signature covers the assertion itself**, not merely the envelope around it. A signed
  wrapper around an unsigned assertion is a known attack and is refused.
- The **issuer** is the provider you configured. A perfectly valid assertion from somebody
  else's tenant is still somebody else's.
- The **audience** is this C5. An assertion minted for another service in the same federation
  cannot be spent here.
- The **validity window** is current, allowing one minute of clock difference, and the
  assertion is no more than five minutes old whatever its own window says.
- It **answers a sign-in this C5 started**. Nothing else is accepted.
- The **assertion has not been seen before**, even under a fresh sign-in.
- It **names somebody**. An assertion with no subject identifies nobody, and nobody does not
  become an account.

### Two things SAML does not do here

**Sign-in started at your provider is not accepted.** If someone clicks a C5 tile in their
provider's application portal, nothing happens. This is deliberate. An assertion that arrives
unasked has nothing tying it to a sign-in C5 started, which removes the strongest of the checks
above and leaves a document anyone who captured one request could re-present. Start at C5's own
sign-in screen instead. Turning this on later would be a considered change, not a checkbox.

**Single logout is not implemented.** Signing out of C5 ends the C5 session and nothing else;
your provider still considers the person signed in, and so does every other application
federated to it. If your organisation relies on federated sign-out, this is not it yet.

## On-prem Active Directory

Choose **On-prem AD** and give C5 an `ldaps://` URL, the base DN to search under, the
service account to search with (its password as a keystore reference), and the group DN
whose members are administrators. C5 searches for the user, binds as them to check the
password, and reads their group membership. The connection is encrypted unless the server
is on this machine.

## Keeping accounts in step

Two ways, and you should pick one, not both:

- **SCIM 2.0** at `/scim/v2`, for deployments reachable from your identity provider
  through a reverse proxy. Generate the bearer token in **Provisioning**; it is shown once.
  Add the proxy's host name to the allowed hosts or the request is refused before it
  reaches the token check.
- **Group sync**, which C5 initiates itself against Microsoft Graph. Nothing needs to reach
  C5 from outside, so this is the right choice for a normal loopback install.

To set group sync up, open **Settings › Enterprise › Provisioning** and find **Microsoft Graph group
sync**. Enter the **Tenant id**, the **Client id** and the **Client secret reference** of an
application with the _Group.Read.All_ and _User.Read.All_ application permissions, **Add** each
group, and press **Save**. It then runs by itself at the interval you
set (every 60 minutes unless you change it, from 5 minutes to 24 hours) while C5 is running, and
soon after a computer that was asleep wakes up. **Sync now** runs it at once and says what it did:

- _Group sync finished: 2 created, 0 re-enabled, 5 updated, 1 disabled._
- _Nothing was synced._, with the reason: something is not filled in and saved yet, or C5 is set to
  offline.
- _Group sync had problems:_, with the first problem.

Both create accounts, set the administrator flag from group membership, and disable people
who leave. Disabling ends their open sessions immediately rather than at the next expiry,
and frees their seat.

**The workspace new people join.** A person whose account is created by single sign-on, a directory
or SCIM joins the **Default** workspace, and sees the tasks and chats that people in it may see. To
choose another one:

1. Open **Settings › Enterprise** and find **Identity and sign-in**.
2. Choose the workspace under **Workspace for new people**. It is saved at once, and C5 says
   _Saved._ It counts for everybody who gets an account from then on.

- **Who may change it:** only the owner of this C5, an administrator of the **Default** workspace, at
  the machine that runs C5. For everybody else the list is greyed out, with the reason under it.
- **People who already have an account** stay in the workspace they are in.
- **If the workspace is deleted**, nobody new can get an account, and the page says _This workspace
  no longer exists, so nobody new can get an account._ The owner chooses another one there. C5 never
  puts people in the **Default** workspace instead.

Each change is recorded in the [audit trail](/c5/security/audit-trail).

Through SCIM, C5 shows your provider one group: its administrators, under the name of the
administrator role or group you configured (_C5 Administrators_ if you set none). The group
lists only administrators who can sign in. When your provider replaces the group's members,
every other account marked administrator loses the role, disabled accounts and accounts
with no sign-in method included, so none of them gets it back later by being re-enabled or
by setting a PIN.

> **This is the one path that can lock you out.** Directory sync is authoritative: if your
> last administrator leaves the admin group, or is removed from the directory, C5 takes the
> role away or disables them like anyone else. The protection that stops you removing the
> last administrator from inside C5 guards the in-app controls, not the directory. When the
> directory disables the last administrator who can sign in, C5 records it in the audit
> trail; an account still marked administrator but with no sign-in method does not count,
> because it can administer nothing. Keep a break-glass administrator outside the synced
> group, and check **Settings › Access** after any change to your group mapping. If it has
> already happened, run `growther user bootstrap-admin --name "<name>" --force` on the
> machine that hosts C5 (with `--external-id` if single sign-on is required); see
> [Getting an administrator account back](#getting-an-administrator-account-back).

Using both against one tenant is refused: the two channels describe the same person with
different identifiers, and C5 stops rather than silently creating two accounts and burning
two seats.

## Every administrator needs a sign-in method

An account marked administrator acts as one only while it can sign in: with a passkey, a
password or a PIN of its own (any one; a passkey is not required), or through your provider
or directory. One without is refused every administrative action and told _This
administrator account has no sign-in credential. Open your profile and set a PIN, a password
or a passkey, then try again._ A disabled account is never an administrator, and neither is
a phone or tablet paired through Remote Control, whoever it is signed in as.

**None** is never offered to an administrator. Under **Authentication** in account setup,
an administrator account is offered **Passkey**, **Password** and **Pin**, and that includes
the first account on a new installation, which is always the administrator. Closing the form
before one is set up says _Please select and configure an authentication method (Passkey,
Password, or PIN) before closing._ If the first account's passkey setup is abandoned, the
installation has no working administrator until a sign-in method is set, on the machine
running C5: enrol the passkey, or choose a PIN or a password instead and save your profile.

### One method per account

Each account has one sign-in method, and choosing a new one replaces the old: setting a PIN
removes the account's password or passkey, and so on. Signing in through your provider or
directory never replaces a passkey, password or PIN the person chose. The provider sign-in
still works, and the account keeps its own method.

### Who can set a PIN, password or passkey

The person themselves, once signed in, or an administrator.

**Changing your own asks for the one you use now.** A new PIN, a new password or a passkey
for your own account asks first for the PIN or password you are replacing, so someone using
your open session cannot switch you to a sign-in of their own. Wrong entries count toward
the usual lockout. An administrator resetting someone else's sign-in is not asked for theirs.

**A session ended by a change must sign in again.** When an administrator changes your role
or your sign-in method, any device still open on your account, a paired phone included, has
to sign in again before it can change a PIN, password or passkey — yours, or for an
administrator anyone else's.

**Single sign-on accounts add a local one only at the computer.** A person who signs in
through single sign-on or a directory can add their own PIN, password or passkey only on the
computer that runs C5; from another device C5 refuses and says why.

**An administrator setting up a passkey for someone stays themselves.** Adding an
administrator who signs in with a passkey from **Users**, or giving an existing person a new
passkey, leaves the administrator signed in as themselves, and the new account is made an
administrator as asked.

**The first sign-in method of an account.** Setting a first PIN or password,
or enrolling a first passkey, without signing in works only on the machine running C5, only
for an account with no sign-in method of any kind, and, for an administrator account, only
while the installation has no working administrator at all, which is first-run setup. So
somebody at the computer who has not signed in cannot put a PIN or password on an account
that signs in through your provider or directory. An administrator account that another
administrator creates gets its PIN or password from that administrator.

An account that signs in with a passkey can switch to a PIN or a password only on the
computer that runs C5, the same as replacing the passkey itself. From another device C5
refuses with _This account signs in with a passkey. Replace it on the computer that runs
C5._ That holds for an administrator resetting someone else's passkey account too.

### Getting an administrator account back

Two commands, both run on the machine that hosts C5: `growther reset-auth <user>` clears an
account's sign-in method, and `growther user bootstrap-admin --name "<name>" --force` adds
another administrator. Either leaves an administrator account with no sign-in method, which
cannot act as an administrator until it has one. What happens next depends on whether
another administrator can still sign in, and both commands say which applies before they
ask:

- **No other administrator can sign in** (you reset the only one, or the directory disabled
  the last): the account can be opened on the machine running C5 without a credential,
  unless single sign-on is required, and profile setup asks the person to choose a passkey,
  password or PIN.
- **Another administrator can sign in:** C5 will not open the account without a credential,
  from the machine or anywhere else. That administrator sets its new passkey, password or
  PIN, and the person then signs in with it.

C5 also has a break-glass recovery sign-in, used by operators' scripts, which works only on
the machine that hosts C5 and is backed by its [device key](/c5/security/secrets-and-keys).
After it, the administrator can choose a new PIN, password or passkey
straight away — once, within 15 minutes — without the one they forgot, even if the account
was locked. `growther reset-auth` stays the usual way back.

With `--external-id <issuer>|<subject>`, `bootstrap-admin` ties the new administrator to the
person's identity at your provider instead. They sign in only through your provider, with
no local sign-in and nothing to choose, and can act as an administrator as soon as they have
signed in that way, provided your provider gives them the administrator role or group. Use
it when single sign-on is required, because a local sign-in without a credential is refused
then.

## Signing in without a browser

On a server with no desktop:

```bash
growther login
```

C5 prints a code and a URL to open on any other device, and completes the sign-in when you
have approved it.

## What the sign-in page shows

Before anybody signs in, C5 shows the people who can sign in, so that you can choose your name. It
does not say which workspace they belong to, or how independently their agents may work. You see that
after you sign in, as far as your rights go.

## What C5 never does

- It never mints a session from the provider's redirect. The redirect is verified and
  parked; a one-time code is exchanged over the signed channel, so the one place a session
  is created stays the one place.
- It never stores your client secret, bind password or Graph secret in a configuration
  file: all three are keystore references. The SCIM token C5 generates goes into this
  machine's keystore or vault when it has one. On a machine with none (or when the keystore
  refuses it), C5 keeps the token in `c5.yaml` instead and says so when it shows you the
  token; `growther secrets migrate` moves it into a keystore later. See
  [Secrets and keys](/c5/security/secrets-and-keys).
- Only an administrator changes who may sign in. The sign-in settings C5 keeps in `c5.yaml`
  (the provider and its issuer, the administrator role or group, the provider's signing
  certificate, whether single sign-on is required, SCIM and group sync) and the SCIM token
  are written only by an administrator's save in **Settings › Enterprise**, the SCIM token
  button, and `growther secrets migrate` / `revert`. Nothing else that writes to `c5.yaml`
  — the keys an MCP server asks for, for example — can set or remove them. A line you edit
  in `c5.yaml` by hand is still read.
- It never accepts an unsigned or wrongly-signed token, a replayed one, or one issued for
  another application.

## A limit worth knowing before you roll out

Browser sign-in completes on the machine running C5, because the redirect goes to `localhost`.
People using C5 on their own machine are unaffected.

Reaching C5 by a corporate host name instead now has a supported path, because it changes how
passkeys are bound and needs to be done in the right order. See
[Reaching C5 by a corporate name](/c5/security/corporate-name). Two things are worth knowing
before you plan around it:

- It moves **passkeys**, not the sign-in flow. OpenID Connect and LDAP work over a corporate
  name without any of it.
- **SAML follows the name too.** C5's assertion consumer address is built from the same
  origin list the passkey name change writes, so setting a corporate name moves it from
  `http://localhost:<port>/api/v1/auth/saml/acs` to `https://<your name>/api/v1/auth/saml/acs`.
  Check the address C5 will register on the Identity card under **Settings › Enterprise**
  (or `GET /api/v1/auth/saml/status`) before you hand it to your provider, and re-register it
  there if you change the name later — the provider posts to whatever address it has on file.
  Capital letters and `:443` count here, unlike for passkeys: C5 uses the first address in your
  sign-in origins that is not `localhost`, spelled as it is written there.
