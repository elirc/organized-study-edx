# File Reading Order

## Junior path

| File | Why it matters | Do not get distracted by |
| --- | --- | --- |
| `README.rst` | Establishes repo identity and stack | Ecosystem details outside this repo |
| `package.json` | Shows JS build and test commands | Full dependency list |
| `pyproject.toml` | Shows Python packaging and plugin entry points | Every XBlock entry immediately |
| `lms/urls.py` | Best LMS route map | Every regex route on first pass |
| `cms/urls.py` | Confirms Studio is separate | Every contentstore handler |
| `docs/decisions/0005-studio-lms-subdomain-boundaries.rst` | Explains subdomain split | Historical nuance on first read |
| `docs/decisions/0011-limit-modulestore-use-in-lms.rst` | Explains why some code avoids modulestore | Migration details |
| `lms/djangoapps/course_home_api/urls.py` | Small, tractable BFF surface | Versioning anxieties |
| `lms/djangoapps/course_home_api/outline/views.py` | Real request assembly flow | Every response field on day one |
| `openedx/core/djangoapps/enrollments/views.py` | DRF, permission, throttle, serialization | Rare branches first |
| `openedx/features/course_bookmarks/views/course_bookmarks.py` | Server-rendered feature with legacy JS | Template details |
| `openedx/features/course_bookmarks/static/course_bookmarks/js/views/bookmark_button.js` | Old frontend interaction pattern | Framework nostalgia |

## Mid-level path

| File | Why it matters | Watch for |
| --- | --- | --- |
| `lms/djangoapps/learner_home/views.py` | Aggregation endpoint with cross-app reads | N+1 and aggregation costs |
| `lms/djangoapps/course_home_api/progress/views.py` | Cross-layer permission + grade computation | Student/staff visibility logic |
| `lms/djangoapps/course_home_api/tasks.py` | Async analytics side effect | Abort conditions and observability |
| `openedx/core/djangoapps/notifications/views.py` | Authenticated API surface | Bulk updates and read/seen semantics |
| `openedx/core/djangoapps/notifications/tasks.py` | Batching, grouping, cadence scheduling | Idempotency and duplicate sends |
| `openedx/core/djangoapps/notifications/models.py` | Preference and digest persistence | Uniqueness and indexing |
| `common/djangoapps/student/models/course_enrollment.py` | Core enrollment invariants | Model weight and legacy coupling |
| `openedx/core/djangoapps/content/course_overviews/models.py` | Cached course metadata layer | Version bumps and invalidation |
| `.github/workflows/unit-tests.yml` | True CI contract for Python | Sharding complexity |
| `docs/concepts/testing/testing.rst` | Official local test guidance | Outdated wording vs current CI |

## Senior path

| File | Why it matters | Senior noticing |
| --- | --- | --- |
| `docs/decisions/0016-add-notifications-app.rst` | Tells you why notifications became a shared app | Organizational coupling |
| `openedx/core/djangoapps/notifications/tasks.py` | Heavy side-effect orchestration | Failure visibility and replay gaps |
| `common/djangoapps/student/models/course_enrollment.py` | Core invariant surface | Domain logic weight in model layer |
| `lms/djangoapps/course_home_api/outline/views.py` | High-value learner request path | Boundary leaks and serializer pressure |
| `lms/djangoapps/learner_home/views.py` | Dashboard aggregation | Serial work and hidden dependencies |
| `openedx/core/djangoapps/zendesk_proxy/utils.py` | External service boundary | Error handling, SSRF assumptions, rate limits |
| `.github/workflows/js-tests.yml` | Legacy JS test contract | Fragility and environmental assumptions |

## First 30 files if you have a full week

Read the junior and mid-level tables in order, then add:

1. `openedx/core/djangoapps/zendesk_proxy/v1/views.py`
2. `openedx/core/djangoapps/zendesk_proxy/utils.py`
3. `openedx/core/djangoapps/enrollments/serializers.py`
4. `openedx/core/djangoapps/enrollments/permissions.py`
5. `openedx/core/djangoapps/enrollments/tests/test_views.py`
6. `openedx/core/djangoapps/notifications/tests/test_views.py`
7. `common/djangoapps/student/tests/factories.py`
8. `xmodule/modulestore/tests/factories.py`
9. `openedx/features/course_bookmarks/static/course_bookmarks/js/spec/bookmark_button_view_spec.js`
10. `docs/concepts/testing/testing.rst`
