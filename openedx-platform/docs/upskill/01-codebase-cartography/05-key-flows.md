# Key Flows

## Flow: Course Home Outline Data
**Why this flow matters:** This is a representative learner-facing BFF flow. It touches authentication, access checks, enrollment state, course metadata, dates, and tool assembly in one request.
**Open these files first:**
- `lms/urls.py:1013-1017` - mounts the course-home API.
- `lms/djangoapps/course_home_api/urls.py:44-85` - shows the outline and related endpoints.
- `lms/djangoapps/course_home_api/outline/views.py:184-260` - request handling and data assembly.
- `lms/djangoapps/course_home_api/tasks.py:22-62` - related async analytics flow.
**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | URL router | `lms/urls.py:1013-1017` | LMS mounts `api/course_home/` | path -> app include | Wrong route assumptions |
| 2 | BFF router | `course_home_api/urls.py:44-71` | Outline endpoint resolves | course key string | Internal API instability |
| 3 | API view | `outline/views.py:184-201` | Auth classes allow JWT, bearer, or session; tracing attrs set | authenticated request | Inactive-user handling |
| 4 | Access boundary | `outline/views.py:201-208` | `get_course_or_403` and masquerade setup | user + course key | Confusing staff vs learner context |
| 5 | Enrollment/context | `outline/views.py:212-253` | overview, enrollment, visibility flags, timezone, links | course overview + enrollment | Unenrolled/public behavior |
| 6 | Domain assembly | `outline/views.py:255-260` | outline tree and date blocks fetched for enrolled/staff | nested block tree | Expensive reads |
| 7 | Side effect | `course_home_api/tasks.py:24-62` | progress analytics can emit later via Celery | event payload | Async visibility |

**Validation and authorization:**
The view authenticates with `JwtAuthentication`, `BearerAuthenticationAllowInactiveUser`, and `SessionAuthenticationAllowInactiveUser` in `outline/views.py:184-188`. Course access is enforced through `get_course_or_403` and staff-aware masquerade setup in `outline/views.py:201-208`.
**Persistence and side effects:**
Reads come from `CourseOverview`, enrollment state, and course block/date helpers in `outline/views.py:212-260`. Related analytics emission happens in `course_home_api/tasks.py:47-62`, not inline with the request.
**Tests that cover it:**
`lms/djangoapps/course_home_api/outline/tests/test_view.py` and `.../test_goals.py` exist, but they were inspected by file presence only in this pass.
**What juniors usually miss:**
- This is a BFF, not a stable public API.
- Staff masquerade changes meaningfully affect data visibility.
- Public course visibility and unenrolled access are feature-flagged, not universal.
**What seniors notice:**
- The view does a lot of orchestration and is a candidate for boundary pressure.
- Data assembly crosses many app boundaries.
- Analytics is separated, which is good for latency, but event integrity still depends on async execution.
**Drill:**
Trace which fields in the response require an active enrollment and which can appear for staff or public access.
**Self-grade:**
- Basic: You can name the endpoint and its view.
- Solid: You can explain the access checks and the difference between route mount and view logic.
- Strong: You can identify which parts of the flow are expensive, which are policy-heavy, and where a bug could leak content.

## Flow: Learner Home Initialization
**Why this flow matters:** It is a good example of a dashboard aggregation endpoint that pulls from many subsystems and can hide performance costs behind a single response.
**Open these files first:**
- `lms/urls.py:197-203`
- `lms/djangoapps/learner_home/urls.py:13-18`
- `lms/djangoapps/learner_home/views.py:88-125`
- `lms/djangoapps/learner_home/views.py:441-459`
**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | URL router | `lms/urls.py:197-203` | learner home API mounted | path include | Hidden ownership |
| 2 | App router | `learner_home/urls.py:13-18` | `init/` resolves to `InitializeView` | request | None |
| 3 | View auth | `learner_home/views.py:444-450` | JWT, bearer, session auth plus permission gate | authenticated user | Restricted app misuse |
| 4 | Masquerade branch | `learner_home/views.py:451-458` | optional masquerade user selected | actual vs masked user | Operator confusion |
| 5 | Enrollment aggregation | `learner_home/views.py:88-125` | enrollments and course modes loaded | list of enrollments + map | N+1 or sorting cost |
| 6 | Access enrichment | `learner_home/views.py:290-324` | prerequisites, openness, staff access computed | dict keyed by course | Policy drift |

