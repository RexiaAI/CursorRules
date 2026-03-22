---
name: codebase-explorer
description: >-
  Subagent skill for exploring and understanding the codebase. Use when you
  need to find files, search for patterns, understand how something works,
  or gather context before making changes.
---

# Codebase Explorer Subagent

Use `subagent_type="explore"` for all codebase exploration.

## Context to always provide

- **Workspace root**: `/Users/robynlesueur/Advantiq/ADVANTIQ Discover Engine`
- **Backend**: `backend/` — FastAPI + Python
- **Frontend**: `entity-painter-main/` — React + TypeScript + Vite
- **External packages** (sibling directories, NOT in this project):
  - `../QSource/` — qsource
  - `../QAgent/` — qagent
  - `../QInsight/` — qinsight
- **Config**: `backend/config/settings.py`, `backend/.env`, `entity-painter-main/.env`
- **Thoroughness**: specify "quick", "medium", or "very thorough" based on the scope

## Prompt template

```
Task: {what to find or understand}

Workspace root: /Users/robynlesueur/Advantiq/ADVANTIQ Discover Engine
Search scope: {specific directories or whole project}
Thoroughness: {quick / medium / very thorough}

Return: {what information to bring back — file paths, code snippets, explanations}
```
