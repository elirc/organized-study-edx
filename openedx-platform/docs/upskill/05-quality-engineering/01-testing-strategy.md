# Testing Strategy

## Test layers in this repo

| Layer | What belongs there | Examples |
| --- | --- | --- |
| Python unit/integration | domain helpers, views, models, tasks | `enrollments/tests/test_views.py`, `notifications/tests/test_views.py`, `course_home_api/tests/test_tasks.py` |
| JS unit | legacy view/model behavior | `course_bookmarks/.../spec/bookmark_button_view_spec.js` |
| Factory/setup helpers | repeated domain setup | `student/tests/factories.py`, `xmodule/modulestore/tests/factories.py` |
| CI shard validation | test inventory correctness | `.github/workflows/unit-tests.yml:179-220` |

## What not to test

- Every field combination in giant aggregation payloads if helper-level coverage already exists.
- Framework behavior Django/DRF already guarantees unless you are depending on a custom twist.

## Repo habits to learn

- Use factories to encode shared invariants.
- Use targeted pytest paths and `--ds=` to match the right runtime.
- Keep JS tests in the matching legacy harness for the code you changed.
