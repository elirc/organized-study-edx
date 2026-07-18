# Language Runtime Model

## Python in this repo

Concept: Python modules execute at import time, objects are often class-based, and runtime wiring can happen through decorators, entry points, and Django app loading.

Why it matters in production:

- Import-time failures can block all tests or app startup.
- Class-based views and models carry behavior as well as data.
- Side effects are often moved to Celery tasks rather than awaited inline.

Real repo anchors:

- Import-time Celery bootstrap sensitivity: `lms/__init__.py`, `cms/__init__.py`, and the observed `kombu` failure during pytest collection.
- Class-based API views: `lms/djangoapps/course_home_api/outline/views.py:86-192`, `openedx/core/djangoapps/enrollments/views.py:119-189`
- Model-centric domain logic: `common/djangoapps/student/models/course_enrollment.py:132-188`
- Background tasks: `lms/djangoapps/course_home_api/tasks.py:22-62`, `openedx/core/djangoapps/notifications/tasks.py:101-244`

Failure modes:

- Importing a module pulls in transitive dependencies you were not thinking about.
- A "simple" model read triggers more work than expected because managers and helpers embed policy.
- Background work hides correctness failures unless you log and test abort paths.

Drill:

Open `lms/djangoapps/course_home_api/tasks.py:24-45` and list every early-return condition.

Self-grade:

- Weak: Names "Python is interpreted."
- Solid: Explains import-time execution and why missing `kombu` blocked pytest.
- Strong: Explains how request code and task code differ in failure handling and observability.

## JavaScript in this repo

Concept: This repo has multiple frontend eras at once.

Why it matters:

- You cannot assume React, TypeScript, or modern bundler-only patterns.
- Testing style depends on the code era.

Real repo anchors:

- Backbone model URL logic: `openedx/features/course_bookmarks/static/course_bookmarks/js/models/bookmark.js:15-34`
- Backbone view mutation flow: `.../views/bookmark_button.js:32-120`
- Jasmine/Karma spec style: `.../spec/bookmark_button_view_spec.js:50-161`
- Build/test command split: `package.json:11-38`

Failure modes:

- Treating legacy code as if it had SPA state guarantees.
- Ignoring server-rendered context injected into inline JS.
- Writing new tests in the wrong harness.

Drill:

Compare `bookmark_button.js` to a modern React mental model. Which responsibilities stay the same even when the framework changes?
