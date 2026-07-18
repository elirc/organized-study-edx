# Domain Glossary

| Term | Meaning here | Where it appears |
| --- | --- | --- |
| LMS | Learner-facing runtime | `lms/urls.py:97-119` |
| CMS / Studio | Authoring-facing runtime | `cms/urls.py:52-71` |
| CourseOverview | Cached relational snapshot of course metadata used for dashboards, catalog, and about pages | `openedx/core/djangoapps/content/course_overviews/models.py:44-67` |
| CourseEnrollment | Core user-to-course relationship with activation, mode, and signals | `common/djangoapps/student/models/course_enrollment.py:1-37`, `132-188` |
| Modulestore | Content storage/runtime abstraction used heavily by XBlocks and some LMS paths | `docs/decisions/0011-limit-modulestore-use-in-lms.rst:1-18` |
| XBlock | Extensible content block model and runtime plugin system | `pyproject.toml:11-52` |
| BFF | Backend-for-frontend, shaped for a specific UI rather than stable external consumers | `lms/djangoapps/course_home_api/urls.py:20-22` |
| Masquerade | Staff/coach viewing learner experience under alternate access context | `lms/djangoapps/course_home_api/outline/views.py:203-210`, `progress/views.py:165-170` |
| Course tool | UI affordance attached to course experience, like bookmarks | `openedx/features/course_bookmarks/plugins.py:14-53` |
| Notification preference | Per-user channel config for notification types | `openedx/core/djangoapps/notifications/models.py:83-177` |
| Digest schedule | Deduplication record for daily/weekly email digests | `openedx/core/djangoapps/notifications/models.py:180-205` |
| Course mode | Enrollment track such as audit or verified | `openedx/core/djangoapps/enrollments/serializers.py:57-68` |
| CCX coach | Special access role with limited learner-view permissions | `lms/djangoapps/course_home_api/progress/views.py:173-183` |

Confusing near-synonyms:

- `course_id` often means an opaque key string, not a small integer.
- `course` may mean a modulestore course block or a `CourseOverview` row depending on layer.
- `notification seen` and `notification read` are separate states in notifications.
- `public API` and `BFF` are not the same. The course-home BFF explicitly avoids a stability guarantee.
