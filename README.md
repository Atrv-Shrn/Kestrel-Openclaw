# 🦅 Kestrel: the self-extending AI devops companion

> A personal coding and devops agent that lives on your machine, learns how you work, builds its own
> tools when it hits a wall, and hands every code change to a Claude Code sub-agent.

**Kestrel is a personal, self-extending devops and coding companion, built on
[OpenClaw](https://openclaw.ai).** It reads your repos for context, edits its own behavioral memory
as it learns your preferences, and never touches repo code itself: every change is delegated to a
Claude Code sub-agent. When it hits a task it can't do yet, it doesn't refuse, it equips itself or
builds the tool, then remembers it for next time.

## How it fits together

```mermaid
flowchart LR
    You["You"] <--> GW["OpenClaw Gateway"]
    GW <--> Agent["Kestrel<br/>(self-extending agent)"]
    Agent -->|"domain work → spawn by id"| Roster["8 engineering specialists<br/>subagents/&lt;name&gt;/"]
    Roster -->|"yield findings"| Agent
    Agent -->|"all code changes"| CC["Claude Code<br/>sub-agent"]
    Agent <--> WS[("workspace/<br/>memory · skills · scripts")]
    Agent -->|"reads for context"| Repos[("repos/<br/>your projects")]
    Agent <-->|"equips itself"| Ext["MCP servers · ClawHub<br/>· Context7"]
```

The agent itself never edits repo code. It reads, decides, and hands the actual change to a Claude
Code sub-agent, which it also spawns for any genuinely heavy or multi-step work. Everything Kestrel
*is* lives in its `workspace/`: its constitution, its memory, and its skills.

## Self-extending

Kestrel doesn't stop at the edge of what it can already do. When it's blocked, it works down a ladder
before ever asking you:

- **Equip itself.** It searches ClawHub for a skill, GitHub for an MCP server, and Context7 for
  up-to-date docs, installs what fits, and keeps going (`skills/self-equip`).
- **Build the tool.** If nothing exists, it writes a reusable script in `scripts/` instead of
  refusing. The tool is permanent and there the next time it comes up (`skills/script`).
- **Only then ask.** It comes back to you when it's genuinely blocked (a credential, an access grant,
  a decision only you can make), not before.

```mermaid
flowchart LR
    B["A task it<br/>can't do yet"] --> Q{"Tool or skill<br/>already exist?"}
    Q -->|yes| I["Install it<br/>(ClawHub · MCP · Context7)"]
    Q -->|no| S["Build a script<br/>(skills/script)"]
    I --> D["Task done ✓<br/>reusable next time"]
    S --> D
```

## Built around you

Kestrel learns how *you* work and does things your way. Its hard rules and standing instructions live
in `INSTRUCTIONS.md`, which it reads every session and appends to whenever you correct it (via
`skills/learn`). That's how it self-evolves: the corrections you give it once become permanent
behavior.

It keeps three kinds of memory, cleanly separated:

```mermaid
flowchart TB
    subgraph M [" "]
      direction LR
      F["🧾 Factual<br/><i>repos/</i><br/>your projects"]
      B["🧠 Behavioral<br/><i>INSTRUCTIONS.md</i><br/>what you taught it"]
      P["🛠️ Procedural<br/><i>skills/ + scripts/</i><br/>how it does things"]
    end
```

It's also careful about what it keeps: durable facts about you, your projects, or the machine go to
`MEMORY.md`, and a dreaming pass tidies that over time, so it stays sharp instead of hoarding noise.

## The skills

Kestrel ships with a small, sharp core, each skill a short procedure it runs on itself:

- **`learn`** routes every correction to the right memory file, so future sessions remember it.
- **`self-equip`** searches ClawHub, GitHub, and Context7 to unblock itself before asking you.
- **`script`** builds a reusable tool in `scripts/` when it can't do something yet, instead of
  refusing.
- **`sync-repo`** pulls the latest from whatever repos you've dropped into `repos/`.

New skills are added the same way: a single natural-language prompt to the `skill-creator` skill
turns *"I wish it could do X"* into a permanent, repeatable procedure.

## The engineering roster

Beyond its own skills, Kestrel fans engineering work out to **8 registered specialists** in
`workspace/subagents/`, each a complete Markdown agent spawned by name for its domain:

| Specialist | Does |
|---|---|
| **devops** 🔧 | shell/system ops, services, glue scripts |
| **infra** ⚓ | containers, cloud CLI, IaC, deploys |
| **ci-cd** 🚦 | pipelines, Actions, build/test/release |
| **code-review** 🔍 | diff/PR review, quality gates |
| **debugger** 🐛 | reproduce + root-cause, specs the fix |
| **test-runner** 🧪 | run suites, triage flakes, coverage gaps |
| **database** 🗃️ | migrations, schema, local DB ops |
| **security** 🛡️ | dependency/secret/vuln audits |

