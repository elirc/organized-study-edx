# Writing Tests Here

## Recipes

### Happy path

- Enrollment read returns current user's enrollment.
- Start with `openedx/core/djangoapps/enrollments/tests/test_views.py:210-230`.

### Validation failure

- Zendesk proxy missing `subject` or `tags` returns `400`.
- Start with `zendesk_proxy/tests/test_v1_views.py:90-101`.

### Permission failure

- Enrollment lookup for another user returns `404`.
- Add alongside `enrollments/views.py:213-221`.

### Cross-user rejection

- Progress view for another student without staff/coach access returns `404`.
- Start with `progress/views.py:180-188`.

### Async side effect

- Progress task aborts when course id or user is invalid.
- Start with `course_home_api/tests/test_tasks.py:110-128`.

### Cache/query filtering

- Notification list excludes expired or non-web rows.
- Start with `notifications/tests/test_views.py:184-212`, `127-154`.

### JS UI state

- Bookmark button disables during request and restores after completion.
- Start with `bookmark_button_view_spec.js:89-125`.

## Commands

```bash
# Verified as attempted but failed due missing dependencies.
python -m pytest lms/djangoapps/course_home_api/tests/test_tasks.py -q --ds=lms.envs.test

# Inferred from docs and CI.
pytest openedx/core/djangoapps/enrollments/tests/test_views.py -q --ds=lms.envs.test
npm run test-jest
npm run test-karma
```
