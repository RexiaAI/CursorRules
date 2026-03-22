---
name: frontend-changes
description: >-
  Subagent skill for making changes to the React/Vite frontend. Use when the
  task involves editing TypeScript/TSX files in entity-painter-main/, modifying
  UI components, hooks, pages, or frontend configuration.
---

# Frontend Changes Subagent

Use `subagent_type="generalPurpose"` for implementation work in the frontend.

## Context to always provide

- **Workspace root**: `/Users/robynlesueur/Advantiq/ADVANTIQ Discover Engine`
- **Frontend root**: `/Users/robynlesueur/Advantiq/ADVANTIQ Discover Engine/entity-painter-main`
- **Framework**: React + Vite + TypeScript + TanStack Query
- **UI library**: Shadcn UI + Tailwind CSS
- **Auth**: MSAL.js (Microsoft Entra ID / Azure AD with PKCE)
- **Key directories**:
  - `src/pages/` — page components
  - `src/components/` — reusable UI components
  - `src/hooks/` — custom React hooks
  - `src/config/` — app configuration
  - `src/integrations/` — API client and external integrations
  - `src/stores/` — state management
  - `src/types/` — TypeScript type definitions
  - `src/utils/` — utility functions
- **Build**: `npm run build` in entity-painter-main/
- **Docker**: multi-stage build, node:18-alpine, nginx:1.27-alpine
- **Rules**: Use British English. Never mock anything. Never add fallback results unless explicitly told to.

## Prompt template

```
Task: {describe the change}

Frontend root: /Users/robynlesueur/Advantiq/ADVANTIQ Discover Engine/entity-painter-main
Key files: {list relevant files}

Requirements:
- {requirement 1}
- {requirement 2}

After making changes, check for linter errors on modified files.
```
