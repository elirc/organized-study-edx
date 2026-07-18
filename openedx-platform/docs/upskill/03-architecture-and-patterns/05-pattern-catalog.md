# Pattern Catalog

## Pattern: BFF For A Specific Frontend
**Problem it solves:** Frontend needs a payload shaped around one screen, not a general public API.
**General shape:** One endpoint composes data from many sources and is allowed to change with the UI.
**Real example:** `lms/djangoapps/course_home_api/urls.py:20-22`
**Second example:** `lms/djangoapps/learner_home/views.py:441-459`
**Why this implementation works:** It documents instability explicitly and keeps the route surface small.
**Failure modes:**
- Consumers outside the intended UI start depending on it.
- View becomes a giant orchestration blob.
**Use it when:**
- One UI needs a tailored payload.
**Avoid it when:**
- You need a stable external integration contract.
**Drill:** Find another endpoint in the repo that looks like aggregation rather than domain CRUD.

## Pattern: Route Mount As System Map
**Problem it solves:** Large monoliths need one place to discover major surfaces.
**General shape:** Top-level URL file composes many app-level routers.
**Real example:** `lms/urls.py:97-119`
**Second example:** `cms/urls.py:52-71`
**Why this implementation works:** It makes runtime composition legible.
**Failure modes:**
- Route files become unreadable dumping grounds.
**Use it when:** You need high-level discoverability.
**Avoid it when:** You need per-feature ownership but no top-level summary.
**Drill:** Mark which mounts in `lms/urls.py` are learner-facing UI versus API.

## Pattern: Shared Auth Decorator For APIs
**Problem it solves:** Repeating auth classes and permissions across many views is noisy and error-prone.
**General shape:** Decorator applies `authentication_classes` and `permission_classes`.
**Real example:** `openedx/core/djangoapps/notifications/permissions.py:11-26`
**Second example:** No second example found.
**Why this implementation works:** It centralizes policy for a related view family.
**Failure modes:**
- A view forgets to use the decorator.
- Decorator hides unexpected auth semantics.
**Use it when:** Several endpoints share the same auth contract.
**Avoid it when:** Endpoints have materially different permission rules.
**Drill:** Explain what "inactive user allowed" means for this decorator.

## Pattern: Anti-Enumeration 404
**Problem it solves:** Prevent revealing whether another user's resource exists.
**General shape:** Return 404 for unauthorized cross-user lookups.
**Real example:** `openedx/core/djangoapps/enrollments/views.py:213-221`
**Second example:** `lms/djangoapps/course_home_api/progress/views.py:180-188`
**Why this implementation works:** It avoids confirming resource existence to unauthorized callers.
**Failure modes:**
- Inconsistent use across endpoints leaks side channels.
**Use it when:** Existence itself is sensitive.
**Avoid it when:** Clients legitimately need distinguishable auth failures.
**Drill:** Describe how this differs from a plain `403`.

## Pattern: Staff/Coach Masquerade Branch
**Problem it solves:** Operators need to inspect learner experience without removing learner-specific policies entirely.
**General shape:** Request user context is replaced or modified under controlled access.
**Real example:** `outline/views.py:203-210`
**Second example:** `progress/views.py:165-170`
**Why this implementation works:** It isolates masquerade setup in a helper rather than scattering special cases.
**Failure modes:**
- Staff context leaks into learner-visible decisions incorrectly.
**Use it when:** Support or coaching workflows need controlled impersonation.
**Avoid it when:** Auditing or privacy constraints forbid it.
**Drill:** Find which values are computed before vs after masquerade.

## Pattern: Lean View, Heavy Serializer Contract
**Problem it solves:** Views should not hand-build every response shape.
**General shape:** Serializer describes nested output and field sourcing.
**Real example:** `openedx/core/djangoapps/enrollments/serializers.py:71-106`
**Second example:** `serializers.py:34-68`
**Why this implementation works:** The contract is visible and field sources are explicit.
**Failure modes:**
- Serializer silently grows expensive computed fields.
**Use it when:** You need explicit transport shape.
**Avoid it when:** You are only rendering HTML templates.
**Drill:** Trace `course_details` back to its source model.

## Pattern: Model Manager As Query Vocabulary
**Problem it solves:** Repeating common filters everywhere leads to inconsistent data semantics.
**General shape:** QuerySet and manager provide named query helpers.
**Real example:** `common/djangoapps/student/models/course_enrollment.py:132-188`
**Second example:** No second example found.
**Why this implementation works:** `active`, `in_progress`, and related methods make policy reusable.
**Failure modes:**
- Manager becomes a second service layer without clear boundaries.
**Use it when:** Filters are truly ubiquitous.
**Avoid it when:** Logic needs external dependencies or multi-system orchestration.
**Drill:** Which helper in this queryset is time-sensitive?

