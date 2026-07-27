# Metis CLI command contract

This document describes the currently shipped P0 contract. Source implementation: [`backend/cli`](https://github.com/linyeping/Metis/tree/main/backend/cli).

## Command surface

```text
metis [PROMPT]
  -p, --print
  --output-format text|json|stream-json
  --workspace PATH
  --permission-mode ask|edit|plan|auto_guard|bypass|auto|read_only
  --allowed-tools a,b,c
  --policy FILE
  --backend NAME
  --base-url URL
  --model NAME
  --max-turns N
  --no-desktop
  --no-mcp
  --debug
  --version
```

Prompt input comes from the positional argument or stdin. P0 always runs one headless task and exits; an interactive TUI is not implied by omitting `-p`.

## Configuration precedence

```text
CLI flags
  > process environment (canonical METIS_* names before compatibility aliases)
  > <workspace>/.metis/settings.json
  > ~/.metis/settings.json
  > ~/.metis/config.json
```

`--allowed-tools` can only reduce the exposed tool set. An explicit policy is merged with workspace permissions and does not bypass hard denies.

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

TUI, sessions, `doctor`, `--attach`, SDK, and cost budgets are future surfaces and are intentionally absent from this P0 contract.
