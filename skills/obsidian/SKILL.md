---
name: obsidian
description: >
  Bridge to Obsidian CLI for vault graph intelligence. Use this skill whenever working in an
  Obsidian vault and you need to: query backlinks/connections between notes, search the vault using
  Obsidian's index, list or toggle tasks across files, check vault health (orphans, deadends,
  unresolved links), read/set frontmatter properties, check sync status, or query tags across the vault.
  Trigger when user says "vault health", "what links to", "open tasks", "backlinks", "orphans",
  "broken links", "unresolved", "tag usage", or asks about connections between notes.
---

# Obsidian CLI Bridge

This skill uses the Obsidian CLI (v1.12.4+) to access Obsidian's runtime — the graph, indexed search,
task aggregation, and properties — things that raw file I/O can't provide.

The CLI communicates with the running Obsidian instance. If Obsidian isn't running, commands will fail.
In that case, tell the user to open Obsidian and retry.

## When to Use This vs. Direct File I/O

| Need | Use |
|------|-----|
| Read/write file contents | Claude's Read/Write/Edit tools (faster, no dependency) |
| Find what links TO a file | `obsidian backlinks` (only Obsidian knows this) |
| Search across vault | `obsidian search` (indexed, faster than grep for large vaults) |
| List all open tasks | `obsidian tasks todo` (aggregates across all files) |
| Check vault connectivity | `obsidian orphans` / `deadends` / `unresolved` |
| Read/set frontmatter properties | `obsidian property:read` / `property:set` (validates YAML) |

## Command Reference

### Search & Discovery

```bash
# Full-text search (returns file paths + match context)
obsidian search query="search term" format=json
obsidian search:context query="search term" limit=10

# Backlinks — what links TO this file
obsidian backlinks path="path/to/file.md"
obsidian backlinks path="path/to/file.md" format=json

# Outgoing links FROM a file
obsidian links path="path/to/file.md"

# File outline (headings)
obsidian outline path="path/to/file.md"
```

### Tasks

```bash
# All incomplete tasks across vault
obsidian tasks todo
obsidian tasks todo format=json

# Tasks in a specific file
obsidian tasks path="path/to/file.md" todo

# Toggle a task (mark done/undone)
obsidian task path="path/to/file.md" line=15 toggle

# Count open tasks
obsidian tasks todo total
```

### Properties (Frontmatter)

```bash
# Read a property
obsidian property:read name="status" path="path/to/file.md"

# Set a property
obsidian property:set name="status" value="active" path="path/to/file.md"

# List all properties in vault
obsidian properties sort=count counts
```

### Vault Health

```bash
# Orphan files — no incoming links (potential dead weight)
obsidian orphans
obsidian orphans total

# Dead-end files — no outgoing links (missing connections)
obsidian deadends
obsidian deadends total

# Unresolved links — broken [[wikilinks]]
obsidian unresolved
obsidian unresolved verbose

# Sync status
obsidian sync:status
```

### Tags

```bash
# All tags with counts
obsidian tags counts sort=count

# Files with a specific tag
obsidian tag name="#some-tag" verbose

# Tags in a specific file
obsidian tags path="path/to/file.md"
```

### Daily Note

```bash
# Read today's daily note content
obsidian daily:read

# Append to daily note
obsidian daily:append content="- Quick capture from CLI"

# Prepend to daily note
obsidian daily:prepend content="## Priority override"

# Get daily note path
obsidian daily:path
```

## Context Gathering Patterns

Before executing commands that need vault context, use the CLI to gather intelligence:

```bash
# What's connected to a file?
obsidian backlinks path="some/file.md"

# All open tasks across vault
obsidian tasks todo

# Search scoped to a folder
obsidian search query="keyword" path="some/folder" format=json

# What's blocked?
obsidian search:context query="#blocked" limit=10
```

## CLI Binary Location

The Obsidian CLI ships with Obsidian 1.12.4+. Common locations:
- **macOS:** `/Applications/Obsidian.app/Contents/MacOS/obsidian`
- **Linux:** typically available as `obsidian` if installed via package manager
- **Windows:** check `%LOCALAPPDATA%\Obsidian\obsidian.exe`

If `obsidian` isn't in PATH, use the full path or ask the user where it's installed.

## Error Handling

If a CLI command returns an error about connection or "Obsidian is not running":
1. Tell the user: "Obsidian needs to be running for CLI commands. Open it and I'll retry."
2. Fall back to direct file I/O for reads/writes (which don't need Obsidian running).
