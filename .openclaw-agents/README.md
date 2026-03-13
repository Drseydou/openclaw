# OpenClaw Multi-Agent Configuration — Dr Ahmed / Alchemyte Team

## Agents

| Agent        | ID          | Model           | Role                                       | Heartbeat |
|--------------|-------------|-----------------|--------------------------------------------|-----------|
| Alchemyte ⚗️ | `main`      | Opus 4.6        | Admin, orchestration, strategic decisions  | 2h        |
| DevAgent 🛠️  | `dev`       | Sonnet 4.6      | Code, debug, deploy, blockchain            | 4h        |
| Assistant ✨  | `assistant` | Haiku 4.5       | Quick tasks, research, reminders           | 30m       |
| ProfBio 🧬   | `profbio`   | Sonnet 4.6      | Biology courses, PPT, QCM                  | 6h        |
| SysAdmin 🖥️  | `sysadmin`  | Sonnet 4.6      | Servers, OpenClaw, n8n, APIs, optimisation | 1h        |

## Token Optimisation

- All agents use `lightContext: true` (minimal bootstrap, SOUL.md only)
- Assistant uses Haiku 4.5 (cheapest/fastest) for quick tasks
- Heartbeat intervals tuned per agent (frequent for assistant/sysadmin, rare for profbio)
- Cron `sessionRetention: 12h` to avoid storing stale sessions
- `maxConcurrentRuns: 2` to limit parallel token consumption

## File Structure

```
~/.openclaw/
├── openclaw.json              # Main config
├── cron-jobs/                 # Cron job storage
├── workspace-main/            # Alchemyte workspace
│   ├── SOUL.md
│   ├── AGENTS.md
│   ├── USER.md
│   └── IDENTITY.md
├── workspace-dev/             # DevAgent workspace
│   ├── SOUL.md
│   ├── AGENTS.md
│   ├── USER.md
│   └── IDENTITY.md
├── workspace-assistant/       # Assistant workspace
│   ├── SOUL.md
│   ├── AGENTS.md
│   ├── USER.md
│   └── IDENTITY.md
├── workspace-profbio/         # ProfBio workspace
│   ├── SOUL.md
│   ├── AGENTS.md
│   ├── USER.md
│   └── IDENTITY.md
└── workspace-sysadmin/        # SysAdmin workspace
    ├── SOUL.md
    ├── AGENTS.md
    ├── USER.md
    └── IDENTITY.md
```

## Adding/Modifying Agents

To add a new agent or change characteristics, tell Dr Ahmed's assistant in chat.
Configuration lives in `~/.openclaw/openclaw.json` and per-agent workspace directories.
