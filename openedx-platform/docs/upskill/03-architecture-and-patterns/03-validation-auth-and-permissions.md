# Validation, Auth, And Permissions

## Validation layers

| Layer | Example |
| --- | --- |
| URL/path shape | `enrollments/urls.py:19-36` |
| Request parsing | `zendesk_proxy/v1/views.py:37` |
| Serializer output contract | `enrollments/serializers.py:34-139` |
| Domain access helper | `outline/views.py:201-208` |
| Background content validation | `notifications/tasks.py:246-254` |

## Authentication map

- Course home outline: `outline/views.py:184-188`
- Learner home: `learner_home/views.py:444-450`
- Notifications: `notifications/permissions.py:20-25`
- Enrollments: `enrollments/views.py:183-188`
- Zendesk proxy: `zendesk_proxy/v1/views.py:38-42`

Pattern to learn:

- This repo often allows inactive users for specific endpoints by using `SessionAuthenticationAllowInactiveUser` and `BearerAuthenticationAllowInactiveUser`.

## Authorization map

- Course access: `outline/views.py:201-208`
- Bookmark tool enablement: `course_bookmarks/plugins.py:26-32`
- Enrollment anti-enumeration guard: `enrollments/views.py:213-221`
- Progress access to another learner: `progress/views.py:173-188`
- Notification query scoping by `request.user`: `notifications/views.py:84-95`, `216-231`

## What a junior might miss

- Queryset filters can be the real authorization boundary.
- Returning 404 instead of 403 can be a deliberate privacy defense.
- Staff/coach/masquerade paths are separate authorization contexts.

## What a senior checks

- Can a user ask for another user's data by tweaking identifiers?
- Does every bulk update filter by the authenticated user?
- Does a feature rely on UI hiding instead of server enforcement?
