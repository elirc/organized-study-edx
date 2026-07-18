# Runtime And Tooling Map

## Python runtime

- Python packaging root: `pyproject.toml:1-10`
- Packages exposed: `cms`, `common`, `lms`, `openedx`, `xmodule` in `pyproject.toml:11-16`
- Test environments: `tox.ini:1-18`
- Shared Django startup is heavy enough that missing dependencies break import during test collection, as seen with missing `kombu`.

## JavaScript runtime

- Asset commands live in `package.json:4-38`.
- Legacy frontend mixes Backbone, jQuery, RequireJS, Jasmine, Karma, and some React.
- Build pipeline uses webpack and a Python Sass wrapper: `package.json:4-15`, `docs/decisions/0017-reimplement-asset-processing.rst:161-183`.

## CI/runtime surfaces

| Surface | Main command | Evidence |
| --- | --- | --- |
| Python unit tests | `python -Wd -m pytest ... --cov=.` | `.github/workflows/unit-tests.yml:121-125` |
| JS tests | `npm run test` | `.github/workflows/js-tests.yml:71-73` |
| Docs | `make docs` -> `make -C docs html` | `Makefile:25-31` |
| Swagger/OpenAPI generation | `python manage.py lms generate_swagger ...` | `Makefile:28-31` |

## Environment and secrets

High-level rules:

- Do not hardcode secrets. See Zendesk auth token usage in `openedx/core/djangoapps/zendesk_proxy/utils.py:22-26`.
- Some apps allow inactive users through dedicated auth classes, for example `SessionAuthenticationAllowInactiveUser` in course home, learner home, notifications, enrollments, and Zendesk proxy.
- CI installs Mongo before many Python tests: `.github/workflows/unit-tests.yml:84-87`.

## Runtime boundaries

| Boundary | Why it matters |
| --- | --- |
| Browser vs Django HTML | Some flows are server-rendered pages with small JS islands, not SPA screens. |
| Browser vs BFF APIs | `course_home_api` and `learner_home` tailor payloads to frontend needs. |
| Django request vs Celery task | Progress analytics and notifications split user-facing work from background side effects. |
| Relational DB vs modulestore | Some features read relational snapshots like `CourseOverview`; others still touch modulestore/XBlock structures. |

## Python notes for JS engineers

- A Django app can expose routes, views, serializers, models, permissions, tasks, and tests in one package. That is normal here.
- Import time matters more than in typical Node apps. Missing transitive dependencies can fail test collection before your target module even loads.
- The line between "service layer" and "fat model" is not perfectly consistent in this repo, so always inspect where invariants actually live.
