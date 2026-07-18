# The Django Request/Response Cycle

Official reference: [Django request/response cycle](https://docs.djangoproject.com/en/4.2/topics/http/middleware/) | [URL dispatcher](https://docs.djangoproject.com/en/4.2/topics/http/urls/)

## How a Request Arrives

gunicorn receives a TCP connection, parses HTTP, and calls the Django WSGI application. Django's WSGI app (`lms/wsgi.py`) is the entry point — it is a Python callable that receives `environ` (the raw HTTP environment) and `start_response`. From that point, Django:

1. Builds a `HttpRequest` object from `environ`.
2. Passes the request through the middleware chain (inbound direction).
3. Resolves the URL to a view callable.
4. Calls the view, getting an `HttpResponse`.
5. Passes the response through the middleware chain (outbound direction).
6. Returns the response bytes to gunicorn.

The middleware chain is configured in `MIDDLEWARE` in [lms/envs/common.py](lms/envs/common.py). The order matters: middleware closer to the top processes the request first (inbound) and the response last (outbound). This means security middleware like CSRF and session middleware should be near the top.

## URL Routing in the LMS

The LMS URL configuration is split across multiple files. The root is [lms/urls.py](lms/urls.py). It includes sub-configurations:

```python
# From lms/urls.py (approximately — read the actual file for exact line numbers)
urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/enrollment/v1/', include('openedx.core.djangoapps.enrollments.urls')),
    path('api/user/', include('openedx.core.djangoapps.user_api.urls')),
    # ...many more
]
```

Each Django app defines its own `urls.py`, and the root URL file includes them. This is the standard Django pattern. The consequence for reading code: to trace a request to the `POST /api/enrollment/v1/enrollment` endpoint, you first check the root URL file to find which include handles `/api/enrollment/v1/`, then open that app's `urls.py` to find the view that handles `/enrollment`.

Open [openedx/core/djangoapps/enrollments/urls.py](openedx/core/djangoapps/enrollments/urls.py) and trace how `POST /api/enrollment/v1/enrollment` maps to a view class.

## DRF View Anatomy

Most API views in this codebase inherit from DRF's `APIView` rather than Django's plain `View`. The difference is that `APIView` adds:

- Content negotiation (parse JSON, form data, etc.)
- Authentication classes (check credentials before the view runs)
- Permission classes (check authorization after authentication)
- Throttling classes (rate limiting)
- Exception handling (turn exceptions into appropriate HTTP responses)

From [openedx/core/djangoapps/enrollments/views.py](openedx/core/djangoapps/enrollments/views.py):

```python
# Quoted from openedx/core/djangoapps/enrollments/views.py (approximately lines 70-120)
class EnrollmentCrossDomainSessionAuth(SessionAuthenticationAllowInactiveUser, SessionAuthenticationCrossDomainCsrf):
    """Session authentication that allows inactive users and cross-domain requests."""
    pass
```

This composite auth class mixes two base classes to create a specialized authentication that:
- Allows inactive users (needed for the enrollment flow, where a user may not yet have confirmed their email)
- Handles cross-domain CSRF (needed for MFE clients calling from a different origin)

Both parent classes override methods from DRF's `BaseAuthentication`. Python's MRO (Method Resolution Order) determines which parent's method runs — left-to-right, depth-first. Since Python uses C3 linearization, this is predictable but requires reading the class hierarchy carefully.

> **Senior aside:** *Composite authentication classes are a code smell if they grow too large. The pattern works here because both mixins are narrow. When you see a class inheriting from 3+ base classes, check whether the combined behavior is still comprehensible as a unit or whether it has become an implicit policy document with no single owner.*

## The Request Lifecycle in a DRF View

When a DRF `APIView` receives a request:

1. `dispatch()` is called, which calls `initial()`.
2. `initial()` runs: `perform_authentication()`, then `check_permissions()`, then `check_throttles()`.
3. `perform_authentication()` calls each class in `authentication_classes` in order until one returns a non-None (user, auth) tuple.
4. `check_permissions()` calls each class in `permission_classes`. All must allow the request.
5. If all checks pass, `get()`, `post()`, etc. is called — your view logic.

This sequencing is the invariant that makes DRF views safe by default: authentication runs before your view code. If `perform_authentication()` raises `AuthenticationFailed`, the view method never executes.

The security trap is putting logic in `dispatch()` or before `initial()` — that logic runs before authentication. In this codebase, look for `@method_decorator` on view methods to see where Django-level decorators are applied. These decorators run in a slightly different order than DRF's class-level attributes.

## Middleware: `crum` and Request Context

The `crum` library stores the current request in a thread-local:

```python
# Illustrative — not from the repo
import crum

class CurrentRequestMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        with crum.set_current_request(request):
            response = self.get_response(request)
        return response
```

After this middleware runs, `crum.get_current_request()` returns the current request from anywhere in the call stack — including deeply nested service functions that do not have `request` as a parameter. This is the mechanism that allows logging, tracking, and monitoring code to attach request context without threading the request through every function call.

The risk is that `crum.get_current_request()` returns `None` outside of a request context (in management commands, Celery tasks, and tests that do not set up the middleware). Code that calls it without checking for `None` will produce `AttributeError: 'NoneType' has no attribute 'user'` in those contexts.

## URL Reversals and `reverse()`

Django's `reverse('enrollment_view')` looks up the URL pattern by its `name=` argument and generates the URL. This is used throughout the codebase to avoid hardcoding URLs in code.

The risk in this codebase is that URL names are not namespaced in older apps. If two apps define a URL pattern with the same name, `reverse()` returns one of them, and which one depends on URL include order. Look for `app_name = 'enrollment'` or `namespace='enrollment'` in `urls.py` files — the newer apps use namespaces; the older ones do not.

## Pitfall Checklist

- Middleware order matters. CSRF middleware must run before views that check CSRF tokens. Session middleware must run before auth middleware that reads from the session.
- DRF's `authentication_classes` replaces Django's `@login_required` — do not mix them on the same view. `@login_required` returns a redirect (302); DRF authentication returns 401.
- `request.data` in DRF is the parsed request body. `request.POST` is the Django-level form data (does not parse JSON). Do not use `request.POST` in DRF views.
- `request.user` may be `AnonymousUser` even after authentication runs, if no credential was recognized. Check `request.user.is_authenticated` before using `request.user.id`.
- `APIView` subclasses that set `authentication_classes = []` disable authentication entirely. Any request reaches the view unauthenticated. This is sometimes intentional (public APIs) but often a mistake.
- URL reversals fail with `NoReverseMatch` at runtime if the URL pattern name does not exist or the arguments are wrong. These errors do not surface until the code path is exercised.
- DRF `throttle_classes` and `permission_classes` must be tuples or lists, not single class references. `permission_classes = IsAuthenticated` (without brackets) silently applies no permission checking.
- `get_response(request)` in middleware must be called exactly once. Middleware that short-circuits (e.g., returning a response before calling `get_response`) bypasses all downstream middleware and the view.

## Drills

1. Open [lms/urls.py](lms/urls.py) and trace the URL pattern for `GET /api/enrollment/v1/enrollments` to the view class that handles it. Read that view class. What authentication and permission classes does it use?

2. Open [lms/envs/common.py](lms/envs/common.py) and find `MIDDLEWARE`. List the middleware classes in order. Identify: which one adds `request.user`? Which one adds CSRF protection? What would break if their positions were swapped?

3. Find a view in [openedx/core/djangoapps/enrollments/views.py](openedx/core/djangoapps/enrollments/views.py) that uses `@method_decorator`. What Django decorator is applied? Does it run before or after DRF's authentication and permission checks?

4. Find the `dispatch()` override in any view class in this codebase. What does it do before calling `super().dispatch()`? Is there any code that runs before DRF's `initial()` (authentication/permission checking)?

5. Open [openedx/core/djangoapps/enrollments/urls.py](openedx/core/djangoapps/enrollments/urls.py). What are the URL names used in this file? Are they namespaced? What would `reverse('enrollment')` resolve to — and is that safe if another app defines a URL with the same name?
