# Side Effects, Async, And Reliability

## Side-effect map

| Side effect | Where it happens | Risk |
| --- | --- | --- |
| Analytics event emission | `course_home_api/tasks.py:54-62` | Silent loss if task aborts |
| Notification row creation | `notifications/tasks.py:156-203` | Duplicate/grouping bugs |
| Immediate email send | `notifications/tasks.py:214-220` | Send-once correctness |
| Digest scheduling | `notifications/tasks.py:222-233` | Deduplication and retries |
| Push notification send | `notifications/tasks.py:235-243` | Partial success |
| Zendesk ticket creation | `zendesk_proxy/utils.py:81-113` | External failure and status translation |

## Reliability concepts in context

- Idempotency: `DigestSchedule` exists because task-level dedupe matters separately from notification-row flags.
- Retries: Celery may repeat work; design branches so duplicate sends are visible or harmless.
- Backpressure: notification tasks batch user IDs with `get_list_in_batches` in `notifications/tasks.py:129`.
- Failure visibility: background flows log, but not every failure is surfaced to the initiating user.

## Risky places

- Notification task mixes persistence and multiple side effects in one function.
- Zendesk proxy catches broad exceptions in `utils.py:111-113`, which is practical but can hide failure detail from callers.

## Drill

For `send_notifications`, identify which operations are safe to retry and which would need dedupe.
