# Project Memory - Knowledge Map Manager

Manage the project knowledge map at `~/.claude/projects-knowledge-map.json`.

## Usage

- `/project-memory` - Show summary of all projects by category
- `/project-memory add` - Add a new project to the knowledge map
- `/project-memory search <query>` - Search projects by name, tech, or category
- `/project-memory update <project-path>` - Update an existing project entry
- `/project-memory stats` - Show statistics
- `/project-memory stale` - Show projects not updated in 60+ days
- `/project-memory cleanup` - Suggest projects to archive
- `/project-memory ports` - Show port allocation map and conflicts

## Behavior

### On invocation with no args (or "show" / "list"):
1. Read `~/.claude/projects-knowledge-map.json`
2. Display a concise summary grouped by category, showing: name, path, status, tech stack, last active date
3. Show category counts at the end

### On "add" (with optional args):
1. Ask for: project name, path (relative to ~/dev), category, tech stack, description, GitHub URL (optional), deployed URL (optional)
2. If the path exists on disk, auto-detect: git remote, last commit date, package.json info, tech stack
3. Auto-detect local ports: scan package.json scripts, .env files, config files (vite.config.*, next.config.*, etc.) for port numbers. Add as `local_ports` array with objects: `{ port, service, start, env_var?, transport? }`
4. Add the entry to the projects array in the JSON
5. Update the `port_map` at root level if the project has ports
6. Update the stats section
7. Set `last_updated` to today's date
8. Confirm the addition

### On "search <query>":
1. Search across: name, path, tech array, category, description, notes
2. Return matching projects with full details

### On "update <project-path>":
1. Find the project by path
2. Re-scan the directory on disk for current state (git info, package.json, etc.)
3. Merge updated fields into the existing entry
4. Set `last_updated` to today

### On "ports":
1. Display the `port_map` from the JSON as a formatted table
2. Highlight conflicts (ports used by multiple projects)
3. Show which projects have no port (static sites, docs, CLI tools, stdio MCP servers)

### On "stats":
1. Show full statistics: by category, by tech, by status, active vs inactive, with/without git, with/without README, port usage

### On "stale":
1. List projects whose `last_active` date is more than 60 days ago or "unknown"
2. Suggest reviewing or archiving them

### On "cleanup":
1. Identify: projects with no git, no README, no package.json, status inactive
2. Suggest candidates for archiving or deletion
3. Never delete anything - only suggest

## Categories

Available categories:
- `flagship` - Main products actively developed and deployed
- `ai-agents` - Multi-agent swarms, AI orchestration
- `wix-work` - Wix employment and platform projects
- `mcp-tools` - MCP servers and developer tools
- `games` - Interactive games
- `websites` - Static sites, personal pages, client sites
- `chrome-ext` - Browser extensions
- `education` - Training materials, courses
- `experiments` - POCs, prototypes, early-stage
- `archive` - Old, dormant, or superseded
- `meta` - Parent folders, configs, organizational

## File Location

Knowledge map: `~/.claude/projects-knowledge-map.json`

## Important Rules

- Always read the JSON file before modifying it
- Always update the `last_updated` field at the root when making changes
- Always recalculate `stats` after adding/removing projects
- When auto-detecting, prefer git data over manual input
- Never delete projects from the map without explicit user approval - mark as `archive` instead
