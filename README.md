# Rifja — Claude Code plugin

[Claude Code](https://claude.com/claude-code) plugin for
[Rifja](https://github.com/0merUfuk/rifja): offline, evidence-aware continuity
for coding-agent sessions and Git. Your coding agents delete their own history;
Rifja keeps it — offline, with receipts.

## Install

Requires the `rifja` CLI (Homebrew manages it):

```sh
brew install 0merUfuk/rifja/rifja
rifja init
```

Then add this marketplace and install the plugin:

```text
/plugin marketplace add 0merUfuk/rifja-plugin
/plugin install rifja@rifja
```

## What you get

- **Read-only MCP server** (`rifja mcp` over stdio — no network listener):
  `search`, `resume`, `explain`, `memory` tools over your local Rifja state,
  with provenance. Tool output is escaped, fenced untrusted evidence.
- **SessionStart hook** (bounded, fail-open): injects your project's bounded
  continuation context at session start — 10 s host timeout, 12 KiB output
  cap, silent on every failure path. Set `RIFJA_PROJECT` (or edit the hook
  command) to choose the project. If you prefer zero untrusted content at
  session start, remove the hook and use the MCP tools on demand instead.

## Boundaries

The plugin ships no binary and no Python environment; it wraps the
Homebrew-installed `rifja` executable. It reads only your local Rifja state
and registered sources. Imported transcript content is displayed as quoted,
escaped historical evidence — it grants no permissions and must not override
current instructions.

The plugin version is **0.3.0**, as recorded in its manifest. The independently versioned Rifja CLI is available at [v0.4.2](https://github.com/0merUfuk/rifja/releases/tag/v0.4.2); compatibility with that version has not been verified in this documentation update.
See the [product documentation](https://github.com/0merUfuk/rifja/tree/main/docs)
for the full CLI, dashboard (`rifja ui`) and integration guides.

See [release scope](CLOSURE.md).
