# Verification Log

Date: 2026-05-18
Timezone: America/Los_Angeles

## Commands run

- `git status --short`
- `Get-ChildItem -Name`
- multiple `rg --files` and `rg -n` inventory commands
- targeted file reads for README, manifests, ADRs, URLs, views, models, tests, and workflows
- `python -m pytest openedx/features/course_bookmarks/tests/test_course_bookmarks.py -q --ds=lms.envs.test`
- `python -m pytest lms/djangoapps/course_home_api/tests/test_tasks.py -q --ds=lms.envs.test`
- `python -m pytest openedx/core/djangoapps/zendesk_proxy/tests/test_v1_views.py -q --ds=lms.envs.test`

## Results

- Inventory and file inspection succeeded.
- All three pytest commands failed before test collection with:
  `ModuleNotFoundError: No module named 'kombu'`
- Failure chain observed:
  `conftest.py` -> `cms.conftest` -> `cms/__init__.py` -> missing dependency.

## Files inspected closely

- `README.rst`
- `package.json`
- `pyproject.toml`
- `Makefile`
- `tox.ini`
- `docs/decisions/0005-studio-lms-subdomain-boundaries.rst`
- `docs/decisions/0011-limit-modulestore-use-in-lms.rst`
- `docs/decisions/0016-add-notifications-app.rst`
- `lms/urls.py`
- `lms/djangoapps/course_home_api/urls.py`
- `lms/djangoapps/course_home_api/outline/views.py`
- `lms/djangoapps/course_home_api/progress/views.py`
- `lms/djangoapps/course_home_api/tasks.py`
- `lms/djangoapps/learner_home/views.py`
- `openedx/core/djangoapps/enrollments/{urls,views,serializers,permissions}.py`
- `openedx/core/djangoapps/notifications/{permissions,urls,views,models,tasks}.py`
- `openedx/core/djangoapps/zendesk_proxy/{urls,utils,v1/views.py}`
- `openedx/features/course_bookmarks/{plugins,urls,views/...}.py`
- bookmark JS files and specs
- `.github/workflows/{unit-tests,js-tests}.yml`
- `docs/concepts/testing/testing.rst`

## Uncertainties

- Full local LMS/CMS boot was not verified.
- Some feature-specific tests were identified by file presence but not executed.
- Course-home outline test internals were not deeply read beyond task coverage and view code.

## Areas intentionally not covered deeply

- Full Studio/content authoring flow internals
- XBlock runtime internals beyond test factories and entry points
- Deployment via Tutor/Devstack outside commands documented in this repo
