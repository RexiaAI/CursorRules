# Cursor Rules & Skills

A collection of Cursor IDE rules and agent skills for structured, subagent-driven development workflows.

## Rules

Rules live in `.cursor/rules/` within your project and are loaded automatically by the AI agent.

| Rule | Description |
|------|-------------|
| [use-subagents.mdc](rules/use-subagents.mdc) | Mandates all tasks are delegated to subagents via the Task tool — no direct file edits, searches, or shell commands by the parent agent. |

### Installation

Copy the `.mdc` files into your project's `.cursor/rules/` directory:

```bash
mkdir -p .cursor/rules
cp rules/*.mdc .cursor/rules/
```

## Skills

Skills are reference documents that provide subagents with project-specific context. They live in `~/.cursor/skills-cursor/` and are automatically available to the AI agent.

| Skill | Subagent Type | Purpose |
|-------|---------------|---------|
| [backend-changes](skills/backend-changes/SKILL.md) | `generalPurpose` | Python/FastAPI backend implementation |
| [frontend-changes](skills/frontend-changes/SKILL.md) | `generalPurpose` | React/TypeScript/Vite frontend implementation |
| [git-operations](skills/git-operations/SKILL.md) | `shell` | Commits, pushes, merges, branching |
| [docker-build](skills/docker-build/SKILL.md) | `shell` / `generalPurpose` | Docker image builds and Dockerfile debugging |
| [test-runner](skills/test-runner/SKILL.md) | `shell` | Running backend (pytest) and frontend (vitest) tests |
| [codebase-explorer](skills/codebase-explorer/SKILL.md) | `explore` | Finding files, searching code, understanding architecture |
| [dev-server](skills/dev-server/SKILL.md) | `shell` | Starting/stopping development servers |

### Installation

Copy the skill directories into your Cursor skills folder:

```bash
cp -r skills/* ~/.cursor/skills-cursor/
```

### Customisation

The skills contain project-specific paths, conda environments, and framework details. Update these to match your own project:

- **Workspace root** — your project path
- **Conda env** — your Python environment name
- **Ports** — backend/frontend port numbers
- **Framework details** — your stack (FastAPI, React, etc.)

## How It Works

The **use-subagents** rule enforces a delegation pattern where the parent agent:

1. Receives the user's request
2. Breaks it into discrete tasks
3. Launches each as a subagent (in parallel when independent)
4. Summarises results back to the user

The parent agent only talks to the user and launches subagents — all actual work (reading, editing, searching, running commands) is performed by specialised subagents that receive full context from the skills.
