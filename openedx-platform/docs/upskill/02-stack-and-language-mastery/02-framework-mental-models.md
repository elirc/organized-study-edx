# Framework Mental Models

## Django request lifecycle

Concept -> code -> drill:

1. Concept: URL routing chooses a view, auth/permissions gate the request, helpers fetch domain data, serializers or templates shape output.
2. Why it matters: When debugging, you need to know whether a bug lives in routing, auth, domain logic, serialization, or template/JS glue.
3. Real code:
   - Route mount: `lms/urls.py:118-119`
   - View auth and access: `openedx/core/djangoapps/enrollments/views.py:183-225`
   - Template render: `openedx/features/course_bookmarks/views/course_bookmarks.py:46-59`
4. Failure modes:
   - Misplaced auth in the wrong layer.
   - Serializer or template shape drift after domain changes.
5. Drill:
   - Take `NotificationReadAPIView` in `openedx/core/djangoapps/notifications/views.py:185-235` and label router, auth, query filter, mutation, response.

## DRF mental model

Use DRF when you need:

- Authentication classes
- Permission classes
- Serialization
- Generic API views
- Consistent HTTP responses

Repo examples:

- `OutlineTabView` uses DRF `RetrieveAPIView`: `outline/views.py:86-192`
- `ProgressTabView` uses DRF `RetrieveAPIView`: `progress/views.py:55-155`
- `NotificationListAPIView` uses DRF `ListAPIView`: `notifications/views.py:42-77`

Sharp edges:

- A DRF view can still become an orchestration blob if too much domain assembly stays in `get`.
- Decorators and class attributes can hide shared auth policy.

## Celery mental model

Concept: A task is not just "do this later." It is a separate failure domain with separate retries, logging, and idempotency concerns.

Repo examples:

- Analytics emission after progress calculation: `course_home_api/tasks.py:24-62`
- Bulk notification creation and digest scheduling: `notifications/tasks.py:101-244`

Sharp edges:

- Retried tasks may duplicate sends.
- Partial success is common.
- Task code often needs stronger logging than request code.
