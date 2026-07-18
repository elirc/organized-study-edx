# Runtimes Explained: LMS, CMS, and Workers

Official reference: [gunicorn docs](https://docs.gunicorn.org/en/stable/) | [Celery workers](https://docs.celeryq.dev/en/stable/userguide/workers.html)

## The Three Process Types

A production Open edX deployment runs three categories of processes, each with different characteristics:

**LMS web workers** — gunicorn processes running the Django LMS application. Handle HTTP requests from learners. URL root is [lms/urls.py](lms/urls.py). The entry point is [lms/wsgi.py](lms/wsgi.py). Settings are loaded from [lms/envs/common.py](lms/envs/common.py) plus environment-specific overrides. Multi-tenancy for multiple organizations happens here through the site configuration system.

**CMS web workers** — gunicorn processes running the Django CMS (Studio) application. Handle HTTP requests from course authors. URL root is [cms/urls.py](cms/urls.py). Entry point is [cms/wsgi.py](cms/wsgi.py). Settings from [cms/envs/common.py](cms/envs/common.py). LMS and CMS share the same database but have separate Django processes. The import-linter contract enforces that LMS and CMS code does not directly call into each other's internal modules.

**Celery workers** — separate Python processes running Celery tasks. No HTTP — they consume messages from Redis queues. The worker reads the same Django settings as the LMS (typically), so it has access to the same database and models. Multiple worker queues allow routing tasks to different worker pools (e.g., a high-priority queue for certificate generation, a low-priority queue for bulk grade reports).

## Why LMS and CMS Are Separate Processes

The split is a product boundary, not a technical one. LMS is the learner-facing product; CMS is the instructor/author-facing product. They have different scaling requirements (LMS serves millions of learners; CMS serves thousands of authors) and different performance profiles.

The shared database means data created in CMS (course content) is immediately readable in LMS — there is no sync step. The shared codebase (this repository) means a bug fix in the enrollment system benefits both.

The [docs/decisions/0013-cms-vs-studio.rst](docs/decisions/0013-cms-vs-studio.rst) ADR explains the naming: "CMS" is the internal Django application name; "Studio" is the product name visible to users. `cms/` in the repo is always Studio.

## gunicorn Worker Model

gunicorn uses one of several worker types. This platform typically uses sync workers (`gunicorn.workers.sync.SyncWorker`) or gevent workers. With sync workers:

- Each worker handles exactly one request at a time.
- While a worker waits for the database, it blocks — no other request can use that worker.
- Concurrency scales by running more workers (processes).
- The typical configuration for this platform: 2–4 workers per CPU core.

The number of concurrent requests the LMS can handle equals the number of gunicorn workers. A view that takes 500ms to respond (including DB queries) limits the server to 2–4 requests/second/CPU on sync workers. This is why slow DB queries are a critical performance concern.

> **Senior aside:** *Synchronous workers are predictable but not efficient under high I/O wait. An alternative is async workers (uvicorn, gevent, Tornado). This platform does not use them because async Django support in the views and signal handlers is incomplete. This is a known scaling limitation.*

## The Settings Hierarchy

Settings are structured as Python modules that import from each other:

```
lms/envs/
├── common.py          # Shared defaults for all LMS deployments
├── test.py            # Test-specific overrides (DATABASES = SQLite, etc.)
├── devstack.py        # Developer local overrides
└── production.py      # Production imports + env var overrides
```

`production.py` typically imports `common.py` and overrides specific settings from environment variables:

```python
# Illustrative — not from the repo
# lms/envs/production.py
from .common import *  # noqa: F403

DATABASES['default']['HOST'] = ENV_TOKENS.get('MYSQL_HOST', 'mysql')
SECRET_KEY = ENV_TOKENS['DJANGO_SECRET_KEY']  # Must be set — no default
```

This hierarchy is why `DJANGO_SETTINGS_MODULE=lms.envs.test` is set in test runs — the test settings include in-memory databases and disabled Celery.

## LMS vs. CMS: What's Shared, What's Separate

**Shared:**
- Django apps in `openedx/core/djangoapps/` — enrolled users, user profiles, content libraries
- Django apps in `common/djangoapps/` — student model, course modes, track events
- The MySQL database
- The MongoDB modulestore
- Redis (Celery broker + cache)

**Separate:**
- URL configurations
- Middleware stacks (LMS and CMS have different middleware)
- Some settings (LMS vs. CMS specific feature flags)
- Django apps in `lms/djangoapps/` (LMS only) and `cms/djangoapps/` (CMS only)
- Gunicorn processes

## Celery Queue Routing

Tasks are routed to different queues based on their characteristics:

```python
# From settings (approximately)
CELERY_TASK_ROUTES = {
    'lms.djangoapps.grades.tasks.recalculate_subsection_grade_v3': {
        'queue': settings.DEFAULT_PRIORITY_QUEUE,
    },
    'lms.djangoapps.instructor_task.tasks.calculate_grades_csv': {
        'queue': settings.HIGH_MEM_QUEUE,
    },
}
```

The grade recalculation task runs in the default queue — it is called frequently (on every problem submission) but is fast. The grades CSV task runs in the high-memory queue — it is called infrequently but loads entire course data into memory.

If all tasks shared one queue, a surge of grade CSV requests would starve grade recalculation tasks, causing visible latency for learners submitting problems.

## Pitfall Checklist

- The LMS and CMS processes start independently. A bug in LMS startup does not affect CMS startup. But a shared Django app (in `openedx/core/`) that fails to import will crash both.
- `DJANGO_SETTINGS_MODULE` must be set before `django.setup()` is called. In tests, `pytest-django` sets this from `pyproject.toml`. In Celery workers, it is set as an environment variable.
- gunicorn preloads the application by default (`preload_app = True`). This means model imports and signal handler registration happen once in the master process, not per worker. Memory is shared (copy-on-write) between workers initially.
- Celery `ALWAYS_EAGER = True` (common in test settings) makes tasks run synchronously in the current process. This is useful for tests but hides errors caused by task serialization — if a task argument is not JSON-serializable, `ALWAYS_EAGER=True` masks the error.
- The LMS can call CMS APIs via HTTP (through the service URL in settings), but not via direct Python imports. Any direct import from `cms.djangoapps` in LMS code is an import-linter violation.

## Drills

1. Open [lms/wsgi.py](lms/wsgi.py) and [cms/wsgi.py](cms/wsgi.py). What is different between them? Which settings module does each load?

2. Open [lms/envs/common.py](lms/envs/common.py) and find `INSTALLED_APPS`. How is this list structured? Find where the entry-point-based Django apps (from `pyproject.toml`) are included.

3. Open [lms/envs/test.py](lms/envs/test.py). Find the `DATABASES` setting. What database engine is used in tests? Why is this faster than MySQL? What class of bugs does it fail to catch?

4. Find the Celery queue routing configuration in the settings files. List the distinct queue names. For each queue, identify one task that routes to it and explain why it belongs there (not in the default queue).

5. Read [docs/decisions/0005-studio-lms-subdomain-boundaries.rst](docs/decisions/0005-studio-lms-subdomain-boundaries.rst). What architectural problem does this ADR address? How does the LMS contact the CMS when it needs course data that only CMS has?
