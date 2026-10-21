# CLI Reference

`ali` is a single Click app installed as `ali` on `pip install octop`.
It is registered in `src/octop/cli/main.py`; commands are loaded
lazily from `src/octop/cli/registry.py`.

```
$ ali --help
Usage: ali [OPTIONS] COMMAND [ARGS]...

  Alienvador command-line interface.

Options:
  -v, --version           Show the installed ali version.
  --user TEXT             Default --user for subcommands (admin acting on behalf
                          of a user). [env: OCTOP_USER]
  --agent TEXT            Default --agent for subcommands. [env: OCTOP_AGENT]
  --json                  Emit machine-readable JSON for list-style commands.
  -h, --help              Show this message and exit.

Commands:
  acp        Run Alienvador agent as ACP server (stdio).
  admin      Admin commands.
  agent      Agent lifecycle commands.
  backup     Export and restore Alienvador backups.
  bridge     Manage remote Alienvador bridge peers.
  chat       [deprecated] Alias for `ali chats`.
  chats      Chat REPL and session management.
  cls        Configure and test Tencent Cloud CLS tracing.
  channel    Channel management commands.
  clean      Remove CLI state or wipe all of ~/.octop.
  completion Shell completion utilities.
  config     CLI state (base URL, defaults).
  cron       Cron job management commands.
  init       Bootstrap an Alienvador server install.
  migrate    Migrate an OpenClaw or Hermes Agent setup into an expert.
  models     Model catalog and active-model settings.
  plugin     Install and manage plugins.
  provider   Provider management (admin write).
  run        Run octop-server in the foreground.
  service    System service lifecycle (start/stop/restart/status).
  skills     Per-agent skill enable/disable.
  update     Check for and install a newer Alienvador release.
  user       User management commands.
  version    Show the installed ali version.
```

> **Tip.** Regenerate the per-subcommand listings below with
> `make docs-cli` (each `ali <cmd> --help` is captured to stdout).

## Global options

| Option | Env | Effect |
|--------|-----|--------|
| `--user NAME` | `OCTOP_USER` | Default `--user` for subcommands (admin acting on behalf of a user) |
| `--agent ID` | `OCTOP_AGENT` | Default `--agent` for subcommands |
| `--json` | — | Emit machine-readable JSON for list-style commands |
| `-v, --version` | — | Print version and exit |

## Transport layers

Alienvador commands pick one of these transports:

| Layer | When | Login? | Examples |
|-------|------|--------|----------|
| **Offline** (local DB only) | Need to read/write `~/.octop` without a running server | No | `init`, `backup`, `plugin`, `agent list`, `chats list/get/create/update/delete`, `cron list`, `user *`, `admin overview/audit`, `models presets/list/active`, `cls config`, `bridge list/get` |
| **Attach** (HTTP / WS) | Need a live `ali run` process (IM, streams, model pulls) | Yes (`ali user login`) | `chats send/repl`, `models ollama-*`, `skills enable/disable`, `provider test` |
| **Live channel status** | Query the running gateway | `OCTOP_ACCESS_TOKEN` | `channel status` |
| **Embedded** (in-process) | CLI boots `OctopServer` for a single command | No | `channel test/probe`, `ali acp`, `ali chats repl`, `ali chats send` (defaults to embedded), `ali agent create/from-expert/start/stop/reload` |
| **Embedded (bridge)** | In-process `BridgeManager` (no full server); CLI cannot keep the WS after exit | No | `bridge probe/create/patch/delete/connect/disconnect/agents` |

The dashboards and HTTP callers manage their own JWTs and do **not**
share `~/.octop/cli_state.json`.

## `ali cls`

Run `ali cls config` on the target machine under the Alienvador service account, using
the service's `OCTOP_HOME` (default `~/.octop`). It saves to the instance database
without a running server or an `OCTOP_ACCESS_TOKEN`. Restart Alienvador to apply the settings.

For a live update, explicitly pass `ali cls --server-url URL config ...`.
The `show`, `test`, and `create-api-key` commands also use HTTP. These operations
require an Alienvador access token with the `observability` permission. Set
`OCTOP_ACCESS_TOKEN` in scripts or enter it at the terminal prompt.
HTTP commands default to `http://127.0.0.1:8088` and support `OCTOP_SERVER_URL`.
Setting this variable alone keeps `config` local.

