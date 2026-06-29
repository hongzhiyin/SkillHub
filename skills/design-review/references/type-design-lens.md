# Type Design Lens

Source note: Adapted from `anthropics/claude-plugins-official`, `plugins/pr-review-toolkit/agents/type-design-analyzer.md`, https://github.com/anthropics/claude-plugins-official.

Use this lens when reviewed code defines or changes types, interfaces, schemas, domain models, state objects, DTOs, enums, tagged unions, or validation boundaries.

## Core Question

Does the type design make invalid states harder to represent and valid use easier to understand?

## Review Axes

### Invariants

Identify the rules the type is supposed to protect:

- required field relationships
- valid state transitions
- mutually exclusive states
- identity and ownership rules
- construction and mutation preconditions
- business constraints encoded in data shape

### Encapsulation

Check whether callers can violate invariants by directly mutating fields, bypassing constructors, passing loosely typed bags, or depending on internal representation.

### Expression

Check whether the type communicates its constraints through names, structure, variants, accessors, and explicit boundaries instead of comments alone.

### Enforcement

Prefer compile-time enforcement when practical. Use construction-time validation or boundary parsing when runtime data is unavoidable.

### Usefulness

The type should prevent real bugs or clarify real business concepts. Avoid elaborate types that add ceremony without protecting a meaningful invariant.

## Common Findings

- Anemic domain objects where behavior belongs with the data.
- Over-wide interfaces with unrelated responsibilities.
- Optional fields that hide mutually exclusive modes.
- `any`, `unknown`, raw dictionaries, or casts used to skip a real boundary.
- Validation performed inconsistently across call sites.
- Types that rely on comments or caller discipline to stay valid.

## Output

For each important type issue, include the invariant, the current weakness, and the cleanest safer type shape. Do not limit the recommendation to the smallest type edit when a clearer model would better express the domain.
