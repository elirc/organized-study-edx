# Models and Managers: The Django ORM in Practice

Official reference: [Django models](https://docs.djangoproject.com/en/4.2/topics/db/models/) | [QuerySets](https://docs.djangoproject.com/en/4.2/ref/models/querysets/)

## What the ORM Actually Does

Django's ORM translates Python method calls into SQL. The key insight is that QuerySets are **lazy**: they do not hit the database until you force evaluation by iterating, calling `list()`, or calling aggregation methods. This laziness is a double-edged sword — it allows query composition, but it also makes it easy to trigger unintended database queries in unexpected places.

```python
# Illustrative — not from the repo
# This does NOT hit the database:
enrollments = CourseEnrollment.objects.filter(user=user)

# This does hit the database (forces evaluation):
for enrollment in enrollments:
    print(enrollment.course_id)
```

In [common/djangoapps/student/models/course_enrollment.py](common/djangoapps/student/models/course_enrollment.py), look for `enrollments_for_user_with_overviews_preload` around line 957. This method exists specifically to avoid the N+1 problem when displaying enrollment lists. It uses `select_related` or `prefetch_related` to load related objects in a single query.

## The `CourseEnrollment` Model

This is the most important model in the LMS. Read the class definition in [common/djangoapps/student/models/course_enrollment.py](common/djangoapps/student/models/course_enrollment.py). Key observations:

**It has a custom Manager.** The `CourseEnrollmentManager` defines methods like `is_course_full()` and `enrollments_for_user()` — business logic that lives on the manager rather than the model. This keeps the model methods focused on single-instance operations and the manager methods focused on collection operations.

**It has a custom QuerySet.** The `CourseEnrollmentQuerySet` (around line 132) defines `.active()` to filter for `is_active=True`. This pattern lets callers write `CourseEnrollment.objects.active()` instead of `CourseEnrollment.objects.filter(is_active=True)` everywhere. The `.active()` queryset method is composable — you can chain it with other filters.

**It has a `SimpleHistoryAdmin`.** The `simple_history` package creates a shadow `HistoricalCourseEnrollment` table that records every change to the model. This is the audit log. Changes to enrollment mode, activation state, and created dates are all recorded. The `HistoricalRecords()` field at the bottom of the model class is what enables this.

## Model Methods vs. Manager Methods: When to Use Each

The rule: model methods operate on a single instance; manager methods operate on collections.

- `enrollment.update_enrollment(is_active=True, mode=mode)` — model method (operates on `self`)
- `CourseEnrollment.objects.is_course_full(course)` — manager method (queries the table)
- `CourseEnrollment.enroll(user, course_key, mode)` — classmethod (creates instances, lives on the class)

The `enroll` classmethod at [common/djangoapps/student/models/course_enrollment.py:675](common/djangoapps/student/models/course_enrollment.py#L675) is technically a classmethod rather than a manager method because it does not return a QuerySet — it returns a single enrollment object. This blurs the line slightly, but the principle holds: classmethods are factories; manager methods are queries.

> **Senior aside:** *The line between "model method" and "service function" is one of the ongoing debates in Django development. This codebase has model methods that contain significant business logic (checking enrollment limits, firing signals, updating caches). Moving that logic to the `api.py` layer would make it easier to test and mock. The fact that it's in the model is historical — it was written before ADR-0002 formalized the `api.py` pattern.*

## The N+1 Problem

The N+1 problem: you query for N objects, then for each object you query for a related object. That is N+1 queries when you could do it in 2.

Example in [common/djangoapps/student/models/course_enrollment.py](common/djangoapps/student/models/course_enrollment.py):

```python
# Illustrative — not from the repo
# N+1 version:
enrollments = CourseEnrollment.objects.filter(user=user)
for enrollment in enrollments:
    print(enrollment.course_overview.display_name)  # One query per enrollment
    # course_overview is a ForeignKey — each access queries the DB

# Fixed version with prefetch:
enrollments = CourseEnrollment.objects.filter(user=user).select_related('course_overview')
for enrollment in enrollments:
    print(enrollment.course_overview.display_name)  # Already loaded — no query
```

The `enrollments_for_user_with_overviews_preload` method around line 957 does this correctly — it calls `prefetch_related_objects` to batch-load the course overviews.

Search for `prefetch_related` and `select_related` in the codebase. Each usage is a place where someone identified an N+1 problem and fixed it. The absence of these calls in a list-returning code path is a warning sign.

## `use_read_replica_if_available`

In [common/djangoapps/util/query.py](common/djangoapps/util/query.py), find `use_read_replica_if_available`. This utility function wraps a QuerySet to route it to a read replica database if one is configured in settings.

```python
# From common/djangoapps/student/models/course_enrollment.py (approximately line 44)
from common.djangoapps.util.query import use_read_replica_if_available
```

The read replica is a MySQL replica database used for read-heavy operations (reports, large queries) to avoid load on the primary database. The pattern is:

```python
# Illustrative — not from the repo
queryset = use_read_replica_if_available(CourseEnrollment.objects.filter(...))
```

The replica may be slightly behind the primary (replication lag). Code that uses the read replica for reads immediately after writes may see stale data. This is a known tradeoff in this architecture.

## TimeStampedModel and `model_utils`

Most models in this codebase inherit from `TimeStampedModel` from the `model_utils` package, which adds `created` and `modified` timestamps that update automatically. This is the audit trail for when records were created and last modified.

The `simple_history` package adds a richer audit trail — it records the complete state of the model at each change, along with who made the change, when, and from which IP address. Look for `history = HistoricalRecords()` in the model definition.

## Django Model Migrations

Migrations are in `migrations/` subdirectories of each app. The `--nomigrations` flag in the test settings skips migration application during tests, which is faster but means migration code is not tested by the normal test suite.

To test a specific migration, you need to run it against a real database with migrations enabled. This is important for data migrations (ones that modify existing data, not just schema). Before merging a data migration, run it against a production-scale snapshot of the database to check execution time.

## The `CourseKeyField`

Django model fields store data in the database as primitive types (strings, integers, etc.). The `CourseKeyField` in [opaque_keys.edx.django.models](openedx/core/djangoapps/enrollments/serializers.py) is a custom field that stores `CourseKey` objects as strings in the database but returns them as `CourseKey` objects when accessed. This is the ORM's custom field mechanism.

```python
# From common/djangoapps/student/models/course_enrollment.py (approximately)
course_id = CourseKeyField(max_length=255, db_index=True)
```

When you read `enrollment.course_id`, you get a `CourseKey` object, not a string. When you filter `CourseEnrollment.objects.filter(course_id=some_key)`, the field converts `some_key` to the string format for the SQL query. This conversion is transparent — it is why you can pass either a `CourseKey` or its string representation to most ORM filters on this field.

## Pitfall Checklist

- `QuerySet.filter()` on a ForeignKey accepts either the related object or its primary key. `filter(user=user_obj)` and `filter(user_id=user_obj.id)` are equivalent, but the latter avoids loading the user object if you only have the ID.
- `get_or_create()` returns a tuple `(instance, created)`. Forgetting to unpack and using the tuple as the model instance produces confusing `AttributeError` errors.
- `update()` bypasses `save()`, model signals, and `pre_save`/`post_save`. If you have signal handlers connected to `post_save`, they will not run if you use `update()` instead of saving instances.
- `delete()` on a QuerySet bypasses model `delete()` methods and `pre_delete`/`post_delete` signals. Same issue.
- `.values()` and `.values_list()` return dicts/tuples, not model instances. Accessing model methods on values() results raises `AttributeError`.
- `select_related` is for ForeignKey and OneToOne relationships (SQL JOIN). `prefetch_related` is for ManyToMany and reverse ForeignKey (separate query). Using `select_related` on a ManyToMany raises an error.
- QuerySets are evaluated multiple times if iterated multiple times. Cache the result with `list(queryset)` if you need to iterate twice.
- `CourseKeyField` stores the string representation. Two `CourseKey` objects that represent the same logical course in different formats (old vs. new) will NOT match when used as filter values — the string representation differs.
- `HistoricalRecords` adds a `history` manager to the model. Using `Model.history.all()` on a large table can be extremely slow — the history table may have many more rows than the main table.

## Drills

1. Open [common/djangoapps/student/models/course_enrollment.py](common/djangoapps/student/models/course_enrollment.py) and read the `CourseEnrollmentQuerySet` class. How many queryset methods does it define? For each, write one sentence explaining when you would use it instead of calling `.filter(...)` directly.

2. Find `enrollment_counts` on the `CourseEnrollmentManager`. How does it count enrollments efficiently? Does it issue one query or multiple? What SQL query would it generate?

3. In [common/djangoapps/student/models/course_enrollment.py](common/djangoapps/student/models/course_enrollment.py), find `enrollments_for_user_with_overviews_preload`. Why does it use `prefetch_related_objects` instead of chaining `.prefetch_related()` on the initial queryset? What is the performance difference?

4. Search for `use_read_replica_if_available` in the codebase. Find two callers. For each, identify: is there any code nearby that writes to the database before or after the read-replica query? If so, is there a replication-lag risk?

5. Find a model in this codebase that uses `simple_history`'s `HistoricalRecords`. Read a test that asserts on the history. What is being checked? What would a real-world scenario look like where historical records would be used in production (not just tests)?
