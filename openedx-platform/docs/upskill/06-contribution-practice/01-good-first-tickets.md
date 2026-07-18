# Good First Tickets

## Ticket 1: Add a notification read-state trace test
**Difficulty:** Easy
**Estimated time:** 1-2 hours
**Skills practiced:** Django tests, state semantics
**Story:** As a maintainer, I want explicit coverage for `last_seen` vs `last_read` so that later refactors do not conflate them.
**Why this is a good contribution:** Small blast radius, meaningful behavior, existing test file nearby.
**Acceptance criteria:**
- [ ] Add a focused test under `openedx/core/djangoapps/notifications/tests/test_views.py`
- [ ] Demonstrate different behavior for seen and read
**Read these anchors first:**
- `openedx/core/djangoapps/notifications/views.py:152-235` - mutation behavior
- `openedx/core/djangoapps/notifications/models.py:54-55` - state fields
**Files likely touched:**
- `openedx/core/djangoapps/notifications/tests/test_views.py` - new test
**Implementation plan:**
1. Create notification rows with different state combinations.
2. Exercise read and seen endpoints.
3. Assert state transition precisely.
**Illustrative fake-code shape:**
```python
# Illustrative fake code: adapt to the repo.
notif = Notification.objects.create(...)
resp = self.client.patch(url, {"notification_id": notif.id}, format="json")
```
**What could go wrong:**
- Confusing `last_seen` with `last_read`
**Suggested checks:**
- Targeted pytest for notifications view tests
**Review questions:**
- Does the test prove behavior or implementation detail?

## Ticket 2: Add a Zendesk config-missing test
**Difficulty:** Easy
**Estimated time:** 1 hour
**Skills practiced:** settings overrides, integration boundary tests
**Story:** As a maintainer, I want a test for missing Zendesk config so we do not regress the `503` behavior.
**Why this is a good contribution:** High value, isolated.
**Acceptance criteria:**
- [ ] Add test for missing URL/token path
**Read these anchors first:**
- `openedx/core/djangoapps/zendesk_proxy/utils.py:64-66`
- `openedx/core/djangoapps/zendesk_proxy/tests/test_v1_views.py:55-120`

## Ticket 3: Add one more bookmark JS spec for failed remove
**Difficulty:** Easy
**Estimated time:** 1-2 hours
**Skills practiced:** legacy JS, Jasmine
**Story:** As a learner, I want the bookmark button state to remain trustworthy after a failed remove.
**Why this is a good contribution:** Small test-only change in an existing harness.
**Acceptance criteria:**
- [ ] Add failing-remove case
- [ ] Assert button state and error banner
**Read these anchors first:**
- `bookmark_button.js:72-120`
- `bookmark_button_view_spec.js:130-160`

## Ticket 4: Document the BFF warning in course-home README
**Difficulty:** Easy
**Estimated time:** 1 hour
**Skills practiced:** architecture communication
**Story:** As a contributor, I want the internal API stability warning to be easier to notice.
**Why this is a good contribution:** Documentation-only, architecture-aligned.
**Acceptance criteria:**
- [ ] Add or update local README/docs near `course_home_api`

## Ticket 5: Add a test for enrollment anti-enumeration
**Difficulty:** Medium
**Estimated time:** 2-3 hours
**Skills practiced:** authz tests
**Story:** As a maintainer, I want explicit coverage that another user's enrollment lookup returns `404`.
**Acceptance criteria:**
- [ ] Test unauthorized cross-user lookup
**Read these anchors first:**
- `enrollments/views.py:213-221`
- `enrollments/tests/test_views.py:155-230`

## Ticket 6: Add a learner-home helper timing note in docs
**Difficulty:** Easy
**Estimated time:** 1 hour
**Skills practiced:** performance reasoning
**Story:** As a new contributor, I want a note about aggregation hotspots before changing learner-home.

## Ticket 7: Add a progress-task invalid-user log assertion
**Difficulty:** Easy
**Estimated time:** 1 hour
**Skills practiced:** task testing
**Story:** As a maintainer, I want a direct assertion for missing-user logging in the progress task.

## Ticket 8: Add notification count test for empty app buckets
**Difficulty:** Easy
**Estimated time:** 1-2 hours
**Skills practiced:** API shape testing
**Story:** As a frontend consumer, I want stable keys even when counts are zero.

## Ticket 9: Add a test around duplicate tags normalization in Zendesk utility
**Difficulty:** Easy
**Estimated time:** 1 hour
**Skills practiced:** pure function/integration helper tests
**Story:** As support staff, I want clean deduplicated tags.

## Ticket 10: Add a comment explaining why CourseEnrollmentFactory ensures CourseOverview exists
**Difficulty:** Easy
**Estimated time:** 30 minutes
**Skills practiced:** reading invariants
**Story:** As a new test author, I want less surprise from enrollment factory behavior.

## Ticket 11: Add a notification list test for `tray_opened` with unseen rows
**Difficulty:** Medium
**Estimated time:** 2 hours
**Skills practiced:** event assertions

## Ticket 12: Add learner-home test around course sorting by enrollment date
**Difficulty:** Medium
**Estimated time:** 2-3 hours
**Skills practiced:** helper-level testing

## Ticket 13: Add one more enrollment serializer test for expired mode inclusion toggle
**Difficulty:** Medium
**Estimated time:** 2 hours
**Skills practiced:** serializer contract reading

## Ticket 14: Add docs note on `--ds=lms.envs.test` vs `--ds=cms.envs.test`
**Difficulty:** Easy
**Estimated time:** 30 minutes
**Skills practiced:** test environment literacy

## Ticket 15: Add a notifications test that proves only `web=True` rows show in list API
**Difficulty:** Easy
**Estimated time:** 1-2 hours
**Skills practiced:** queryset-based auth and filtering
