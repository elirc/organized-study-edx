# Python For JavaScript Engineers

This page is intentionally extra Python-heavy.

## Translate the mental model

| If you know this in JS | Map it to this in Python/Open edX |
| --- | --- |
| Express route handler | Django view or DRF APIView |
| Middleware-auth + route guards | `authentication_classes`, `permission_classes`, decorators |
| JSON schema / DTO | DRF serializer |
| ORM model + repository mix | Django model + manager + helper APIs |
| Worker job | Celery task |
| Test factory | FactoryBoy or custom XBlock factory |

## Python concepts you should practice here

### 1. Import time is real

Example:

- Pytest import failed because `conftest.py` imported `cms.conftest`, which imported `cms/__init__.py`, which imported Celery-related code and required `kombu`.

Lesson:

- In Python, "I only want to run one test file" does not guarantee only that file's imports matter.

### 2. Classes often hold the web contract

Examples:

- `OutlineTabView` in `lms/djangoapps/course_home_api/outline/views.py:86-192`
- `NotificationListAPIView` in `openedx/core/djangoapps/notifications/views.py:42-77`

Read these like:

1. Class attributes set the rules.
2. Methods implement the behavior.
3. Helper imports show dependencies.

### 3. Models are not just tables

Examples:

- `CourseEnrollmentQuerySet.active()` in `common/djangoapps/student/models/course_enrollment.py:132-142`
- Manager methods in `course_enrollment.py:188-260`

Lesson:

- In this repo, data access, policy, and convenience logic sometimes live in the model layer, not only in service objects.

### 4. Exceptions are part of control flow

Examples:

- `collect_progress_for_user_in_course` catches invalid course IDs, missing users, and missing enrollments separately in `course_home_api/tasks.py:28-45`.
- Zendesk proxy turns `AttributeError` and `KeyError` into `400` in `zendesk_proxy/v1/views.py:75-80`.

Lesson:

- Python code often encodes expected failure branches with exceptions more directly than many JS codebases do.

### 5. Comprehensions and dict-building are everywhere

Examples:

- Course mode map construction in `learner_home/views.py:104-123`
- Count map in `notifications/views.py:133-143`

Lesson:

- When reading Python, slow down around comprehensions. They compress control flow into one expression.

## Drills

1. Rewrite `get_enrollments` from `learner_home/views.py:88-125` into plain English, line by line.
2. Find one `try/except` that protects correctness and one that only protects UX.
3. Explain why `CourseEnrollmentFactory` in `common/djangoapps/student/tests/factories.py:153-192` creates or finds a `CourseOverview`.

## Self-grading

- Weak: "Python is like JS but indentation-based."
- Solid: Explains imports, class attributes, exceptions, and comprehensions using repo examples.
- Strong: Can predict where hidden work or side effects happen before running the code.
