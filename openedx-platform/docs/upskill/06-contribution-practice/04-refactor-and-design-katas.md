# Refactor And Design Katas

1. Identify a boundary leak in `OutlineTabView` and propose a seam extraction plan.
2. Design an idempotency strategy for `send_notifications`.
3. Split a large learner-home helper into two helpers without changing payload shape.
4. Reduce duplication between notification read and seen mutation paths.
5. Improve enrollment API type/contract clarity without a full rewrite.
6. Design a safe migration if `CourseOverview` fields need to change.
7. Propose how to measure N+1 risk in learner-home.
8. Write an RFC for a bookmark frontend modernization path.

Self-grading:

- Weak: Proposes a rewrite.
- Solid: Proposes incremental steps and tests.
- Strong: Includes migration, rollback, observability, and contract risk.
