# Concurrency and I/O in Open edX

Official references: [Python GIL docs](https://docs.python.org/3/glossary.html#term-global-interpreter-lock) | [Celery docs](https://docs.celeryq.dev/en/stable/) | [Django async support](https://docs.djangoproject.com/en/4.2/topics/async/)

Open edX's concurrency model has three distinct layers that interact in non-obvious ways: Django's synchronous request/response cycle, Celery's distributed task queue, and the GIL's effect on threading within a worker process. Understanding all three is necessary to read a signal handler chain and know whether a given operation is synchronous or asynchronous.

## The GIL

The Global Interpreter Lock means only one Python thread executes Python bytecode at a time in a given CPython process. The practical consequences:

- **CPU-bound work does not scale with threads in Python.** Two threads doing heavy computation on one CPU core will not run in parallel — they will time-slice around the GIL.
- **I/O-bound work does benefit from threads.** While one thread is waiting for a database response, the GIL is released, allowing another thread to run.
- **This is why gunicorn can use worker threads for Django.** The workers are spending most of their time waiting for MySQL or Memcached, not computing — the GIL releases during those waits.

In this codebase, CPU-bound work (grade recalculation, bulk report generation) is handled by Celery workers, not by threads within the gunicorn process. The GIL is not a limiting factor for Celery because each Celery worker is a separate process with its own GIL.

## Django's Sync/Async Story

Django supports both synchronous and async views as of Django 3.1. In this codebase, **almost all views are synchronous**. This is not an oversight — it is a deliberate choice given that most of the ORM, signal handlers, and third-party libraries used here are not async-safe.

The synchronous model means:

- One request ties up one gunicorn worker thread for its entire duration.
- A slow database query or upstream HTTP call blocks that worker.
- Concurrency comes from running many gunicorn workers, not from async.

The consequence for reading code: when you see `time.sleep()` or a synchronous HTTP call inside a view, it is a performance problem, not a bug in the async model. There is no event loop to yield to.

Look at [lms/djangoapps/courseware/block_render.py](lms/djangoapps/courseware/block_render.py) — the render path for XBlocks is entirely synchronous. Each XBlock's `student_view` is called sequentially. For a course page with 10 blocks, that is 10 sequential view renders before the response is assembled.

> **Senior aside:** *The lack of async in views is a known scalability constraint. Attempts to add async support have been slow because signal handlers — which run synchronously inside the request — make assumptions about thread-local state (see `crum.get_current_request()`). Changing the concurrency model would require auditing every signal handler.*

## Celery's Task Model

Celery is the async task backbone of this platform. When a view cannot or should not block on a long operation, it calls `.apply_async(...)` on a Celery task, which puts a message on a Redis queue. A Celery worker process picks up the message and executes the task independently.

The key files:

- [lms/djangoapps/grades/tasks.py](lms/djangoapps/grades/tasks.py) — grade recalculation tasks.
- [lms/djangoapps/instructor_task/tasks.py](lms/djangoapps/instructor_task/tasks.py) — bulk instructor operations (CSV export, bulk enrollment, certificate generation).
- [lms/djangoapps/certificates/api.py](lms/djangoapps/certificates/api.py) — certificate generation, which delegates to a Celery task.

The most important pattern to understand is the signal → task handoff. Look at [lms/djangoapps/grades/signals/handlers.py](lms/djangoapps/grades/signals/handlers.py) around the handler for `PROBLEM_WEIGHTED_SCORE_CHANGED`. The handler receives a Django signal (synchronously, inside the HTTP request), and its job is to call `recalculate_subsection_grade_v3.apply_async(...)`. The handler is fast — it just enqueues work. The actual grade computation happens on a Celery worker.

The pattern in [lms/djangoapps/grades/tasks.py](lms/djangoapps/grades/tasks.py):

```python
# Quoted from lms/djangoapps/grades/tasks.py (approximately lines 57-80)
@shared_task(base=LoggedPersistOnFailureTask)
@set_code_owner_attribute
def compute_all_grades_for_course(**kwargs):
    """
    Compute grades for all students in the specified course.
    """
    ...
    for course_key_string, offset, batch_size in _course_task_args(course_key=course_key, **kwargs):
        kwargs.update({...})
        compute_grades_for_course_v2.apply_async(
            kwargs=kwargs, queue=settings.POLICY_CHANGE_GRADES_ROUTING_KEY
        )
```

Notice: a task that fans out to more tasks. `compute_all_grades_for_course` is a coordinator — it does no actual grade computation, just schedules batches. This fan-out pattern avoids a single task that times out processing millions of students.

## Task Failure and Retry

Celery tasks can fail. The `base=LoggedPersistOnFailureTask` in the `@shared_task` decorator means failures are persisted — the task result is saved even when the task raises. This is used for the instructor task model, where the instructor checks the status of a long-running CSV export.

The retry pattern:

```python
# Illustrative — not from the repo
@shared_task(bind=True, max_retries=3)
def my_task(self, ...):
    try:
        do_something()
    except TemporaryError as exc:
        raise self.retry(exc=exc, countdown=30)  # retry after 30 seconds
```

In [lms/djangoapps/grades/tasks.py](lms/djangoapps/grades/tasks.py), look for `KNOWN_RETRY_ERRORS` — a tuple of exception types that are expected occasionally and should be retried automatically. `DatabaseError` and `ValidationError` are in that list. This tells you something: grades tasks run in a distributed system where transient DB failures are expected.

## Thread-Local State

Django (and this codebase) uses thread-local storage for request context. The `crum` library ([lms/djangoapps/courseware/block_render.py](lms/djangoapps/courseware/block_render.py) imports `crum.get_current_request()`) stores the current request in a thread-local variable.

This works fine in a synchronous Django server. It breaks in two scenarios:

1. Celery tasks — there is no current request in a Celery worker, so `crum.get_current_request()` returns `None`. Code in tasks that calls `get_current_request()` without checking for `None` will fail.
2. Async views — thread-locals are per-thread, not per-coroutine. In async code, multiple coroutines share a thread, so thread-locals break.

Search for `crum.get_current_request()` in the codebase and check whether each call site guards against `None`. The ones that don't are latent bugs waiting for an async migration.

## The Most Common Concurrency Bug in This Codebase

**Race condition in grade recalculation.** When a learner submits a problem, a signal fires, a Celery task is enqueued, and the task reads the problem score from the database. If the database write of the problem score has not committed by the time the task runs, the task reads stale data and computes an incorrect grade.

The code addresses this with `RECALCULATE_GRADE_DELAY_SECONDS = 2` in [lms/djangoapps/grades/tasks.py](lms/djangoapps/grades/tasks.py) — tasks are scheduled with a 2-second countdown (`countdown=RECALCULATE_GRADE_DELAY_SECONDS`) to allow the write to propagate. This is a heuristic, not a guarantee. On a loaded system, 2 seconds may not be enough.

> **Senior aside:** *The correct solution to read-your-own-writes in a task is to pass the necessary data as task arguments rather than re-reading from the database. The delay heuristic is simpler to implement but inherently fragile. The TODO in [lms/djangoapps/grades/signals/handlers.py](lms/djangoapps/grades/signals/handlers.py) around the delay constant acknowledges this.*

## Pitfall Checklist

- Celery tasks run in a separate process with no shared memory. Passing a Django model instance as a task argument does not work — pass the primary key and reload in the task.
- Thread-locals (including `crum.get_current_request()`) are `None` inside Celery tasks. Always guard against `None`.
- `@shared_task` is preferred over `@app.task` because it does not require access to the Celery app object at import time.
- `apply_async(countdown=N)` delays task execution but does not guarantee the task runs exactly N seconds later. High queue load can delay it further.
- Django signals fire synchronously. Slow signal handlers slow down the HTTP response. If a handler does database work or HTTP calls, it should enqueue a Celery task instead.
- The GIL does not protect against race conditions in I/O — two threads can interleave database reads and writes. Use `select_for_update()` or `transaction.atomic()` when you need serialization.
- Celery task state (`PENDING`, `STARTED`, `SUCCESS`, `FAILURE`) is stored in the result backend (Redis in this deployment). If Redis is cleared, task history is lost — this is why `InstructorTask` model stores task state in MySQL as well.
- `task.delay(arg)` is shorthand for `task.apply_async(args=[arg])`. It does not support `countdown`, `eta`, or `queue` — use `apply_async` for anything beyond the simplest fire-and-forget.
- If a task is `bind=True`, the first argument is `self` (the task instance). Forgetting `bind=True` when calling `self.retry()` raises `NameError`.
- Celery `soft_time_limit` sends a `SoftTimeLimitExceeded` exception; `time_limit` sends `SIGKILL`. Tasks that hold database connections or file handles should handle `SoftTimeLimitExceeded` to clean up.

## Drills

1. Open [lms/djangoapps/grades/signals/handlers.py](lms/djangoapps/grades/signals/handlers.py). Find the handler that fires a Celery task. What arguments does it pass? Which of those are serializable (JSON-safe)? Which are not?

2. Open [lms/djangoapps/instructor_task/tasks_base.py](lms/djangoapps/instructor_task/tasks_base.py). Read the base task class. What does it do that a plain `@shared_task` does not? What problem is it solving?

3. In [lms/djangoapps/grades/tasks.py](lms/djangoapps/grades/tasks.py), find the `KNOWN_RETRY_ERRORS` tuple. For each exception type listed, explain: why might this error be transient rather than permanent?

4. Search for `crum.get_current_request()` in three different files. For each, determine: is this call safe to make from a Celery task? How do you know?

5. Open [lms/djangoapps/courseware/block_render.py](lms/djangoapps/courseware/block_render.py) and find `make_track_function`. This creates a closure used for event tracking inside XBlocks. What does the closure capture? What happens if the closure is called after the request has ended (e.g., from a Celery task that delayed execution)?
