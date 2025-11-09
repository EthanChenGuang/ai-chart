# AI-Chart Constitution & Governance

This directory contains the authoritative constitution and governance documents for the AI-Chart project.

## 📄 Files in This Directory

### 1. **constitution.md** ⭐ START HERE
The main authoritative document defining all 7 core principles, governance framework, and project metadata.

**When to use**: 
- Architecture and technical decision-making
- Code review references
- PR justification
- Dispute resolution

**Key sections**:
- 7 Core Principles with rationale
- Governance (amendment process, compliance, audit)
- Project metadata
- Sync Impact Report (version history)

### 2. **CONSTITUTION_QUICK_REFERENCE.md** 👥 FOR TEAMS
Quick reference card with 7 principles at a glance, daily usage patterns, PR templates, and red flags.

**When to use**:
- Onboarding new team members
- Daily development reference
- PR checklist template
- Code review quick check

**Key sections**:
- 7 Principles summary (one page each)
- Daily work checklist
- PR template section
- Monthly review guide
- Red flags list

### 3. **CONSTITUTION_VALIDATION.md** 🔍 FOR AUDITS
Comprehensive validation checklist, compliance audit procedures, and amendment tracking guide.

**When to use**:
- Monthly architecture reviews
- Auditing PR compliance
- Planning amendments
- Training auditors

**Key sections**:
- Complete validation checklist
- Principle interdependencies
- Amendment guidelines
- Compliance audit procedures
- Status summary

---

## 🎯 Seven Core Principles (Quick Reference)

| # | Principle | Key Requirement | Reference |
|---|-----------|-----------------|-----------|
| I | Test-First Development | Write tests FIRST, then implement | constitution.md (line 28) |
| II | Type-Safe Excellence | Strict TypeScript, no `any` | constitution.md (line 43) |
| III | Component-Driven Architecture | Modular React in app/components/ | constitution.md (line 57) |
| IV | Performance & UX First | Lighthouse ≥90, WCAG 2.1 AA | constitution.md (line 71) |
| V | Integration-First Testing | Real browser tests, no mocks | constitution.md (line 85) |
| VI | Developer Experience & Documentation | Clear structure, linting, docs | constitution.md (line 99) |
| VII | Simplicity & Pragmatism | Max 3 layers, no over-engineering | constitution.md (line 113) |

---

## 📋 How to Use These Documents

### For Developers
1. Read `CONSTITUTION_QUICK_REFERENCE.md` to understand the 7 principles
2. Reference daily checklist before coding
3. Check "red flags" in PR review process
4. Link to constitution in PR descriptions

### For Code Reviewers
1. Use the PR template section from `CONSTITUTION_QUICK_REFERENCE.md`
2. Reference relevant principles in review comments
3. For complex decisions, link to full explanation in `constitution.md`
4. Escalate violations to architecture review if needed

### For Architecture Reviews (Monthly)
1. Use checklist from `CONSTITUTION_VALIDATION.md`
2. Audit recent PRs for principle compliance
3. Document any deviations with justification
4. Plan amendments if needed

### For Maintainers
1. Use amendment process from `constitution.md` (Governance section)
2. Update version per semantic versioning rules
3. Notify team and update this README if needed
4. Follow changelog pattern in Sync Impact Report

---

## 🔄 Amendment Process

### Quick Changes (PATCH - e.g., typos, clarifications)
- Update version: 1.0.0 → 1.0.1
- Update LAST_AMENDED_DATE in constitution.md
- Document in commit message
- No formal approval needed

### Significant Changes (MINOR - e.g., new principle, expand guidance)
- Update version: 1.0.0 → 1.1.0
- Require architectural review
- Update all dependent files
- Notify team
- Update LAST_AMENDED_DATE

### Breaking Changes (MAJOR - e.g., remove/redefine principle)
- Update version: 1.0.0 → 2.0.0
- Require maintainer approval
- Create migration guide
- Document backwards compatibility impact
- Update LAST_AMENDED_DATE

Full amendment procedure: See `constitution.md` Governance section

---

## 📊 Current Status

| Aspect | Status | Details |
|--------|--------|---------|
| Version | 1.0.0 | Initial release, all checks passed |
| Ratified | 2025-11-09 | Effective immediately |
| Last Amended | 2025-11-09 | At creation |
| Validation | ✅ PASSED | All 7 principles defined, governance complete |
| Template Alignment | ✅ VERIFIED | All dependent spec kit templates aligned |
| Ready for Use | ✅ YES | Constitution is authoritative reference |

---

## 🔗 Related Documents

**In this project**:
- `.specify/templates/plan-template.md` - Includes "Constitution Check" gate
- `.specify/templates/spec-template.md` - User story structure supports testing
- `.specify/templates/tasks-template.md` - Task phases follow TDD workflow

**Should exist**:
- `README.md` - Link to constitution
- `docs/ARCHITECTURE.md` - Reference principles in design decisions
- `.github/pull_request_template.md` - Include constitution alignment section

---

## ❓ FAQ

**Q: Can I violate a principle?**
A: Only with explicit justification in a "Constitution Exception" PR. Document the why, how long, and when it will be remediated. Requires maintainer awareness.

**Q: What if principles conflict?**
A: Follow priority order in `CONSTITUTION_QUICK_REFERENCE.md`. If still unclear, escalate to architecture review.

**Q: How often should we review?**
A: Monthly (first Monday recommended). Use checklist from `CONSTITUTION_VALIDATION.md`.

**Q: How do we change the constitution?**
A: Follow amendment process in `constitution.md` Governance section. Match semantic versioning rules.

**Q: Who enforces the constitution?**
A: All team members during code review. Maintainers during architecture reviews.

**Q: What if I don't understand a principle?**
A: Read the full explanation in `constitution.md`. Ask in PR review or architecture discussion.

---

## 📞 Contact & Questions

For questions about specific principles or governance procedures:
- Check the full text in `constitution.md`
- Review examples in `CONSTITUTION_QUICK_REFERENCE.md`
- Escalate to architecture review if needed

---

**Version**: 1.0.0 | **Ratified**: 2025-11-09

Constitution is ACTIVE. All technical decisions reference these principles.

🚀 **Ready to build great software!**
