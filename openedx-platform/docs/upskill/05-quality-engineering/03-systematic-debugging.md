# Systematic Debugging

General method:

1. Reproduce.
2. Narrow the layer.
3. Form the cheapest falsifiable hypothesis.
4. Test that hypothesis with logs, targeted requests, or a focused test.
5. Fix root cause.
6. Add regression coverage.

## Scenario: Targeted pytest fails before test collection
**Reproduction:** Run a single pytest command and get `ModuleNotFoundError: kombu`.
**First question:** Is the problem in the test file or startup/import environment?
**Narrowing path:**
1. Read the traceback and identify the earliest repo import.
2. Note that `conftest.py` imports `cms.conftest`.
3. Follow to `cms/__init__.py` and Celery bootstrap.
**Useful probes:**
- `pip show kombu`
- read `tox.ini`
- compare with `.github/workflows/unit-tests.yml:94-100`
**Likely root causes:**
- Test requirements not installed.
- Wrong virtualenv.
**Regression test to add:**
- Usually none; fix environment/bootstrap docs instead.
**Senior lesson:** Not every failing command is a feature bug. Environment parity is part of debugging.

## Scenario: Learner cannot see another learner's progress as staff coach
**Reproduction:** Request progress with `student_id` parameter and get `404`.
**First question:** Is the failure in ID parsing or access policy?
**Narrowing path:**
1. Inspect `progress/views.py:156-188`.
2. Check `has_ccx_coach_role` and staff access.
3. Verify target `student_id` exists.
**Useful probes:**
- breakpoint or log before `raise Http404`
**Likely root causes:**
- Invalid `student_id`
- user lacks coach/staff role
- CCX validation failure
**Regression test to add:**
- One authorized and one unauthorized cross-user progress access test.
**Senior lesson:** Privacy-preserving failures often look like "not found."

## Scenario: Notification tray count looks wrong
**Reproduction:** UI count differs from expected unseen notifications.
**First question:** Is the bug in read/seen semantics or queryset filters?
**Narrowing path:**
1. Compare `NotificationCountView` in `notifications/views.py:124-149` with list queryset in `77-95`.
2. Check `last_seen` versus `last_read`.
3. Confirm `web=True` filter.
**Useful probes:**
- targeted ORM query in shell
- unit test similar to `test_list_notifications_with_channels`
**Likely root causes:**
- counting seen/read differently
- app-name breakdown mismatch
- expired rows included elsewhere
**Regression test to add:**
- A test with one read-but-unseen and one seen-but-unread row.
**Senior lesson:** State naming matters. Similar fields often encode different product semantics.

## Scenario: Bookmark button shows error but state stays wrong
**Reproduction:** Click bookmark, request fails, button text/class appears inconsistent.
**First question:** Is the bug in AJAX branch handling or initial state setup?
**Narrowing path:**
1. Read `bookmark_button.js:32-120`.
2. Verify whether failure branch calls `setBookmarkState`.
3. Compare with Jasmine spec behavior in `bookmark_button_view_spec.js:130-160`.
**Useful probes:**
- browser devtools network tab
- add one focused Jasmine spec
**Likely root causes:**
- optimistic UI state without rollback
- error banner logic not paired with state reset
**Regression test to add:**
- failed add and failed remove should preserve prior button state
**Senior lesson:** Legacy UI bugs are often tiny state machine bugs.

## Scenario: Zendesk proxy returns 500
**Reproduction:** POST to proxy and get server error.
**First question:** Is the failure local config, remote API response, or local exception?
**Narrowing path:**
1. Inspect `utils.py:64-113`.
2. Check whether `ZENDESK_URL` and token exist.
3. Check outbound response status and content.
**Useful probes:**
- app logs
- mocked test mirroring `test_post`
**Likely root causes:**
- missing config
- network failure
- unexpected remote response shape
**Regression test to add:**
- configuration-missing path should return `503`
**Senior lesson:** Integration boundaries need precise status translation and logs.
