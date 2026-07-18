# System Map

## Repo shape

`openedx-platform` is a modular monolith with multiple runtime personalities.

| Area | What it owns | Evidence |
| --- | --- | --- |
| `lms/` | Learner-facing Django runtime | `lms/urls.py:97-119` |
| `cms/` | Studio/authoring Django runtime | `cms/urls.py:52-71` |
| `openedx/core/djangoapps/` | Shared platform apps and APIs | `openedx/core/djangoapps/enrollments/views.py:1-57` |
| `common/djangoapps/` | Shared data models and utility apps | `common/djangoapps/student/models/course_enrollment.py:132-188` |
| `xmodule/` | XBlock and modulestore-heavy learning content runtime | `pyproject.toml:11-52`, `xmodule/modulestore/tests/factories.py:99-182` |
| `docs/` | Existing project docs and ADRs | `docs/index.rst`, `docs/decisions/` |
| `lms/static/js`, `cms/static/js`, `common/static/js`, `xmodule/js` | Legacy and mixed frontend code | `package.json:11-38`, `docs/concepts/testing/testing.rst:250-289` |

## Runtime map

```text
Browser
  -> LMS routes in lms/urls.py
     -> Django views / DRF APIViews
        -> shared apps in openedx.core.djangoapps and common.djangoapps
           -> CourseOverview cache, CourseEnrollment, modulestore/XBlock, external services
           -> Celery tasks for analytics and notifications

Browser
  -> CMS routes in cms/urls.py
     -> authoring handlers and contentstore APIs

Legacy JS / Backbone / jQuery / RequireJS / Karma
  -> server-rendered pages and fragments

Webpack + Sass
  -> built static bundles for newer frontend slices and shared assets
```

## Ownership map

| Concern | Main files to start with | Public interface? |
| --- | --- | --- |
| LMS route composition | `lms/urls.py` | Yes |
| Studio route composition | `cms/urls.py` | Yes |
| Learner dashboard init | `lms/djangoapps/learner_home/views.py` | BFF-like internal API |
| Course home data | `lms/djangoapps/course_home_api/urls.py`, `.../outline/views.py` | BFF-like internal API |
| Enrollments | `openedx/core/djangoapps/enrollments/urls.py`, `.../views.py` | Public-ish REST surface inside platform |
| Notifications | `openedx/core/djangoapps/notifications/urls.py`, `.../views.py`, `.../tasks.py` | Internal platform API |
| Shared course metadata | `openedx/core/djangoapps/content/course_overviews/models.py` | Internal core model |
| Enrollment persistence | `common/djangoapps/student/models/course_enrollment.py` | Internal core model |
| Legacy bookmark UI | `openedx/features/course_bookmarks/` | Internal feature surface |
| CI and checks | `.github/workflows/unit-tests.yml`, `.github/workflows/js-tests.yml` | Project contract |

## Public interfaces vs private internals

Public or semi-public contracts:

- Route mounts in `lms/urls.py:118-160` and `cms/urls.py:93-144`.
- Course-home endpoints in `lms/djangoapps/course_home_api/urls.py:24-85`.
- Enrollment endpoints in `openedx/core/djangoapps/enrollments/urls.py:19-36`.
- Notification endpoints in `openedx/core/djangoapps/notifications/urls.py:18-36`.
- XBlock entry points in `pyproject.toml:11-52`.

Private or implementation-heavy internals:

- Modulestore and XBlock test factories in `xmodule/modulestore/tests/factories.py:99-182`.
- Enrollment queryset and manager details in `common/djangoapps/student/models/course_enrollment.py:132-260`.
- Notification batching and grouping details in `openedx/core/djangoapps/notifications/tasks.py:101-244`.

## Architectural boundaries worth taking seriously

- Studio vs LMS split: `docs/decisions/0005-studio-lms-subdomain-boundaries.rst:16-41`
- LMS should avoid broad modulestore usage: `docs/decisions/0011-limit-modulestore-use-in-lms.rst:1-18`
- Notifications live as a new shared LMS app for platform workflows: `docs/decisions/0016-add-notifications-app.rst:1-16`

## Verification Notes

- Verified top-level directories by shell listing.
- Verified existing docs convention under `docs/`.
- Verified runtime mounts in `lms/urls.py` and `cms/urls.py`.
