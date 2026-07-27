<div align="center">

# Metis CLI

**Bring the Metis agent runtime to terminals, scripts, and CI.**

[中文](README.md) · [Latest release](https://github.com/linyeping/metis-cli/releases/latest) · [Command contract](docs/command-contract.md) · [Metis source](https://github.com/linyeping/Metis)

</div>

Metis CLI is the headless distribution surface for Metis. Its source remains beside the shared agent runtime in the main Metis repository; this repository contains installation documentation, the stable command contract, and Windows CI-verified single-file releases without duplicating the backend.

## Install

1. Download `metis.exe` and `metis.exe.sha256` from the [latest release](https://github.com/linyeping/metis-cli/releases/latest).
2. Verify the SHA256 checksum.
3. Put `metis.exe` in a stable directory such as `%LOCALAPPDATA%\Programs\Metis CLI` and add that directory to the user PATH.
4. Run `metis --version` and `metis --help`.

The Windows x64 executable does not require a system Python or Node.js installation. It is not code-signed yet, so Windows SmartScreen may display a warning.

## Configure a model

Inject credentials through environment variables in automation:

```powershell
$env:METIS_LLM_BACKEND = "openai"
$env:METIS_LLM_BASE_URL = "https://api.example.com/v1"
$env:METIS_LLM_MODEL = "your-model"
$env:METIS_LLM_API_KEY = "your-api-key"
```

The CLI also reads non-secret settings from `~/.metis/config.json`, `~/.metis/settings.json`, and `<workspace>/.metis/settings.json`. On Windows, desktop and CLI share the current user's Credential Manager entry `Metis/LLM/API-Key`: save the API key once in desktop settings and it is available in the terminal without copying the secret into project files or model context. Environment variables and explicit configuration still take precedence.

## Run

Running `metis` in a real terminal opens the multi-turn TUI. A positional prompt becomes its first task. With `--attach`, the TUI reuses the active Metis desktop runtime, model configuration, and approval UI:

```powershell
metis
metis "Inspect this repository, then wait for my follow-up"
metis --attach
```

The TUI streams replies, tool activity, and todo/plan summaries. Embedded mode confirms sensitive tool actions in the terminal; attached mode waits for approval or rejection in desktop. Built-in commands are `/help`, `/sessions`, `/resume`, `/continue`, `/new`, `/workspace`, `/status`, `/clear`, and `/exit`.

Use `-p` for scripts, CI, or a single result. Stdin, `json`, and `stream-json` always keep the non-interactive contract:

```powershell
metis "Inspect this repository" -p --workspace . --permission-mode plan

"Run tests and summarize failures" | metis -p `
  --workspace . `
  --output-format stream-json `
  --permission-mode ask `
  --no-desktop
```

Every run is recorded in the same `~/.metis/session-state.db` used by desktop. You can inspect, export, and continue the same Chat, Cowork, Code, and CLI sessions from the terminal:

```powershell
metis sessions list
metis sessions show <id-or-prefix> --output-format json
metis sessions export <id-or-prefix> --format markdown --output session.md

metis --resume <id-or-prefix> "Continue this task"
metis resume <id-or-prefix> "Continue this task"
metis --continue "Continue the latest session"
```

Session IDs accept an exact value or unique prefix. A resumed run returns to the stored workspace unless `--workspace` explicitly overrides it.

When Metis desktop is running, the CLI can hand the task to that active runtime and use its model configuration, tool state, warm session, and approval UI:

```powershell
metis --attach "Inspect this project"
metis --attach --resume <id-or-prefix> "Continue"
metis --attach --continue "Continue the latest session"
```

An attached run waits for approval or rejection in the desktop app instead of immediately exiting with code `2`. The CLI does not scan ports: it discovers the desktop through a random token protected by the current-user ACL, then verifies the PID, instance ID, protocol, and event schema. Because `--attach` uses the desktop runtime configuration, model, permission, policy, tool-toggle, and max-turn overrides are rejected.

The same executable also exposes environment and sandbox diagnostics:

```powershell
metis doctor --output-format json
metis doctor --deep
metis sandbox status --output-format json
metis sandbox repair
```

- `text` renders human-readable replies and tool summaries.
- `json` emits one final `metis.cli_result.v1` object.
- `stream-json` emits one existing `metis.agent_event.v1` event per line.

A headless run never waits for an unavailable approval UI. It emits a redacted error and exits with code `2` when confirmation is required. See the [command contract](docs/command-contract.md) for all options and exit codes.

## Release provenance

The main Metis repository builds and verifies `metis.exe` on Windows, including shared credentials, session lifecycle, interactive TUI behavior, packaged attach/resume, stale-instance handling, and secret-leak checks. This repository mirrors only successful `CLI Windows` artifacts from the Metis `main` branch, rechecks SHA256, and creates or updates the corresponding release.

## License

[PolyForm Noncommercial 1.0.0](LICENSE) © 2026 linyeping. Free for personal and non-commercial use; commercial use requires written authorization.
