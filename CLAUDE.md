# Project Context: [PROJECT_NAME]
- **Project**: [PROJECT_NAME]
- **Tech Stack**: [TECH_STACK] (e.g., React, Less, ECharts, Bootstrap)
- **Primary Plan**: `[DOCS_DIR]/implementation_plan.md`
- **Architecture**: `workflow_docs/ARCHITECTURE.md` (Read this for design decisions)

## Recommended Workflow: Explore → Plan → Code → Commit

### 1. Explore (Research Phase)
- Read relevant files, PRDs, and UI mockups before coding
- Use Plan Mode (`Shift+Tab` twice) to safely analyze codebase
- Ask Claude to understand existing patterns without making changes

### 2. Plan (Design Phase)
- Stay in Plan Mode for complex tasks
- Use `ultrathink:` prefix for deep analysis on architectural decisions
- Create detailed implementation plan before writing code
- Example: `ultrathink: design a migration plan for [feature]`

### 3. Code (Implementation Phase)
- Exit Plan Mode (`Shift+Tab`) to enable file editing
- Implement incrementally, following the approved plan
- Use `/task [ID]` to sync with implementation plan

### 4. Commit (Finalization Phase)
- Run linter: `npm run lint` or `eslint`
- Update task status in implementation plan
- Use `/finish` to complete and commit

## Plan Mode Quick Reference
| Action | Command |
|--------|---------|
| Enter Plan Mode | `Shift+Tab` (twice) |
| Exit Plan Mode | `Shift+Tab` (once) |
| Deep thinking | `ultrathink: [prompt]` |
| Start with Plan Mode | `claude --permission-mode plan` |

## Coding Standards
- Follow existing patterns in project directories.
- Use `mock/` for frontend-only development.
- Adhere to the visual specs (colors, margins) defined in UI resources.

## Rules
- **Rule**: Always ask for clarification if the PRD and UI mockup have conflicting information.
- **Rule**: Ensure new components are responsive and adhere to the project's visual style guide.
- **Rule**: For complex multi-file changes, use Plan Mode first to design the approach.
