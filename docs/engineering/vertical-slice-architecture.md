## What it does

`vertical-slice-architecture` designs, reviews, and migrates code organized around use cases. Each slice owns one operation with one responsibility and keeps the behavior that changes with it together.

## When to reach for it

Type `/vertical-slice-architecture` when you need to draw a new slice boundary, check an existing one, or migrate a use case incrementally.

## Where a slice ends

The boundary follows the operation's trigger, result, and owned effects. A command can delegate a domain decision to an aggregate it shares with other commands. A read operation can access the data it needs directly. The approach works with CRUD, CQRS, and event-driven systems.

## Common questions

**Do the projector and query need separate slices?**

Separate them when their distinct triggers, dependencies, or rates of change justify independent boundaries. They can live together when they serve the same read model and tend to change together. Check whether the split improves ownership enough to justify the extra wiring.

**How much do we migrate in one pass?**

Agree on one use case with the requester. Verify its behavior through the normal entry point and review the result together before expanding the migration.

## It's working if

- You can name each slice's operation and trace its effects to their owners.
- A review explains how a boundary affects a concrete change and cites the relevant code.
- A migration preserves the agreed behavior and shows which use case has moved.

## Where it fits

Use this standalone skill when you have a use case or area to work on. [Improve codebase architecture](https://aihero.dev/skills-improve-codebase-architecture) surveys a codebase for improvement candidates. [Codebase design](https://aihero.dev/skills-codebase-design) helps shape the interfaces and seams within a design. [Ask Matt](https://aihero.dev/skills-ask-matt) maps the full set.
