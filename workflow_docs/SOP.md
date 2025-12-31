# Claude Code Workflow SOP (Standard Operating Procedure)

This document outlines the optimized "文档驱动开发" (Documentation-Driven Development) workflow for the **[PROJECT_NAME]**.

## 1. Session Start (Task Initialization)
Instead of manually listing all file paths, use a standardized prompt:
- **Action**: Locate the current task ID from the `[Implementation Plan].md`.
- **Command**: `Please start task [ID]. Read the plan, check the corresponding PRD and UI mockup, and summarize the implementation strategy.`

## 2. Contextual Development
- **UI First**: Before coding a component, ask Claude to describe the UI from the design file (PNG/Figma export) to ensure it "sees" the same margins and colors you do.
- **Incremental Implementation**: Break large tasks into smaller "commits".
- **Visual Feedback (视觉反馈)**: Use specific terms like "increase right padding by 8px" or "match the primary color from the design".

## 3. The "Finish Line" Protocol
For every completed sub-task:
1.  **Lint**: Run `eslint --fix [modified_files]` (or project specific linter).
2.  **Verify**: Check if mock data matches the API spec.
3.  **Plan Update**: Mark the task as done in the implementation plan file.
4.  **Commit**: Let Claude write the commit message using the structure established in previous sessions.

## 4. Maintenance
- Regularly update `CLAUDE.md` if tech stack or key paths change.
- Use `/clear` to reset context if the conversation becomes too long or confusing.