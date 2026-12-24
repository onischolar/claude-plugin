# Setup

How to get from nothing to a working `oni` connection. SKILL.md has the short Connect steps; this file has the detail.

## Install OniScholar Desktop

OniScholar Desktop is free and runs on macOS 13+ and 64-bit Windows 10/11. It bundles `oni` and its runtime; no Node.js install is needed.

When `oni` cannot be found, tell the user this Skill needs OniScholar Desktop and give them https://onischolar.com/desktop to download and install it. Continue once they have installed it and opened it once: run the Connect steps in SKILL.md again.

## Locate `oni`

| Where | Launcher |
| --- | --- |
| PATH | `oni` |
| macOS app | `/Applications/OniScholar.app/Contents/Resources/cli/oni` |
| Windows, default folder | `& "$env:LOCALAPPDATA\Programs\OniScholar\resources\cli\oni.cmd"` |
| Windows, custom folder | `<install folder>\resources\cli\oni.cmd` |

Every reference file writes plain `oni`; substitute the launcher you found. `oni version --json` confirms it runs without contacting Desktop.

## Connection

Desktop starts a local service when it opens (default `http://127.0.0.1:23120`) and writes the connection details to `agent.json` in its data folder, readable only by the user and removed when Desktop quits:

| OS | `agent.json` |
| --- | --- |
| macOS | `~/Library/Application Support/OniScholar/agent.json` |
| Windows | `%APPDATA%\OniScholar\agent.json` |
| Linux | `~/.config/OniScholar/agent.json` (or `$XDG_CONFIG_HOME/OniScholar/agent.json`) |

`oni` resolves the connection in this order and uses the first that applies:

1. `--url` and `--token` together
2. `ONI_URL` and `ONI_TOKEN` together
3. `--config <path>` or `ONI_CONFIG`
4. The `agent.json` above
5. `http://127.0.0.1:23120` with no token (every library command then fails with `ONI_TOKEN_MISSING`)

Half a pair (`--url` without `--token`, or one of the two variables) is an error. Only loopback addresses (`localhost`, `127.0.0.1`, `::1`) are accepted. In normal use, pass none of these: option 4 applies.

`oni status --json` reports `data.connected` (service reachable, API version matches), `data.authenticated` (token accepted; when `false`, `data.authError` says why), `data.baseUrl` and `data.connectionSource` (`argument`, `environment`, `config` or `default`).

## Remote and cloud agents

The local service accepts loopback connections only. An agent on another machine can still work on a library folder that is mounted or synced to it, but every `oni` command that talks to Desktop must run on the computer where Desktop is installed.