Deployments can also supply `OCTOP_AGENTOBS_ENABLED=1`, `CLS_ENDPOINT`,
`CLS_TOPIC_ID`, and `CLS_API_KEY` in the service environment or in
`$OCTOP_HOME/env` and restart Alienvador. This fallback takes effect when neither
CLS nor Langfuse is configured and enabled in the database.

```bash
ali cls config
ali cls config --new --region ap-guangzhou --app-name alienvador-prod
ali cls config --existing --region ap-guangzhou --topic-id YOUR_TRACE_TOPIC_ID
ali cls config --cls-endpoint ap-guangzhou.cls.tencentcs.com --cls-topic-id YOUR_TRACE_TOPIC_ID --cls-api-key YOUR_CLS_API_KEY
ali cls create-api-key --region ap-guangzhou --application-id agent-app-xxxx --name alienvador-key
ali cls show
ali --json cls test
```

The wizard offers a new application, an existing Trace Topic ID, or a selection
from the region's applications. The new-application flow reuses a matching name
and access type on a repeat run. Binding a known Topic ID works with either a
CLS API Key (`x-cls-apikey`, no CAM policy required) or push-only AK/SK
credentials. Enabling CLS switches an active Langfuse backend to CLS when Octop applies
the settings.

For API Key authentication, pass `--cls-endpoint`, `--cls-topic-id`, and
`--cls-api-key` (or set `CLS_ENDPOINT` and `CLS_API_KEY`, or pass
`--auth-mode api_key` and enter the key at the hidden prompt). `--cls-endpoint`
accepts a standard CLS domain (such as `ap-guangzhou.cls.tencentcs.com` or
`https://ap-guangzhou.cls.tencentyun.com/v1/traces`, automatically inferring the
region and public/internal network) or a custom OTLP URL. For Cloud API
keys, enter `SecretId` and `SecretKey` at the hidden prompts or supply
`TENCENTCLOUD_SECRET_ID` and `TENCENTCLOUD_SECRET_KEY` together. When both are
present without `--auth-mode`, `CLS_API_KEY` takes precedence (except with
`--new`, which requires Cloud API keys). Omitting credentials reuses the saved
credential for the chosen auth mode. Use `--access-type Langfuse|Agent`,
`--internal` / `--public`, and `--mask-content` / `--no-mask-content` to change
the saved options. For STS, use the server's CLS environment configuration,
including `TENCENTCLOUD_TOKEN`. Use `ali cls create-api-key` to call CLS
`CreateApiKey` for an application using saved or environment Cloud API keys.

`show` identifies the active backend and displays masked settings. `test` probes
the management API and the configured OTLP ingestion endpoint from the server.
Both use the server's environment when its active backend is `cls_env`.
`config` (`configure` is also accepted as an alias) saves to the database. When switching from environment-based
tracing, it retains the active region, access type, endpoint and masking options
and uses a saved or explicitly supplied long-lived credential pair. All three commands accept
the global `--json` option before `cls`. A failed probe exits with status 1.

## `ali init`

Bootstrap a fresh install (DB migrations, JWT secret, first admin).
Idempotent on the DB; pass `--force` to delete application state under `~/.octop` first. The install runtime (`venv/`, `bin/`) is kept.

```
Usage: ali init [OPTIONS]

  Bootstrap an Alienvador server (~/.octop dir, DB migrations, JWT secret, first admin).

Options:
  --admin-username TEXT       [env: OCTOP_ADMIN_USERNAME]
  --admin-password TEXT       [env: OCTOP_ADMIN_PASSWORD]
  --admin-display-name TEXT   [env: OCTOP_ADMIN_DISPLAY_NAME]
  --force                     Delete Octop data under ~/.octop. Keeps venv/ and bin/.
  --yes                       Skip all interactive prompts.
  -h, --help                  Show this message and exit.
```

## `ali run`

Start the FastAPI app in the foreground (delegates to
`octop.launch.run_foreground_blocking`).

```
Usage: ali run [OPTIONS]

  Start the Alienvador server (foreground; uvicorn).

Options:
  --host TEXT                 Override OCTOP_BIND_HOST.
  --port INTEGER RANGE        Override OCTOP_PORT (0-65535, 0 = OS-assigned).
  --reload / --no-reload      Enable uvicorn auto-reload (dev only).
  --ssl / --no-ssl            Enable HTTPS with a self-signed cert (or a real one).
  --certfile PATH             TLS certificate (PEM).
  --keyfile PATH              TLS private key (PEM).
  --log-level [debug|info|warning|error]
  -h, --help                  Show this message and exit.
```

## `ali service`

