# Architecture Decision Record (ADR)

## 1. Mock Strategy
- **Decision**: [e.g., Use local JSON files in `mock/` directory / Use Mock Service Worker (MSW)].
- **Context**: Enables rapid frontend iteration without waiting for backend API availability.
- **Usage**: New components should simulate data flow using this strategy before real API integration.

## 2. Styling Methodology
- **Decision**: [e.g., Less / CSS Modules / Tailwind / Styled Components].
- **Context**: [Reason for choice, e.g., Scoped styling to prevent leaks, Team familiarity].
- **Convention**: [e.g., One `.less` file per component].

## 3. UI/Component Library
- **Decision**: [e.g., Ant Design / Bootstrap / Material UI / Headless UI].
- **Context**: [Reason, e.g., Project requirements for complex tables, Speed of development].
- **Constraint**: [e.g., Must support custom theming].

## 4. State Management
- **Decision**: [e.g., Redux / Context API / MobX / Zustand].
- **Context**: [Reason, e.g., Global state needs vs. Local component state].