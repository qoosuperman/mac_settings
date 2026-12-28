---
description: Review uncommitted changes using Codex CLI (not MCP). Codex autonomously explores the entire project.
argument-hint: [--base <branch>] [--title "<text>"] [--prompt "<text>"]
allowed-tools: Bash(bash:*), Bash(codex review:*), Bash(git:*), Read, Grep, Glob
---

⚠️ **Must read and follow the skill below before executing this command:**

@skills/codex-cli-review/SKILL.md

## Context

- Git status: !`bash -c 'git status -sb'`
- Changed files: !`bash -c 'git diff --name-only HEAD 2>/dev/null | head -10'`

## Task

Use Codex CLI to review uncommitted changes.

### Arguments

```
$ARGUMENTS
```

### Execute

Follow the skill to choose the mode from the arguments, then run `codex review` directly.

## Output

Use the report format defined in the skill.

## Examples

```bash
# Review uncommitted changes
/codex-cli-review

# Compare with main branch
/codex-cli-review --base main

# With title
/codex-cli-review --title "Feature: User Auth"

# Custom review prompt
/codex-cli-review --prompt "Focus on security and performance"
```
