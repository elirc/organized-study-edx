# Security Checklist

## Repo-specific checklist before merge

- Authorization: Does every user-scoped query filter by `request.user` or an equivalent policy helper?
- IDOR: If an identifier for another user can be supplied, is there a role/ownership check like `progress/views.py:173-188`?
- Anti-enumeration: If existence is sensitive, should unauthorized access return `404` like `enrollments/views.py:213-221`?
- Input validation: Are required payload fields handled explicitly like `zendesk_proxy/v1/views.py:75-80`?
- Secrets: Are tokens only read from settings like `zendesk_proxy/utils.py:22-26`?
- SSRF/outbound risk: Does the code call only configured hosts rather than request-supplied URLs?
- XSS: If raw HTML is passed through, do you understand its source and sanitization story?
- CSRF: For session-authenticated mutation flows, is CSRF handled or intentionally cross-domain-enabled?
- Rate limiting: Is abuse-prone traffic throttled, like Zendesk proxy and enrollments?
- Bulk updates: Could a broad filter mark or mutate another user's data?

## Real risk anchors

- Cross-user enrollment read risk: `enrollments/views.py:213-221`
- Cross-user notification mutation risk if filters changed: `notifications/views.py:215-231`
- External proxy trust boundary: `zendesk_proxy/v1/views.py:67-74`
- Inactive-user authentication nuance: multiple views listed in `01-codebase-cartography/05-key-flows.md`
