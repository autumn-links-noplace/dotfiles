---
name: code
description: TDD workflow with code quality principles from Fowler, Martin, and McConnell for planning and implementing features
license: MIT
compatibility: opencode
metadata:
  workflow: tdd
  audience: developers
  principles: fowler,martin,mcconnell
---

# Code: planning and implementation

Use test-driven development: plan behavior and tests, write a failing test, make it pass with the simplest suitable implementation, and refactor safely. Prefer small, independently testable vertical slices. Follow user instructions and project conventions, and do not commit without user approval.

## Load applicable references

Read these files relative to this skill's base directory when their conditions apply. Supporting files are not loaded automatically.

- **Planning a feature or technical implementation:** `references/plan.md`, plus `references/testing.md` for the test strategy.
- **Implementing or refactoring code:** `references/tdd.md` and `references/code-quality.md`; consult `references/architecture.md` for design and component boundaries.
- **Designing or reviewing a simplified interface to complex or repeated interactions, including UI-test screen objects:** `references/facades.md`.
- **Designing, writing, or reviewing tests:** `references/testing.md`.
- **Planning, writing, or reviewing tests for an iOS app:** also read `references/ios-testing-pyramid.md`. For simulator execution and parallel isolation, load the separate `xcode-simulator-tests` skill when available.
- **Language-specific design or implementation:** consult `references/language-considerations.md` and relevant project conventions.

Use only the references relevant to the current task. Apply their guidance in context, not as rigid quotas or a substitute for explicit user requirements. When tracking tools are unavailable or not used by the project, manage the workflow without inventing them.
