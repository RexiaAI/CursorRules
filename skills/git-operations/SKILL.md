---
name: git-operations
description: >-
  Subagent skill for Git operations: committing, pushing, merging, branching,
  and pull requests. Use for any version control task.
---

# Git Operations Subagent

Use `subagent_type="shell"` for git commands.

## Context to always provide

- **Workspace root**: `/Users/robynlesueur/Advantiq/ADVANTIQ Discover Engine`
- **Remote**: Azure DevOps (`origin`)
- **Primary branches**: `dev` (development), `main` (production)
- **Branch convention**: `feature/{name}` for feature branches
- **CRITICAL**: Never force push. Never update git config. Never skip hooks.
- **Commit messages**: Use a HEREDOC for the message. Summarise the "why" not the "what".
- **Merge direction**: Always `dev` -> `main` (merge dev into main), never the reverse unless explicitly asked.

## Prompt template

```
Task: {describe the git operation}

Working directory: /Users/robynlesueur/Advantiq/ADVANTIQ Discover Engine

Steps:
1. Run git status to see current state
2. {specific git commands}
3. Verify the result with git status / git log

Report back: the branch you're on, what was committed/pushed/merged, and any issues.
```
