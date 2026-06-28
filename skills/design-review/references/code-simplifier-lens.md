# Code Simplifier Lens

Source note: Adapted from `anthropics/claude-plugins-official`, `plugins/code-simplifier/agents/code-simplifier.md`, https://github.com/anthropics/claude-plugins-official.

Use this lens when the user asks for refactoring, elegance, simplification, maintainability, or "make this cleaner." The goal is behavior-preserving clarity, not fewer lines.

## Non-Negotiable Rule

Preserve behavior exactly. A simplification is invalid if it changes outputs, side effects, error behavior, ordering, or supported edge cases.

## Simplification Signals

- Deep nesting or control flow that can become guard clauses or named helpers.
- Dense ternaries, clever chains, or compact code that costs reader effort.
- Repeated branches that can collapse into one clearer flow.
- Generic or misleading names that obscure intent.
- Pass-through wrappers, one-use abstractions, or factory/strategy structures with no earned second use case.
- Feature-specific logic leaking into shared utilities.
- Comments explaining obvious "what" instead of useful "why."
- Code that is technically correct but harder than neighboring code to extend.

## Balance Checks

Do not recommend simplification when:

- The current abstraction names a useful domain concept.
- Inlining would hide intent at the call site.
- Duplication represents different business knowledge that may change separately.
- The code is performance-sensitive and the simpler form would need measurement first.
- The refactor would be broader than the user-requested scope.

## Suggested Refactor Shape

Prefer the smallest safe step:

- rename one concept
- extract one helper
- delete one unearned wrapper
- split one overloaded function
- make one boundary explicit
- collapse one duplicate branch

Each suggestion must include how to verify behavior stayed the same.

