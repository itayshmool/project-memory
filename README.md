# project-memory

A Claude Code skill for managing a local knowledge map of all your dev projects.

## What it does

Scans, catalogs, and tracks your `~/dev` projects in a single JSON file. Tracks:
- Project name, path, category, status, tech stack
- GitHub URL, deployed URL
- Local dev server ports and start commands
- Port conflict detection

## Installation

Copy `skill.md` into your Claude Code skills directory:

```bash
cp skill.md ~/.claude/skills/project-memory/skill.md
```

The skill expects a knowledge map file at `~/.claude/projects-knowledge-map.json`. Run `/project-memory add` to start building it, or generate one by scanning your dev directory.

## Commands

| Command | Description |
|---|---|
| `/project-memory` | List all projects by category |
| `/project-memory add` | Add a new project (auto-detects git, tech, ports) |
| `/project-memory search <query>` | Search projects by any field |
| `/project-memory update <path>` | Re-scan and refresh a project entry |
| `/project-memory stats` | Full statistics breakdown |
| `/project-memory ports` | Port allocation map with conflict warnings |
| `/project-memory stale` | Find inactive projects (60+ days) |
| `/project-memory cleanup` | Suggest archival candidates |

## Knowledge Map Schema

```json
{
  "version": "1.1",
  "last_updated": "2026-05-08",
  "owner": "itayshmool",
  "base_path": "~/dev",
  "categories": { ... },
  "projects": [
    {
      "name": "my-project",
      "path": "my-project",
      "category": "flagship",
      "status": "active",
      "tech": ["React", "TypeScript"],
      "description": "...",
      "github": "https://github.com/...",
      "deployed_url": "https://...",
      "last_active": "2026-05-08",
      "local_ports": [
        { "port": 3000, "service": "Express backend", "start": "npm run dev" },
        { "port": 5173, "service": "Vite frontend", "start": "npm run dev" }
      ]
    }
  ],
  "port_map": { ... },
  "stats": { ... }
}
```

## License

MIT
