# Designing and reviewing vertical slices

Start with what changes together when a use case changes. A folder per operation helps when the behavior, dependencies, and tests follow that boundary. Trace the runtime path to see where changes actually land. See [Vertical Slice Architecture](https://www.jimmybogard.com/vertical-slice-architecture/).

| Operation | Ownership and dependencies |
| --- | --- |
| Simple CRUD | A slice can use persistence directly when the operation and its invariants fit that approach. Keep the use-case-specific query or update local. |
| Command with aggregate invariants | The slice owns orchestration. The aggregate root owns the domain decision and can be shared by commands affecting the same aggregate. One command can map to one domain method, such as `approveOrder` calling `order.approve()`. |
| Projection | A projector applies source facts to its owned read model. In an event-driven system, check duplicate delivery, replay, and ordering against the project's delivery guarantees. |
| Query | Read the data needed for the caller. When a materialized read model supplies it, the query accesses that model directly and leaves application state unchanged. |

## Projection and query granularity

Treat projection and query as distinct operations. Separate their slices when their triggers, dependencies, or reasons to change warrant independent boundaries. For example, a projector might consume events and use a write store while an HTTP query depends only on a reader. Co-locating those entry points can make sense when both serve the same read model and usually change together. Trace each operation separately in either layout.

Look for evidence that a split improves locality, ownership, or testability. Extra packages, pass-through interfaces, and wiring add cost when the only change is moving files. Several queries can read the same model. Identify the owning writer and any project-defined maintenance operations.

## Review and migration evidence

- Follow the normal entry point to validation, domain decisions, persistence, and publications. Identify the owner of each effect.
- Examine change history or a realistic change request. Note which slices would need edits and why. Shared domain rules and infrastructure can be appropriate when they serve a stable responsibility.
- For a move, compare observable behavior at the old and new boundaries. Include relevant validation, authorization, transaction boundaries, and events in the comparison. Preserve compatibility with existing callers and persisted data.