Install and manage the Alienvador system service. The backend is detected
automatically (systemd on Linux, launchd on macOS); the scope
(`user` vs `system`) can be forced via `--scope` or
`OCTOP_SERVICE_SCOPE`.

```
Usage: ali service [OPTIONS] COMMAND [ARGS]...

  Manage the Alienvador system service (systemd on Linux, launchd on macOS).

Commands:
  start     Install (if missing) and start the service.
  stop      Stop the service.
  restart   Restart the service.
  status    Print whether the service is installed / running / healthy.
```

`status` probes the HTTP health endpoint and prints journal/log hints
on failure.

On Linux, `start` and `restart` install a systemd drop-in
(`ali.service.d/10-nofile.conf`) with `LimitNOFILE=65535` (user
units are capped to the process hard rlimit so systemd cannot fail to
spawn). The main unit file is not rewritten unless it is missing or
you pass `--force-install`. `restart` always runs `systemctl restart`
even if writing the drop-in fails, so an upgrade that only restarts
still comes back. To undo: delete the drop-in, then
`systemctl daemon-reload && systemctl restart ali`.

## `ali user`

Local-DB user management. `login` requires a running server; the
rest are offline.

```
Usage: ali user [OPTIONS] COMMAND [ARGS]...

  User management commands (local DB; no server login required).

Commands:
  create    Create a new user.
  list      List all users.
  passwd    Reset a user's password (admin).
  role      Set a user's role.
  disable   Disable a user.
  delete    Delete a user.
  login     Login against a running server; stores JWT for optional remote HTTP attach.
```

## `ali agent`

Lifecycle and templates. Most commands boot an embedded
`OctopServer` to operate on the local DB without a remote round-trip.

```
Usage: ali agent [OPTIONS] COMMAND [ARGS]...

  Agent lifecycle commands.

Commands:
  create        Create a new agent.
  from-expert   Create an agent from a bundled expert template.
  list          List agents.
  use           Pin this agent as the default for subsequent commands.
  start         Start the agent runtime.
  stop          Stop the agent runtime.
  reload        Reload the agent runtime.
  delete        Delete the agent row (and runtime).
  experts       List bundled expert templates.
```

`create` and `from-expert` accept `--user` (admin only) to create
agents on behalf of another user. `use` writes the agent id into
`~/.octop/cli_state.json` so subsequent commands default to it.

## `ali chats`

Thread CRUD + interactive REPL. The REPL and `send` use an embedded
server (no separate `ali run` needed); `list` / `get` / `create` /
`update` / `delete` work fully offline against `~/.octop/octop.db`.

```
Usage: ali chats [OPTIONS] COMMAND [ARGS]...

  Thread list/history and interactive chat (CLI channel / local DB).

Commands:
  list        List conversation threads for an agent.
  get         Show message history for a thread.
  create      Start a new thread (/new equivalent).
  update      Rename or pin a thread.
  delete      Delete a thread.
  send        Send one message and stream the response.
  repl        Interactive chat REPL (embedded server + CLI gateway channel).
```

`ali chat` is a deprecated alias that prints a stderr warning and
forwards to `chats`.

## `ali bridge`

User-scoped Alienvador-to-Alienvador peer links (same surface as Dashboard **远程桥接**).
`--user` / pinned `default_user` selects the local owner. `--peer-user` is
the **remote** login. `probe` talks HTTP only; `create --connect` /
`connect` / `agents` verify the Bridge WebSocket then close it — start
`ali run` to keep a link alive (auto-reconnect).

```
Usage: ali bridge [OPTIONS] COMMAND [ARGS]...

  Manage remote Alienvador bridge peers (add / edit / probe / connect).

Commands:
  list        List saved bridge connections.
  get         Show one saved connection.
  probe       Test peer credentials (login + list experts).
  create      Add a peer (optional Bridge WS handshake).
  patch       Update name / notes / icon / credentials / auto-reconnect.
  delete      Delete a saved connection.
  connect     Dial and verify Bridge WS, then close the CLI session.
  disconnect  Mark a connection disconnected in the local DB.
  agents      Dial, list remote experts via the tunnel, then close.
```

`probe` without `CONNECTION_ID` requires `--url` and `--peer-user`.
`probe CONNECTION_ID` reuses the stored password when `--peer-password`
is omitted. `create` always needs the remote password: pass
`--peer-password` or type it at the hidden prompt.

## `ali channel`

Use `octop channel kinds` to discover available types, including installed channel
plugins. `list` shows the saved channels of one agent. The CLI and dashboard
share the built-in form fields and defaults in
`src/octop/infra/gateway/channels/catalog.json`.

