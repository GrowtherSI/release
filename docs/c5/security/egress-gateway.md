---
title: Egress gateway
description: For administrators. How C5 applies your network rules to agent gateways and to the commands agents run, what the sandbox keeps commands away from, and what to do when confinement blocks something.
order: 4
---

# Egress gateway

C5's network rules — the [data-loss checks](/c5/security/data-protection), the
[Network Containment allowlist](/c5/security/guardrails), the
[offline setting](/c5/configuration/network) and the audit trail — apply to C5's own tools.
The **egress gateway** extends them to two things that would otherwise go around them:

- **The commands agents run** (`run_command`). These are **confined by default**: they reach
  the network only through the egress gateway, and an operating-system sandbox keeps them
  away from your secrets and lets them write only in their task's folders.
- **The agent gateways' own traffic** — OpenClaw, Hermes Agent and PicoClaw — and the MCP
  servers C5 starts, while they are routed through it. By default (**Auto**) that is
  whenever an egress rule is on. The gateways' own shell and web tools are
  [off by default](#the-gateways-own-tools-are-off-by-default) as well; routing covers what
  still runs.

It is a small proxy that C5 runs on this machine only (`127.0.0.1`, port `4302`). Nothing
outside the machine can connect to it, and every program that uses it has its own
credential, so each connection in the audit trail says which program and which agent made
it.

To move it to another port, set the `C5_EGRESS_GATEWAY_PORT` environment variable before C5
starts; C5's tools for Hermes Agent and PicoClaw ([below](#c5s-tools-for-hermes-agent-and-picoclaw))
listen on port `4303`, moved with `C5_MCP_HOST_PORT`. Choose a port of 1024 or above: C5
never opens a lower one. With a lower port the gateway stays off, and **Settings › Tools ›
Egress gateway** says **Not running** followed by the reason (the port is below 1024, so C5
does not open it); for C5's tools it says **C5 tools over MCP: off** followed by the same
reason. **Not running** with any other reason means the gateway could not start, and the
reason says why.

This page is for administrators. Every setting on it can be changed only by an
administrator, using C5 on the machine itself.

## What it guarantees

For every connection that goes through it, C5:

- **checks the destination** against your rules before anything is sent: offline refuses
  everything, Network Containment allows only the domains and ports on its list, and private
  addresses on your network are refused unless you allow them;
- **checks the address the name really points to**, so a public name that resolves to a
  private address is refused;
- **records it** in the audit trail: which program, which agent, which host and port, whether
  it was allowed, how much data went each way. Never the page, the query or the content;
- **applies the data-loss checks to what is sent**, where it can see it (below).

| Kind of traffic | Destination checked | Content checked by the data-loss rules |
| --- | --- | --- |
| Plain HTTP | Yes | Yes |
| HTTPS from a program that trusts C5's inspection certificate | Yes | Yes |
| HTTPS from any other program | Yes | **No** — only the host name is visible |
| WebSocket | Yes, and the address | Not the messages |
| Your SI model providers | Recorded | Never inspected |

**Your SI model providers are always reachable.** Requests to the providers you configured
are allowed even under Network Containment and offline, because C5 itself needs them to
work; each one is still recorded. An administrator can hold them to Network Containment like
everything else, but then providers missing from the allowlist stop working.

## `run_command` is confined by default

When an agent runs a command, C5 runs it in an operating-system sandbox (macOS and Linux)
that lets it reach the network only through the egress gateway, write only in its own
folders, and read nothing that holds your secrets.

**What still works:**

- Web requests over HTTP and HTTPS through the gateway: `git clone https://…`, `npm install`,
  `pip install`, `curl https://…`, subject to your rules.
- Writing in the task's own folder; in the task's **Code Directory**, when it has one and the
  command runs inside it; and in a temporary folder of the command's own,
  removed when it ends. `mktemp` and `npm install` keep working (their temporary files and
  npm's cache go in that folder), and so do `git commit` and other everyday git work.
- Coding tools, without widening the sandbox: compiling C or Swift (clang with modules,
  swiftc), `go run` and `go build`, pip, npm, pnpm (version 11 or later), yarn, uv, bun, deno
  and cargo keep their caches in the command's own temporary folder instead of the
  computer's shared cache folders. Nothing is shared between commands, so each starts with
  an empty cache, and a first build may take a little longer. A command with no network
  still uses the Go modules you have already downloaded, read-only, so such a build works
  offline; with a network, Go asks your module proxy, so `@latest` and `go get -u` find the
  newest version. The same goes for a pnpm or yarn that Corepack has already downloaded on this
  computer: a command with no network uses it, read-only, and one with a network downloads the
  version the project asks for into its own temporary folder.
- Reading and listing files elsewhere, apart from the secrets and sign-ins listed below.
- While **Network Containment** and **offline** are both off: services on this machine's own
  `localhost` (a test server, a local database such as Postgres or Redis) and local sockets,
  such as a database's. Your GnuPG and SSH agents are never among them (below). On Linux, only services the command starts itself are reachable on
  `localhost`; services already running on the machine are not.

**What is blocked:**

- Writing anywhere else: shell start-up files, login items, other tasks' folders, C5's own
  data, and the temporary files of other programs.
- Writing in the folder a command starts in, when that folder is outside its task's folder
  (another task's folder, the top of the **Agent Working Folder**, one of your development
  folders). The command can still read and list files there. In chat, C5 asks first, naming
  the folder, and only that one command may write there if you approve; no saved **Always**
  answers that question. Task runs and schedules are never paused for it: the folder simply
  stays read-only to them.
- Changing what your own `git` runs later. In a folder a command may write that is not its
  task's own (your Code Directory, a folder you approved), the repository's git hooks and git
  settings stay read-only: its submodules' included (on Linux, submodules inside submodules,
  and a submodule that is not checked out, which stays read-only as a whole); hooks the
  project keeps in its own files, such as husky's `.husky` folder, a `.githooks` folder or
  whatever folder the repository's settings name for hooks; and those of every other project
  kept inside that folder. So updating or checking out submodules, creating git worktrees, and
  setting up or editing hooks from an agent's command do not work there; you can still do
  them yourself. On Linux, a command is refused when the folder holds too many projects to
  check them all.
- Using your gpg-agent or ssh-agent, in every network setting, confinement off included. A
  command that reached one could sign or decrypt with your keys without reading them. The
  agents' sockets are blocked on macOS and Linux: the
  default GnuPG folder, a moved `GNUPGHOME`, GnuPG's folder under the Linux runtime folder
  (an agent started after the command included), the agent `SSH_AUTH_SOCK` names, and common
  agents such as GNOME Keyring and 1Password. So is any socket inside a credential folder,
  such as an ssh connection-sharing socket in `~/.ssh`. `SSH_AUTH_SOCK` is not passed to
  commands. Git over HTTPS is unaffected. The same holds for extensions (MCP servers) running
  in the sandbox.
- Reading C5's own settings and secrets — its configuration file with your provider keys, the
  device key, its databases — from any folder. On Linux, a command started inside C5's
  settings or secrets folder is refused.
- Reading the [text copies](/c5/configuration/data-location#text-copies-of-your-documents) C5
  keeps of the PDF and Office files and images in your **QMD Data Folders**, and the search index
  that holds their text. Agents get those documents through memory search, which counts as reading
  untrusted content.
- Moving, renaming or replacing the folder it may write in. A command can change everything
  inside its task's folder, but not the folder itself, nor the **Agent Working Folder** or a
  **Development Folder** that lies inside a folder it may write in. On Linux, a command is refused
  when a link in a folder it may write leads to one of these.
- Reading common credential stores: `~/.ssh`, `~/.aws`, `~/.gnupg`, `~/.azure`, `~/.kube`,
  `~/.config/gcloud`, `~/.config/gh`, the macOS keychains and cookies, the Linux keyrings,
  browser profiles (Chrome, Chromium, Brave, Edge, Arc, Vivaldi, Opera, Firefox, Safari),
  `.netrc`, `.git-credentials`, `.npmrc`, `.pypirc` and Docker's `config.json`.
- Reading the token files of package registries and similar tools: Cargo's
  (`~/.cargo/credentials.toml`, and the older `~/.cargo/credentials`), RubyGems'
  (`~/.gem/credentials`, and `~/.local/share/gem/credentials`, where RubyGems 3.2 and later
  keeps it), Composer's `auth.json`, Maven's master password (`~/.m2/settings-security.xml`),
  Terraform's (`~/.terraform.d/credentials.tfrc.json`), Vault's (`~/.vault-token`),
  PostgreSQL's (`~/.pgpass`), hub's (`~/.config/hub`) and Poetry's `auth.toml`
  (`~/.config/pypoetry/auth.toml` on Linux, `~/Library/Application Support/pypoetry/auth.toml`
  on a Mac). The tools' general settings beside them, such as `~/.cargo/config.toml`,
  `~/.m2/settings.xml` and Poetry's `config.toml`, stay readable, so builds keep their
  mirrors.
- The same stores where C5's environment moves them. With `CARGO_HOME`, `XDG_CONFIG_HOME`,
  `XDG_DATA_HOME`, `COMPOSER_HOME`, `GH_CONFIG_DIR` or `POETRY_CONFIG_DIR` set when C5
  starts, the token files at the moved location are hidden too — Cargo's, GitHub CLI's and
  Google Cloud's folders, Composer's `auth.json`, hub's settings, Poetry's `auth.toml`,
  RubyGems' key and the Linux keyrings. So are the files and folders these variables move:
  AWS (`AWS_SHARED_CREDENTIALS_FILE`, `AWS_CONFIG_FILE`, and the token files in
  `AWS_WEB_IDENTITY_TOKEN_FILE` and `AWS_CONTAINER_AUTHORIZATION_TOKEN_FILE`), Azure (the
  whole `AZURE_CONFIG_DIR` folder, and the files in `AZURE_FEDERATED_TOKEN_FILE` and
  `AZURE_CLIENT_CERTIFICATE_PATH`: a workload-identity token, a service principal's
  certificate and key), Google Cloud (the whole `CLOUDSDK_CONFIG` folder, and the files in
  `GOOGLE_APPLICATION_CREDENTIALS`, `CLOUDSDK_AUTH_CREDENTIAL_FILE_OVERRIDE` and
  `CLOUDSDK_AUTH_ACCESS_TOKEN_FILE`), Kubernetes (every file in `KUBECONFIG`), Docker
  (`config.json` in `DOCKER_CONFIG`), GnuPG (the whole `GNUPGHOME` folder), `.netrc`
  (`NETRC`), PostgreSQL (`PGPASSFILE`), npm (`NPM_CONFIG_USERCONFIG`, in any mix of upper and
  lower case, as npm accepts) and a Vault token file named by `VAULT_TOKEN=ref:file:…`. A
  value written with a leading `~/` (for example `NPM_CONFIG_USERCONFIG="~/ci/npmrc"` in
  quotes) is read as your home folder, as npm, the AWS CLI and gpg read it; any other
  relative value is ignored. A moved folder that is your home folder, above it (the root
  folder `/` included), or holds the command's working folder is not hidden whole, so the
  task can still read its own files; the keys and tokens inside it still are (GnuPG's
  private keys, GitHub CLI's `hosts.yml`, Google Cloud's credential files, the Azure CLI's
  token cache and service-principal files, and every `.keyring` and `.keystore` file in the
  Linux keyrings folder, whatever its name), even for a command run from inside that folder.
  On Linux, such a keyring file is hidden if it exists when the command starts. A token kept
  somewhere no variable names is not hidden.
- Reading the agent gateways' sign-ins — OpenClaw's paired-device key and token and its stored
  provider keys, Hermes Agent's and Codex's sign-ins, Claude Code's and Gemini CLI's stored
  credentials — and the files that hold the gateways' and the egress gateway's own keys and
  settings.
- Connecting to the agent gateways on this machine (OpenClaw, Hermes Agent, PicoClaw) or to
  C5's own services. A gateway runs what it is asked outside any sandbox.
- Becoming root. C5 refuses `sudo`, `su` and similar commands before they start, and `sudo` cannot
  run inside the sandbox either. No setting changes that; the agent is told so.
- Docker's socket and those of other container engines (Podman, containerd, Colima, Lima,
  OrbStack, Rancher Desktop), in every network setting, confinement off included: control of
  a container engine is control of the machine. Work that needs a container engine must run
  unconfined.
- On a Mac with **Remote Login** switched on, `ssh` into this same computer, which would run
  commands outside the sandbox with your full access. `ssh` to other computers is not
  affected by this rule.
- On Linux, seeing or reaching C5's own running program, or any program outside the
  sandbox: each command gets a process space of its own.
- Getting another program to run something for it outside the sandbox, whatever the network
  settings. On a Mac a command cannot open apps, files or web addresses
  (`open`), change any app's preferences (`defaults write`) or control other apps with
  AppleScript. On Linux it cannot ask the desktop's message bus or your user's systemd to
  start a program for it (`systemd-run --user`). On every computer it cannot reach a running
  terminal multiplexer or editor server (tmux, GNU screen, zellij, Emacs, Neovim, kitty,
  WezTerm). The same holds for extensions (MCP servers) an administrator runs in the sandbox.
- `ssh`, `scp` and `git` remotes of the form `git@host:…` to other machines, and any other
  direct connection that is not HTTP or HTTPS.
- Everything external while the gateway is not running.

When a command fails because of confinement, the result tells the agent so and names the
setting. Usually the fix is in the command: use an `https://` remote instead of
`git@host:`, for example. A command that tried to write somewhere it may not — its folder was
read-only, or, on a Mac, the shared `/tmp` — is told so, and where it may write (its task's
folder and its own temporary folder), rather than that its network is confined.

### Once a command has reached the network

What a command fetches is content someone outside could have written. So a command that
reached the network through the gateway counts as having read web content, and so does every
command that ran without network confinement, because C5 cannot tell what it reached. A
command that reads a file made by such work counts the same way. From then on, that chat's or
run's commands get no network at all — not even `localhost` or local sockets — until an
administrator marks the work trusted or, in chat, you start a fresh conversation. This holds
whatever **Command network confinement** says, while **After untrusted content**
(**Settings › Extensions**) is at **On**, the default, or **Strict**. What else changes once
work has read untrusted content is in [Permissions](/c5/security/permissions).

### Without an operating-system sandbox

On **Windows**, on Linux without a working bubblewrap (`bwrap`), or with the **Shell sandbox**
setting switched off, nothing confines a command: it could read your credentials and C5's
secrets, write anywhere your account can and reach the network directly. So:

- **Task runs, schedules, and calls from Hermes Agent or PicoClaw through
  [C5's tools](#c5s-tools-for-hermes-agent-and-picoclaw)** never run a command, whatever is
  granted. The result says why.
- **In chat**, every command asks first, with a warning that it runs unconfined, and no saved
  **Always** answers it. A command you approve gets the proxy settings only, so programs that
  honour them go through the gateway and others do not; the result says so.
- **A command you approved that way counts as having read web content** (above), so, with
  **After untrusted content** at **On** or **Strict**, the chat's later commands are not run
  at all: nothing on this machine could keep them off the network.

An **Always Deny** you gave still refuses the command without asking.

**Shell sandbox** is on by default, and only an administrator can switch it off; it has no
switch in Settings (see [The settings](#the-settings)).

### Turning confinement off

**Settings › Tools › Command network confinement** (shown to administrators only). It is
**on** by default. Turning it off asks you to confirm, because then every command an agent
runs can reach any host on any port directly, unaudited, outside your allowlist, the offline
setting and the data-loss checks. Only the command text itself is still checked. The rest of
the sandbox stays: commands still write only in their own folders, still cannot read your
secrets, and still cannot reach your gpg-agent or ssh-agent, container engines or the agent
gateways (OpenClaw, Hermes Agent with its gateways and dashboard, PicoClaw), which run
commands outside the sandbox for whoever reaches them.

1. Open **Settings › Tools** and find **Command network confinement**.
2. Turn the switch off. The card says what that exposes.
3. Choose **Turn off confinement**, or **Keep it on** to leave it as it was.

It takes effect at once, without **Save**. If the card says _This setting could not be read, so it
is not known whether commands are confined_, press **Retry**.

Two Linux cases are refused outright with confinement off, since the sandbox there cannot
close single ports or that kind of bus: a command, or an extension in the **Sandboxed**
sandbox, is not run while one of the agent gateways is installed or running, or on a
computer whose desktop message bus is of the older kind (started by `dbus-launch`, common
without systemd). Switch confinement back on there, or set the extension to **Sandboxed,
offline**.

Because C5 cannot see where an unconfined command connects, each one counts as having read
web content (above): with **After untrusted content** at **On** or **Strict**, after the
first command in a chat or run the later ones get no network after all. Turn confinement off only if your agents need direct connections (ssh to a server,
say) and you accept that.

## The gateways' own tools are off by default

OpenClaw, Hermes Agent and PicoClaw give their agents tools of their own — a command line,
web search, a browser — that run inside the gateway, where C5's approvals, the Guardian, the
data-loss checks and the audit trail never see them. Routing a gateway through the egress
gateway checks where those tools connect, not what they do: a routed command line still runs
commands nobody approved. So, on every installation and whatever your egress rules say:

- **OpenClaw**: C5 turns off OpenClaw's own shell, web and other network tools for every
  agent, checks that OpenClaw accepted the change, and does not send work to an agent that
  still has one. That includes starting sub-agents or new sessions: a sub-agent could pick
  any folder to work in, your home folder included, and from there change OpenClaw's
  settings or a shell start-up file. Agents can still list, wait for and cancel sub-agents
  that already exist. Its file tools (read, write, edit, apply patch) stay, bound to the agent's
  own workspace: C5 sets that in OpenClaw's settings too, and does not send work to an agent
  whose workspace is your home folder or holds OpenClaw's settings. Agents search, read the
  web and run commands through C5's own tools instead.
- **Hermes Agent and PicoClaw**: C5 can neither turn their own tools off nor check that they
  are off, so it uses them for chat only. Task steps, schedules, swarm hand-offs and C5's own
  background work go to the next coordinator in the list instead. When there is no other one, that
  work cannot run, and the administrators get one notification explaining why.
- **Cloud model providers' own web search** (OpenRouter's web plugin and `:online` models,
  OpenAI's search option) is removed from C5's requests, and models that only search the web
  are skipped.

Every chat or run handed to a gateway agent is also treated as having read untrusted content
from the start, even with OpenClaw's network tools off, because the agent can still read
files and memory it wrote earlier. The agent's card in **Fleet › Roster** says **Untrusted
from dispatch**, a Kanban card assigned to it carries a shield that explains the same when
you hover it, and a task's details show the same notice when its run was sent to one.

Only an administrator can lift this, by setting **Deny providers' native network tools** to
off (see [The settings](#the-settings)); that puts back exactly what C5 changed. What it
means for each gateway is in
[Native network tools](/c5/configuration/agent-gateways#native-network-tools).

If you allow a gateway its own shell, the rule against commands as root holds there too: C5 answers
a call with `sudo`, `su` or the like with a refusal, whatever the gateway's tool is called, as long
as the call holds the command in a field with a usual name, such as `command`, `cmd` or `script`.

## Routing the agent gateways

**Route agent gateways through C5** (Settings › Tools › Egress gateway) has three choices:

- **Auto** (the default): routes OpenClaw, Hermes Agent and PicoClaw through the egress
  gateway whenever an egress rule is on (data-loss checks, Network Containment, the
  offline posture, or **System Control** switched on), and leaves them direct when none is.
  The card says what Auto is doing right now and why.
- **On**: always route them.
- **Off**: never route them. Whatever of their own tools still runs then bypasses your
  egress rules.

With the gateways' own tools off by default (above), routing covers what still runs: chat
with Hermes Agent and PicoClaw, which use their own tools there; OpenClaw's own connections;
and every gateway's tools once an administrator turns that default off.

When routing starts, C5 configures each gateway to use the egress gateway for its outgoing
connections and records exactly what it changed, so when routing stops each gateway is
restored as it was. C5 asks before any change that would start or stop routing, because
OpenClaw restarts and its running turns are interrupted: press **Route and restart** or **Go
direct and restart**, or **Cancel**. **Auto** follows changes made elsewhere too: a data-loss mode,
**System Control** or **Zero-Trust Default** saved in Settings can start or stop routing, and a line
under the heading of that tab says so before you save.

- **OpenClaw** is restarted to pick up the change.
- **Hermes Agent**: C5 changes the Hermes settings file and notifies you to restart the
  Hermes gateway (`hermes gateway restart`); profile gateways that C5 starts pick it up on
  their next start.
- If the egress gateway stops or stops answering while gateways are routed through it, C5
  **switches them back to direct** so your agents keep working, alerts the administrators,
  and routes them again once it is back.

**Keep in mind what routing cannot do.** A program that ignores its proxy settings and makes
its own connections is not stopped: for example the shell commands and browsers that Hermes
Agent and PicoClaw run for their agents, and the Chrome that OpenClaw's browser tool launches
once its own tools are turned back on. Only `run_command` has its network confined by the
operating system.

## Checking HTTPS content (TLS inspection)

To apply the data-loss checks to HTTPS content, the gateway has to read it, which only works
for a program that trusts C5's own inspection certificate. C5 creates that certificate on
this machine and gives it **only to the programs it starts or configures**, never to your
system or your browser.

The setting has four values: **off**, **auto** (the default: inspect while the data-loss
checks are on), **on** and **required** (refuse HTTPS that cannot be inspected). Even when
it is on, only programs known to trust the certificate are inspected, so turning it on never
breaks a program that does not. Today that means the Hermes profile gateways C5 starts,
PicoClaw on Linux, and OpenClaw on macOS: while C5 inspects and routes OpenClaw, it restarts
OpenClaw's service trusting the certificate, and from then on inspects OpenClaw's own
requests, not the commands it runs. Commands agents run are inspected only with **on** or
**required**. SI model providers and a few services that refuse inspection are never
inspected.

## C5's tools for Hermes Agent and PicoClaw

Hermes Agent and PicoClaw cannot take C5's tools the way OpenClaw does. C5 can offer them
its tools through a local MCP server instead (off by default). An administrator turns it on
in **Settings › Tools**, on the **Egress gateway** card (**Serve C5's tools to Hermes and
PicoClaw (MCP)**), and says, for the main Hermes gateway, each Hermes profile or PicoClaw,
**which existing C5 agent it acts as**; only those are connected, and every tool call runs
with that agent's permissions and audit, like any other C5 tool call. These calls come from
inside a gateway C5 cannot see into, and nobody can answer a question from there, so:

- **A call that needs an approval is refused at once**, instead of waiting for an answer
  that cannot come, and a notification names the tool, so you can grant it to that agent in
  **Settings › Extensions** if the work should do it.
- **They are treated as having read untrusted content** from the first call: their commands
  get no network, and a blanket approval no longer covers their riskier actions (see
  [Permissions](/c5/security/permissions)).
- **Tasks they create belong to a person.** Under **Who owns the tasks it creates**, an
  administrator picks the C5 account that owns every task Hermes Agent or PicoClaw creates
  through C5's tools; only an enabled account can be chosen. With **Nobody (refuse task
  requests)**, the default, those task requests are refused.
- **A command needs a sandbox**: on a computer without one, it is never run
  ([above](#without-an-operating-system-sandbox)).

## The settings

All are administrator-only, and C5 refuses a change from anyone else or from a paired phone.
In **Settings › Tools**, **Command network confinement** has its own card, and the **Egress
gateway** card holds routing, the gateway itself, TLS inspection, the private destinations
and C5's tools over MCP (with who owns their tasks and which agent each one acts as). The
others have no control in Settings; they are stored settings an administrator changes.

The top of the **Egress gateway** card shows whether the gateway runs and how each agent gateway is
connected; **Refresh status** reads it again. The choices on the card save as you make them, except
two that you save yourself:

- **Private destinations allowed**: type one destination per line, then press **Save allowlist**.
  An entry C5 cannot use is named under the box.
- **Which C5 agent each gateway profile acts as**: choose a profile and an agent, press **Add**, then
  **Save mapping**. **Remove** takes one out, again with **Save mapping**. The gateways pick it up
  when they next start.

If you leave the tab with an allowlist or a mapping you have not saved, C5 asks first. An
organisation's policy can decide the **Gateway** setting, the **Shell sandbox** and the data-loss
mode; **Gateway** and the data-loss mode then show **Managed** and cannot be changed (see
[Managed configuration](/c5/configuration/enterprise-policy)).

| Setting | Values | Default | What it does |
| --- | --- | --- | --- |
| **Command network confinement** (`run_command_network_confinement`) | on, off | **on** | Confines the network of commands agents run, as above. |
| **Shell sandbox** (`terminal_sandbox_enabled`) | on, off | **on** | Runs every command an agent runs in the operating-system sandbox. Off, commands run unconfined: never in task runs, schedules or gateway calls, and in chat only after a warned approval. |
| **Egress gateway** (`egress_gateway_mode`) | off, auto, on | **auto** | `auto` runs the gateway while **Command network confinement** is on (the default, so commands can reach the web), while any of your egress rules is on (data-loss checks, Network Containment, System Control or offline), or while anything is routed through it. In Settings: **Gateway**. |
| **Route agent gateways through C5** (`egress_gateway_routing`) | on, auto, off | **auto** | Routes OpenClaw, Hermes Agent and PicoClaw through it; **auto** routes while an egress rule is on. |
| **Egress TLS inspection** (`egress_tls_inspection`) | off, auto, on, required | **auto** | Whether HTTPS content is inspected, as above. In Settings: **TLS inspection**. |
| **Egress private allowlist** (`egress_gateway_private_allowlist`) | addresses, address ranges, `host:port`, host names, `*.domain` | empty | Private destinations on your network that are allowed, such as an intranet server. In Settings: **Private destinations allowed**. |
| **Egress LLM provider hosts** (`egress_gateway_inference_hosts`) | host names | empty | Extra hosts treated as SI model providers. |
| **LLM hosts follow Network Containment** (`egress_gateway_inference_follows_containment`) | true, false | **false** | Holds model provider hosts to Network Containment and offline too. |
| **Egress no-inspect hosts** (`egress_gateway_no_inspect_hosts`) | host names | empty | Hosts never inspected. |
| **C5 tools over MCP** (`c5_mcp_host`) | off, on | **off** | Offers C5's tools to Hermes Agent and PicoClaw. In Settings: **Serve C5's tools to Hermes and PicoClaw (MCP)**. |
| **C5 MCP agent mapping** (`c5_mcp_host_agent_map`) | `root` (the main Hermes gateway), a Hermes profile name or `picoclaw` → an existing C5 agent | empty | Which C5 agent each one acts as. Nothing is connected without it. In Settings: **Which C5 agent each gateway profile acts as**. |
| **C5 MCP host owner** (`c5_mcp_host_owner_user_id`) | an enabled C5 account | nobody | Who owns the tasks Hermes Agent and PicoClaw create through C5's tools. With nobody, those task requests are refused. In Settings: **Who owns the tasks it creates**. |
| **Deny providers' native network tools** (`native_egress_deny_strategy`) | deny, off | **deny** | Keeps the gateways' own shell, web and other network tools off whatever your egress rules say, as [above](#the-gateways-own-tools-are-off-by-default). **off** puts back what C5 changed in OpenClaw's settings, lets Hermes Agent and PicoClaw take tasks and background work again, and leaves cloud providers' own web search in place. |

## What it does not cover

- HTTPS content from programs that do not trust the inspection certificate (OpenClaw on Linux
  and Windows, the commands OpenClaw runs, the main Hermes gateway, PicoClaw on macOS and
  Windows, MCP servers) is checked by destination only.
- Programs that ignore proxy settings, as listed under routing above.
- **Connected databases.** Databases do not speak HTTP, so these connections do not go through the
  gateway. C5 connects only to the host and port an administrator saved, never to a cloud's metadata
  address or to C5's own ports, and offline only to this computer and private networks. A SQL Server
  may pass C5 on to another host only within Azure SQL, or to a host the administrator named. See
  [Connecting a database](/c5/tools/databases).
- Your SI model providers are reachable under Network Containment and offline, so a prompt
  can carry data to a provider you configured.
- While routing is switched back after a failure, the gateways' traffic is direct; you are
  alerted.
- With confinement on and Network Containment and offline both off, a command can reach any
  service on this machine's `localhost` (except C5's own and the agent gateways') and any
  local socket except a container engine's or one that would run something for it (above).
  That is the price of keeping coding agents working.

## If you need to undo routing without C5

If C5 is not running and a gateway is still routed through the stopped egress gateway:

```sh
openclaw config set proxy.enabled false && openclaw gateway restart
```

For Hermes Agent, open `~/.hermes/.env`, delete the block between the two lines that mention
the C5 egress gateway, and run `hermes gateway restart`. `growther uninstall` also restores
both.

## Where to go next

- [Guardrails](/c5/security/guardrails) — Network Containment and the data-loss checks.
- [Permissions](/c5/security/permissions) — approvals, and what changes once work has read
  untrusted content.
- [Network and egress](/c5/configuration/network) — everything C5 itself connects to, and offline.
- [OpenClaw and Hermes](/c5/configuration/agent-gateways)
- [Audit trail](/c5/security/audit-trail)
