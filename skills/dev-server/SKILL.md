---
name: dev-server
description: >-
  Subagent skill for starting/stopping dev servers. Use when the user asks
  to start or restart the frontend or backend.
---

# Dev Server Subagent

Use `subagent_type="shell"` for starting servers.

## Context to always provide

- **Workspace root**: `/Users/robynlesueur/Advantiq/ADVANTIQ Discover Engine`
- **Backend**: `cd backend && conda run -n discover-engine uvicorn main:app --reload --host 0.0.0.0 --port 8000`
  - Runs on port **8000**
  - Uses conda env `discover-engine`
- **Frontend**: `cd entity-painter-main && npm run dev`
  - Runs on port **8080** (or whatever Vite assigns)
- **IMPORTANT**: Backend and frontend are on DIFFERENT ports. Never start both on the same port.
- Set `block_until_ms: 0` for dev servers as they are long-running processes.

## Prompt template

```
Task: Start the {frontend / backend / both}

Working directory: /Users/robynlesueur/Advantiq/ADVANTIQ Discover Engine

Commands:
- Backend: cd backend && conda run -n discover-engine uvicorn main:app --reload --host 0.0.0.0 --port 8000
- Frontend: cd entity-painter-main && npm run dev

Use block_until_ms: 0 for these commands. Report back once they are running.
```
