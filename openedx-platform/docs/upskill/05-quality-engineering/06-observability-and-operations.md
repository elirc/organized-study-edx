# Observability And Operations

## What exists

- New Relic/custom monitoring attributes in course-home and learner-home flows: `outline/views.py:196-199`, `progress/views.py:210-213`
- Event tracking in progress analytics and notifications: `course_home_api/tasks.py:54-62`, `notifications/views.py:220-232`, `notifications/tasks.py:235-243`
- CI artifacts for warnings and coverage: `.github/workflows/unit-tests.yml:127-160`, `237-260`

## How would I know this broke?

| Flow | Signal |
| --- | --- |
| Course home outline | API failures, slow traces, learner complaints |
| Learner home init | dashboard load latency, error rates |
| Notifications | unread count mismatch, missing digests, event gaps |
| Zendesk proxy | support ticket creation failures and logs |

## Local vs prod difference reminders

- Local missing dependency failures may appear before app logic.
- CI includes Mongo and pinned system packages that your laptop may not.
- JS tests rely on browser/runtime setup that is easy to miss locally.