## Pattern: Relational Cache Model
**Problem it solves:** Deep content storage is expensive for common read paths.
**General shape:** Cache a relational snapshot for dashboards, catalog, and about pages.
**Real example:** `openedx/core/djangoapps/content/course_overviews/models.py:44-67`
**Second example:** The ADR rationale for reduced modulestore dependence appears in `docs/decisions/0011-limit-modulestore-use-in-lms.rst:1-18`
**Why this implementation works:** Read-heavy views can avoid deeper storage on common paths.
**Failure modes:**
- Staleness
- invalidation pain
- consumers treating cache as universal truth
**Use it when:** Read frequency is high and source data is expensive.
**Avoid it when:** Strong immediate consistency is mandatory.
**Drill:** Explain why changing `CourseOverview.VERSION` is expensive.

## Pattern: Test Factory Encodes Hidden Invariants
**Problem it solves:** Complex domain setup is repetitive and error-prone in tests.
**General shape:** Factories create dependent rows or content structures automatically.
**Real example:** `common/djangoapps/student/tests/factories.py:153-192`
**Second example:** `xmodule/modulestore/tests/factories.py:99-182`
**Why this implementation works:** Tests stay focused on behavior, not setup mechanics.
**Failure modes:**
- Factory magic hides important invariants from learners.
**Use it when:** Setup cost is high.
**Avoid it when:** You need readers to see the exact shape explicitly.
**Drill:** Why does `CourseEnrollmentFactory` create or find `CourseOverview`?

## Pattern: Guarded External Proxy
**Problem it solves:** Internal systems need to perform a privileged external action on behalf of a user safely.
**General shape:** Authenticated request comes in, server rebuilds trusted identity, outbound request uses server-side credentials.
**Real example:** `openedx/core/djangoapps/zendesk_proxy/v1/views.py:66-74`
**Second example:** `openedx/core/djangoapps/zendesk_proxy/utils.py:22-26`
**Why this implementation works:** It avoids trusting caller-provided identity and keeps secrets server-side.
**Failure modes:**
- Trusting body identity fields
- weak rate limits
- poor error translation
**Use it when:** Users need a privileged integration but should not hold the credential.
**Avoid it when:** A direct client integration is safe and simpler.
**Drill:** What part of the incoming request body is intentionally ignored?

## Pattern: Custom Throttle For Abuse-Prone Endpoint
**Problem it solves:** Some endpoints need different request rates than default API traffic.
**General shape:** Subclass `UserRateThrottle` and set a route-specific rate.
**Real example:** `openedx/core/djangoapps/zendesk_proxy/v1/views.py:21-29`
**Second example:** `openedx/core/djangoapps/enrollments/views.py:99-116`
**Why this implementation works:** Staff/server traffic and user traffic can be treated differently.
**Failure modes:**
- Shared cache misconfiguration
- bypass via alternate auth path
**Use it when:** Abuse or accidental spam is likely.
**Avoid it when:** Global defaults are already correct.
**Drill:** Compare Zendesk throttle to enrollment throttle.

## Pattern: Bulk Create Then Requery
**Problem it solves:** Need efficient inserts plus later access to generated primary keys.
**General shape:** `bulk_create`, then fetch rows again using a correlation field.
**Real example:** `openedx/core/djangoapps/notifications/tasks.py:201-213`
**Second example:** `notifications/models.py:143-149` for preference creation
**Why this implementation works:** It balances insert efficiency with later side-effect needs.
**Failure modes:**
- Correlation key collisions
- duplicate fetches after retries
**Use it when:** Large batches must be inserted efficiently.
**Avoid it when:** You need row-by-row hooks or transactions with side effects.
**Drill:** What correlation field is used to re-fetch notifications?

## Pattern: Separate Row-Level And Task-Level Dedupe
**Problem it solves:** One dedupe strategy rarely fits both stored notifications and scheduled jobs.
**General shape:** Row flags handle one concern; a separate scheduling model handles task dedupe.
**Real example:** `notifications/models.py:188-193`
**Second example:** `notifications/tasks.py:222-233`
**Why this implementation works:** It keeps immediate-buffer semantics distinct from daily/weekly task scheduling.
**Failure modes:**
- Engineers assume one flag is enough for all cadences.
**Use it when:** Different async paths need different dedupe scopes.
**Avoid it when:** One operation truly is single-path.
**Drill:** Summarize the distinction in one sentence.

## Pattern: Background Analytics Emission
**Problem it solves:** User-facing requests should not block on analytics pipelines.
**General shape:** Compute payload and emit event in a task.
**Real example:** `lms/djangoapps/course_home_api/tasks.py:47-62`
**Second example:** notification events in `notifications/tasks.py:235-243`
**Why this implementation works:** Request latency and analytics delivery are decoupled.
**Failure modes:**
- Lost events
- stale payloads
- unobserved failures
**Use it when:** Analytics is valuable but not user-critical.
**Avoid it when:** The side effect is required for correctness.
**Drill:** Which fields are added to progress data before emit?
