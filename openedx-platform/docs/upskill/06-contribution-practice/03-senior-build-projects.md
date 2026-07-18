# Senior Build Projects

## Project 1: Course-Home Aggregation Boundary Extraction
**Problem statement:** `OutlineTabView` orchestrates too many concerns in one request path.
**Product value:** Easier maintenance and better performance instrumentation.
**Design checklist:** preserve payload shape, isolate access policy, measure helper cost.
**Architecture decisions:** service object vs pure helper module; serializer ownership.
**Likely files/modules:** `lms/djangoapps/course_home_api/outline/views.py`, serializers, tests.
**Migration plan:** extract read-only helper seams first, no contract change.
**Test plan:** endpoint contract tests plus helper tests.
**Security plan:** verify access checks remain in the same effective place.
**Performance plan:** add timing before and after.
**Rollout/rollback plan:** behind no flag if behavior-preserving; revert helper extraction if unstable.
**Open questions:** which fields are cheapest to separate first?

## Project 2: Notification Idempotency Hardening
**Problem statement:** Notification creation and digest scheduling combine many side effects.
**Product value:** Fewer duplicate or missing sends.
**Likely files/modules:** `notifications/tasks.py`, `notifications/models.py`, tests.

## Project 3: Learner-Home Latency Investigation And Query Reduction
**Problem statement:** Dashboard aggregation likely hides costly serial work.
**Product value:** Faster learner dashboard loads.
**Likely files/modules:** `learner_home/views.py`, helper dependencies, tests, instrumentation.

## Project 4: Enrollment Boundary Documentation And Targeted Refactor
**Problem statement:** Enrollment behavior spans view, serializer, model, and helpers.
**Product value:** Lower contributor confusion, safer future changes.

## Project 5: Legacy Bookmark Flow Modernization Plan
**Problem statement:** Bookmarks live in a server-rendered + Backbone island.
**Product value:** Better maintainability with minimal user-visible risk.
**Stretch goal:** propose a migration path to a smaller modern frontend component without changing the server contract all at once.
