# Claude Stow Package Style Guide

`claude/` is a stow package deploying to `~/.claude/` (global Claude Code config). Not to be confused with `.claude/`, this repo's project-level config.

## Layout

```
claude/.claude/
├── CLAUDE.md          # Loaded in every session. Keep it to rules that change behavior everywhere.
├── rules/<topic>.md   # Path-scoped rules (`paths:` frontmatter). Loaded only when matching files are touched.
├── skills/<name>/SKILL.md  # Workflows loaded on demand.
└── agents/<name>.md   # Subagents that benefit from a fresh context.
```

`~/.claude/settings.json` is machine-local and not managed here. `.gitignore` lists it as a guard against committing it by accident.

`~/.claude/skills/` is a real directory (it also holds unmanaged synced skills), so stow links each skill individually. Restow after adding a skill. `agents/` and `rules/` are linked as whole directories.

## Where guidance goes

- **CLAUDE.md**: applies to most sessions. Each rule should counter something the model would otherwise do. Don't restate default behavior.
- **rules/**: language- or file-type-specific conventions. Scope with `paths:`.
- **skills/**: a procedure for a specific task. The `description` decides when Claude loads it.
- **agents/**: work that needs an independent view or a broad exploration. Subagents already receive the global CLAUDE.md, so reference its rules instead of copying them.

State each rule in one place. Other files point to it.
