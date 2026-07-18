# Trace Tables

## UI to API Trace: Bookmark Toggle

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| Click event | `bookmark_button.js:32-41` | DOM event | frontend view | choose add/remove branch | double-click race |
| POST body | `bookmark_button.js:46-50` | `usage_id=<id>` | frontend view | AJAX payload | wrong usage id |
| Fragment context | `course_bookmarks.py:76-83` | API URL + language + course | Django view | inject into inline JS | stale context |

## Persistence Trace: Enrollment Serializer

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| Enrollment row | `course_enrollment.py` | model instance | persistence | active/mode/course relation | stale overview |
| Serializer | `enrollments/serializers.py:79-88` | nested JSON | transport | attach `course_details` | expensive nested access |

## Auth Trace: Progress For Another Student

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| Student id param | `progress/views.py:156-163` | string/int | transport | parse to int | bad input |
| Access check | `progress/views.py:173-183` | bool | authz | staff/coach gate | privacy leak |
| User fetch | `progress/views.py:185-188` | user instance | persistence | load target student | existence leak |

## Error Trace: Missing Zendesk Config

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| Config read | `zendesk_proxy/utils.py:64-66` | settings values | integration layer | detect unavailable config | noisy fallback |
| Return status | `utils.py:66` | `503` | integration layer | translate config issue | caller ambiguity |
