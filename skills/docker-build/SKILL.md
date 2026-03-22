---
name: docker-build
description: >-
  Subagent skill for Docker operations: building images, debugging Dockerfile
  issues, and managing containers. Use for any Docker-related task.
---

# Docker Build Subagent

Use `subagent_type="shell"` for Docker commands, `subagent_type="generalPurpose"` if Dockerfile editing is also needed.

## Context to always provide

- **Workspace root**: `/Users/robynlesueur/Advantiq/ADVANTIQ Discover Engine`
- **Backend Dockerfile**: `backend/Dockerfile` — Python 3.13-slim-bookworm, multi-stage build
- **Frontend Dockerfile**: `entity-painter-main/Dockerfile` — node:18-alpine + nginx:1.27-alpine, multi-stage build
- **Backend base image**: `python:3.13-slim-bookworm`
- **Frontend base image**: `node:18-alpine` (build), `nginx:1.27-alpine` (runtime)
- **Backend system deps**: `msodbcsql18`, `libgssapi-krb5-2`, `libreoffice-core`, `default-jre-headless`
- **External packages**: `qagent`, `qsource`, `qinsight` installed from local wheels/dirs

## Prompt template

```
Task: {describe the Docker issue or build task}

Workspace root: /Users/robynlesueur/Advantiq/ADVANTIQ Discover Engine
Relevant Dockerfile: {backend/Dockerfile or entity-painter-main/Dockerfile}

Error (if any):
{paste error}

Investigate and fix the issue. Report back what was wrong and what was changed.
```
