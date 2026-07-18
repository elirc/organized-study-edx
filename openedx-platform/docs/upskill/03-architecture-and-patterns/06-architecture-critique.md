# Architecture Critique

## Strong design choices

- Explicit LMS vs Studio boundary guidance exists in ADRs instead of living only in team folklore.
- Course-home BFF explicitly states its stability expectations.
- Notifications model separates preferences from notification rows and further separates digest scheduling concerns.
- Zendesk proxy avoids trusting user-supplied identity fields.
- CI shards Python tests and verifies shard coverage against the suite.

## Confirmed risks

1. High orchestration density in request views.
   Evidence: `lms/djangoapps/course_home_api/outline/views.py:192-260`, `lms/djangoapps/learner_home/views.py:88-239`
   Impact: harder debugging, performance opacity, boundary erosion.

2. Heavy model/service spread for enrollment behavior.
   Evidence: `openedx/core/djangoapps/enrollments/views.py:119-225`, `common/djangoapps/student/models/course_enrollment.py:132-260`
   Impact: harder ownership and invariant discovery.

3. Notification task mixes persistence and multiple outbound side effects.
   Evidence: `openedx/core/djangoapps/notifications/tasks.py:156-243`
   Impact: retries and partial failure semantics are hard to reason about.

4. Legacy frontend heterogeneity increases onboarding and test friction.
   Evidence: `package.json:16-38`, `docs/concepts/testing/testing.rst:250-289`, bookmarks JS files.

## Hypotheses to investigate

- Learner-home initialization may contain serial work and cross-app read amplification.
- Course-home outline assembly may be a latency hotspot under large enrollments or complex courses.
- Notification preference creation and batch scheduling may want stronger explicit idempotency tests.

## What I would change in 3 months

1. Add low-noise instrumentation around learner-home and course-home aggregation helpers.
2. Extract thin domain assemblers from the largest request views without changing payloads.
3. Strengthen notification async tests around duplicate scheduling and retry semantics.
4. Document a clearer policy for when new LMS features may touch modulestore directly.

## Migration ideas and test strategy

| Recommendation | Migration path | Test strategy |
| --- | --- | --- |
| Extract course-home assemblers | Move read-only chunks behind helper/service seams one branch at a time | Existing endpoint tests plus snapshot/contract tests |
| Add perf instrumentation to learner-home | Start with timing metrics around helper groups | Assert no behavior change; compare staging traces |
| Harden notification idempotency | Add duplicate-delivery scenarios and failure-in-the-middle tests | Unit tests around task branches and scheduling rows |
| Clarify enrollment ownership | Add architecture notes before large refactors | Contract tests around existing API payloads |