```bash
octop --json channel kinds
octop channel describe telegram
octop --agent AGENT_ID channel config --kind telegram
octop --agent AGENT_ID channel list
octop --agent AGENT_ID channel get CHANNEL_ID
octop --agent AGENT_ID channel config --channel-id CHANNEL_ID
```

| Built-in kind | Manual credentials | QR binding |
|---|---|---|
| `weixin` | `bot_uin`, `token` or an `accounts` array | `bind weixin` |
| `qq` | `app_id`, `secret` | `bind qq` |
| `wecom` | `bot_id`, `secret` | `bind wecom` |
| `feishu` | `app_id`, `app_secret` | `bind feishu` or `feishu-setup --platform lark` |
| `yuanbao` | `app_key`, `app_secret` | `bind yuanbao` |
| `dingtalk` | `client_id`, `client_secret` | `bind dingtalk` |
| `telegram`, `discord`, `slack` | `bot_token` and platform-specific options | — |
| `whatsapp` | Cloud uses `access_token` and `phone_number_id`. WAHA and Evolution use `bridge_url` and optional `bridge_api_key` and `session_name`. | `bind whatsapp` for bridges |
| `xiaoyi` | `ak`, `sk`, `agent_id` | — |
| `mqtt` | `host` | — |

Run `octop --agent AGENT_ID channel bind dingtalk` to start a scan. Pass
`--channel-id CHANNEL_ID` to rebind an existing channel of the same kind.
DingTalk checks the connection before saving. The interactive `config` wizard
also offers manual entry, display settings, QQ group permissions, and an
optional probe. Cancelling the wizard does not save a partial channel.

Use `--config -` to read a JSON object from standard input and keep credentials
out of shell history. The following examples assume a private local JSON file.

```bash
octop --agent AGENT_ID channel probe --kind mqtt --config - < mqtt.json
octop --agent AGENT_ID channel create --kind mqtt --disabled --config - < mqtt.json
octop --agent AGENT_ID channel patch CHANNEL_ID --config '{"port":8883}' --enabled
octop --agent AGENT_ID channel test CHANNEL_ID
octop --agent AGENT_ID channel status CHANNEL_ID
octop --agent AGENT_ID channel delete CHANNEL_ID
```

`patch` merges nested objects and replaces supplied arrays. Omitted credentials
and masked values keep the stored secret. To clear an optional secret, set it to
`null` or an empty string in JSON. In the interactive editor, leave password
prompts blank to keep the saved value. `get` returns `secrets_set` paths and
omits secret values. JSON list output omits configuration.

`probe` uses an embedded gateway without saving. Add `--channel-id` to test a
partial draft against stored credentials. `test` checks the saved configuration.
Both can briefly open a platform connection. `status [CHANNEL_ID]` reads the
running server's live status with `OCTOP_ACCESS_TOKEN` (channels permission).
Use `OCTOP_SERVER_URL` or `--server-url` to override `http://127.0.0.1:8088`.
A missing runtime record indicates unknown connectivity. Other channel commands
use the local Alienvador installation.

## `ali cron`

Local DB cron management. `run-now` requires a running `ali run`
because the actual fire is dispatched through the live
`CronManager`.

```
Usage: ali cron [OPTIONS] COMMAND [ARGS]...

  Cron job management commands.

Commands:
  list        List cron jobs for an agent.
  create      Create a cron job.
  delete      Delete a cron job.
  run-now     Trigger a cron job immediately.
```

`create --trigger` accepts cron expressions (`"0 9 * * *"`) and the
`interval:N` / `date:ISO8601` aliases. A `date:` job runs once and
then disables itself, whether the run succeeds or fails. If the
server is down for more than 24 hours past that time and the job
never ran, it is marked `missed` and disabled. The row stays in the
list. `--task-type text` pushes the prompt verbatim; `--task-type
agent` (default) runs the LLM and pushes the reply. `--prompt` is
required, must be non-empty and ≤ 2000 characters.

## `ali provider`

Local DB provider CRUD. `test` requires a running server.

```
Usage: ali provider [OPTIONS] COMMAND [ARGS]...

  Provider management commands (local DB).

Commands:
  list      List providers.
  create    Create a provider.
  delete    Delete a provider.
  test      Ping the provider (requires running server).
```

## `ali models`

Provider presets and active model management.