**Validation and authorization:**
The endpoint requires `IsAuthenticated` and `NotJwtRestrictedApplication` in `learner_home/views.py:444-450`.
**Persistence and side effects:**
The view reads enrollments, course modes, opt-outs, enterprise data, certificates, and more across helpers in `learner_home/views.py:88-239`.
**Tests that cover it:**
`lms/djangoapps/learner_home/test_views.py`, `test_serializers.py`, and `test_waffle.py` exist by file inventory.
**What juniors usually miss:**
- "One endpoint" does not mean "one query."
- Sorting and enrichment work can dominate latency.
- Dashboard code often becomes a magnet for hidden coupling.
**What seniors notice:**
- Many helper calls suggest a need to measure serial work.
- This is a prime place for accidental N+1 queries and cross-team contract drift.
**Drill:**
List five external subsystems learner home depends on before serialization.
**Self-grade:**
- Basic: You can describe the endpoint.
- Solid: You can name at least three helper groups it calls.
- Strong: You can propose what to instrument first if the dashboard gets slow.

## Flow: Enrollment Read And Update API
**Why this flow matters:** This flow teaches permission checks, throttling, serialization, and the difference between user-scoped and server-scoped access.
**Open these files first:**
- `lms/urls.py:118-119`
- `openedx/core/djangoapps/enrollments/urls.py:19-36`
- `openedx/core/djangoapps/enrollments/views.py:73-116`
- `openedx/core/djangoapps/enrollments/views.py:119-225`
- `openedx/core/djangoapps/enrollments/serializers.py:71-106`
**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | URL router | `lms/urls.py:118-119` | Enrollment API mounted | path include | None |
| 2 | Endpoint map | `enrollments/urls.py:19-36` | route chooses read/list/update views | username, course key | Ambiguous path shapes |
| 3 | Throttle/auth | `enrollments/views.py:73-116` | custom user/staff/API-key throttling | request identity | Abuse or over-throttling |
| 4 | Permission gate | `enrollments/views.py:211-221` | cross-user reads return 404 unless privileged | username scope | IDOR-style leakage |
| 5 | Serialization | `enrollments/serializers.py:71-106` | enrollment joined with course overview and modes | nested JSON | Expensive nested reads |

**Validation and authorization:**
`EnrollmentView` accepts JWT, bearer, or session auth in `enrollments/views.py:183-187`, then hides unauthorized cross-user lookups with a 404 in `enrollments/views.py:213-221`.
**Persistence and side effects:**
The view delegates enrollment retrieval to API helpers and serializes through `CourseEnrollmentSerializer` in `serializers.py:71-106`. Core enrollment invariants live deeper in `common/djangoapps/student/models/course_enrollment.py:132-188`.
**Tests that cover it:**
`openedx/core/djangoapps/enrollments/tests/test_views.py:155-230` includes happy-path enrollment tests.
**What juniors usually miss:**
- Returning 404 instead of 403 can be a deliberate anti-enumeration choice.
- API keys bypass some user throttling logic.
- Serializer shape depends on `CourseOverview`.
**What seniors notice:**
- The view claims it should stay lean, which is a useful design contract.
- Enrollment logic spans view, API helper, serializer, core model, and signals.
**Drill:**
Explain why this API needs both throttle logic and privilege-based lookup rules.
**Self-grade:**
- Basic: You can find the route and serializer.
- Solid: You can explain why cross-user requests may get 404.
- Strong: You can point to where invariants stop being "view concerns" and become domain concerns.

