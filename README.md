# Document-Driven Development Workflow (Claude Code)

This repository contains a standardized, engineering-focused workflow for collaborating with **Claude Code CLI**, following [Anthropic's official best practices](https://www.anthropic.com/engineering/claude-code-best-practices).

## Core Philosophy: Explore → Plan → Code → Commit

> "Steps #1-#2 are crucial—without them, Claude tends to jump straight to coding a solution."
> — Anthropic Engineering

| Phase | Mode | Purpose |
|-------|------|---------|
| **Explore** | Plan Mode | Research codebase, read PRDs and mockups |
| **Plan** | Plan Mode | Design implementation with `ultrathink:` |
| **Code** | Normal Mode | Execute the approved plan incrementally |
| **Commit** | Normal Mode | Lint, update status, commit changes |

## Spec-Based Workflow (for Large Features)

For new projects or large features, use the interview-first approach:

```bash
# 1. Create minimal spec file
echo "# Feature: User Auth\n\n## Initial Ideas\n- OAuth2 login" > SPEC.md

# 2. Let Claude interview you (40+ deep questions)
> /interview SPEC.md

# 3. Start new session to execute (clean context)
claude --permission-mode plan
> Read @SPEC.md and create implementation plan
```

This ensures systematic requirement gathering before coding.

## File Structure

```
.claude/
├── settings.json       # Model (opusplan) and permissions
└── commands/           # Custom slash commands
    ├── interview.md    # /interview [spec] - Systematic requirement gathering
    ├── task.md         # /task [ID] - Start task from plan
    ├── finish.md       # /finish - Complete with lint & commit
    └── impl-plan.md    # /impl-plan [feature] - Create implementation plan

CLAUDE.md               # Project memory (read at session start)

workflow_docs/
├── SOP.md              # Standard Operating Procedure (detailed guide)
├── ARCHITECTURE.md     # Architecture Decision Records
└── custom_prompts.md   # Prompt library for common scenarios
```

## Quick Start

### 1. Enter Plan Mode
```
Press Shift+Tab twice → "⏸ plan mode on"
```

Or start with Plan Mode:
```bash
claude --permission-mode plan
```

### 2. Explore & Plan
```
> Read the auth module and explain how it works
> ultrathink: design a plan for adding OAuth2 support
```

### 3. Exit Plan Mode & Implement
```
Press Shift+Tab → Returns to normal mode
> /task 1
```

### 4. Finish & Commit
```
> /finish
```

## Model Configuration

This workflow uses `opusplan` model (configured in `.claude/settings.json`):
- **Plan Mode**: Uses Opus for superior reasoning
- **Execution Mode**: Automatically switches to Sonnet for efficient coding

## Slash Commands

| Command | Description |
|---------|-------------|
| `/interview [spec]` | Systematic requirement gathering via Q&A |
| `/impl-plan [feature]` | Create implementation plan for a feature |
| `/task [ID]` | Start implementing a task from the plan |
| `/finish` | Run linter, update status, generate commit |

## Setup for New Projects

1. **Copy Files**: Copy `CLAUDE.md`, `.claude/`, and `workflow_docs/` to your project root
2. **Configure CLAUDE.md**: Update tech stack and common commands for your project
3. **Configure Architecture**: Fill out `workflow_docs/ARCHITECTURE.md` with your decisions
4. **Start**: Run `claude --permission-mode plan` to begin exploring

## References

- [Claude Code Best Practices](https://www.anthropic.com/engineering/claude-code-best-practices)
- [Plan Mode Documentation](https://code.claude.com/docs/en/common-workflows#how-to-use-plan-mode)
- [Model Configuration](https://code.claude.com/docs/en/model-config)

---
*Optimized for the Explore → Plan → Code → Commit workflow.*
