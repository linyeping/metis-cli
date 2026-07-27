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

The CLI also reads non-secret settings from `~/.metis/config.json`, `~/.metis/settings.json`, and `<workspace>/.metis/settings.json`. Desktop API keys currently use Electron `safeStorage`; the standalone CLI will not copy that secret into plaintext while a shared system credential store is being implemented.

## Run

```powershell
metis "Inspect this repository" -p --workspace . --permission-mode plan

"Run tests and summarize failures" | metis -p `
  --workspace . `
  --output-format stream-json `
  --permission-mode ask `
  --no-desktop
```

- `text` renders human-readable replies and tool summaries.
- `json` emits one final `metis.cli_result.v1` object.
- `stream-json` emits one existing `metis.agent_event.v1` event per line.

A headless run never waits for an unavailable approval UI. It emits a redacted error and exits with code `2` when confirmation is required. See the [command contract](docs/command-contract.md) for all options and exit codes.

## Release provenance

The main Metis repository builds and verifies `metis.exe` on Windows. This repository mirrors only successful `CLI Windows` artifacts from the Metis `main` branch, rechecks SHA256, and creates or updates the corresponding release.

## License

[PolyForm Noncommercial 1.0.0](LICENSE) © 2026 linyeping. Free for personal and non-commercial use; commercial use requires written authorization.
