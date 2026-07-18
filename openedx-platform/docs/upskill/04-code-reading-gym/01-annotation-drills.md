# Annotation Drills

For each excerpt, annotate:

- Inputs
- Outputs
- Dependencies
- Invariants
- Side effects
- Failure modes

## Drill 1

Excerpt: `lms/djangoapps/course_home_api/tasks.py:24-45`

Prompt: Mark every abort condition and say why aborting is safe or unsafe.

## Drill 2

Excerpt: `openedx/core/djangoapps/enrollments/views.py:211-225`

Prompt: Explain the security reason for returning `404`.

## Drill 3

Excerpt: `openedx/core/djangoapps/notifications/views.py:77-95`

Prompt: Which filters are business rules, and which are authorization?

## Drill 4

Excerpt: `openedx/core/djangoapps/notifications/tasks.py:156-203`

Prompt: Mark which values are per-user, per-notification-type, or per-batch.

## Drill 5

Excerpt: `openedx/features/course_bookmarks/plugins.py:26-32`

Prompt: What invariant decides tool visibility?

## Drill 6

Excerpt: `openedx/features/course_bookmarks/static/course_bookmarks/js/models/bookmark.js:15-34`

Prompt: Predict the URL shape when the bookmarked block is nested deeper than a unit.

## Drill 7

Excerpt: `common/djangoapps/student/tests/factories.py:167-192`

Prompt: What hidden persistence invariant is this factory satisfying?

## Drill 8

Excerpt: `openedx/core/djangoapps/zendesk_proxy/utils.py:64-113`

Prompt: Separate configuration errors, remote errors, and local exceptions.

## Drill 9

Excerpt: `lms/djangoapps/learner_home/views.py:92-123`

Prompt: Identify list-building work, sorting, and possible query expansion.

## Self-grading rubric

- Weak: Names files but cannot identify ownership or side effects.
- Solid: Correctly marks inputs, outputs, and at least one invariant.
- Strong: Identifies hidden coupling, likely failure path, and a test you would add.
