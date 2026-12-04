---
name: vertical-slice-architecture
description: Design, review, and incrementally migrate software organized by use case.
disable-model-invocation: true
---

# Vertical Slice Architecture

Organize around one operation with one responsibility. Keep the behavior that changes with that operation together from its entry point through the effects it owns. Minimize coupling between slices.

Read the repository's instructions, glossary, architecture docs, and relevant ADRs. Trace a comparable operation through its entry point, handlers, dependencies, and tests. Use the project's naming and layout. Read [DESIGN-AND-REVIEW.md](./DESIGN-AND-REVIEW.md) for boundary decisions and examples.

## Design

1. Describe the operation, its trigger, its caller-visible result, and its owned effects in domain language.
2. Identify which behavior belongs to the slice, which invariants belong to the domain, and which dependencies the slice needs. Choose the simplest approach that preserves those invariants and fits the project.
3. Propose the entry point, ownership, dependencies, and how to verify the behavior. Surface boundary choices that would change a contract, consistency guarantee, or existing ownership rule.

## Review

Trace the actual execution and cite file and line evidence. Look for unrelated responsibilities in a slice, shared code that forces unrelated operations to change together, and effects written outside their owner. Check that any proposed split pays for the additional boundaries and wiring. For each finding, give the consequence and the smallest correction that preserves behavior.

## Migrate

1. Agree with the requester on the first use case, the scope of the move, and the contract and behavior to preserve.
2. Establish a baseline through the normal entry point. Move one use case, including the behavior and dependencies it owns. Keep shared code available while other callers still use it.
3. Verify the migrated entry point, including relevant failure paths and persisted or emitted effects. Report what moved, what passed, and what still uses the old structure. Align with the requester before expanding to the next use case.