## Flow: Notifications List And Read State
**Why this flow matters:** It demonstrates per-user data isolation, bulk update semantics, and the difference between "seen" and "read."
**Open these files first:**
- `lms/urls.py:1063-1064`
- `openedx/core/djangoapps/notifications/urls.py:18-36`
- `openedx/core/djangoapps/notifications/views.py:42-95`
- `openedx/core/djangoapps/notifications/views.py:152-235`
- `openedx/core/djangoapps/notifications/models.py:39-80`
**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | URL router | `lms/urls.py:1063-1064` | Notification API mounted | include | None |
| 2 | List endpoint | `notifications/urls.py:24-31` | list/count/read routes exposed | authenticated request | Route proliferation |
| 3 | Auth decorator | `notifications/permissions.py:11-26` | shared auth and permission classes applied | user-bound request | Inconsistent usage if skipped |
| 4 | Queryset filter | `notifications/views.py:77-95` | only current user's web notifications and non-expired rows listed | paginated rows | Cross-user leakage if filter changed |
| 5 | Read mutation | `notifications/views.py:191-235` | single-id or app-wide mark-read paths | PATCH payload | Over-broad update |

**Validation and authorization:**
The decorator `allow_any_authenticated_user` sets auth and `IsAuthenticated` in `notifications/permissions.py:11-26`. Read mutations always filter by `user=request.user` in `notifications/views.py:216-231`.
**Persistence and side effects:**
Rows come from `Notification` in `notifications/models.py:39-80`. Read and seen timestamps mutate rows directly; event emission accompanies some state changes in `notifications/views.py:220-232`.
**Tests that cover it:**
`openedx/core/djangoapps/notifications/tests/test_views.py:39-239` covers list filtering, auth failure, tray-opened event emission, expiry filtering, and ordering.
**What juniors usually miss:**
- `last_seen` and `last_read` mean different user interactions.
- Queryset filters are the real permission boundary here.
- Expiry is enforced in the read model, not only by cleanup jobs.
**What seniors notice:**
- Bulk update endpoints deserve careful review for accidental scope expansion.
- User isolation depends on every mutation preserving `user=request.user`.
**Drill:**
Find every place in the views file where `request.user` scopes a query.
**Self-grade:**
- Basic: You know list vs read vs count endpoints.
- Solid: You can explain seen/read semantics.
- Strong: You can describe how a subtle filter bug would become a privacy incident.

## Flow: Notification Creation And Digest Scheduling
**Why this flow matters:** This is the best async flow in the inspected sample set. It teaches batching, preferences, grouping, and delayed side effects.
**Open these files first:**
- `openedx/core/djangoapps/notifications/tasks.py:101-244`
- `openedx/core/djangoapps/notifications/models.py:83-205`
- `docs/decisions/0016-add-notifications-app.rst:1-16`
**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Task entry | `notifications/tasks.py:102-113` | feature flag and validation gate | user ids + course + context | Silent suppression |
| 2 | Audience filtering | `notifications/tasks.py:129-152` | batches and per-user preferences loaded | filtered user ids | Preference mismatch |
| 3 | Row creation | `notifications/tasks.py:156-203` | in-app notification rows built and bulk created | unsaved then saved models | Duplicate/grouping errors |
| 4 | Immediate email | `notifications/tasks.py:214-220` | immediate cadence emails sent | user->notification map | send-once correctness |
| 5 | Digest scheduling | `notifications/tasks.py:222-233` | daily/weekly digests scheduled | user->cadence map | dedupe/retry concerns |
| 6 | Push/event side effects | `notifications/tasks.py:235-243` | events and push messages emitted | notification content | partial failure visibility |

