# Project Context

<!-- TODO: 填写实际项目信息 -->
- **Tech Stack**: React, TypeScript, Less
- **Build**: `npm run build`
- **Lint**: `npm run lint`
- **Test**: `npm test`

## Key Resources
- @workflow_docs/ARCHITECTURE.md for design decisions
- Use `mock/` directory for frontend-only development

## Workflow
- 大型功能开发前，用 `/interview SPEC.md` 生成详细 spec
- Spec 完成后开新会话执行，避免上下文污染

## Rules
- PRD 与 UI mockup 冲突时，先询问确认
- 复杂多文件改动前，先用 Plan Mode 设计方案
- 新组件需响应式，遵循项目视觉规范