```
Usage: ali models [OPTIONS] COMMAND [ARGS]...

  Model catalog and active-model settings.

Commands:
  presets       List built-in provider templates from octop-harness.
  list          List all resolved models across enabled providers.
  active        Show or set the global default model (admin).
  config        Interactively create a provider from presets and set the active model.
  ollama-list   List local Ollama models (requires a running server).
  ollama-pull   Pull a model via Ollama (requires a running server).
  ollama-rm     Remove a local Ollama model (requires a running server).
```

## `ali skills`

Per-agent skill enable / disable. All subcommands need a running
server (the dashboard's Skill Hub and bundled `~/.octop/skills/`
library are queried at boot).

```
Usage: ali skills [OPTIONS] COMMAND [ARGS]...

  Manage agent skills (enable / disable / list).

Commands:
  list      List skills for an agent.
  enable    Enable a skill for the agent.
  disable   Disable a skill for the agent.
  config    Show / edit the per-agent skills config.
```

## `ali admin`

Local DB admin operations. `rotate-jwt-secret` works without a
running server (it edits the SQLite secret row directly).

```
Usage: ali admin [OPTIONS] COMMAND [ARGS]...

  Admin commands (local DB).

Commands:
  overview             Show admin overview (user count, agent state distribution).
  audit                Show audit log entries.
  providers            Global (admin) providers.
  rotate-jwt-secret    Rotate the JWT secret directly via the local DB.
```

## `ali captcha`

Login captcha maintenance against the local database. Works fully offline
(edits the SQLite settings row directly) — the escape hatch for when a
misconfigured captcha provider (wrong keys, unreachable vendor, hostname
not allowlisted) locks everyone out of the dashboard, since the settings
UI itself requires login to reach.

```
Usage: ali captcha [OPTIONS] COMMAND [ARGS]...

  Login captcha maintenance against the local database.

Commands:
  reset    Clear stored captcha settings so login falls back to the slider default.
```

Boot-env captcha (`OCTOP_CAPTCHA_*`) is not touched by `reset` — unset
those in the environment file if they are the actual lockout cause.
Restart `ali run` (if already running) for the change to apply.

## `ali backup`

Export and restore Alienvador backups. Works fully offline.

```
Usage: ali backup [OPTIONS] COMMAND [ARGS]...

  Backup and restore database + local agent workspaces.

Commands:
  create     Create a backup archive (DB + workspaces + config).
  restore    Restore a backup archive into ~/.octop.
  auto       Automatic backup status and one-shot run.
```

### `ali backup auto`

Automatic backups are scheduled **inside** a running `ali run` process
(via the same system-job mechanism as TLS renewal). Configure in
`config.json` under `backup`, with env overrides
`OCTOP_BACKUP_AUTO_ENABLED`, `OCTOP_BACKUP_SCHEDULE`,
`OCTOP_BACKUP_RETENTION_COUNT`, or via the dashboard Backup settings.

```
Usage: ali backup auto [OPTIONS] COMMAND [ARGS]...

Commands:
  status  Print automatic backup settings from config.json.
  run     Create one automatic backup now and prune by retention.
```

Default schedule when enabled: `cron:0 4 * * *` (daily 04:00, server
timezone). Automatic archives are named `octop-auto-backup-*.tar.gz`;
retention only deletes those files and never touches manual
`octop-backup-*.tar.gz` archives.

## `ali update`

Check for and install a newer Alienvador release from the configured
channel (PyPI by default).

```
Usage: ali update [OPTIONS]

  Check for and install a newer Alienvador release.

Options:
  --check / --no-check     Only check; do not install.
  --channel TEXT           Release channel (pypi, testpypi, custom index).
  -h, --help               Show this message and exit.
```

## `ali plugin`

Install and manage third-party plugins (drop into `~/.octop/plugins/`).
The same plugin manager powers the dashboard's "Plugins" page.

Alienvador also **seeds bundled plugins** into `~/.octop/plugins/` during
`ali init` and every `ali run` start. They are listed in Admin →
Plugins but stay **globally disabled** until you turn them on. An id
already recorded in `config.json` → `bundled_plugins_seeded` is not
copied again after uninstall.

```
Usage: ali plugin [OPTIONS] COMMAND [ARGS]...

  Install and manage plugins.

Commands:
  list       List installed plugins.
  install    Install a plugin (local path or git URL).
  uninstall  Remove an installed plugin.
  reload     Reload all installed plugins without restart.
```

## `ali migrate`

Bring an existing OpenClaw or Hermes Agent setup into one Alienvador expert. The
source is read where it lives (`~/.openclaw`, `~/.hermes`, or `--from`) and is
never modified.

