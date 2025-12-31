# Project Context: [PROJECT_NAME]
- **Project**: [PROJECT_NAME]
- **Tech Stack**: [TECH_STACK] (e.g., React, Less, ECharts, Bootstrap)
- **Primary Plan**: `[DOCS_DIR]/implementation_plan.md`
- **Architecture**: `workflow_docs/ARCHITECTURE.md` (Read this for design decisions)

## Standard Workflow
1. **Task Initialization**: Use `/task [id]` logic to sync with the Implementation Plan.
2. **Context Gathering**: Always check PRDs in `[DOCS_DIR]/` and UI mockups in `[DOCS_DIR]/UI/`.
3. **Quality Control**: Run `npm run lint` or `eslint` before every commit.
4. **Completion**: Update the Task ID in the implementation plan to `[x]`, and generate a structured commit message.

## Coding Standards
- Follow existing patterns in project directories.
- Use `mock/` for frontend-only development.
- Adhere to the visual specs (colors, margins) defined in UI resources.

## Rules
- **Rule**: Always ask for clarification if the PRD and UI mockup have conflicting information.
- **Rule**: Ensure new components are responsive and adhere to the project's visual style guide.