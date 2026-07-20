# TOOLS.md — Local Notes

Skills define *how* things work. This file is for *your* specifics — the stuff unique to this
machine. Keep it short; update it as you learn your way around.

## Environment
- Host: `<OS_ENVIRONMENT>` (e.g. WSL2 Ubuntu 24.04), user `<USER>`.
- Workspace: ~/.openclaw/workspace (this folder).
- Code lives in repos/ — empty until a personal/side-project repo gets added.

## Where the tools are
Don't keep a hand-written list here — it goes stale. Look them up live:
- MCP servers + plugins: in openclaw.json (`mcp.servers` and `plugins.entries`). Source of truth.
- CLIs: on PATH. `command -v <name>` tells you if one exists.
- `claude` (Claude Code) is already installed and authenticated on this box — no fresh login
  needed. It's the sub-agent for all code edits (see AGENTS.md > Editing code).
- Skills: in skills/ (your own procedures); third-party ClawHub ones in skills/clawhub/.
- Sub-agents: eight engineering specialists in subagents/<name>/ (registered in openclaw.json →
  agents.list[]); each has its own skills/ that merges over the shared skills/.
- The one rule that never changes: repo code is edited only by the Claude Code sub-agent,
  never by you directly.

## Secrets
- All secrets live in workspace/.env, templated by .env.example. Starts empty — add entries as
  you get equipped with real services (skills/self-equip).
- Read them at runtime; never hard-code, echo, commit, or paste them into chat / sub-agent prompts.

## Related
Add hosts, the *locations* of tokens (never their values), and any service nicknames here as you
go.
