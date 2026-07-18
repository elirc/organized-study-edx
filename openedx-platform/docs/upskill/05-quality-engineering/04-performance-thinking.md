# Performance Thinking

Measure first.

## Performance domains in this repo

| Domain | Likely hotspot | Evidence |
| --- | --- | --- |
| Request aggregation | course home, learner home | `outline/views.py:192-260`, `learner_home/views.py:88-239` |
| DB query count | enrollments, notifications | `learner_home/views.py:103-123`, `notifications/views.py:125-143` |
| Content graph reads | progress and outline | `progress/views.py:229-248`, `outline/views.py:255-260` |
| Async batch work | notifications | `notifications/tasks.py:129-243` |
| Legacy frontend bundle/test complexity | JS build/test matrix | `package.json:16-38`, `.github/workflows/js-tests.yml:35-73` |

## Things to look for

- N+1 queries in dashboard aggregation.
- Serial helper calls that could be grouped.
- Broad queryset updates without indexes.
- Repeated modulestore access on learner requests.
- Heavy notification side effects in one task.

## How to investigate

- Start with targeted pytest or API tests plus query-count tooling where available.
- Add timing logs around helper groups, not every line.
- Compare CI/runtime guidance to local observations before chasing phantom perf bugs.
