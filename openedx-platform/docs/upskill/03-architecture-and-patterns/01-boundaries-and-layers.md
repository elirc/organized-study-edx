# Boundaries And Layers

## Intended layers

| Layer | What it should own | Real examples | Common leak |
| --- | --- | --- | --- |
| Routing | URL composition and app mounting | `lms/urls.py:97-119`, `cms/urls.py:52-71` | Business logic in route files |
| Transport/API | Auth, validation, response shaping | `enrollments/views.py:119-225`, `notifications/views.py:42-95` | Too much orchestration in `get` |
| Domain/service | Enrollment rules, notification grouping, access policies | `common/djangoapps/student/models/course_enrollment.py`, `notifications/tasks.py` | Hidden domain logic in helpers and models |
| Persistence | `CourseOverview`, `CourseEnrollment`, `NotificationPreference` | `course_overviews/models.py:44-140`, `notifications/models.py:39-205` | Direct view dependence on storage quirks |
| Worker | Async analytics, digests, cleanup | `course_home_api/tasks.py`, `notifications/tasks.py` | Non-idempotent retries |
| Frontend | User interaction and rendering | bookmark JS files | Trusting UI-only permission checks |
| Test | Factories, fixtures, environment scaffolding | `common/djangoapps/student/tests/factories.py`, `xmodule/modulestore/tests/factories.py` | Factories hiding too much setup |

## Good boundaries

- Course-home routes declare BFF instability explicitly: `course_home_api/urls.py:20-22`
- Zendesk proxy uses authenticated server identity instead of trusting request payload identity: `zendesk_proxy/v1/views.py:67-74`
- Notification auth policy is centralized in a decorator: `notifications/permissions.py:11-26`

## Boundary leaks

- `OutlineTabView` is a transport layer object that also performs heavy orchestration across dates, enrollment, overview, tools, and updates: `outline/views.py:192-260`
- `CourseEnrollment` model layer carries substantial query and domain behavior: `course_enrollment.py:132-260`

## Junior / Mid-level / Senior ladder

- Junior: Name the layer a file belongs to.
- Mid-level: Spot when one layer is doing another layer's job.
- Senior: Propose a migration path that improves boundaries without destabilizing behavior.
