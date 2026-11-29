---
name: pr
description: Use when the user wants to open a pull request or needs PR title and description copy for the current branch. Opens it with gh, or writes it to a file on request.
argument-hint: [--file]
allowed-tools: Bash(git status *) Bash(git diff *) Bash(git log *) Bash(git push *) Bash(gh pr *)
---

Write a PR title and description for the current branch.

## Mode

- **Default**: push the branch if it has no upstream, run `gh pr create`, and return the URL.
- **`--file`** (or "write it to a file"): write `pr-description.md` in the repo root as `# <title>` followed by the description, and return the path.

## Context

Base is the repo's default branch (ask if unclear). Read the commits and diff against it. Commits with a Claude `Co-Authored-By` trailer are AI-assisted. If you can't tell, ask. If none are, say so in the disclaimer.

## Title

Use the format in CLAUDE.md.

## Description

```
**AI Disclaimer**
This PR summary and description were written with the aid of Claude. The following commits were implemented with the aid of AI: <short SHAs, comma-separated>

---

<What the PR does and why, 2-4 sentences.>

<Architecture: only if a reviewer needs a non-obvious design decision explained. Usually omit.>

<Testing: always include. Be specific about automated tests and manual steps.>
```

- The AI Disclaimer is the only attribution. Append no other footer or session link.
- 3-5 paragraphs including the disclaimer. Synthesize; don't restate commit messages.
- Write for an engineer who knows the codebase but not this change.
- If an adequate description needs more than 5 paragraphs, stop and ask whether to write the long version or split the PR.
