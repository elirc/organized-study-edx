# Module 03: Server Mastery

This module covers the runtime, infrastructure, and protocol layers that make the platform work. It goes beyond "how to write Django code" to "how Django, Celery, the XBlock runtime, MySQL, and MongoDB work together under load."

The platform has three categories of runtime complexity that a junior often underestimates:

1. **Two-database architecture** — relational data in MySQL, course content in MongoDB (via the modulestore). Code that queries both must handle different consistency guarantees.
2. **XBlock plugin system** — content types (video, problem, HTML, etc.) are plugins discovered and instantiated at runtime via the `stevedore` entry point mechanism. Understanding this system is necessary to read half the codebase.
3. **Celery task lifetime** — tasks are not just async functions; they have state, retry logic, result persistence, and routing rules that matter for correctness.

## Files in This Module

| File | What it teaches |
|------|----------------|
| [01-runtimes-explained.md](01-runtimes-explained.md) | gunicorn workers, Celery workers, the LMS vs. CMS runtime split |
| [02-http-handlers.md](02-http-handlers.md) | Request lifecycle deep dive, XBlock AJAX handlers, streaming responses |
| [03-databases-and-data-layer.md](03-databases-and-data-layer.md) | MySQL ORM, MongoDB modulestore, the N+1 trap, transactions, indexes |
| [04-xblock-and-celery-internals.md](04-xblock-and-celery-internals.md) | XBlock plugin system, field storage, runtime services, task lifecycle |
| [05-auth-and-multi-tenancy.md](05-auth-and-multi-tenancy.md) | Course-level multi-tenancy, org isolation, IDOR prevention, OAuth scopes |
| [exercises.md](exercises.md) | Runtime identification, database hunts, XBlock tracing drills |

## The Secondary Feature Threads

This module uses two secondary threads beyond the enrollment flow:

- **Problem submission**: XBlock AJAX handler → problem scoring → grade signal → Celery task
- **Instructor grade report**: Instructor dashboard → `instructor_task.api.py` → Celery → CSV in S3 → status poll