**Validation and authorization:**
This is a background task, so auth is upstream. Validation is content-based through `is_notification_valid` in `notifications/tasks.py:246-254`.
**Persistence and side effects:**
Preferences and digest dedupe semantics live in `notifications/models.py:83-205`. The task mixes row creation, immediate email, digest scheduling, analytics event emission, and push dispatch.
**Tests that cover it:**
`openedx/core/djangoapps/notifications/tests/test_tasks_with_account_level_pref.py`, `push/tests/test_tasks.py`, and `email/tests/test_tasks.py` exist by file inventory.
**What juniors usually miss:**
- Idempotency is not free just because this is a Celery task.
- Grouping and bulk create change what "one notification" means.
- A task can partially succeed.
**What seniors notice:**
- This flow wants explicit replay and failure-observability strategy.
- Row-level flags and task-level dedupe are intentionally separate.
**Drill:**
Draw the branches for immediate email, digest email, push, and web-only notification creation.
**Self-grade:**
- Basic: You can describe the main branches.
- Solid: You can explain why digest scheduling needs its own model.
- Strong: You can identify where retries could duplicate side effects.

## Flow: Bookmark Tool Visibility And Page Interaction
**Why this flow matters:** It is a compact example of server policy plus client interaction in a legacy frontend stack.
**Open these files first:**
- `openedx/features/course_bookmarks/plugins.py:14-53`
- `openedx/features/course_bookmarks/views/course_bookmarks.py:26-87`
- `openedx/features/course_bookmarks/static/course_bookmarks/js/views/bookmark_button.js:32-120`
- `openedx/features/course_bookmarks/static/course_bookmarks/js/spec/bookmark_button_view_spec.js:59-161`
**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Tool gate | `plugins.py:26-33` | enrollment or bookmark edit permission enables tool | request + course key | Incorrect visibility |
| 2 | Page render | `course_bookmarks.py:30-59` | login, CSRF, course access, fragment render | HTML page context | Course access leak |
| 3 | Fragment render | `course_bookmarks.py:67-87` | API URL and language injected | HTML + inline JS | Context mismatch |
| 4 | JS click | `bookmark_button.js:32-90` | POST or DELETE performed; button state updated | ajax request | Broken UX or missing CSRF |
| 5 | JS tests | `bookmark_button_view_spec.js:59-161` | interaction and error states asserted | fake AJAX requests | Legacy harness fragility |

**Validation and authorization:**
Server access checks use `login_required`, `ensure_valid_course_key`, and `get_course_with_access` in `course_bookmarks.py:30-44`. Tool visibility also checks `EDIT_BOOKMARK` in `plugins.py:30-32`.
**Persistence and side effects:**
The page itself is server-rendered; mutation happens against a bookmarks API URL injected into the fragment in `course_bookmarks.py:76-83`.
**Tests that cover it:**
`openedx/features/course_bookmarks/tests/test_course_bookmarks.py:17-44` covers tool enabling. `bookmark_button_view_spec.js:59-161` covers client behavior.
**What juniors usually miss:**
- Server-side tool visibility is a permission decision, not just UI preference.
- Old JS tests still matter because the feature still ships.
**What seniors notice:**
- This is a classic legacy-island pattern: HTML shell, fragment, inline JS, separate API.
**Drill:**
Find where a non-enrolled staff user still gets bookmarks tool access.
**Self-grade:**
- Basic: You can explain click behavior.
- Solid: You can name the server and client boundaries.
- Strong: You can explain why permission checks must remain server-authoritative.

