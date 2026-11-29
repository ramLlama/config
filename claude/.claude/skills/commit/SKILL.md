---
name: commit
description: Use whenever committing changes, whether asked directly or via /commit. Stages and commits with Conventional Commits. Pass --staged to commit only staged files; otherwise commits all changes.
argument-hint: [--staged]
allowed-tools: Bash(git add *) Bash(git commit *) Bash(git status *) Bash(git diff *) Bash(git log *)
---

Commit the current changes. Only commit when I've asked for it.

1. **Stage.** With `--staged`, commit only what is already staged. Otherwise stage all changes, including untracked files, by file name (not `git add -A`). Skip anything that looks like secrets and tell me.
2. **Message.** Use the format in CLAUDE.md. Match the repo's recent log style. Add a body only when the why isn't obvious from the diff.

Show the result with `git log --oneline -1`.
