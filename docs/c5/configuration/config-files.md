---
title: Config files
description: Manage your keys, coordinator addresses, and settings in ~/.growther/config/c5.yaml.
order: 3
---

# Config files

Most of the time, you manage C5 through the web interface in **Settings**.

Behind the scenes, C5 keeps your API keys, local coordinator addresses, and bootstrap
settings in a single file on your computer:

```text
~/.growther/config/c5.yaml
```

On Windows that is `%USERPROFILE%\.growther\config\c5.yaml`. C5 creates the file the first
time it starts. It replaces the `~/.growther/.env` file of older versions.

## What is in `c5.yaml`

The file is organized into clear sections:

- **Core & System Settings** — Your license key seed and port. The home directory is **not**
  one of them: as a *setting*, `GROWTHER_HOME` in `c5.yaml` is ignored and C5 says so, because
  the home has to be known before this file can be found. It is resolved from the launcher
  environment and `home.json` instead. (One exception: a legacy `GROWTHER_HOME:` line in the
  *default* home's `c5.yaml` is still honoured once at boot and migrated into `home.json`.)
  Confirm what your install actually uses with `growther home show` — see
  [Where your data lives](/c5/configuration/data-location).
- **API & MCP Services** — Search tokens (Brave), GitHub access tokens, and chat integrations. `GITHUB_PERSONAL_ACCESS_TOKEN` is for the GitHub extension only. Backups to GitHub read another name, `GROWTHER_C5_GITHUB_TOKEN`: add it as a line of its own (see [Backups](/c5/security/backups)).
- **LLM Coordinators & Agent Platforms** — Base URLs and keys for local model runners like LM Studio, Ollama, and llama.cpp, and, if you set them, the addresses of the OpenClaw, Hermes and PicoClaw gateways (`OPENCLAW_GATEWAY_URL`, `HERMES_GATEWAY_URL`, `HERMES_DASHBOARD_URL`, `PICOCLAW_GATEWAY_URL`). A gateway address set here wins over the **Host** and **Port** on that gateway's card, which then cannot be edited. See [Local model servers and gateways](/c5/cli/environment#local-model-servers-and-gateways).
- **Cloud LLM Providers** — API keys for Anthropic, OpenAI, Google Gemini, AWS Bedrock, and others.
- **Custom Keys** — Any extra environment variables you add yourself.

Here is a short example of what it looks like:

```yaml
# --- 1. C5 Core & System Settings ---
PORT: "4299"

# --- 2. API & MCP Services ---
BRAVE_API_KEY: "BSAHohpa..."
GITHUB_PERSONAL_ACCESS_TOKEN: ""

# --- 3. LLM Coordinators & Agent Platforms ---
LMSTUDIO_BASE_URL: "http://127.0.0.1:1234/v1"
LMSTUDIO_API_KEY: ""
OLLAMA_BASE_URL: "http://127.0.0.1:11434/v1"
LLAMACPP_BASE_URL: "http://127.0.0.1:8080/v1"
OPENROUTER_API_KEY: ""

# --- 4. Cloud LLM Providers ---
ANTHROPIC_API_KEY: "sk-ant-api03-..."
OPENAI_API_KEY: ""
GEMINI_API_KEY: ""
```

## Changing the file

**API keys** go in this file. Settings has no field for them, except for LM Studio's token, which you can paste on its card in **Settings › Integrations** (see [If LM Studio asks for a token](/c5/configuration/lm-studio#if-lm-studio-asks-for-a-token)).

1. On the computer running C5, go to **Settings › Integrations** and click **Open Config**. The file opens in TextEdit on macOS, Notepad on Windows, and `nano` in a terminal window on most Linux desktops. Only an administrator can use this button. You can also open the file in any text editor yourself.
2. Find the line for your key, such as `OPENAI_API_KEY: ""`, and paste the key between the two quotation marks. If there is no such line, add one at the end in the same form: the name, a colon, a space, and the value in quotation marks.
3. Save the file.

The key names of every provider, and how to turn a provider on, are in [Adding a provider](/c5/configuration/model-providers#adding-a-provider).

**Addresses of local model servers** can be changed here, or on the server's card in **Settings › Integrations**: enter the **Base URL**, starting with `http://` or `https://`, and click **Save**. C5 refuses link-local addresses (`169.254.…`) and those of cloud metadata services. Only an administrator at the computer running C5 can do that. For LM Studio, Ollama and llama.cpp the address works with or without `/v1` at the end. The address of an Inferencer server is used exactly as written.

### Live updates (Hot reloading)

When you update a coordinator Base URL (like moving LM Studio or Ollama to another machine or port) or add an API key:

- C5 picks up the changes **immediately**.
- You do **not** need to restart the C5 server.
- A value C5 was given in its environment when it started wins over the same name in this file. See [Environment variables](/c5/cli/environment).
- The model scanner instantly uses your new address to find available models.
- Every other connection C5 makes to that server — health and latency checks, image checks — uses it too.
- To go back to the default address, clear the address on the server's card in **Settings › Integrations** and click **Save**. Deleting the line from this file is not enough: C5 can keep using the address until it restarts, and after that it uses the address stored in Settings, if one was saved on the card.
- A gateway address (`OPENCLAW_GATEWAY_URL` and the others) is never stored in Settings. Delete its line, and once C5 restarts it goes back to the **Host** and **Port** on that gateway's card, or the default.

When C5 writes to this file after you click **Save** in the app, it preserves your existing comments, blank lines, and custom keys.

## File permissions and security

Your `c5.yaml` file holds sensitive passwords and tokens. C5 saves it with owner-only (`0600`) permissions:

- Only your user account can read or write to it.
- Other user accounts on the same computer cannot open it.

> **Warning**
> Treat `c5.yaml` like a password file. Do not commit it to public version control or paste its contents into public messages.
> See [Local encryption](/c5/security/encryption).

## The CLI configuration file (cli.yaml)

Along with `c5.yaml`, C5 keeps your terminal log filter preferences in:

```text
~/.growther/config/cli.yaml
```

This file remembers which log categories (such as `agents`, `database`, `skills`, or `voice`) you
have toggled on or off while running the `growther` command.

- When you press a category hotkey in the terminal, C5 updates `cli.yaml` immediately.
- You can also edit `cli.yaml` in a text editor to choose which logs you want to see before starting C5.
- See [Log filtering](/c5/cli/log-filtering) for the full guide and list of categories.

## Where to go next

- [Log filtering](/c5/cli/log-filtering) — live category filtering and CLI hotkeys.
- [Model providers](/c5/configuration/model-providers) — how to connect cloud and local models.
- [Settings](/c5/configuration/settings) — a full map of the settings screen.
- [Guardrails](/c5/security/guardrails) — safety limits and network allowlists.
