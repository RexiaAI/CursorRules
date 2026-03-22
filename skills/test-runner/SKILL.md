---
name: test-runner
description: >-
  Subagent skill for running tests. Use when you need to run backend Python
  tests or frontend tests.
---

# Test Runner Subagent

Use `subagent_type="shell"` for running tests.

## Context to always provide

- **Workspace root**: `/Users/robynlesueur/Advantiq/ADVANTIQ Discover Engine`
- **Backend tests**: `conda run -n discover-engine python -m pytest backend/tests/ -v`
  - Unit tests: `backend/tests/unit/`
  - Integration tests: `backend/tests/integration/`
  - Specific file: `conda run -n discover-engine python -m pytest backend/tests/unit/{file} -v`
- **Frontend tests**: `cd entity-painter-main && npx vitest run`
- **Rules**: NEVER mock anything. Use real services.

## Prompt template

```
Task: Run {backend unit / backend integration / frontend / specific} tests

Working directory: /Users/robynlesueur/Advantiq/ADVANTIQ Discover Engine

Command: {exact test command}

Report back: number of tests passed/failed, and full output of any failures.
```
