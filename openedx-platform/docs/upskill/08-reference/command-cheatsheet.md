# Command Cheatsheet

| Command | Purpose | Status |
| --- | --- | --- |
| `git status --short` | check worktree | Verified |
| `make docs` | build repo docs | Inferred from `Makefile:25-27` |
| `make test-requirements` | install Python test deps | Inferred from CI |
| `npm ci` | install JS deps | Inferred from CI |
| `npm run build-dev` | build dev assets | Inferred from `package.json:4-15` |
| `npm run test-jest` | run Jest tests | Inferred from `package.json:16-18` |
| `npm run test-karma` | run legacy JS tests | Inferred from `package.json:18-27` |
| `pytest path/to/test.py --ds=lms.envs.test` | run LMS-scoped Python test | Inferred from docs |
| `pytest path/to/test.py --ds=cms.envs.test` | run CMS-scoped Python test | Inferred from docs |
| `python manage.py lms generate_swagger ...` | generate API schema | Inferred from `Makefile:28-31` |

Attempted but failed locally:

- `python -m pytest openedx/features/course_bookmarks/tests/test_course_bookmarks.py -q --ds=lms.envs.test`
- `python -m pytest lms/djangoapps/course_home_api/tests/test_tasks.py -q --ds=lms.envs.test`
- `python -m pytest openedx/core/djangoapps/zendesk_proxy/tests/test_v1_views.py -q --ds=lms.envs.test`
