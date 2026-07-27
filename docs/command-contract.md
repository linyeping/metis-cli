# Metis CLI command contract

This document describes the currently shipped headless and session contract. Source implementation: [`backend/cli`](https://github.com/linyeping/Metis/tree/main/backend/cli).

## Command surface

```text
metis [PROMPT]
  -p, --print
  --attach
  --output-format text|json|stream-json
  --workspace PATH
  --permission-mode ask|edit|plan|auto_guard|bypass|auto|read_only
  --allowed-tools a,b,c
  --policy FILE
  --backend NAME
  --base-url URL
  --model NAME
  --max-turns N
  --resume ID
  --continue
  --no-desktop
  --no-mcp
  --debug
  --version

metis resume ID [PROMPT]
metis sessions list [--limit N] [--archived] [--output-format text|json]
metis sessions show ID [--output-format text|json]
metis sessions export ID [--format json|markdown] [--output FILE]
metis doctor [--deep] [--output-format text|json]
metis sandbox status [--deep] [--output-format text|json]
metis sandbox repair [--output-format text|json]
```

Prompt input comes from the positional argument or stdin. The CLI runs one headless task and exits; an interactive TUI is not implied by omitting `-p`.

## Configuration precedence

```text
CLI flags
  > process environment (canonical METIS_* names before compatibility aliases)
  > <workspace>/.metis/settings.json
  > ~/.metis/settings.json
  > ~/.metis/config.json
  > Windows Credential Manager (API key only)
```

`--allowed-tools` can only reduce the exposed tool set. An explicit policy is merged with workspace permissions and does not bypass hard denies.

Desktop and CLI use the same current-user Credential Manager target, `Metis/LLM/API-Key`. The key is never included in diagnostic output, session exports, or model context.

## Sessions

CLI and desktop share `~/.metis/session-state.db`; there is no separate CLI history store. New CLI sessions use the Code surface. Resuming a desktop Chat, Cowork, or Code session preserves its surface and stored workspace unless `--workspace` is explicitly supplied.

Session lookup accepts an exact ID or a unique prefix. `--continue` selects the most recently updated active session. Tool activity is stored as typed transcript records rather than assistant messages.

Machine-readable session schemas are:

- `metis.cli_sessions.v1` for `sessions list`.
- `metis.cli_session.v1` for `sessions show`.
- `metis.session_export.v1` for JSON export.

## Desktop attach

`--attach` submits the task to the active production Metis desktop backend. Attached `--resume` and `--continue` are resolved against the desktop session library and preserve the normal `text`, `json`, and `stream-json` output contracts.

Discovery uses `%LOCALAPPDATA%\Metis\runtime\desktop-attach.json`; development uses a separate record. The record is protected for the current Windows user and contains a random token, PID, instance ID, protocol version, and event schema. The CLI does not scan ports and never writes the token to stdout or stderr. A stale or incompatible instance exits `3`.

Attached permission requests wait for the existing desktop approval UI. Because the desktop owns execution policy, `--attach` rejects `--permission-mode`, `--allowed-tools`, `--policy`, provider/model overrides, `--max-turns`, `--no-desktop`, and `--no-mcp` with exit `64`.

## Diagnostics

`doctor` is read-only; `--deep` adds active probes. `sandbox status` is also read-only. `sandbox repair` is the only diagnostic command that may change runtime state and must be invoked explicitly. JSON responses use the shipped versioned diagnostic schemas and redact credentials.

## Output

`stream-json` reuses `metis.agent_event.v1`; it does not define a second `{v,t,data}` protocol. `json` emits exactly one `metis.cli_result.v1` summary. Runtime diagnostics go to stderr so machine-readable stdout remains valid UTF-8.

## Exit codes

| Code | Meaning |
|---:|---|
| `0` | Success; the runtime emitted `done` |
| `1` | Task failure or incomplete run |
| `2` | Permission required in a non-interactive run |
| `3` | Provider, environment, sandbox, or runtime failure |
| `4` | Maximum turns exceeded |
| `5` | User cancellation |
| `64` | Argument, workspace, settings, or policy error |

On `permission_request`, the CLI emits the event in `stream-json`, closes the generator without resuming it, writes a redacted structured error to stderr, and exits `2`.

## Compatibility

The CLI and desktop release share the Metis product version. Event compatibility is governed by `metis.agent_event.v1`; consumers should ignore unknown additive fields and must not depend on generated `event_id` or timestamps.

TUI, SDK, and cost budgets are future surfaces and are intentionally absent from this contract.