```
Usage: ali migrate openclaw [OPTIONS]
       ali migrate hermes [OPTIONS]

Options:
  --from DIRECTORY     Source home directory (default: auto-detect).
  --agent TEXT         Expert to migrate into.
  --user TEXT          Owner of the migrated connectors.
  --skip [models|files|skills|mcp|channels]
                       Leave one kind of content out (repeatable).
  --overwrite          Replace existing workspace files and skills, and the
                       default model.
  --dry-run            Show what would happen; write nothing.
  -h, --help           Show this message and exit.
```

| Section | OpenClaw | Hermes Agent | Lands in Alienvador as |
|---------|----------|--------------|-------------------|
| `models` | `models.providers`, `agents.defaults.model`, keys from `.env` / `env` / legacy `auth-profiles.json` | `model`, `providers` / `custom_providers`, keys from `.env` | Model providers and, when none is set yet, the default model |
| `files` | Workspace `AGENTS.md`, `SOUL.md`, `IDENTITY.md`, `USER.md`, `MEMORY.md`, `TOOLS.md`, `HEARTBEAT.md`, `memory/*.md` | `SOUL.md`, `memories/MEMORY.md`, `memories/USER.md` | Files in the expert's workspace |
| `skills` | `<workspace>/skills`, `~/.openclaw/skills` | `~/.hermes/skills` except the bundled ones | Workspace skills of the expert |
| `mcp` | `mcp.servers` | `mcp_servers` | Custom MCP servers of the acting user (stdio and streamable HTTP) |
| `channels` | `channels.*` for Telegram, Discord, Feishu, QQ, WeCom, DingTalk | The same platforms' variables in `.env` | Channels of the expert, **disabled** |

Nothing that already exists is replaced: a second run reports everything as
skipped. `--overwrite` replaces workspace files, skills and the default model;
providers, MCP servers and channels are never overwritten. Channels arrive
disabled so the old assistant and Alienvador do not both answer on the same bot —
stop the old one, then enable the channel.

Scheduled jobs, SSE-only MCP servers, OAuth-only model logins and platforms
Alienvador has no channel for are listed after the table and left behind. Start
with `--dry-run`; root `--json` prints the same report as JSON. The command
exits with status 1 when any item failed.

```text
$ ali --agent <id> migrate openclaw --dry-run
$ ali --agent <id> migrate hermes --from /srv/hermes --skip channels
```

Like `agent create`, the command boots a short-lived in-process server; if
`ali run` is already running, restart it afterwards to load the migrated
providers and channels.

## `ali acp`
Expose an Alienvador agent as a stdio JSON-RPC ACP server. Boots a
standalone `OctopServer` (reads `~/.octop`); does **not** require
`ali run` to be running.

```
Usage: ali acp [OPTIONS]

  Run Alienvador agent as ACP server (stdio).

Options:
  --agent TEXT   Agent to expose (default: OCTOP_AGENT or first agent).
  --debug        Log to stderr.
  -h, --help     Show this message and exit.
```

See [ACP integration](./acp.md) for the Zed setup example and the
runner object schema.

## `ali clean`

Reset CLI state, or delete Octop data under `~/.octop`. `--all` keeps the
install runtime (`venv/`, `bin/`). Destructive — read the help carefully.

```
Usage: ali clean [OPTIONS]

  Remove CLI state, or delete Octop data under ~/.octop (keeps venv/ and bin/).

Options:
  --state / --all       What to remove.
  --yes                 Skip the confirmation prompt.
  -h, --help            Show this message and exit.
```

## `ali config`

Inspect / edit `~/.octop/cli_state.json` (default base URL, user,
agent).

```
Usage: ali config [OPTIONS] COMMAND [ARGS]...

  CLI state (base URL, defaults).

Commands:
  show       Print the current CLI state.
  set-user   Pin the default --user.
```

## `ali completion` / `ali version`

```text
$ ali completion show bash   # dump a shell snippet
$ ali completion install     # append to ~/.zshrc / ~/.bashrc
$ ali version                # print the installed ali version
```

## CLI state file

`~/.octop/cli_state.json` stores:

```json
{
  "base_url": "http://127.0.0.1:8088",
  "token": null,
  "default_user": null,
  "default_agent": null
}
```

The path is exposed as `octop.cli.support.state.default_state_path()`
and can be overridden via `OCTOP_HOME`. Delete the file to log out
the CLI without hitting the server. The dashboard and HTTP callers
do not share this file — they manage their own tokens.
