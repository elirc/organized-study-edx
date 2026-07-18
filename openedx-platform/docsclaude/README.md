# Open edX Platform: Engineering Upskill Curriculum

This curriculum uses the `openedx-platform` repository as a laboratory for growing from junior to mid/senior-level engineering competence. Every concept is anchored in real code from this codebase, with file-and-line citations you can open and verify. The target is not "familiarity with Open edX" — it is transferable engineering judgment, grounded here.

The platform is a Python 3.12 / Django monolith powering two services: LMS (learner-facing) and CMS/Studio (authoring-facing). It uses Django REST Framework for APIs, Celery for async tasks, MySQL for relational data, MongoDB for course content, the XBlock plugin system for courseware components, and a Django signals bus for decoupled side effects. No React lives in this repository — micro-frontends are separate repos — so this curriculum treats the backend as the primary stack.

A reader finishing all eight modules should be able to: own a risky database migration, argue about layering in a design review, write a test that catches a real regression, read a signal handler chain and name the coupling risk, and explain why the opaque-key abstraction exists and what breaks if you bypass it.

## Week-by-Week Plan

| Week | Module | Theme |
|------|--------|-------|
| 1 | 01 — Language and Runtime Core | Python mental model: scope, closures, async, imports |
| 2 | 01 — exercises + 02 begins | Type annotations, runtime contracts |
| 3 | 02 — Django Deep Dive | Request/response cycle, models, DRF |
| 4 | 02 — exercises + 03 begins | Auth, middleware, signals |
| 5 | 03 — Server Mastery | Runtimes, Celery, XBlock, databases |
| 6 | 04 — Architecture and Patterns | Layering, validation, transactions, caching |
| 7 | 05 — Quality Engineering | Testing, debugging, performance, security |
| 8 | 06 + 07 — Practice + Career | Tickets, katas, review, interviews |

This pacing assumes 10–15 hours per week of focused study. A compressed track is in [00-fast-track.md](00-fast-track.md).

## Module Index

| Module | One-line hook |
|--------|--------------|
| [01 — Language and Runtime Core](01-language-and-runtime-core/README.md) | The Python mental model a junior needs to predict behavior without running the code. |
| [02 — Django Deep Dive](02-django-deep-dive/README.md) | How Django's request pipeline, ORM, DRF, middleware, and signals actually work in this codebase. |
| [03 — Server Mastery](03-server-mastery/README.md) | Runtimes, Celery internals, XBlock plugin system, database layer including MongoDB. |
| [04 — Architecture and Patterns](04-architecture-and-patterns/README.md) | Layering, boundaries, transactions, caching, and the named patterns this codebase uses. |
| [05 — Quality Engineering](05-quality-engineering/README.md) | Tests, debugging methods, performance thinking, and a security checklist for this stack. |
| [06 — Practice Tracks](06-practice-tracks/README.md) | Reading katas, modify tickets, build projects, and senior design exercises. |
| [07 — Career Skills](07-career-skills/README.md) | Code review, PR/RFC writing, and interview preparation grounded in this repo. |
| [CRITIQUE.md](CRITIQUE.md) | Honest self-assessment of this curriculum — read it before deciding how much to trust the material. |

## Conventions

**File references** are Markdown links with line ranges: [path/to/file.py:LINE-LINE](path/to/file.py#LLINE-LLINE). Open them in your editor. If a line range is approximate due to the file's size, the text says "approximately."

**Illustrative code** is hand-written to demonstrate a concept more cleanly than production code allows. It is always labeled:

```python
# Illustrative — not from the repo
```

**Quoted code** is copy-pasted from the repo with a citation. Do not confuse the two.

**Senior asides** are callouts marking observations that a senior engineer would notice and a junior would not. They are used sparingly — 1–3 per file — so they carry weight.

**Drills** at the end of each file are 5–30 minute tasks you do in the codebase, not quizzes.

## The Primary Feature Thread

Most worked examples trace the **course enrollment and grade recording flow**:

1. User registers: [openedx/core/djangoapps/user_authn/views/register.py](openedx/core/djangoapps/user_authn/views/register.py)
2. User enrolls: [openedx/core/djangoapps/enrollments/views.py](openedx/core/djangoapps/enrollments/views.py) → [api.py](openedx/core/djangoapps/enrollments/api.py) → [CourseEnrollment.enroll](common/djangoapps/student/models/course_enrollment.py#L675-L800)
3. Courseware access check: [lms/djangoapps/courseware/access.py:139](lms/djangoapps/courseware/access.py#L139)
4. Problem submission → grade signal: [lms/djangoapps/grades/signals/handlers.py](lms/djangoapps/grades/signals/handlers.py)
5. Async grade recalculation: [lms/djangoapps/grades/tasks.py](lms/djangoapps/grades/tasks.py)
6. Certificate issued: [lms/djangoapps/certificates/api.py](lms/djangoapps/certificates/api.py)

Secondary threads used to diversify examples:
- **Course authoring**: `cms/djangoapps/contentstore/` → modulestore → XBlock
- **Bulk instructor tasks**: `lms/djangoapps/instructor_task/api.py` → Celery
- **Content libraries**: `openedx/core/djangoapps/content_libraries/api/`
- **Login/session**: `openedx/core/djangoapps/user_authn/views/login.py`

## The Senior Mindset

A junior asks "how do I make it work?" A mid-level asks "is this the right pattern for this codebase?" A senior asks "what does this commit us to, who pays the cost if it's wrong, and how do we reduce blast radius before merging?"

This codebase rewards the senior mindset. It has a 10+ year history, live contractual interfaces between apps, performance-sensitive grade recalculation paths, and a signal bus that makes it easy to add a side effect without realizing you are doing it inside a database transaction. The curriculum tries to surface those traps explicitly.
