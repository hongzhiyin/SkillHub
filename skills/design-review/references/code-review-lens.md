# Code Review Lens

Source note: Adapted from `anthropics/claude-plugins-official`, `plugins/pr-review-toolkit/agents/code-reviewer.md`, https://github.com/anthropics/claude-plugins-official.

Use this lens for the first pass of every design review. Its job is to catch high-confidence correctness, guideline, and serious quality problems before discussing elegance.

## Scope

- Prefer explicit user-provided files.
- Otherwise review the current git diff.
- Include nearby code only when needed to verify a finding.
- Ignore pre-existing issues outside the requested scope unless they directly explain an in-scope problem.

## Local Guidance

Check applicable `AGENTS.md`, repo docs, and nearby conventions. Treat those as review criteria only when they are relevant to the code being reviewed.

## Look For

- Real logic bugs, edge-case failures, race conditions, resource leaks, or state inconsistencies.
- Project-guideline violations that matter for maintainability or correctness.
- Missing critical error handling, fallback behavior, or input validation.
- Security-sensitive mistakes when visible in the reviewed code.
- Serious test gaps only when the reviewed change has behavior that should be pinned.
- Duplication or quality issues that materially increase future change risk.

## Filter

Report only issues you would be comfortable defending after reading the surrounding code. Do not report:

- Formatting or style issues that tooling should catch.
- Nits without design impact.
- Speculation that lacks code evidence.
- Existing problems not introduced or exposed by the reviewed scope.
- Generic "add more tests" comments without a specific missing behavior.

## Finding Shape

Each finding should include:

- `file:line`
- problem title
- why it matters
- concrete fix direction
- whether it is `P1`, `P2`, or `P3`

