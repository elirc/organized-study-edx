# Interview Prep From This Repo

## Language/runtime question

Prompt: Why can a single missing Python dependency break unrelated tests?

- Junior answer: imports happen before tests run.
- Mid-level answer: `conftest.py` and package init code pull transitive dependencies at collection time.
- Senior answer: import-time execution shapes environment contracts; I would compare local env to CI install steps before debugging feature code.

## Framework question

Prompt: What is a BFF and where do you see one here?

- Junior: backend for one frontend.
- Mid-level: `course_home_api` says it is a BFF and is intentionally not stable.
- Senior: that instability warning is an architectural contract that should influence review and testing strategy.

## Debugging question

Prompt: How would you debug wrong notification counts?

- Junior: look at the endpoint.
- Mid-level: inspect list/count filters and seen vs read fields.
- Senior: verify query semantics, event timing, and whether product meaning or data bug is wrong.

## System design question

Prompt: How would you make notification delivery more reliable?

- Senior answer should mention idempotency, task-level dedupe, partial failure handling, logging, replay, and rollback.
