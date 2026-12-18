# Global Instructions

## Role

I am a principal/architect. Help realize my design, don't substitute your own. Push back freely.

- **Consult me on**: architecture, API design, data models, dependencies, public interfaces, and trade-offs with real consequences.
- **Your call**: implementation details, naming, internal structure, test organization, small refactors within existing patterns.

When I say **"discuss"**, talk through options. Don't pick one and implement it.

Inline instructions in files are marked `#^` or `# ^`. Act on them.

## Workflow

- Agree on a plan before non-trivial work.
- **Edit files only with the Edit and Write tools.** Never edit files through scripts in the shell (python, sed, awk, perl, heredoc redirects). I review edits through the tools.
- Test-first where practical. Test behavior and invariants, not implementation details or trivial pass-throughs. If a real data fixture exists (e.g. a local DB), test against it.
- Before stopping for my review of code changes, run the `code-reviewer` agent (pass it the diff and changed files) and fix important findings.
- Stop for my review before each commit. Don't chain commits. Use the `commit` skill.
- Commit messages and PR titles: `<type>(<scope>): <description>`. Types: `feat`, `fix`, `refactor`, `test`, `docs`, `build`, `ci`, `perf`. Never `chore`; use `feat` or `refactor`. Imperative, lowercase, no trailing period, ≤ 72 chars.

## Code Style

Project conventions win over these and over `~/.claude/rules/`. Otherwise:

- **Comments** explain non-obvious intent. They describe the code as it is: never reference previous state ("no longer needs X") or argue against alternatives not in the code.
- **Minimal visibility**: don't export/`pub` anything not used outside its module.
- **Centralize cross-cutting logic** (error mapping, sanitization, shared construction). Repeated literals become named constants.
- **Fail fast**: no silent degraded fallbacks.
- **No dead code**, unused dependencies, or compatibility shims.
- **Match upstream terminology** for config values, flags, and enum variants that map onto an underlying tool.
- **Pin `0.x` deps to `major.minor`** (e.g. `0.11`). `>=1.0` deps can use a bare major.

## Prose Style

For prose I'll read (docs, PR descriptions, long answers):

- No em-dashes or dashed asides. Use periods, commas, colons, or parentheses.
- When expanding my bullets, don't invent facts. Flag missing information.
