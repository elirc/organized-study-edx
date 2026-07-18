# Fast Track: One Weekend Orientation

This is the compressed version for a time-constrained engineer who needs to get oriented fast. Four timed blocks, four goals. Do them in order. Do not skip the reading — the reading is the work.

---

## Block 1 — System Shape (90 minutes)

**Goal**: Build a mental map of what lives where and why two services share one repository.

Read [docs/decisions/0002-inter-app-apis.rst](docs/decisions/0002-inter-app-apis.rst) completely. This single ADR explains the architectural contract every Django app in this repo is supposed to follow: expose a public `api.py`, hide your models from other apps, treat other apps' internals as off-limits.

Then open the repository root and note the major top-level directories:

- `lms/` — the learner-facing service. URL routes in [lms/urls.py](lms/urls.py).
- `cms/` — Studio, the authoring service. URL routes in [cms/urls.py](cms/urls.py).
- `openedx/core/djangoapps/` — shared apps that both services depend on.
- `common/djangoapps/` — older shared apps, gradually being reorganized.
- `xmodule/` — the XBlock implementations for content types (video, problem, HTML, sequence, course).

Read [pyproject.toml](pyproject.toml) lines 1–20. The entry points under `[project.entry-points."xblock.v1"]` show how XBlock content types are registered as plugins — this is the stevedore plugin mechanism. You will see it again throughout the codebase.

Read [pyproject.toml](pyproject.toml) lines around `[tool.importlinter.contracts]`. The "lms and cms are independent" contract is enforced by import-linter at CI time. The list of `ignore_imports` is a live inventory of the boundary violations the team has not yet fixed. Each entry is a known architectural debt.

**Checkpoint**: Can you name which import-linter contract is violated by `openedx.core.djangoapps.course_groups.cohorts` importing from `lms.djangoapps.courseware.courses`? What does the comment say about it?

---

## Block 2 — Trace One Feature End to End (2 hours)

**Goal**: Build a concrete mental model of the enrollment flow, from HTTP request to database write to signal emission.

The enrollment flow is the best-connected path through the codebase. Trace it in this order:

**Step 1** — The API view. Open [openedx/core/djangoapps/enrollments/views.py](openedx/core/djangoapps/enrollments/views.py) and find `class EnrollmentView`. Notice the `authentication_classes` and `permission_classes` set on the class. Notice that the `post` method calls `api.add_enrollment(...)` — not a model directly. This is the ADR-0002 pattern: views call `api.py`, not models.

**Step 2** — The API function. Open [openedx/core/djangoapps/enrollments/api.py](openedx/core/djangoapps/enrollments/api.py). Find `add_enrollment`. Notice it delegates to a configurable `data_api` (see `DEFAULT_DATA_API`). This indirection allows the enrollment backend to be swapped in settings — an extensibility seam.

**Step 3** — The model method. Open [common/djangoapps/student/models/course_enrollment.py](common/djangoapps/student/models/course_enrollment.py) and read `CourseEnrollment.enroll` at approximately line 675–800. Notice:
- The `CourseEnrollmentStarted` filter runs first — this is the Hooks Extension Framework filter, which allows plugged-in code to block or modify enrollment before it happens.
- `check_access=False` by default — callers must opt into validation, which means callers that forget the flag silently skip enrollment-closed checks.
- The method ends by firing `COURSE_ENROLLMENT_CREATED.send_event(...)` — this is an OpenEdX Event (openedx-events), not a Django signal. Note the difference.

**Step 4** — The signal side effect. Open [lms/djangoapps/grades/signals/handlers.py](lms/djangoapps/grades/signals/handlers.py) and look for handlers decorated with `@receiver`. Each receiver is a side effect that runs synchronously in the same request/response cycle. Scroll until you find a handler that calls `.apply_async(...)` on a Celery task. That is the point where execution exits the HTTP request and continues on a worker.

**Checkpoint**: Can you explain the difference between an OpenEdX Event (`openedx_events.learning.signals.COURSE_ENROLLMENT_CREATED`) and a Django signal (`django.dispatch.Signal`)? Hint: look at the import paths. One is platform-internal, the other is a versioned cross-service contract.

---

## Block 3 — Make One Real Change (60–90 minutes)

**Goal**: Prove you can navigate the codebase, find the right file, make a change, and run the affected tests.

Pick the easiest modify ticket from [06-practice-tracks/02-modify-tickets.md](06-practice-tracks/02-modify-tickets.md) — labeled Easy. Read the ticket. Before touching code:

1. Find the files the ticket names.
2. Read the surrounding context (the 30 lines before and after the change point).
3. Write down what the change is and what could go wrong.
4. Make the change.
5. Run the test file the ticket names.

The test command pattern for this repo is:

```bash
pytest path/to/test_file.py::TestClass::test_method -x
```

The `--nomigrations` flag is set in `pyproject.toml` by default for all tests — migrations are skipped to keep test runs fast, but this means your model changes will not be automatically applied in tests unless you account for them.

If the tests pass, read the test code and ask: what isn't tested here that should be? That question is how you develop the testing instinct.

---

## Block 4 — Read Critically (45 minutes)

**Goal**: Practice the senior habit of reading code as a critic, not just a reader.

Open [CRITIQUE.md](CRITIQUE.md) and read it completely. Note where it flags weaknesses in this very curriculum — that is intentional, and it is a model of the kind of honest self-assessment a senior engineer applies to their own design docs and PRs.

Then open [lms/djangoapps/grades/rest_api/v1/gradebook_views.py](lms/djangoapps/grades/rest_api/v1/gradebook_views.py) and read the comment at approximately line 47. It says: "TODO these imports break abstraction of the core Grades layer." Read the imports the comment is pointing at. Can you explain specifically which contract is violated and what the consequence is if the grades internal API changes?

Then open [openedx/core/djangoapps/enrollments/views.py](openedx/core/djangoapps/enrollments/views.py) and find the comment "TODO Implement proper permissions" at approximately line 213. What is the security consequence if that endpoint is called without the missing permission check? Who can call it today?

Write down two observations in the form: "This code has [specific problem] because [reason], and the consequence is [effect]." That sentence structure is the code review voice you are building toward.

---

## What to Do Next

If you have another weekend, work through [01-language-and-runtime-core/README.md](01-language-and-runtime-core/README.md). The Python mental model module is the highest-leverage investment for a junior who is newer to Python — the language features that cause silent bugs in this codebase are not the obvious ones.

If you are already comfortable with Python, jump to [04-architecture-and-patterns/01-layering.md](04-architecture-and-patterns/01-layering.md). That file explains the structural rules of this codebase and what happens when they are violated — which is the most actionable knowledge for contributing to the repo.
