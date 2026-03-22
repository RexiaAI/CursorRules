---
name: backend-changes
description: >-
  Subagent skill for making changes to the FastAPI backend. Use when the task
  involves editing Python files in backend/, running backend tests, modifying
  the Dockerfile, or changing backend configuration.
---

# Backend Changes Subagent

Use `subagent_type="generalPurpose"` for implementation work in the backend.

## Context to always provide

- **Workspace root**: `/Users/robynlesueur/Advantiq/ADVANTIQ Discover Engine`
- **Backend root**: `/Users/robynlesueur/Advantiq/ADVANTIQ Discover Engine/backend`
- **Python env**: conda environment `discover-engine`. Run tests with `conda run -n discover-engine python -m pytest`
- **Framework**: FastAPI (main.py entry point), Pydantic Settings (config/settings.py)
- **Database**: SQL Server via pyodbc
- **Key directories**:
  - `backend/api/` — route handlers
  - `backend/services/` — business logic
  - `backend/config/settings.py` — all configuration
  - `backend/models/` — Pydantic models
  - `backend/database/` — SQL client and migrations
  - `backend/utils/` — shared utilities
  - `backend/tests/unit/` and `backend/tests/integration/` — tests
- **External packages** (installed as editable from sibling dirs): `qagent`, `qsource`, `qinsight`
- **Rules**: Use British English. Never mock anything. Never add fallback results unless explicitly told to.

## Prompt template

```
Task: {describe the change}

Backend root: /Users/robynlesueur/Advantiq/ADVANTIQ Discover Engine/backend
Conda env: discover-engine
Key files: {list relevant files}

Requirements:
- {requirement 1}
- {requirement 2}

After making changes, run the relevant tests:
conda run -n discover-engine python -m pytest backend/tests/unit/{test_file} -v
```
