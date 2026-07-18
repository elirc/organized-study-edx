# Mid-Level Feature Tickets

## Ticket 1: Add structured timing instrumentation to learner-home helper groups
**Difficulty:** Hard
**Estimated time:** 1-2 days
**Skills practiced:** observability, performance, low-risk refactoring
**Story:** As a maintainer, I want visibility into learner-home latency contributors.
**Why this is a good contribution:** Cross-layer but low product risk.
**Acceptance criteria:**
- [ ] Emit timing or tracing around major helper groups
- [ ] No response shape changes
**Design notes required:** Which helper groups to time and why.
**Risk:** Noise or sensitive data in logs.
**Rollback:** Remove instrumentation code.

## Ticket 2: Add explicit contract tests for course-home outline public vs enrolled access
**Difficulty:** Hard
**Estimated time:** 2-3 days
**Skills practiced:** feature flags, access policy, API contract tests

## Ticket 3: Add configuration-missing and remote-failure branches to Zendesk proxy coverage
**Difficulty:** Medium
**Estimated time:** 1 day
**Skills practiced:** integration testing, status translation

## Ticket 4: Refactor notification auth decorator usage into a test-enforced convention
**Difficulty:** Hard
**Estimated time:** 2 days
**Skills practiced:** architecture guardrails, tests

## Ticket 5: Add notification task tests for duplicate scheduling prevention
**Difficulty:** Hard
**Estimated time:** 2-3 days
**Skills practiced:** async reliability, persistence semantics

## Ticket 6: Add a small performance benchmark or query-count guard around learner-home enrollment aggregation
**Difficulty:** Hard
**Estimated time:** 2 days

## Ticket 7: Improve enrollment API error messages without changing security semantics
**Difficulty:** Medium
**Estimated time:** 1-2 days

## Ticket 8: Add a focused docs page near course-home describing BFF consumer expectations
**Difficulty:** Medium
**Estimated time:** 1 day

## Ticket 9: Add tests for bookmark tool visibility across enrolled, staff, and anonymous users
**Difficulty:** Medium
**Estimated time:** 1 day

## Ticket 10: Add a notification API test proving app-wide read only affects the specified app
**Difficulty:** Medium
**Estimated time:** 1 day
