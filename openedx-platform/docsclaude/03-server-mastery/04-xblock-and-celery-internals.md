# XBlock Internals and Celery Task Lifecycle

Official reference: [XBlock docs](https://docs.openedx.org/projects/xblock/en/latest/) | [Celery task docs](https://docs.celeryq.dev/en/stable/userguide/tasks.html)

## The XBlock Plugin System

XBlock is the courseware component architecture. Every piece of learner-facing content — a video, a problem, an HTML page, a discussion, a sequence of units — is an XBlock. The plugin system works like this:

1. **Registration** — XBlock types are registered as entry points in [pyproject.toml](pyproject.toml) under `[project.entry-points."xblock.v1"]`. Example: `problem = "xmodule.capa_block:ProblemBlock"`.

2. **Discovery** — the `stevedore` library reads these entry points at runtime and builds a registry of available block types.

3. **Instantiation** — when the platform encounters a block reference (a `UsageKey`) in a course structure, it looks up the block type in the registry and calls the class's `__init__`.

4. **Field storage** — XBlock fields (`String`, `Integer`, `Dict`, etc.) are stored separately from the class, in a "field data" backend. The XBlock runtime provides a `field_data` object that the block uses to read and write its field values.

The key insight: an XBlock instance does not own its data. Its data lives in the field data backend, and the XBlock instance is a view over that data. This is why the same XBlock class can represent different states for different users — each user has separate entries in the student state backend.

## Field Scopes

XBlock fields have a `scope` attribute that determines where the data is stored:

- `Scope.content` — the OLX content (the "definition" of the block: the question text, the solution). Stored in the modulestore. Same for all users.
- `Scope.settings` — configuration per-usage (the block's settings in a specific course location). Stored in the modulestore. Same for all users.
- `Scope.user_state` — per-user, per-block state (student's answer, number of attempts). Stored in the student state backend (MySQL).
- `Scope.user_state_summary` — aggregated per-block state across all users. Used for analytics.
- `Scope.preferences` — per-user, cross-course preferences.

From [xmodule/capa_block.py](xmodule/capa_block.py):

```python
# From xmodule/capa_block.py (approximately lines 50-80)
attempts = Integer(
    help="Number of attempts taken by the student on this problem",
    default=0,
    scope=Scope.user_state
)

data = XMLString(
    help="XML data for the problem",
    scope=Scope.content,
    default='<problem></problem>'
)
```

`attempts` (user state) is stored per-user. `data` (content) is the problem definition — the same for everyone. When a student submits an answer, `attempts` is incremented in the student state backend. The problem XML in `data` never changes for the student.

## The Student State Backend

The student state backend maps `(user, block_usage_key, field_name)` → `value`. In production, this is the `StudentModule` model in MySQL. Look at [lms/djangoapps/courseware/models.py](lms/djangoapps/courseware/models.py) for the model definition.

`StudentModule` is one of the largest tables in the database on a production instance. Every student's answer to every problem is a row. For a course with 10,000 students and 100 problems, that is up to 1,000,000 rows just for problem state.

The access pattern is important: reads happen for every block render (loading the student's previous state). Writes happen only on submission. The table is read-heavy.

## XBlock Services

The XBlock runtime provides services to blocks via `self.runtime.service(block, 'service_name')`. Services are how blocks access Django systems:

- `block.runtime.service(self, 'user')` — returns user information.
- `block.runtime.service(self, 'field-data')` — returns the field data backend.
- `block.runtime.service(self, 'completion')` — returns the completion tracking service.
- `block.runtime.service(self, 'enrollments')` — returns enrollment information.

The runtime in [openedx/core/djangoapps/xblock/runtime/runtime.py](openedx/core/djangoapps/xblock/runtime/runtime.py) implements these service registrations. An XBlock that uses `self.runtime.service(self, 'grades')` can report scores, which triggers grade recalculation.

> **Senior aside:** *The service injection pattern is how the XBlock framework keeps blocks testable — in tests, you can provide mock services. The same block code works in LMS (with production services), Studio (with authoring services), and tests (with mock services). This is the dependency injection pattern applied at the plugin level.*

## XBlock AJAX Handlers

When a student interacts with an XBlock (clicks a button, submits an answer), the browser sends an AJAX request to the block's handler endpoint:

```
POST /courses/{course_id}/xblock/{usage_id}/handler/{handler_name}
```

The handler endpoint in [lms/djangoapps/courseware/block_render.py](lms/djangoapps/courseware/block_render.py) loads the XBlock, dispatches to the named handler method, and returns the handler's response. For problem submission, the handler is `submit_problem`, which:

1. Parses the submitted answer.
2. Grades the answer against the correct answer.
3. Updates `attempts` and `student_answers` in student state.
4. Returns JSON with the grade and feedback.
5. Fires a grade signal that triggers Celery recalculation.

This is the complete problem submission thread: HTTP → block_render.py → XBlock handler → grade signal → Celery.

## Celery Task Lifecycle in Detail

A Celery task goes through these states:

1. **PENDING** — the task message is in the queue. No worker has picked it up yet.
2. **STARTED** — a worker has picked up the message and started executing.
3. **SUCCESS** or **FAILURE** — the task completed or raised an unhandled exception.
4. **RETRY** — the task raised an exception and has been re-queued.

For instructor tasks, the `InstructorTask` model in MySQL tracks this state alongside Celery's own state. This is intentional — Celery's result backend (Redis) is volatile; the MySQL record persists.

The base class `LoggedPersistOnFailureTask` in [lms/djangoapps/instructor_task/tasks_base.py](lms/djangoapps/instructor_task/tasks_base.py) provides:

- Logging of task start, end, and failure.
- Persisting the failure result even when the task raises.
- Updating the `InstructorTask` record with progress.

```python
# Illustrative — not from the repo
class LoggedPersistOnFailureTask(Task):
    abstract = True

    def on_failure(self, exc, task_id, args, kwargs, einfo):
        # Save the failure result to the database
        update_instructor_task_with_failure(task_id, exc)
        super().on_failure(exc, task_id, args, kwargs, einfo)
```

## Task Idempotency

A task that runs twice should produce the same result as running once. This is important because:

- Celery can deliver a task message more than once (at-least-once delivery).
- Retry logic reruns tasks after failure.

The grade recalculation task is idempotent: recalculating a grade twice gives the same result (the second calculation overwrites the first with the same value). The CSV generation task is NOT perfectly idempotent — running it twice generates two files (or overwrites the first with the same data). The code handles this by checking if a task is already running before submitting a new one.

## Pitfall Checklist

- XBlock fields with `Scope.user_state` are per-user. Accessing `block.attempts` loads the current user's attempts. If you change `block.runtime.user_id` without resetting the field data cache, you read the wrong user's data.
- `block.save()` does NOT exist on XBlock instances — XBlock data is saved through the field data backend, not Django's ORM `save()`. Modifying a field value does not auto-save it. Explicit save calls are needed in some runtimes.
- XBlock handlers must return `webob.Response` objects, not Django `HttpResponse`. The `block_render.py` code converts between the two. Returning a Django response from a handler silently returns wrong content type.
- Celery tasks that accept Django model instances as arguments will fail: model instances are not JSON-serializable. Pass primary keys and reload in the task.
- The `InstructorTask` model prevents duplicate task submission via a unique constraint on `(task_type, task_input, task_key)`. If a task submission fails with `IntegrityError`, it means a task with identical parameters is already running. The API layer handles this and returns the existing task instead of creating a new one.
- XBlock field defaults are evaluated once when the class is defined. If the default is a mutable object, it is shared across instances — the same bug as Python's mutable default argument.
- `stevedore` loads entry points lazily by default. If the entry point module raises on import, the XBlock type silently fails to register. The block renders as an `ErrorBlock` instead. This is easy to miss in testing.

## Drills

1. Open [xmodule/capa_block.py](xmodule/capa_block.py). List the XBlock fields defined on `ProblemBlock`. For each field, identify its scope. Which fields are per-user? Which are shared across all users?

2. Open [lms/djangoapps/courseware/block_render.py](lms/djangoapps/courseware/block_render.py). Find the XBlock handler dispatch code. What happens if a student requests a handler that does not exist on the block? What HTTP status code is returned?

3. Open [openedx/core/djangoapps/xblock/runtime/runtime.py](openedx/core/djangoapps/xblock/runtime/runtime.py). Find where services are registered. List 5 services. For each, describe what the service provides to the block.

4. Open [lms/djangoapps/instructor_task/models.py](lms/djangoapps/instructor_task/models.py). Find the `InstructorTask` model. What fields prevent submitting a duplicate task? Under what conditions is this constraint relevant?

5. Trace the complete flow for a student clicking "Submit" on a multiple-choice problem. Start from the AJAX request URL, go through block_render.py, into the XBlock handler, through grade signals, to the Celery task. Name each file and approximately which function handles each step.