## Flow: Zendesk Proxy Ticket Submission
**Why this flow matters:** It is a clean security boundary example: authenticated input comes in, a privileged external call goes out.
**Open these files first:**
- `openedx/core/djangoapps/zendesk_proxy/urls.py:10-12`
- `openedx/core/djangoapps/zendesk_proxy/v1/views.py:21-44`
- `openedx/core/djangoapps/zendesk_proxy/v1/views.py:66-84`
- `openedx/core/djangoapps/zendesk_proxy/utils.py:22-113`
- `openedx/core/djangoapps/zendesk_proxy/tests/test_v1_views.py:17-120`
**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | URL route | `zendesk_proxy/urls.py:10-12` | `v1` route mounted | request | None |
| 2 | Auth + throttle | `v1/views.py:21-42` | per-user hourly throttle and inactive-user-capable auth | authenticated request | Abuse or support spam |
| 3 | Request shaping | `v1/views.py:66-74` | server uses authenticated user identity, not requester payload | subject/body/tags/custom fields | User spoofing if changed |
| 4 | External call | `utils.py:48-85` | payload JSON posted to configured Zendesk URL | ticket payload | Config or network failure |
| 5 | Error translation | `utils.py:64-113` | config and exception failures mapped to HTTP-ish statuses | status code | Hidden operational failures |

**Validation and authorization:**
The endpoint authenticates in `v1/views.py:38-42` and rate-limits in `v1/views.py:21-29`. It intentionally uses `request.user.username` and `request.user.email` instead of trusting the incoming requester payload in `v1/views.py:67-74`.
**Persistence and side effects:**
No local DB write is central here; the privileged side effect is `requests.post` to Zendesk in `utils.py:81-85`.
**Tests that cover it:**
`openedx/core/djangoapps/zendesk_proxy/tests/test_v1_views.py:55-120` covers active/inactive users, bad requests, and rate limiting.
**What juniors usually miss:**
- A proxy endpoint is a trust boundary, not a pass-through form handler.
- Rate limiting is part of correctness here, not only ops hygiene.
**What seniors notice:**
- The code is careful not to trust requester name/email from the body.
- URL construction relies on configured base URL; review for outbound-host assumptions.
**Drill:**
Explain why the view ignores the request body's requester identity fields.
**Self-grade:**
- Basic: You can explain the endpoint purpose.
- Solid: You can point to the spoofing defense.
- Strong: You can describe how you would test this boundary against abuse.

## Flow: Python And JS Test Execution In CI
**Why this flow matters:** Understanding the test contract prevents "works on my machine" confusion.
**Open these files first:**
- `.github/workflows/unit-tests.yml:19-125`
- `.github/workflows/js-tests.yml:11-74`
- `docs/concepts/testing/testing.rst:98-139`
- `docs/concepts/testing/testing.rst:236-289`
**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Python matrix | `unit-tests.yml:20-47` | shards, Python 3.12, Mongo 7, Ubuntu 24.04 | matrix vars | CI drift |
| 2 | Python env | `unit-tests.yml:72-125` | installs requirements, computes shard paths, runs pytest | shard test list | Environment mismatch |
| 3 | JS env | `js-tests.yml:26-73` | installs Node, Firefox, Python deps, npm deps, runs `npm run test` | build/test artifacts | Legacy browser assumptions |
| 4 | Local guidance | `testing.rst:118-139` | targeted pytest usage documented | pytest args | Docs/CI mismatch |

**Validation and authorization:**
Not an auth flow. The key validation is environment parity and shard correctness.
**Persistence and side effects:**
Coverage and warnings artifacts are uploaded in `unit-tests.yml:127-160`, `237-260`.
**Tests that cover it:**
The CI definitions are themselves the source of truth; shard-count verification appears in `unit-tests.yml:179-220`.
**What juniors usually miss:**
- The monolith has multiple test roots and settings modules.
- Missing dependencies can fail collection before your chosen test starts.
**What seniors notice:**
- Shard correctness is explicitly verified in CI.
- JS tests depend on pinned browser/runtime behavior.
**Drill:**
Write the smallest possible pytest command you would use to run an LMS-only test file locally.
**Self-grade:**
- Basic: You know which workflow runs Python and which runs JS.
- Solid: You know why `--ds=lms.envs.test` matters.
- Strong: You can predict why a dependency import problem blocks unrelated tests.
