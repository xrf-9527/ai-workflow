# Claude Code Workflow SOP (Standard Operating Procedure)

This document outlines the **Explore → Plan → Code → Commit** workflow, following Anthropic's official best practices.

## Overview: Why Plan Mode Matters

> "Steps #1-#2 are crucial—without them, Claude tends to jump straight to coding a solution."
> — Anthropic Engineering Best Practices

Plan Mode separates research from execution, enabling safer and more thorough development.

---

## Phase 1: Explore (Research)

**Goal**: Understand the codebase and requirements before making changes.

### Activate Plan Mode
```
Press Shift+Tab twice → Shows "⏸ plan mode on"
```

Or start a new session in Plan Mode:
```bash
claude --permission-mode plan
```

### What to do
- Read relevant files, PRDs in `[DOCS_DIR]/`, and UI mockups
- Ask Claude to explain existing patterns
- Identify dependencies and potential risks

### Example prompts
```
> Read the authentication module and explain how sessions are managed.
> What files would be affected if we add OAuth2 support?
```

---

## Phase 2: Plan (Design)

**Goal**: Create a detailed implementation plan before writing code.

### Use Extended Thinking for Complex Decisions
```
> ultrathink: design a migration plan for adding OAuth2 authentication
```

### Iterate on the Plan
- Ask clarifying questions
- Request alternatives
- Validate assumptions

### Example prompts
```
> What are the tradeoffs between JWT and session-based auth?
> Create a step-by-step plan for implementing this feature.
> What about backward compatibility with existing users?
```

### Optional: Save the Plan
```
> Write this plan to docs/plans/oauth2-migration.md
```

---

## Phase 3: Code (Implementation)

**Goal**: Execute the approved plan incrementally.

### Exit Plan Mode
```
Press Shift+Tab → Returns to normal mode
```

### Use Task Commands
```
/task [ID]   → Start implementing a specific task from the plan
```

### Best Practices
- Implement one step at a time
- Verify each step before moving on
- Use mock data in `mock/` for frontend-only development

---

## Phase 4: Commit (Finalization)

**Goal**: Validate, document, and commit changes.

### Run the Finish Command
```
/finish
```

This will:
1. Run linter (`eslint --fix`)
2. Update task status in implementation plan
3. Generate a structured commit message

### Manual Steps (if needed)
```bash
npm run lint
git add .
git commit -m "feat: add OAuth2 authentication support"
```

---

## Model Configuration

### Recommended: Use `opusplan`

The `opusplan` model automatically switches between:
- **Opus** in Plan Mode (superior reasoning)
- **Sonnet** in execution mode (efficient code generation)

```bash
# Start with opusplan
claude --model opusplan

# Or configure in settings
# .claude/settings.json → "model": "opusplan"
```

---

## Quick Reference

| Phase | Mode | Key Action |
|-------|------|------------|
| Explore | Plan Mode | `Shift+Tab` twice, read files |
| Plan | Plan Mode | `ultrathink:` for deep analysis |
| Code | Normal Mode | `Shift+Tab` to exit, `/task [ID]` |
| Commit | Normal Mode | `/finish` or `/commit` |

---

## Maintenance

- Update `CLAUDE.md` if tech stack or key paths change
- Use `/clear` to reset context if conversation becomes too long
- Regularly review and update the implementation plan