Specialists run commands and write glue scripts, but **never edit repo code and never spawn Claude
Code** — anything code-shaped comes back to the main agent, which owns the Claude Code path. Each
ships with its heartbeat **off**; enable any during first-run setup.

### Recommended MCP servers

Kestrel ships none (they're account/stack-specific and a bad one can crash the gateway). Install per
role as needed (`skills/self-equip`):

| Specialist | Suggested MCPs |
|---|---|
| devops | shell/process managers |
| infra | Docker · cloud CLI (AWS/GCP/Azure) · Terraform · Kubernetes |
| ci-cd | GitHub/GitLab · CI providers |
| code-review | GitHub PRs · linters |
| debugger | log aggregators · Sentry · Context7 |
| test-runner | coverage + test-framework tooling |
| database | Postgres/MySQL/SQLite MCP · migration tools |
| security | Snyk/Trivy · secret scanners · CVE feeds |

## Proactive checks (optional)

`HEARTBEAT.md` is a proactive loop that's **off by default**, since a personal agent shouldn't nag.
When you want it, add a check (is my side project up, any failed systemd units, disk below X) and
Kestrel runs it on a timer, staying silent unless something needs you.

## Deployment

Kestrel runs entirely **locally**, on any Linux box or WSL2. There's no cloud requirement: it lives
on your machine, next to your code.

## Installation

The cleanest way to apply Kestrel is on a **fresh OpenClaw install** (a clean `~/.openclaw/`), so its
config and workspace drop in without colliding with an existing setup.

**Prerequisites**

- OpenClaw installed, with a runnable gateway ([openclaw.ai](https://openclaw.ai)).
- A model provider configured for the `<PROVIDER>/<MODEL>` you pick (e.g. a local Ollama daemon, or
  any provider OpenClaw supports).
- The Claude Code CLI installed and authed, so Kestrel can delegate code changes to a sub-agent.

**Steps**

1. **Drop the config blocks into `openclaw.json`.** Open `~/.openclaw/openclaw.json` and place each
   block from this repo's `openclaw.json` where it belongs (`agents.defaults`, `gateway`, `plugins`,
   `session`, `tools`). On a fresh install you can use it almost as is.
2. **Fill in the placeholders.** Search the files for `<...>` and swap each for your real value
   (`<OWNER_NAME>`, `<USER>`, `<PROVIDER>/<MODEL>`, `<GATEWAY_TOKEN>`, …). Full list in
   [Configuration](#configuration).
3. **Copy the workspace in.** Copy everything under `workspace/` into `~/.openclaw/workspace/`. That's
   Kestrel's whole brain: its constitution, memory, and skills.

Start the gateway and you're live. On first run Kestrel walks through `BOOTSTRAP.md` to learn who you
are, then you delete that file.

---

## Repo structure

This repository is the **generalized, shareable config** behind Kestrel. Every personal or secret
value is a placeholder.

```
.
├── README.md            ← you are here
├── openclaw.json        ← engine config (model, gateway)
└── workspace/           ← copied into ~/.openclaw/workspace/
    ├── AGENTS.md          constitution (loaded every session + into every sub-agent)
    ├── SOUL.md            persona & values
    ├── IDENTITY.md        who the agent is (Kestrel)
    ├── USER.md            who you are (filled on first run)
    ├── INSTRUCTIONS.md    behavioral memory (learned rules)
    ├── MEMORY.md          durable facts
    ├── HEARTBEAT.md       optional proactive checks (off by default)
    ├── TOOLS.md           local environment notes
    ├── BOOTSTRAP.md       first-run identity script (delete after setup)
    ├── .env.example       template for secrets (copy to .env, never committed)
    ├── skills/            the agent's core skills
    ├── subagents/         8 engineering specialists (devops, infra, ci-cd, …)
    ├── repos/             working copies of your repos (contents git-ignored)
    └── scripts/           permanent tools the agent builds for itself
```

## Configuration

Everything personal or secret is a placeholder. Replace each before deploying:

| Placeholder | Meaning |
|---|---|
| `<OWNER_NAME>` | Who the agent works for (you) |
| `<USER>` | Host username in the workspace path |
| `<OS_ENVIRONMENT>` | Your host environment (e.g. `WSL2 Ubuntu 24.04`) |
| `<PROVIDER>/<MODEL>` | The model every session and sub-agent runs on |
| `<GATEWAY_TOKEN>` | Gateway auth token (generate your own) |

Real secrets never live in git: copy `workspace/.env.example` → `workspace/.env` (git-ignored) and
fill it in as you connect services.

---

*Built on [OpenClaw](https://openclaw.ai). Code changes delegated to
[Claude Code](https://claude.com/claude-code).*
