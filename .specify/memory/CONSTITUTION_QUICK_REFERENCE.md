# AI-Chart Constitution: Quick Reference Card

**Version**: 1.0.0 | **Ratified**: 2025-11-09 | **Authoritative Source**: `.specify/memory/constitution.md`

---

## The 7 Principles at a Glance

### I. 🧪 Test-First Development (NON-NEGOTIABLE)
**Write tests FIRST. They MUST fail before you implement.**
- RED → FAIL → GREEN → PASS → REFACTOR
- Tests are specs. User approves tests before code.
- No exceptions. No "I'll test later."

**Quick Check**: Did you write tests first? Did they fail? ✓

---

### II. 🔒 Type-Safe Excellence  
**No `any`. Strict TypeScript everywhere.**
- Interfaces for all data structures
- Explicit types on public APIs
- Build rejects type errors
- TSDoc comments auto-generate docs

**Quick Check**: Run `tsc --strict` without errors? ✓

---

### III. 🧩 Component-Driven Architecture
**Modular React components in `app/components/`**
- Single responsibility per component
- Clear props interfaces
- React 19 features, Server Components
- Composition > inheritance
- No prop drilling (use context/state properly)

**Quick Check**: Can you test/reuse this component standalone? ✓

---

### IV. ⚡ Performance & UX First
**Fast apps. Accessible to everyone.**
- Lighthouse ≥90 (all categories)
- Lazy load, code split, dynamic imports
- Images: `next/image`, WebP/AVIF
- Monitor: LCP, FID/INP, CLS
- WCAG 2.1 AA accessibility

**Quick Check**: Does your feature pass Lighthouse audit? ✓

---

### V. 🔗 Integration-First Testing
**Test real scenarios with real browsers, not mocks.**
- Use Playwright/Cypress (real browser)
- Contract tests for API boundaries
- Realistic user journeys
- No mocking databases/services if possible
- Real test data > fixtures

**Quick Check**: Would a user's real action pass this test? ✓

---

### VI. 📖 Developer Experience & Documentation
**Clear structure. Easy to onboard. No guessing.**
- Routes: `app/`
- Components: `app/components/`
- Utils: `lib/`
- README: Setup + workflow + deploy
- Architecture: `docs/ARCHITECTURE.md`
- ESLint 9 + Prettier (pre-commit)
- Clear PR template with principle refs

**Quick Check**: Can a new dev understand this without asking? ✓

---

### VII. 🎯 Simplicity & Pragmatism
**Reject over-engineering. Use framework features directly.**
- Max 3 architectural layers
- Use Next.js routing, server actions directly
- No unnecessary wrappers
- Optimize by measurement, not speculation
- Prefer Tailwind + native CSS > external libs
- Implement only what's needed now

**Quick Check**: Is there a simpler way to do this? ✓

---

## Usage in Your Daily Work

### 📝 Before You Start Coding

**Principle Check** (from plan-template.md):
- [ ] Which principles does this feature satisfy?
- [ ] Are you using TDD? (Principle I)
- [ ] Will types be strict? (Principle II)
- [ ] Are components reusable? (Principle III)
- [ ] Is performance measured? (Principle IV)
- [ ] Are integration tests real? (Principle V)
- [ ] Is documentation clear? (Principle VI)
- [ ] Is this simple? (Principle VII)

### 🧪 Writing Tests (Principle I)

```
1. Write test (RED - fails)
2. Get user approval on test
3. Write implementation (GREEN - pass)
4. Refactor (maintain GREEN)
5. Commit when GREEN
```

### 🔍 Code Review Checklist

Before approving a PR:

- [ ] Tests written first? (I)
- [ ] Strict TypeScript, no `any`? (II)
- [ ] Components modular + testable? (III)
- [ ] Performance considered? (IV)
- [ ] Integration tests present? (V)
- [ ] Documented clearly? (VI)
- [ ] Solution simple + direct? (VII)

### 📋 PR Template Section

```markdown
## Constitution Alignment

Principles satisfied by this PR:
- [ ] I. Test-First Development
- [ ] II. Type-Safe Excellence
- [ ] III. Component-Driven Architecture
- [ ] IV. Performance & UX First
- [ ] V. Integration-First Testing
- [ ] VI. Developer Experience & Documentation
- [ ] VII. Simplicity & Pragmatism

## Complexity Justification (if needed)
[If violating any principle, explain why and for how long]
```

---

## When Principles Conflict (Rare)

**Resolve using this priority order:**

1. **I. Test-First** (mandatory, no exceptions)
2. **II. Type-Safe** (strict, no `any`)
3. **IV. Performance** (user experience critical)
4. **V. Integration** (real tests > mocks)
5. **VI. Documentation** (clarity > compression)
6. **III. Components** (modularity > coupling)
7. **VII. Pragmatism** (simplicity) 

**If still unclear**: Escalate to architecture review

---

## Amendment Process (Changing the Constitution)

### 🟢 PATCH (typo fixes, clarifications)
- Update LAST_AMENDED_DATE
- Bump: 1.0.0 → 1.0.1
- Document in commit

### 🟡 MINOR (new principle, expand guidance)
- Requires architectural review
- Notify team
- Update templates
- Bump: 1.0.0 → 1.1.0
- Update LAST_AMENDED_DATE

### 🔴 MAJOR (remove/redefine principle)
- Requires maintainer approval
- Create migration guide
- Update all templates
- Document backwards compat impact
- Bump: 1.0.0 → 2.0.0
- Update LAST_AMENDED_DATE

---

## Files to Reference

| File | Purpose |
|------|---------|
| `.specify/memory/constitution.md` | Full authoritative text (read this!) |
| `.specify/memory/CONSTITUTION_VALIDATION.md` | Validation checklist and audit guide |
| `.specify/templates/plan-template.md` | Plans include "Constitution Check" gate |
| `.specify/templates/spec-template.md` | Specs support testing discipline |
| `.specify/templates/tasks-template.md` | Tasks organized by TDD phases |
| `README.md` | Should link to constitution |
| `docs/ARCHITECTURE.md` | Reference principles in design decisions |

---

## Monthly Architecture Review

**First Monday of each month** (or as scheduled):

1. Review PRs for principle compliance
2. Audit recent code against 7 principles
3. Document any deviations (with justification)
4. Identify improvements
5. Update constitution if needed

**Audit Checklist**:
- [ ] Principles clear to team?
- [ ] Any principles regularly violated?
- [ ] Any amendments needed?
- [ ] Process working smoothly?

---

## Red Flags 🚩

Stop and escalate if you see:

- ❌ Code without tests (Principle I)
- ❌ `any` types or `@ts-ignore` (Principle II)
- ❌ Components with >5 nested props (Principle III)
- ❌ No performance baseline (Principle IV)
- ❌ Only mocked unit tests (Principle V)
- ❌ Undocumented architecture (Principle VI)
- ❌ >3 architectural layers (Principle VII)

→ Flag in PR and ask for justification

---

## Summary

**TL;DR**: Tests first. Strict types. Modular components. Fast. Real tests. Clear docs. Simple.

**Questions?** Reference `.specify/memory/constitution.md` (full text with rationale)

**Questions still?** Ask in code review or architecture discussion.

**Constitution Changes?** Follow amendment process above.

---

**Version**: 1.0.0 | **Ratified**: 2025-11-09

Constitution is ACTIVE. All technical decisions use this as reference.

🎯 **Let's build better software together.**

