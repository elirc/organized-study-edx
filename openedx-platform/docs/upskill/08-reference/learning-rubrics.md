# Learning Rubrics

## Junior

Observable behaviors:

- Can locate route, view, model, and test for a small feature.
- Can explain one permission boundary with file anchors.
- Can run or at least correctly formulate a targeted test command.
- Avoids drive-by refactors.

## Mid-level

Observable behaviors:

- Can change a flow across route/view/serializer/test safely.
- Can describe invariants and failure modes, not just control flow.
- Can debug environment vs code problems separately.
- Can review a PR for correctness, security, and maintainability.

## Senior

Observable behaviors:

- Can critique architecture with tradeoffs, not just complaints.
- Can propose migration and rollback plans.
- Can reason about latency, data isolation, retries, and blast radius.
- Can teach others where the real boundaries are.

Self-assessment checklist:

- I can explain why `course_home_api` is not a stable public API.
- I can point to at least one anti-enumeration pattern in the repo.
- I can explain why `CourseOverview` exists separately from deeper content storage.
- I can name one async flow and its likely idempotency risks.
