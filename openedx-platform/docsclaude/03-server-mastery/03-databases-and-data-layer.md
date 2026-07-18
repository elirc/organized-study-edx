# Databases and the Data Layer

Official reference: [Django ORM](https://docs.djangoproject.com/en/4.2/topics/db/) | [MongoDB PyMongo](https://pymongo.readthedocs.io/)

## Two Databases, Two Mental Models

The platform stores data in two fundamentally different database systems:

**MySQL** — the relational database. Stores: user accounts, enrollments, grades, certificates, roles, instructor tasks, course overviews, and all metadata. Django ORM translates model operations to SQL. ACID transactions are available. Schema is enforced.

**MongoDB** — the document database. Stores: course content (the actual OLX XML for course units, problems, videos). Accessed via the `modulestore` abstraction layer, NOT via the Django ORM. No SQL. No foreign key constraints. Schema is flexible — a `ProblemBlock` document can have fields that `HtmlBlock` does not.

The critical rule: **do not confuse the two**. A `CourseKey` identifies a course in both systems, but querying enrollments (MySQL) and querying course structure (MongoDB) are completely different operations with different performance characteristics and different failure modes.

## The Modulestore

The modulestore is the abstraction layer over MongoDB that manages course content. It is accessed via:

```python
# From any file that needs course content
from xmodule.modulestore.django import modulestore

store = modulestore()
course = store.get_course(course_key)  # Loads the course structure from MongoDB
```

The modulestore has two backends:
- **Split Modulestore** — the current production backend. Stores drafts and published versions separately. Every publish creates a new version. Supports course snapshots.
- **Old Mongo Modulestore** — the legacy backend. Some courses still run on this. The ADR [docs/decisions/0011-limit-modulestore-use-in-lms.rst](docs/decisions/0011-limit-modulestore-use-in-lms.rst) describes the plan to reduce LMS dependency on the modulestore.

The important implication: course content is NOT in MySQL. `CourseOverview` in MySQL is a denormalized cache of course metadata (display name, start date, end date) — it is populated from the modulestore and updated when courses are published. If `CourseOverview` is stale or missing, you get `CourseOverview.DoesNotExist` where you expect course data.

## `select_for_update()` and Locking

When two requests try to modify the same enrollment simultaneously, one must wait. The correct pattern:

```python
# Illustrative — not from the repo
with transaction.atomic():
    enrollment = CourseEnrollment.objects.select_for_update().get(
        user=user, course_id=course_key
    )
    enrollment.mode = new_mode
    enrollment.save()
```

`select_for_update()` issues `SELECT ... FOR UPDATE`, which acquires a row-level lock. Any other transaction trying to lock the same row will wait until this transaction commits or rolls back.

Without this, two requests can read the same enrollment simultaneously, each decide to upgrade the mode, and both write — with the second write silently overwriting the first. The result is a race condition that is hard to reproduce in development but frequent at production scale.

In [common/djangoapps/student/models/course_enrollment.py](common/djangoapps/student/models/course_enrollment.py), look for uses of `select_for_update()` in the enrollment update methods. The absence of it in some paths is a known fragility.

## Transactions: `atomic()` and `outer_atomic()`

Django's `transaction.atomic()` creates a savepoint if already inside a transaction, or starts a new transaction if not. This is the standard way to compose atomic operations.

The codebase also uses `outer_atomic()` from [common/djangoapps/util/db.py](common/djangoapps/util/db.py). This is a custom context manager that ensures the operation runs in an outermost transaction (not a savepoint). It is used for operations that must not be rolled back if an outer transaction is rolled back.

```python
# From lms/djangoapps/courseware/views/views.py (approximately)
from common.djangoapps.util.db import outer_atomic

with outer_atomic():
    enrollment = CourseEnrollment.enroll(user, course_key)
    # This runs in a top-level transaction, not a savepoint
```

The distinction matters in tests: `TestCase` wraps each test in a transaction that rolls back. `outer_atomic()` inside a test may behave differently than in production because there is no "outer" transaction in production, but there is one in `TestCase`. This is one reason why `TransactionTestCase` exists.

## Indexes and Query Plans

MySQL indexes dramatically affect query performance. In the course enrollment model, look for:

```python
# From common/djangoapps/student/models/course_enrollment.py (approximately)
class Meta:
    unique_together = (('user', 'course_id'),)
    indexes = [
        models.Index(fields=['course_id', 'is_active', 'mode'], name='enrollment_course_is_active_mode'),
    ]
```

The composite index `(course_id, is_active, mode)` makes the common query "all active verified enrollments in course X" efficient. Without it, MySQL would scan all enrollments in the course to filter by `is_active` and `mode`.

To inspect a query plan, use `EXPLAIN` in MySQL:

```sql
EXPLAIN SELECT * FROM student_courseenrollment
WHERE course_id = 'course-v1:edX+DemoX+2024'
  AND is_active = 1
  AND mode = 'verified';
```

If `EXPLAIN` shows `type: ALL` (full table scan) or `rows: 1000000`, the query needs an index.

## The N+1 in CourseOverview

`CourseOverview` is a denormalized MySQL table. When the enrollment list view loads 10 enrollments:

```python
# Illustrative — not from the repo
enrollments = CourseEnrollment.objects.filter(user=user, is_active=True)
for e in enrollments:
    print(e.course_overview.display_name)  # One query per enrollment
```

Fix:

```python
# Illustrative — not from the repo
enrollments = CourseEnrollment.objects.filter(
    user=user, is_active=True
).select_related('course_overview')
```

`select_related('course_overview')` issues a SQL JOIN, loading course overview data in the same query. The method `enrollments_for_user_with_overviews_preload` in [common/djangoapps/student/models/course_enrollment.py](common/djangoapps/student/models/course_enrollment.py) at approximately line 957 does this correctly.

## Caching Layers

The platform uses two cache backends:

**Memcached / Redis** — configured in `CACHES` in settings. Used for:
- Django session storage
- `TieredCache` from `edx-django-utils` — two-level cache (request-level dict + Memcached)
- `RequestCache` — per-request in-memory cache that resets between requests

**Django's `cache` module** — accessed via `from django.core.cache import cache`. Returns the default configured backend.

`TieredCache` in [common/djangoapps/student/models/course_enrollment.py](common/djangoapps/student/models/course_enrollment.py) is used for `CourseEnrollment` lookups — the enrollment status is cached per request to avoid repeated DB queries when the enrollment is checked multiple times in one request (e.g., in middleware, view, and template).

> **Senior aside:** *Two-level caching (request-level + shared cache) is the correct pattern for data that is frequently read within a request but relatively stable. The risk is stale data: if enrollment changes during a request, the request-level cache will serve the old status for the rest of that request. This is acceptable for read-heavy operations but dangerous for write paths that depend on freshly-read enrollment state.*

## Pitfall Checklist

- Accessing `enrollment.course_overview` without `select_related` or a prior `prefetch_related` issues a new database query every time. In a loop, this is N+1.
- `transaction.atomic()` does not disable autocommit outside the block — it only applies to the code inside the `with` block. Code outside runs with autocommit (one transaction per statement).
- MongoDB operations in the modulestore are NOT included in Django's database transaction. If a MySQL transaction rolls back, a MongoDB write that happened during that transaction does NOT roll back.
- `select_for_update()` requires being inside a transaction. Using it outside a transaction is a no-op on some databases and an error on others.
- The read replica (via `use_read_replica_if_available`) may lag behind the primary by seconds. Writing to primary and immediately reading from replica may return stale data.
- `CourseOverview` is a cache of course data. It can be stale if course updates in the modulestore have not been published to `CourseOverview`. Always use `CourseOverview.get_from_id(course_key)` which handles refresh, not direct `.objects.get()` which uses the cached value.
- Django migrations are applied to MySQL only. There are no MongoDB migrations — schema changes to course content documents are handled by the XBlock field system (fields with defaults).

## Drills

1. Open [common/djangoapps/student/models/course_enrollment.py](common/djangoapps/student/models/course_enrollment.py) and find the model's `Meta` class. List all indexes defined. For each index, write the SQL query it optimizes.

2. Find a view in the LMS that queries both a MySQL table and the modulestore (MongoDB) in the same request. What happens if the modulestore is unavailable? Does the view degrade gracefully or fail completely?

3. Open [lms/djangoapps/grades/models.py](lms/djangoapps/grades/models.py). Find `PersistentSubsectionGrade`. Read the `bulk_create_or_update` method (approximately line 228). What transaction pattern does it use? What happens if the `bulk_create` fails with an `IntegrityError`?

4. Find a usage of `TieredCache` or `RequestCache` in the enrollment system. What is the cache key? What is the TTL? What happens if the cached data is stale?

5. Open [lms/djangoapps/courseware/courses.py](lms/djangoapps/courseware/courses.py) and find `get_course_with_access`. Does it query the modulestore or `CourseOverview`? What happens if the course exists in the modulestore but `CourseOverview` has not been updated yet?
