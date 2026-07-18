# Django Admin and Management Commands

Official reference: [Django admin](https://docs.djangoproject.com/en/4.2/ref/contrib/admin/) | [Management commands](https://docs.djangoproject.com/en/4.2/howto/custom-management-commands/)

## Django Admin in This Codebase

The Django admin at `/admin/` is used by Open edX site operators for data management operations that do not have a dedicated UI. It is not a primary interface — most operational tasks go through the instructor dashboard or management commands. But it is available and customized extensively.

Find admin registrations with:

```bash
grep -r "admin.site.register\|class.*ModelAdmin\|class.*StackedInline" lms/ --include="*.py" | head -20
```

The pattern in this codebase for admin customization:

```python
# From common/djangoapps/student/admin.py (approximately)
@admin.register(CourseEnrollment)
class CourseEnrollmentAdmin(admin.ModelAdmin):
    raw_id_fields = ('user',)
    list_display = ('user', 'course_id', 'mode', 'is_active', 'created')
    list_filter = ('mode', 'is_active')
    search_fields = ('user__username', 'user__email', 'course_id')
    date_hierarchy = 'created'
```

The `raw_id_fields = ('user',)` is important: without it, the admin renders a dropdown of all users, which loads the entire users table into memory. For a platform with millions of users, that crashes the admin. `raw_id_fields` replaces the dropdown with a text input plus a lookup popup.

## The `SimpleHistoryAdmin` Pattern

Models using `django-simple-history` have their admin classes inherit from `SimpleHistoryAdmin`:

```python
# Illustrative — not from the repo
from simple_history.admin import SimpleHistoryAdmin

@admin.register(CourseEnrollment)
class CourseEnrollmentAdmin(SimpleHistoryAdmin):
    ...
```

This adds a "History" button to each admin record showing all historical states. It is useful for debugging: "was this enrollment active at 3pm yesterday?" can be answered by viewing the history.

## Management Commands

Management commands (`manage.py <command>`) are how long-running administrative operations are triggered. In this codebase, they are used for:

- Grade recalculation (`manage.py compute_grades`)
- User retirement (`manage.py remove_retired_users`)
- Bulk enrollment (`manage.py batch_enroll_users`)
- Database migrations (`manage.py migrate`)
- Course structure rebuilds

A management command lives in `<app>/management/commands/<name>.py`:

```python
# Illustrative — not from the repo
from django.core.management.base import BaseCommand

class Command(BaseCommand):
    help = 'Recompute grades for a course'

    def add_arguments(self, parser):
        parser.add_argument('course_id', type=str)
        parser.add_argument('--batch-size', type=int, default=100)

    def handle(self, *args, **options):
        course_key = CourseKey.from_string(options['course_id'])
        # do the work...
        self.stdout.write(self.style.SUCCESS('Done'))
```

Look at [lms/djangoapps/grades/management/commands/compute_grades.py](lms/djangoapps/grades/management/commands/compute_grades.py) for a real example. Note how it uses `apply_async` to fan out to Celery tasks rather than computing grades synchronously in the command — long-running management commands should always delegate to Celery to avoid timeouts and memory pressure.

## The Instructor Task Pattern

The most important async operation pattern in this codebase is the **instructor task**: a long-running operation initiated by an instructor that runs in Celery and reports progress back to the instructor dashboard.

The key files:

- [lms/djangoapps/instructor_task/api.py](lms/djangoapps/instructor_task/api.py) — the API for submitting tasks
- [lms/djangoapps/instructor_task/models.py](lms/djangoapps/instructor_task/models.py) — the `InstructorTask` model that tracks task state
- [lms/djangoapps/instructor_task/tasks_base.py](lms/djangoapps/instructor_task/tasks_base.py) — the base Celery task class for instructor tasks

The flow:

1. Instructor clicks "Generate Grade Report" in the dashboard.
2. The view calls `instructor_task.api.submit_calculate_grades_csv(request, course_key)`.
3. `submit_calculate_grades_csv` creates an `InstructorTask` record in the database, then calls `submit_task()` which calls `task.apply_async()`.
4. The Celery task runs `calculate_grades_csv`, which writes a CSV to S3 and updates the `InstructorTask` record with status and progress.
5. The instructor polls the task status endpoint, which reads the `InstructorTask` record, until status is `SUCCESS`.

The `InstructorTask` model stores:
- `task_type` — which kind of task (grade CSV, bulk enrollment, etc.)
- `task_input` — JSON-encoded input parameters
- `task_output` — JSON-encoded output (progress, error message, file location)
- `task_state` — Celery task state (`QUEUED`, `RUNNING`, `SUCCESS`, `FAILURE`)

This pattern is reusable: any long-running instructor operation that produces a file or modifies many records follows it. Look at [lms/djangoapps/instructor_task/api.py](lms/djangoapps/instructor_task/api.py) for the full list of operations that use it.

> **Senior aside:** *The instructor task pattern is the right design for long-running operations — the request returns immediately with a task ID, and the client polls for status. The failure mode is well-handled: if the Celery worker crashes, the task is retried (or marked FAILED with a message). The antipattern is making the HTTP request wait synchronously for the operation to complete — that times out for large courses.*

## `drf-spectacular` and API Discovery

Management commands are not exposed via the API, but understanding what commands exist is part of system knowledge. The command in [lms/djangoapps/instructor_task/management/commands/](lms/djangoapps/instructor_task/management/commands/) (if it exists) vs. the Celery task shows the split: management commands are triggered by operators with server access; Celery tasks are triggered by instructor-facing UI.

## Pitfall Checklist

- Management commands run in the application process with all Django settings loaded. They can import models and call Django ORM methods. But they have no `request` object — `crum.get_current_request()` returns `None`.
- `BaseCommand.handle()` should not be called directly — use `call_command('my_command', arg)` from code, or `manage.py my_command arg` from the shell.
- `self.stdout.write()` vs. `print()` in management commands: `stdout.write` uses Django's style helpers for colored output and respects `--no-color`. `print()` always goes to stdout and cannot be captured in tests using `call_command(stdout=buffer)`.
- Django admin actions (`@admin.action`) are called with the QuerySet of selected objects, not individual instances. Using `instance.save()` inside an action instead of `queryset.update()` causes N saves instead of one.
- `raw_id_fields` on ForeignKey fields prevents loading the full related table in admin. Always use it for user or course foreign keys on any model with more than a few hundred related objects.
- The admin is not protected by rate limiting by default. An attacker with admin credentials can enumerate users or download large datasets quickly. Consider adding throttling.
- `InstructorTask.task_output` is JSON-encoded as a string, then stored in a text column. Deeply nested JSON or very long outputs can exceed column limits if not sized correctly.

## Drills

1. Open [lms/djangoapps/instructor_task/api.py](lms/djangoapps/instructor_task/api.py). Find `submit_calculate_grades_csv`. Trace the call: what `InstructorTask` record is created? What Celery task is called? What arguments does it receive?

2. Open [lms/djangoapps/instructor_task/models.py](lms/djangoapps/instructor_task/models.py). Read the `InstructorTask` model. What fields store task input and output? What is the `task_key` field used for? What prevents duplicate tasks for the same operation on the same course?

3. Open [lms/djangoapps/grades/management/commands/compute_grades.py](lms/djangoapps/grades/management/commands/compute_grades.py). Read the command. Does it run grade computation synchronously or delegate to Celery? What happens if the command is killed mid-run?

4. Find a `ModelAdmin` class in this codebase that uses `list_display` with a custom method (not just a model field). Read the method. Does it make a database query? If so, does the admin list view have an N+1 problem?

5. Find a management command that accepts `--batch-size` or similar pagination arguments. Why does it accept this argument? What would happen without it on a production dataset with millions of records?
