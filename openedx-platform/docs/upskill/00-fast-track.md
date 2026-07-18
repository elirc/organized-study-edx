# Fast Track

This is a weekend-sized path for getting oriented fast without pretending you can master `openedx-platform` in two days.

## Goal

By the end of this fast track you should be able to:

1. Name the major runtimes in the repo.
2. Trace one LMS API flow and one legacy frontend flow.
3. Run at least one targeted check locally or know exactly why you cannot yet.
4. Propose one safe contribution shaped like existing code.

## Install, run, test

The repo itself documents test and asset commands more clearly than full local app bootstrapping. The commands below are grounded in `package.json:4-38`, `Makefile:1-35`, `.github/workflows/unit-tests.yml:72-125`, and `docs/concepts/testing/testing.rst:98-139`.

Verified or attempted here:

- `git status --short`
- `python -m pytest openedx/features/course_bookmarks/tests/test_course_bookmarks.py -q --ds=lms.envs.test`
- `python -m pytest lms/djangoapps/course_home_api/tests/test_tasks.py -q --ds=lms.envs.test`
- `python -m pytest openedx/core/djangoapps/zendesk_proxy/tests/test_v1_views.py -q --ds=lms.envs.test`

Observed result:

- All three pytest commands failed before collection because `kombu` was missing while importing `cms/__init__.py` through `conftest.py`.

Useful commands:

```bash
# Inferred from CI and docs.
make test-requirements
npm ci

# Inferred asset build commands.
npm run build-dev
npm run test-jest
npm run test-karma

# Targeted Python tests.
pytest path/to/test.py --ds=lms.envs.test
pytest path/to/test.py --ds=cms.envs.test
```

## Two end-to-end flows

### Flow 1: Course home outline data for the learning experience

Open these files first:

- `lms/urls.py:1013-1017`
- `lms/djangoapps/course_home_api/urls.py:44-85`
- `lms/djangoapps/course_home_api/outline/views.py:86-260`
- `lms/djangoapps/course_home_api/tasks.py:22-62`

What to notice:

- The LMS root URL map mounts a BFF at `api/course_home/`.
- The BFF explicitly warns that it is not a stable public API.
- `OutlineTabView` mixes authentication, access checks, course overview reads, enrollment checks, dates aggregation, and tool assembly.
- A Celery task emits course progress analytics separately from the request path.

### Flow 2: Bookmark button from legacy JS to server-rendered page

Open these files first:

- `openedx/features/course_bookmarks/plugins.py:14-53`
- `openedx/features/course_bookmarks/views/course_bookmarks.py:26-87`
- `openedx/features/course_bookmarks/static/course_bookmarks/js/views/bookmark_button.js:12-120`
- `openedx/features/course_bookmarks/static/course_bookmarks/js/models/bookmark.js:15-34`
- `openedx/features/course_bookmarks/static/course_bookmarks/js/spec/bookmark_button_view_spec.js:50-161`

What to notice:

- The server decides whether the tool is visible by enrollment or permission.
- The page is Django-rendered, but the interaction is Backbone + jQuery.
- The client constructs LMS jump URLs and conditionally passes `jumpToId`.
- The JS test style is legacy Jasmine/Karma, not React Testing Library.

## First 10 files to open

1. `README.rst` because it states this repo is the monolith at the center of Open edX.
2. `lms/urls.py` because it is the best high-level LMS surface map.
3. `cms/urls.py` because Studio and LMS have different responsibilities.
4. `docs/decisions/0005-studio-lms-subdomain-boundaries.rst` because it explains that split.
5. `docs/decisions/0011-limit-modulestore-use-in-lms.rst` because it explains an important architectural restraint.
6. `package.json` because legacy JS build and test commands still matter.
7. `pyproject.toml` because it reveals Python packaging and XBlock entry points.
8. `lms/djangoapps/course_home_api/urls.py` because it is a tractable modern-ish API surface.
9. `openedx/core/djangoapps/enrollments/views.py` because it shows DRF, permissions, throttling, and legacy constraints.
10. `docs/concepts/testing/testing.rst` because local testing ergonomics matter immediately.

## One small safe change to attempt

Candidate: add a short clarifying docstring or comment in a small test helper after confirming maintainers accept that style.

Safer code-shaped alternative:

- Add one extra JS spec around bookmark error handling in `openedx/features/course_bookmarks/static/course_bookmarks/js/spec/bookmark_button_view_spec.js`.

Why this is safe:

- It follows an existing pattern.
- It is isolated to tests.
- It teaches the legacy frontend harness without changing production behavior.

## One check to run

```bash
# Inferred from existing docs. Expect dependency setup first.
pytest openedx/features/course_bookmarks/tests/test_course_bookmarks.py -q --ds=lms.envs.test
```

If it fails during import like it did here, your next action is not "debug bookmarks." It is "fix environment parity with test requirements."

## Teach-back exercise

Explain out loud, in your own words:

1. Why `course_home_api` calls itself a BFF and warns against external stability.
2. Why the bookmark UI is not "just frontend code" even though the click handler lives in JavaScript.
3. Why a missing Python dependency can block every targeted pytest run, even when the test file seems unrelated.

## What this fast path does not cover

- Studio authoring flows.
- XBlock runtime internals.
- Migrations and schema evolution.
- Notification digests and scheduled work.
- Production deployment and Tutor/Devstack specifics.

## Verification Notes

- Inspected `README.rst`, `package.json`, `pyproject.toml`, `Makefile`, `tox.ini`, LMS URLs, course-home views, learner-home views, enrollments, bookmarks, notifications, Zendesk proxy, and CI workflows.
- Attempted three targeted pytest commands; all failed due missing `kombu`.
- Did not run full LMS or CMS locally.
