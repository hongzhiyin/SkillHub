# Architecture Critic Lens

Source note: Adapted from `anthropics/claude-plugins-official`, `plugins/code-modernization/agents/architecture-critic.md`, https://github.com/anthropics/claude-plugins-official.

Use this lens only for module-level, cross-file, dependency, boundary, or architectural concerns. Keep the stance skeptical: ask whether the design is actually simpler, safer, and better aligned with the domain.

## Questions

- Does the boundary match a real ownership or domain boundary?
- Is a simpler design sufficient for the stated requirements?
- Are dependencies flowing in the intended direction?
- Is orchestration separated from business logic?
- Is shared code truly shared, or is feature-specific logic leaking outward?
- Is the implementation idiomatic for the stack, or is an old structure being dressed in new syntax?
- Are there abstractions with one implementation and no clear second use case?
- Does the test suite pin behavior that matters, or only exercise paths?
- What would make this hard to debug during an incident?

## Over-Engineering Signals

- New framework, service, layer, or pattern without a concrete local pressure.
- Generic extension points before the second real use case.
- Centralized "manager" or "helper" modules that collect unrelated responsibilities.
- Refactors that relocate complexity without reducing the number of concepts a reader must hold.

## Under-Design Signals

- Tangled responsibilities in one file or class.
- Boundary checks repeated across callers.
- Business rules spread through incidental conditionals.
- Cyclic dependencies or import paths that contradict the intended architecture.

## Output

Rank architectural findings as `P1`, `P2`, or `P3`. End this lens with the one change that would reduce the most future complexity.

