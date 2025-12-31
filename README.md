# Document-Driven Development Workflow (Claude Code)

This repository contains a standardized, engineering-focused workflow for collaborating with **Claude Code CLI**. It is designed to move away from "vibe coding" toward a rigorous **Documentation-Driven Development (DDD)** approach.

## Core Philosophy
1.  **Plan First**: Every change starts with an entry in an Implementation Plan.
2.  **Context-Rich**: Claude is explicitly directed to PRDs and UI designs before writing code.
3.  **Verification-Driven**: Mock data or tests are updated *before* the component implementation.
4.  **Automated Quality**: Linting and status updates are baked into the workflow.

## File Structure

```
.claude/
├── settings.json       # Permissions and Claude Code configuration
└── commands/           # Custom slash commands
    ├── task.md         # /task [ID] - Start a task from implementation plan
    └── finish.md       # /finish - Complete task with lint and commit

CLAUDE.md               # Project memory (read at session start)

workflow_docs/
├── SOP.md              # Standard Operating Procedure
├── ARCHITECTURE.md     # Architecture Decision Records
└── custom_prompts.md   # Prompt library for common scenarios
```

### 1. `CLAUDE.md` (Project Memory)
Claude reads this file at the start of every session. It defines:
- Project metadata and tech stack.
- Paths to the primary implementation plan and architecture docs.
- High-level coding standards and rules.

### 2. `.claude/settings.json` (Configuration)
Configures Claude Code CLI behavior:
- **Permissions**: Defines a global ignore list (`node_modules`, `build`, etc.) to save tokens and protect sensitive files.

### 3. `.claude/commands/` (Slash Commands)
Custom slash commands as Markdown files with YAML frontmatter:
- **`/task [ID]`**: Read implementation plan, locate task, check PRD/UI, prepare mock data.
- **`/finish`**: Run linter, update plan status, generate commit message.

### 4. `workflow_docs/` (Knowledge Base)
- **`SOP.md`**: The Standard Operating Procedure for daily development.
- **`ARCHITECTURE.md`**: An ADR (Architecture Decision Record) template to track design choices.
- **`custom_prompts.md`**: A library of optimized prompts for common scenarios.

## Setup for New Projects

1.  **Copy Files**: Copy `CLAUDE.md`, `.claude/`, and `workflow_docs/` to your project root.
2.  **Initialize**: Replace placeholders like `[PROJECT_NAME]`, `[TECH_STACK]`, and `[DOCS_DIR]` in all files.
3.  **Define Architecture**: Fill out `workflow_docs/ARCHITECTURE.md` with your project's technical decisions.
4.  **Start Coding**: Open Claude Code and use the slash commands.

## Common Commands

- `/task [ID]`: Claude reads the plan, PRD, and UI, then prepares the mock/verification layer.
- `/finish`: Claude runs linting, updates the plan status, and generates a structured commit message.

---
*Created to optimize the interaction between human developers and AI coding agents.*
