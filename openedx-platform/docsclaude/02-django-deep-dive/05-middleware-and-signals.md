# Middleware and Django Signals

Official reference: [Django middleware](https://docs.djangoproject.com/en/4.2/topics/http/middleware/) | [Django signals](https://docs.djangoproject.com/en/4.2/topics/signals/)

## Middleware Anatomy

A Django middleware is a callable that wraps the view chain. The modern style:

```python
# Illustrative — not from the repo
class MyMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response
        # One-time setup goes here

    def __call__(self, request):
        # Code here runs before the view (inbound)
        response = self.get_response(request)
        # Code here runs after the view (outbound)
        return response
```

The important invariant: `self.get_response(request)` calls the rest of the middleware chain plus the view. Middleware that does NOT call `get_response` short-circuits — it returns a response without ever reaching the view. This is how rate-limit middleware, IP blocking, and maintenance mode work: they intercept the request and return a response directly.

The `MIDDLEWARE` setting in [lms/envs/common.py](lms/envs/common.py) lists middleware in order. The first middleware wraps all the rest. A useful mental model: `MIDDLEWARE = [A, B, C]` means the call chain is `A(B(C(view)))`. Request processing order is A → B → C → view. Response processing order is view → C → B → A.

## Important Middleware in This Codebase

**`SessionMiddleware`** — reads the session cookie, loads the session from the database or cache, and attaches it to `request.session`. Must run before any middleware that reads `request.session` (including auth middleware).

**`AuthenticationMiddleware`** — uses `request.session` to set `request.user`. Must run after `SessionMiddleware`.

**`CsrfViewMiddleware`** — checks CSRF tokens on unsafe methods (POST, PUT, DELETE). Must run before view dispatch.

**`CurrentRequestMiddleware` (from `crum`)** — stores the request in thread-local storage, making it accessible via `crum.get_current_request()` from anywhere in the call stack.

**`SafeSessionMiddleware` in [openedx/core/djangoapps/safe_sessions/middleware.py](openedx/core/djangoapps/safe_sessions/middleware.py)** — adds additional session security (prevents session fixation attacks, validates session user matches logged-in user). Look at this file to understand the platform's defense against session hijacking.

## The Signal System

Django signals are an in-process publish/subscribe mechanism. A signal is fired (`signal.send(sender, **kwargs)`) and all connected receivers run synchronously before `send()` returns.

The key facts:

1. **Synchronous** — signal handlers run in the caller's thread before `send()` returns. Slow handlers slow down the caller.
2. **No return value** — `send()` returns a list of `(receiver, return_value)` tuples, but callers almost never check them.
3. **Registered at import time** — handlers must be imported to be registered (this is why `ready()` exists in `apps.py`).
4. **Database transactions** — signals fire inside whatever database transaction the caller is in. This has critical implications (see below).

From [lms/djangoapps/grades/signals/handlers.py](lms/djangoapps/grades/signals/handlers.py):

```python
# From lms/djangoapps/grades/signals/handlers.py (approximately lines 55-75)
@receiver(score_set, dispatch_uid='submissions_score_set_handler')
def submissions_score_set_handler(sender, **kwargs):
    """
    Consume the score_set signal defined in the Submissions API, and convert it
    to a PROBLEM_WEIGHTED_SCORE_CHANGED signal...
    """
    ...
    PROBLEM_WEIGHTED_SCORE_CHANGED.send(...)
```

The `dispatch_uid='submissions_score_set_handler'` argument prevents double-registration — if the module is accidentally imported twice, the handler only connects once.

## The Sync-In-Transaction Trap

The most dangerous pattern in a signal-heavy codebase: a signal fires inside a database transaction, and the signal handler either reads uncommitted data or enqueues a Celery task that reads the data.

```python
# Illustrative — not from the repo
with transaction.atomic():
    enrollment = CourseEnrollment(user=user, course_id=course_key)
    enrollment.save()
    # post_save signal fires here — INSIDE the transaction
    # If the signal handler enqueues a Celery task that reads enrollment...
    # ...the task may run before the transaction commits
    # The task reads nothing (the row is not visible outside the transaction)
```

The fix is `transaction.on_commit()`:

```python
# Illustrative — not from the repo
from django.db import transaction

def post_save_handler(sender, instance, created, **kwargs):
    def enqueue_task():
        recalculate_grade.apply_async(args=[instance.pk])
    transaction.on_commit(enqueue_task)
```

`transaction.on_commit()` defers the callback until the outermost transaction commits. If the transaction is rolled back, the callback never runs.

In this codebase, the grade recalculation tasks are enqueued via signal handlers. Search for `transaction.on_commit` in the signals code — its presence or absence tells you whether the developers have accounted for this trap.

> **Senior aside:** *The sync-in-transaction trap is one of the most common causes of "intermittent" data inconsistency bugs in Django applications. The symptom is: a Celery task reads stale or missing data "sometimes." The root cause is always that the task was enqueued inside a transaction. Always use `transaction.on_commit()` for any side effect that reads data written by the current transaction.*

## OpenEdX Events vs. Django Signals

This codebase uses two signal systems:

**Django signals** (`django.dispatch.Signal`) — in-process, synchronous, no schema enforcement. Used for internal app-to-app communication within the monolith. Example: `COURSE_GRADE_CHANGED` in [openedx/core/djangoapps/signals/signals.py](openedx/core/djangoapps/signals/signals.py).

**OpenEdX Events** (`openedx_events`) — cross-service events with versioned schemas (using `attrs` data classes). Can be consumed in-process (like Django signals) or bridged to Kafka/Redis event buses for cross-service consumption. Example: `COURSE_ENROLLMENT_CREATED` from `openedx_events.learning.signals`.

The practical difference:

- Django signal: `COURSE_GRADE_CHANGED.send(sender=None, user=user, course_key=course_key, grade=grade)` — no schema, any kwargs.
- OpenEdX Event: `COURSE_ENROLLMENT_CREATED.send_event(enrollment=CourseEnrollmentData(...))` — typed schema, validated at construction.

When a signal is used for cross-service communication (e.g., other services need to know about enrollment), use OpenEdX Events. When a signal is purely internal (one app in the monolith notifying another), Django signals are acceptable.

## `disconnect` in Tests

Signal handlers make tests harder because they run side effects automatically. The pattern for isolating a test from signal effects:

```python
# Illustrative — not from the repo
from django.db.models.signals import post_save
from common.djangoapps.student.models import CourseEnrollment

# In your test:
post_save.disconnect(receiver=some_handler, sender=CourseEnrollment)
try:
    # your test code
finally:
    post_save.connect(receiver=some_handler, sender=CourseEnrollment)
```

The grades test suite uses this pattern extensively. See [lms/djangoapps/grades/tests/](lms/djangoapps/grades/tests/) for examples.

## Pitfall Checklist

- Middleware that does not call `get_response` short-circuits all downstream middleware, including error handling. If your middleware raises an exception before calling `get_response`, the error middleware does not run.
- Signal receivers registered with `dispatch_uid` are deduped by that UID. Without `dispatch_uid`, importing a module twice (possible in some test configurations) registers the handler twice, causing it to run twice.
- `signal.send()` calls receivers even if `sender` does not match — it calls ALL receivers, unless you passed `sender=MyModel` when connecting. Always specify a `sender` for model signals to avoid being called for every model's signal.
- `transaction.on_commit()` callbacks do NOT run if the test is wrapped in `TestCase` (which always rolls back) — the transaction never commits. Use `TransactionTestCase` to test `on_commit` callbacks.
- `signal.send_robust()` catches exceptions from receivers and returns them; `signal.send()` lets exceptions propagate. In production, use `send_robust()` for critical signals that should not be disrupted by a misbehaving receiver.
- Modifying `request` in middleware is permanent — the modified request is what the view receives. Document middleware side effects carefully; they are non-local.
- `__init__` in middleware is called once at server startup. `__call__` is called on every request. Do not put per-request state in `self` attributes set in `__init__` — it will be shared across requests in a threaded server.

## Drills

1. Open [lms/envs/common.py](lms/envs/common.py). Find the `MIDDLEWARE` list. For any three middleware classes, read their source code and identify: what does each add to `request`? What would break if it were removed?

2. Open [lms/djangoapps/grades/signals/handlers.py](lms/djangoapps/grades/signals/handlers.py). Find a signal handler that calls `apply_async`. Is it inside a `transaction.on_commit()` callback, or does it call `apply_async` directly? What is the consequence of the approach taken?

3. Open [common/djangoapps/student/models/course_enrollment.py](common/djangoapps/student/models/course_enrollment.py). The `enroll` classmethod fires `COURSE_ENROLLMENT_CREATED.send_event(...)`. Is this inside a `transaction.atomic()` block? What happens if the signal fires before the enrollment is committed to the database?

4. Find a test in [lms/djangoapps/grades/tests/](lms/djangoapps/grades/tests/) that disconnects a signal handler. Read the test. Why is the handler disconnected? What would happen if the handler were not disconnected?

5. Find a usage of `transaction.on_commit()` in the codebase. Read it. What callback is deferred? Could that callback run if the transaction is rolled back? What would happen to the Celery task in that case?
