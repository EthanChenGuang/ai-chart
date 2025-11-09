<!-- 
  SYNC IMPACT REPORT
  
  Version Change: NONE (Initial Creation) → 1.0.0
  Status: Created from constitution-prompt.md (spec-driven)
  
  Principles Added:
  - I. Test-First Development (NON-NEGOTIABLE)
  - II. Type-Safe Excellence
  - III. Component-Driven Architecture
  - IV. Performance & User Experience First
  - V. Integration-First Testing
  - VI. Developer Experience & Documentation
  - VII. Simplicity & Pragmatism
  
  Templates Updated:
  ✅ plan-template.md - Verified "Constitution Check" gate aligns with principles
  ✅ spec-template.md - Confirmed user story structure supports testing discipline
  ✅ tasks-template.md - Verified task phases support TDD workflow
  
  No breaking changes. This is the initial ratification of AI-Chart project constitution.
-->

# AI-Chart Constitution

## Core Principles

### I. Test-First Development (NON-NEGOTIABLE)

Enforce strict Test-Driven Development (TDD) discipline following the Red-Green-Refactor cycle:

- **All feature implementation MUST begin with tests written first**
- Tests are validated and approved by the user BEFORE any implementation code
- Tests MUST fail in the RED phase (confirming the feature doesn't yet exist)
- Only after tests fail do developers write implementation code to make tests PASS
- No implementation code is ever written before tests exist
- This principle is mandatory and supersedes all convenience considerations

**Rationale**: Tests serve as executable specifications that define expected behavior before implementation. This prevents scope creep, ensures completeness, and catches regressions early. Red-Green-Refactor enforces discipline and creates a living test suite that documents the system's behavior.

---

### II. Type-Safe Excellence

Maintain strict TypeScript standards across the entire codebase:

- Use strict TypeScript mode with no `any` type allowances
- Define explicit interfaces and types for all data structures, props, and API responses
- Leverage TypeScript's inference where appropriate but prefer explicit annotations for public APIs
- Enforce type safety in build process; reject compilation with type errors
- Generate type documentation automatically from TSDoc/JSDoc comments

**Rationale**: Types serve as executable documentation and prevent runtime errors. Strong typing catches bugs at compile time, enables IDE tooling for refactoring and discovery, and reduces cognitive overhead when reading unfamiliar code.

---

### III. Component-Driven Architecture

Build with composable, reusable React components following modern best practices:

- All UI elements must be modular, self-contained components in the `app/components/` directory
- Each component: single responsibility, well-documented props interface, optional Storybook stories
- Use React 19 latest features (Server Components where beneficial, hooks for state management)
- Prefer composition over inheritance; avoid prop drilling with context or state management
- Enforce component prop validation and meaningful error boundaries

**Rationale**: Component reusability and testability drive development velocity and code quality. Isolated, composable components enable parallel development, easier testing, and rapid UI iteration. Clear interfaces make components predictable and maintainable.

---

### IV. Performance & User Experience First

Optimize for both perceived and actual performance metrics:

- Target Lighthouse scores ≥90 across all categories (Performance, Accessibility, Best Practices, SEO)
- Implement lazy loading, code splitting, and dynamic imports for routes and heavy components
- Enforce image optimization via `next/image` and modern formats (WebP, AVIF)
- Monitor Core Web Vitals (LCP, FID/INP, CLS) with automated testing; track against targets
- Accessibility MUST meet WCAG 2.1 AA standards (keyboard navigation, screen reader support, color contrast)

**Rationale**: User experience directly impacts engagement, retention, and business outcomes. Performance is a feature; slow applications lose users. Accessibility is both a legal and ethical requirement that expands the user base.

---

### V. Integration-First Testing

Prioritize realistic, end-to-end validation over isolated unit tests:

- Integration tests use actual Next.js dev server, real browser automation (Playwright/Cypress)
- Contract tests define and verify API boundaries before implementation
- Unit tests validate complex business logic; UI tests validate user workflows
- Test realistic user journeys: data fetching, form submission, navigation, error states
- Avoid mocking whenever possible; use test databases and real service instances

**Rationale**: Integration tests provide higher confidence than mocked unit tests and catch real-world issues earlier. Testing realistic scenarios (not mocks) reveals integration failures, race conditions, and edge cases that isolated tests miss.

---

### VI. Developer Experience & Documentation

Enable rapid, confident development with clear guidance and minimal friction:

- Project structure must be intuitive: routes in `app/`, components in `app/components/`, utilities in `lib/`
- Comprehensive README with local setup, development workflow, and deployment instructions
- Inline code comments for non-obvious logic; architectural decisions in `docs/ARCHITECTURE.md`
- Establish linting and formatting rules (ESLint 9, Prettier) that run on commit (pre-commit hooks)
- Maintain a clear contribution guide specifying PR review criteria aligned with these principles

**Rationale**: Clear structure and documentation reduce cognitive load and onboarding time. Automated formatting and linting catch style issues before review, enabling reviewers to focus on logic and architecture.

---

### VII. Simplicity & Pragmatism

Reject over-engineering; favor direct, proven solutions over speculative abstractions:

- Use Next.js framework features directly (routing, server actions, data fetching) without unnecessary wrappers
- Maximum 3 top-level architectural layers; justify any additions
- Avoid premature optimization; optimize based on measured performance data
- Prefer built-in solutions (native CSS, Tailwind, Next.js APIs) over external libraries unless clear value
- Defer complexity until genuinely needed; implement only what's required for current feature

**Rationale**: Simplicity improves maintainability, reduces bugs, and speeds development. Each abstraction adds cognitive overhead and potential failure points. When in doubt, choose the solution that requires the least code and fewest dependencies.

---

## Governance

### Amendment Process

- Constitution changes require explicit documentation of rationale and business/technical impact
- All amendments must be reviewed and approved by project maintainers before implementation
- Backwards compatibility must be assessed; breaking changes require migration plan
- Version bumps follow semantic versioning:
  - **MAJOR**: Principle removal/redefinition (breaking change to project governance)
  - **MINOR**: New principle addition or material expansion of guidance
  - **PATCH**: Clarifications, wording refinements, non-semantic corrections

### Compliance & Audit

- PRs must reference which principles they satisfy; reviewers verify compliance
- Complexity claims require justification against principles
- Monthly architectural reviews assess principle adherence; document deviations with explicit rationale
- Use this constitution as the authoritative reference for all technical decisions and code reviews
- Violations must be exceptional and pre-approved; use "Constitution Exception" PRs for temporary deviations

### Guidance & References

- Runtime development guidance: See `.specify/` directory for templates, command workflows, and development aids
- Implementation support: Plan template includes "Constitution Check" gate; all plans must validate compliance
- Task organization: Tasks template organizes work by user story to align with testing discipline and independent validation

---

## Project Metadata

**Name**: AI-Chart  
**Language**: TypeScript (React + Next.js)  
**Framework Versions**: React 19.2.0, Next.js 16.0.1  
**Styling**: Tailwind CSS 4 with PostCSS  
**Linting**: ESLint 9 with Next.js config  
**Package Manager**: pnpm 10.13.1  

**Development Goals**:
- Build a responsive, performant web application
- Maintain high code quality and type safety
- Ensure excellent accessibility and UX
- Enable rapid iteration with confidence through comprehensive testing

---

**Version**: 1.0.0 | **Ratified**: 2025-11-09 | **Last Amended**: 2025-11-09
