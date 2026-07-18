# Risk Register

| Risk | Evidence | File anchors | Impact | Likelihood | Suggested test | Suggested fix | Confidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Course-home view orchestration is too dense | Many responsibilities in one `get` | `lms/djangoapps/course_home_api/outline/views.py:192-260` | correctness/perf/debuggability | Medium | contract + perf tests | extract helper seams | High |
| Learner-home aggregation may hide serial work | many helper calls and enrichment passes | `lms/djangoapps/learner_home/views.py:88-239` | latency | Medium | query-count/timing tests | instrument and batch | Medium |
| Notification retries may duplicate side effects | one task mixes row create, email, push, events | `openedx/core/djangoapps/notifications/tasks.py:156-243` | duplicate sends or partial inconsistency | Medium | retry/idempotency tests | clearer dedupe and replay strategy | High |
| Unauthorized scope bug could leak notification data | security boundary is queryset filter | `openedx/core/djangoapps/notifications/views.py:77-95`, `215-231` | privacy incident | Low-Medium | authz regression tests | preserve user scoping | High |
| Enrollment endpoint contract/security could regress | anti-enumeration 404 is subtle | `openedx/core/djangoapps/enrollments/views.py:213-221` | privacy leak | Medium | explicit authz test | document and test rule | High |
| External support proxy depends on config correctness | returns 503/500 based on settings or remote failure | `openedx/core/djangoapps/zendesk_proxy/utils.py:64-113` | support outage | Medium | config-missing and remote-failure tests | stronger monitoring and docs | High |
| Local test setup confusion slows contributors | missing `kombu` blocked collection | `conftest.py` import path via observed failure | onboarding friction | High | environment smoke doc | improve setup guidance | High |
