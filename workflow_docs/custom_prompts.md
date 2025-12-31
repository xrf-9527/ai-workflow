# Custom Prompt Library

Copy and paste these prompts into Claude Code to accelerate your workflow.

## Starting a New Feature
> "Based on CLAUDE.md, identify the next pending task in the implementation plan. Cross-reference it with the PRD and UI folder. Propose a technical plan including file changes and new components needed."

## Refining UI Components
> "I'm looking at the visual mockup [PNG_NAME]. The current implementation has too much whitespace on the right. Please adjust the ECharts grid configuration or Less styles to match the mockup's compact density."

## Preparing for Commit
> "I'm done with the code. Please:
> 1. Run lint on the changed files.
> 2. Update the status of Task [ID] in the implementation plan.
> 3. Provide a git commit command with a structured message including 'Major Changes', 'Functionality', and 'Tech Details'."

## Bug Fixing
> "There is a mismatch between the API response in [MOCK_FILE] and the UI expectation. Compare them against the PRD and fix the mapping logic in the Component."
