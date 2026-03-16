# Obsidian Vault Conventions

This is an Obsidian vault. All files you read and write MUST use Obsidian-flavored markdown so the vault builds a connected knowledge graph, not a pile of disconnected files.

## Wikilinks

Use `[[wikilinks]]` to connect files. This is how Obsidian builds its graph view and backlinks.

```markdown
[[path/to/file]]                    ← link to a file
[[path/to/file|Display Name]]      ← aliased link (custom display text)
[[path/to/file#Heading]]           ← deep link to a specific heading
```

**When to create links:**
- Any reference to another vault file should be a wikilink
- Connect related notes: daily notes → weekly plans, plans → goals, projects → related projects
- Link to source material when referencing it

**When NOT to link:**
- External URLs — use standard `[text](url)` markdown
- Paths to files outside the vault — use plain text
- Casual mentions that don't need navigation

## Reading Links — Follow the Graph

When you encounter `[[wikilinks]]` while reading a vault file, treat them as context pointers:
- If the linked file is relevant to the current task, **read it** to gather context
- Backlinks matter: if a file is linked from many places, those are the files where that topic is active
- Don't read every linked file blindly — use judgment based on the task at hand
- Never ignore a wikilink as plain text — it's a deliberate connection the user made

## Frontmatter

Every file should have YAML frontmatter with relevant properties. Obsidian indexes these for search, Bases, and filtering.

```yaml
---
type: note          # note, meeting, plan, review, project, reference, etc.
date: 2025-01-15    # ISO date
tags:               # optional, for categorization
  - some-tag
---
```

When reading a file with frontmatter, use the properties as context (type, status, dates, custom fields). When creating files, always include frontmatter appropriate to the content.

## Callouts

Use Obsidian callouts for content that needs visual emphasis:

```markdown
> [!note] Title
> Content here.

> [!tip] Title
> Content here.

> [!warning] Title
> Content here.

> [!important] Title
> Content here.
```

Built-in types: `note`, `tip`, `warning`, `danger`, `important`, `info`, `question`, `example`, `abstract`, `todo`, `success`, `failure`, `bug`, `quote`

You can also use custom callout types — they render as generic callouts but are semantically clear:

```markdown
> [!decision] Use PostgreSQL for the new service
> Evaluated Mongo vs Postgres. Postgres wins on joins and ACID guarantees.
```

## Tags

Use `#tags` for cross-cutting categorization that spans multiple files. Tags complement wikilinks — links connect specific files, tags group files by topic.

```markdown
- Task about backend work #backend
- This is #blocked waiting on API team
```

## Writing Rules

1. **Always use wikilinks** to connect to other vault files — never plain text paths
2. **Always include frontmatter** with at least `type` and `date`
3. **Follow existing conventions** — read nearby files to match the vault's style
4. **Preserve existing links** — when editing a file, don't remove wikilinks unless asked
5. **Use callouts** for decisions, warnings, blockers, or anything that needs to stand out
