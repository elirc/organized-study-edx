# Review Katas

## Kata 1: "Optimize notification list by removing filters"
**Author intent:** Faster query.
**Fake diff summary:**
- Removed `user=request.user` from notification lookup.
- Kept ordering.
**Files this resembles:**
- `openedx/core/djangoapps/notifications/views.py:77-95`
**Your task:** Review this PR.
**Expected findings:**
Blocking:
- Cross-user data leak.
Important:
- Perf claim is meaningless without measurement.
Optional:
- Ask for query plan if performance is real.
**Good review comment example:**
> This changes the authorization boundary because the queryset is currently scoped to `request.user`. We cannot merge a perf optimization that broadens visibility. Can we measure a safer alternative first?

## Kata 2: "Return 403 instead of 404 for enrollment lookup"
**Author intent:** More explicit auth error.
**Files this resembles:**
- `openedx/core/djangoapps/enrollments/views.py:213-221`
**Expected findings:**
Blocking:
- Reintroduces user/enrollment enumeration risk.

## Kata 3: "Inline analytics emit in course-home GET"
**Author intent:** Simpler code.
**Files this resembles:**
- `lms/djangoapps/course_home_api/tasks.py:54-62`
**Expected findings:**
Blocking:
- Moves non-critical side effect into request latency path.

## Kata 4: "Use requester email from Zendesk payload"
**Author intent:** Preserve form input.
**Files this resembles:**
- `zendesk_proxy/v1/views.py:67-74`
**Expected findings:**
Blocking:
- Breaks trust boundary and enables spoofing.

## Kata 5: "Mark all notifications read without app filter"
**Author intent:** Simpler mobile client.
**Files this resembles:**
- `notifications/views.py:223-235`
**Expected findings:**
Important:
- Scope expansion needs explicit product and privacy decision.

## Kata 6: "Refactor learner-home into one huge helper"
**Author intent:** Cleaner view.
**Files this resembles:**
- `lms/djangoapps/learner_home/views.py:88-239`
**Expected findings:**
Important:
- Could improve readability, but may worsen testability if boundaries stay vague.

## Kata 7: "Drop DigestSchedule, use email_scheduled only"
**Author intent:** Fewer tables.
**Files this resembles:**
- `notifications/models.py:188-205`
**Expected findings:**
Blocking:
- Row-level and task-level dedupe serve different scopes.

## Kata 8: "Remove CourseOverview dependency from enrollment serializer"
**Author intent:** Simpler serialization.
**Files this resembles:**
- `enrollments/serializers.py:79-88`
**Expected findings:**
Important:
- Need to understand which consumers rely on course metadata already being attached.
