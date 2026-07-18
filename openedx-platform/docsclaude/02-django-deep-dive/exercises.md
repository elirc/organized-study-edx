# Module 02 Exercises

## Self-Grading Scale

- **0** — Could not attempt; the concept is still opaque.
- **1** — Wrong on a key detail; understand the error now.
- **2** — Mostly right, missed a subtlety.
- **3** — Correct with a clear explanation that would satisfy a senior reviewer.

---

## Exercise 1: Trace a Request (25 min)

Make this request (or simulate it in your head by reading the code):

```
POST /api/enrollment/v1/enrollment
Content-Type: application/json
Authorization: Bearer <jwt-token>
Body: {"course_id": "course-v1:edX+DemoX+2024", "mode": "audit"}
```

**Predict and trace:**
1. Which middleware processes this request first?
2. Which authentication class succeeds in authenticating the JWT?
3. Which serializer validates the body?
4. Which function actually creates the enrollment record?
5. What database tables are written to?
6. What signals or events are fired after the enrollment is created?
7. What HTTP status code and response body does the view return on success?

**Strong answer (score 3)**: cites specific classes, methods, and line ranges for each step. Names the signals that fire and what each signal receiver does. Identifies any Celery tasks enqueued.

---

## Exercise 2: N+1 Hunt (20 min)

Open [lms/djangoapps/courseware/views/views.py](lms/djangoapps/courseware/views/views.py). Find any view that renders a page with multiple courses or enrollments.

**Predict and check:**
Does the view use `select_related` or `prefetch_related` when querying enrollments or course overviews? If not, how many database queries does the view make for a user with 10 enrolled courses?

**Verification**: Add `connection.queries` logging (or run the Django debug toolbar equivalent) to count queries. Compare actual vs. predicted.

**Strong answer**: states the exact number of queries, names which model access triggers each extra query, and proposes the fix.

---

## Exercise 3: Write a Test for Authentication (30 min)

Write (without running — write the code and verify it would work by reading the test patterns in the repo) a test that verifies:

- An unauthenticated request to `POST /api/enrollment/v1/enrollment` receives a 401 response.
- An authenticated request from a user without the right permissions receives a 403 response.
- An authenticated request with valid data succeeds with 200.

Use the factory patterns from [common/djangoapps/student/tests/factories.py](common/djangoapps/student/tests/factories.py).

**Strong answer**: uses `APIClient` (from DRF test utilities), uses `UserFactory`, correctly sets `Authentication` headers, and asserts on response status codes.

---

## Exercise 4: Signal Timing (20 min)

Read this code from [common/djangoapps/student/models/course_enrollment.py](common/djangoapps/student/models/course_enrollment.py) around the `enroll` method (approximately lines 790-810).

**Predict:**
The `COURSE_ENROLLMENT_CREATED.send_event(...)` call fires an event inside `enroll()`. Is `enroll()` called inside a database transaction? Trace back from `enroll()` — does the view or API layer wrap it in `transaction.atomic()`?

If yes: what is the consequence for any event handler that tries to read the enrollment record from the database?

If no: is there a risk that the event fires but the enrollment write fails (and the event consumer acts on a non-existent enrollment)?

**Strong answer**: identifies whether `enroll()` is inside a transaction, names the consequence of each scenario, and identifies the `transaction.on_commit()` pattern as the fix if needed.

---

## Exercise 5: Middleware Order Bug (15 min)

Suppose someone accidentally reorders `MIDDLEWARE` in [lms/envs/common.py](lms/envs/common.py) so that `AuthenticationMiddleware` comes BEFORE `SessionMiddleware`.

**Predict:**
What happens? Specifically: what does `request.user` contain when `AuthenticationMiddleware` runs without `request.session` being populated?

**Check**: Read Django's `AuthenticationMiddleware` source or its documentation. What does it read to determine the current user?

**Strong answer**: explains that `AuthenticationMiddleware` reads `request.session['_auth_user_id']`, which does not exist if session middleware has not run — so `request.user` becomes `AnonymousUser` for all requests, breaking authentication silently.

---

## Exercise 6: DRF Serializer Source (10 min)

In [openedx/core/djangoapps/enrollments/serializers.py](openedx/core/djangoapps/enrollments/serializers.py), `CourseSerializer` has:

```python
invite_only = serializers.BooleanField(source="invitation_only")
```

**Predict:**
If a `CourseBlock` object (not `CourseOverview`) is passed to `CourseSerializer`, does `source="invitation_only"` work? What attribute does it look up on the object?

**Check**: Look at `CourseBlock` (in [xmodule/course_block.py](xmodule/course_block.py)) and `CourseOverview` (in [openedx/core/djangoapps/content/course_overviews/models.py](openedx/core/djangoapps/content/course_overviews/models.py)). Does each have an `invitation_only` attribute?

**Strong answer**: identifies whether each object type has the attribute, identifies the attribute type (model field vs. XBlock field), and explains what DRF does when the attribute is missing (raises `AttributeError` during serialization).

---

## Exercise 7: Admin N+1 (15 min)

Find a `ModelAdmin` in this codebase where `list_display` includes a field that accesses a ForeignKey.

**Predict:**
How many database queries does the admin list page make for 25 records (the default `list_per_page`)?

**Fix:**
Write the `list_select_related` attribute that would reduce this to 2 queries.

**Strong answer**: identifies the ForeignKey access, counts queries (1 for the list + N for related objects = N+1), and writes `list_select_related = ('related_model',)`.

---

## Exercise 8: Signal Double-Registration (10 min)

In [lms/djangoapps/grades/signals/handlers.py](lms/djangoapps/grades/signals/handlers.py), most `@receiver` decorators include `dispatch_uid='...'`.

**Predict:**
What would happen if `dispatch_uid` were removed and the handler module were imported twice (e.g., once via `apps.py` ready() and once via a test import)?

**Verify the answer conceptually** by reading Django's signal connection code (documentation is sufficient — you do not need to run this).

**Strong answer**: explains that without `dispatch_uid`, Django connects a new receiver entry each time `connect()` is called; importing twice registers twice; the handler runs twice per signal fire; this causes grade calculations to run twice, inserting duplicate records or causing `IntegrityError` on unique constraints.
