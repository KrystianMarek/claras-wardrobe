# Implementation Tasks (ToDo)

This directory contains detailed implementation task documents and roadmap items.

## Purpose

Use this folder for:
- Complex implementation plans requiring documentation
- Feature implementation checklists
- Multi-phase rollout plans
- Technical debt tracking documents

## Naming Convention

Use descriptive kebab-case names:
```
<category>-<description>.md
```

Examples:
- `feature-user-authentication.md`
- `refactor-database-schema.md`
- `migration-cloud-provider.md`

## Current Tasks

| Document | Description | Priority | Status |
|----------|-------------|----------|--------|
| [feature-wardrobe-3d-model.md](./feature-wardrobe-3d-model.md) | Create 3D model of alcove wardrobe for fabrication | High | 🟡 In Progress |
| [rebuild-wardrobe-internal-divider.md](./rebuild-wardrobe-internal-divider.md) | Add V4 divider, split drawers 2→4, adjust doors/rod | High | 🟢 Complete |

## Task Document Template

```markdown
# Task: <Title>

## Status
🔴 Not Started | 🟡 In Progress | 🟢 Complete

## Priority
Critical | High | Medium | Low

## Description
What needs to be done and why.

## Acceptance Criteria
- [ ] Criterion 1
- [ ] Criterion 2

## Implementation Steps
1. Step 1
2. Step 2

## Dependencies
- What must be completed first?

## Notes
Additional context or considerations.
```

## Workflow

1. Create task document when starting significant work
2. Update status as work progresses
3. Update this README index
4. Archive or mark complete when done
