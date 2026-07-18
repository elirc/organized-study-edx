# Module 02: Django Deep Dive

There is no React in this repository. The micro-frontends (learner dashboard, course home, authoring UI) live in separate repos and communicate with this codebase through REST APIs. This module covers the Django layer that those frontends call, plus the Django patterns that power the traditional Mako-rendered pages that still exist in the LMS and Studio.

The module covers the request/response cycle, the ORM and model managers, Django REST Framework (DRF) for API surfaces, authentication and permission classes, middleware and signals, and the Django admin and management commands. Every concept is illustrated with real code from this codebase.

## Why Django Deep Dive Before Architecture

Django is the frame around all the platform's logic. Before you can understand the architecture (Module 04), you need to be comfortable reading a Django view class, understanding what `authentication_classes` does, tracing through a serializer validation, and knowing what happens in Django's middleware chain. This module builds that foundation.

## Files in This Module

| File | What it teaches |
|------|----------------|
| [01-request-response-cycle.md](01-request-response-cycle.md) | How a request travels from socket to view to response; middleware chain; URL routing |
| [02-models-and-managers.md](02-models-and-managers.md) | Django ORM, model methods vs. managers, queryset chaining, N+1 traps |
| [03-drf-serializers-and-views.md](03-drf-serializers-and-views.md) | DRF APIView vs. ModelSerializer, validation, nested serializers, error responses |
| [04-authentication-and-permissions.md](04-authentication-and-permissions.md) | JWT, session auth, permission classes, the multi-auth pattern in this codebase |
| [05-middleware-and-signals.md](05-middleware-and-signals.md) | Django middleware anatomy, signal dispatch, the sync-in-transaction trap |
| [06-admin-and-management.md](06-admin-and-management.md) | Django admin customization, management commands, the instructor task pattern |
| [exercises.md](exercises.md) | Django-specific drills with self-grading rubrics |

## Primary Reference Points

The enrollment flow is the best thread for this module:

- View: [openedx/core/djangoapps/enrollments/views.py](openedx/core/djangoapps/enrollments/views.py)
- Serializer: [openedx/core/djangoapps/enrollments/serializers.py](openedx/core/djangoapps/enrollments/serializers.py)
- API: [openedx/core/djangoapps/enrollments/api.py](openedx/core/djangoapps/enrollments/api.py)
- Model: [common/djangoapps/student/models/course_enrollment.py](common/djangoapps/student/models/course_enrollment.py)

The instructor task flow is the second thread:

- View: [lms/djangoapps/instructor/views/api.py](lms/djangoapps/instructor/views/api.py) (approximately)
- Model: [lms/djangoapps/instructor_task/models.py](lms/djangoapps/instructor_task/models.py)
- Task: [lms/djangoapps/instructor_task/tasks.py](lms/djangoapps/instructor_task/tasks.py)
