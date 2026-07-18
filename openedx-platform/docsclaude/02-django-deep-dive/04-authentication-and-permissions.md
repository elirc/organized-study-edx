# Authentication and Permissions

Official reference: [DRF authentication](https://www.django-rest-framework.org/api-guide/authentication/) | [DRF permissions](https://www.django-rest-framework.org/api-guide/permissions/)

## The Two-Layer Auth Model

Authentication in this codebase uses two layers:

1. **Django session auth** — for server-rendered pages and same-domain MFE calls. The browser sends a session cookie. Django resolves it to a user.
2. **JWT auth** — for cross-domain API calls from MFEs and third-party integrations. The client sends a `Bearer` JWT token in the `Authorization` header.

Both layers coexist because the platform is in transition: older pages use session auth; newer MFEs use JWT. Views that need to serve both clients use a composite authentication class that tries each method in order.

From [openedx/core/djangoapps/enrollments/views.py](openedx/core/djangoapps/enrollments/views.py):

```python
# Quoted from openedx/core/djangoapps/enrollments/views.py (approximately lines 60-70)
class EnrollmentCrossDomainSessionAuth(
    SessionAuthenticationAllowInactiveUser,
    SessionAuthenticationCrossDomainCsrf
):
    """Session authentication that allows inactive users and cross-domain requests."""
    pass
```

And further in the view:

```python
# Quoted from openedx/core/djangoapps/enrollments/views.py (approximately lines 100-120)
class EnrollmentView(APIView):
    authentication_classes = (
        JwtAuthentication,
        EnrollmentCrossDomainSessionAuth,
        BearerAuthenticationAllowInactiveUser,
    )
```

DRF tries each authentication class in order. The first one that returns `(user, auth)` wins. If none succeeds, the request is treated as anonymous. This means: JWT auth is tried first (for MFE clients), then session auth (for browser clients), then bearer token (for API integrations).

## `AllowInactiveUser` Variants

Several authentication classes in this codebase have `AllowInactiveUser` in their names. Django's default session authentication rejects users whose `is_active = False`. The `AllowInactiveUser` variants skip that check, allowing users who have not yet confirmed their email to enroll.

The enrollment flow needs this: a user registers, gets an email confirmation, and may enroll in a course before confirming. The enrollment view needs to allow this temporarily-inactive user.

The risk is that `AllowInactiveUser` effectively bypasses an account state check. If an admin deactivates an account for abuse, that user can still call any endpoint using the `AllowInactiveUser` auth class. This is a known tradeoff documented in the authentication class comments.

## Permission Classes

Where authentication answers "who are you?", permission classes answer "are you allowed to do this?". DRF calls every permission class's `has_permission()` method. **All must return `True`** — it is AND logic, not OR.

From [openedx/core/lib/api/permissions.py](openedx/core/lib/api/permissions.py):

```python
# Quoted from openedx/core/lib/api/permissions.py (approximately lines 14-45)
class ApiKeyHeaderPermission(permissions.BasePermission):
    """
    Django REST Framework permissions class used to manage API Key integrations
    Deprecated
    """
    def has_permission(self, request, view):
        api_key = getattr(settings, "EDX_API_KEY", None)
        if api_key is not None and request.META.get("HTTP_X_EDX_API_KEY") == api_key:
            audit_log("ApiKeyHeaderPermission used", ...)
            return True
        return False
```

Note the "Deprecated" in the docstring. The API key header approach is a legacy pattern — a shared secret in a header is less secure than OAuth tokens. It still exists because some internal services use it and the migration to proper OAuth is incomplete.

The `ApiKeyHeaderPermissionIsAuthenticated` class uses OR logic by combining two checks:

```python
# From openedx/core/lib/api/permissions.py (approximately lines 55-65)
class ApiKeyHeaderPermissionIsAuthenticated(ApiKeyHeaderPermission, permissions.IsAuthenticated):
    def has_permission(self, request, view):
        api_permissions = ApiKeyHeaderPermission.has_permission(self, request, view)
        is_authenticated_permissions = permissions.IsAuthenticated.has_permission(self, request, view)
        return api_permissions or is_authenticated_permissions
```

This is an OR permission — either the API key is present OR the user is authenticated. This pattern appears when an endpoint needs to be callable both by automated services (API key) and by authenticated users (session/JWT).

## Role-Based Access in the LMS

Beyond DRF permissions, the LMS has its own role system:

```python
# From lms/djangoapps/courseware/access.py (approximately lines 25-35)
from common.djangoapps.student.roles import (
    CourseBetaTesterRole,
    CourseInstructorRole,
    CourseStaffRole,
    GlobalStaff,
    OrgInstructorRole,
    ...
)
```

Roles are stored as `CourseAccessRole` model records in the database. The check `CourseStaffRole(course_key).has_user(user)` queries this table.

The `has_access` function in [lms/djangoapps/courseware/access.py:139](lms/djangoapps/courseware/access.py#L139) is not a DRF permission class — it is a domain-level authorization function. It is called from within view code (or from DRF permission classes that delegate to it):

```python
# From lms/djangoapps/courseware/access.py (approximately lines 139-160)
def has_access(user, action, obj, course_key=None):
    """
    Check whether a user has access to the given action on the given object.
    """
    # dispatch on obj type
    if isinstance(obj, CourseBlock):
        return _has_access_course(user, action, obj)
    elif isinstance(obj, XBlock):
        return _has_access_to_block(user, action, obj, course_key)
    # ... more dispatch
```

This function returns an `AccessResponse` object (not a bool), which carries both the boolean result and an `error_code` string explaining the denial reason. The `error_code` is used in the UI to show appropriate messages ("course not yet open", "not enrolled", etc.).

> **Senior aside:** *The `has_access` dispatch function is a known maintenance burden — every new type of object that needs access checking requires a new branch. A cleaner design would define an `Accessible` protocol and dispatch through method resolution. The function's age means refactoring it is high-risk: it is called from hundreds of places and any regression in access control would be a security issue.*

## The `openedx-authz` Integration

The codebase is gradually moving to `openedx-authz` for authorization — a more structured permission system. Look for `from openedx_authz.constants.permissions import COURSES_VIEW_COURSE` and similar imports in [cms/djangoapps/contentstore/views/course.py](cms/djangoapps/contentstore/views/course.py). This is the new system; the `has_access` function is the old system. Both coexist during the migration.

## `@login_required` vs. DRF Authentication

The `@login_required` decorator from `django.contrib.auth.decorators` redirects unauthenticated users to the login page (302 redirect). DRF's authentication returns 401 Unauthorized.

In this codebase, function-based views (non-DRF) use `@login_required`. DRF views use `authentication_classes`. They should not be mixed on the same view — `@login_required` runs before DRF's authentication, and if the Django session is not set, it redirects before DRF can try JWT authentication. This breaks API clients that use JWT.

Look for views in [lms/djangoapps/courseware/views/views.py](lms/djangoapps/courseware/views/views.py) that use `@login_required` — these are the older views that serve server-rendered pages, not API responses. They are correct for their use case.

## Pitfall Checklist

- DRF permission classes use AND logic. If you want OR logic, you must implement it explicitly (like `ApiKeyHeaderPermissionIsAuthenticated`).
- `authentication_classes = []` disables authentication. `permission_classes = []` disables all permission checks (allows anonymous access). Both are sometimes intentional for public endpoints.
- `request.user.is_anonymous` checks Django's AnonymousUser. `request.user.is_authenticated` is the complementary check. Do not use `request.user is None` — DRF always provides a user object, even for anonymous requests.
- The `AllowInactiveUser` authentication variants check credentials correctly but do not verify account state. They should only be used on endpoints where account deactivation should not block access.
- The API key header (`HTTP_X_EDX_API_KEY`) is in `request.META`, not `request.headers`. Django's `META` dict uses uppercase and underscores, with `HTTP_` prefix for headers. `Authorization: Bearer` is `request.META['HTTP_AUTHORIZATION']`.
- Role model queries hit the database on every call. If a view calls `has_access()` or `CourseStaffRole(...).has_user(user)` N times in a loop, that is N database queries. Cache role checks if you need them in tight loops.
- JWT tokens contain an expiry. Expired tokens return 401. If a client is not refreshing tokens, this appears as intermittent 401 errors — test for this explicitly.
- `@ensure_csrf_cookie` adds a CSRF cookie to the response. `@csrf_protect` enforces the CSRF check on POST. `@csrf_exempt` disables CSRF for a view. The cross-domain session auth classes handle CSRF separately through the `Cross-Domain-CSRF` mechanism.

## Drills

1. Open [openedx/core/djangoapps/enrollments/views.py](openedx/core/djangoapps/enrollments/views.py). Find `EnrollmentView`. List all authentication and permission classes it uses. For each, write one sentence: what credential or condition does it check?

2. Open [openedx/core/lib/api/permissions.py](openedx/core/lib/api/permissions.py). Read `IsCourseStaffInstructor`. What model does it query? What SQL query does `has_permission()` trigger? Is there any caching?

3. Open [lms/djangoapps/courseware/access.py](lms/djangoapps/courseware/access.py) and read the `_has_access_to_course` function. Trace all the conditions that return `ACCESS_GRANTED` for a regular enrolled student. What checks are performed in order?

4. Find a view in this codebase where `@login_required` and DRF authentication are used together. Explain the behavior when an unauthenticated request sends a JWT token — does `@login_required` intercept it before DRF can authenticate via JWT?

5. The comment at [openedx/core/djangoapps/enrollments/views.py:213](openedx/core/djangoapps/enrollments/views.py#L213) says "TODO Implement proper permissions." Read the endpoint. What is the current permission? What user could call this endpoint today? What is the security implication?
