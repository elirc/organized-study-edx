# Data Model And Persistence

## Key entities

| Entity | Purpose | Evidence |
| --- | --- | --- |
| `CourseOverview` | Relational cache of course metadata | `course_overviews/models.py:44-67` |
| `CourseEnrollment` | User-course relationship with active state and mode | `course_enrollment.py:132-188` |
| `Notification` | Per-user notification row with channel state | `notifications/models.py:39-80` |
| `NotificationPreference` | Per-user per-type channel configuration | `notifications/models.py:83-177` |
| `DigestSchedule` | Deduped scheduling record for daily/weekly digests | `notifications/models.py:180-205` |

## Relationships and indexes

- `Notification.user` is a FK to the auth user model: `notifications/models.py:45`
- Notification email buffering has a composite index: `notifications/models.py:64-70`
- Notification preferences enforce uniqueness on `(user, app, type)`: `notifications/models.py:93-105`
- `CourseOverview.id` is a `CourseKeyField` primary key: `course_overviews/models.py:71-73`

## Consistency expectations

- `CourseEnrollmentFactory` expects a `CourseOverview` to exist or creates one for tests: `student/tests/factories.py:167-192`
- Enrollment serializers depend on `course_overview` being present: `enrollments/serializers.py:79-88`
- Notification task dedupe is split between row flags and `DigestSchedule`: `notifications/models.py:188-193`

## Safe schema change guidance

1. Find every read path before changing a model.
2. Check serializers, views, tasks, factories, and migrations.
3. Prefer additive migrations before destructive changes.
4. Add or update tests that prove old and new state handling.
5. Plan rollback for data shape changes used by async jobs.

## What juniors usually miss

- Cached relational models can be source-of-truth for many read paths even if another deeper system also exists.
- Test factories often reveal hidden persistence assumptions.
