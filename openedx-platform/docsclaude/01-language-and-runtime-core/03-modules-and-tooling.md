# Modules, Packages, and Tooling

Official references: [Python import system](https://docs.python.org/3/reference/import.html) | [pyproject.toml spec](https://packaging.python.org/en/latest/specifications/pyproject-toml/)

Understanding the import system and build tooling is not optional in this codebase. The entry point mechanism that registers XBlock types, the plugin system that discovers Django apps, and the import-linter contracts that enforce architectural boundaries all depend on Python's import machinery. If you do not understand how imports work, you cannot debug ImportError, circular import, or misconfigured plugin failures.

## How Python Finds Modules

When Python executes `import foo`, it searches `sys.path` in order:

1. The directory of the current script (or `''` for the REPL).
2. `PYTHONPATH` directories.
3. Installation directories (site-packages).

In this project, the top-level directories `lms/`, `cms/`, `openedx/`, `common/`, and `xmodule/` are all importable because the project installs itself with `pip install -e .` (editable install), which adds the project root to `sys.path`. That is why `from lms.djangoapps.courseware.access import has_access` works without any relative import gymnastics.

The `[tool.setuptools] packages = ["cms", "common", "lms", "openedx", "xmodule"]` in [pyproject.toml](pyproject.toml) tells setuptools which top-level packages to include in the distribution.

## Import Time vs. Runtime

Python executes module-level code when a module is imported. This is significant:

- Django model definitions run at import time — when Django imports your app's `models.py`, all `class MyModel(models.Model)` definitions execute, registering the model with the ORM.
- Signal receivers decorated with `@receiver` register at import time — but only if the module containing them is imported. This is why Django apps have an `apps.py` with a `ready()` method that imports signal handlers.

```python
# Illustrative — not from the repo
# In myapp/apps.py
class MyAppConfig(AppConfig):
    def ready(self):
        import myapp.signals.handlers  # noqa: F401 — import for side effect only
```

Look at [lms/djangoapps/grades/apps.py](lms/djangoapps/grades/apps.py) — you will find the `ready()` method importing the grades signal handlers. Without this, grades would not recalculate after problem submissions.

## Circular Imports and the Deferred Import Pattern

Large Django apps frequently need to import from each other in ways that create import cycles. The standard fix is to defer the import to inside a function:

```python
# Illustrative — not from the repo
def get_course_grade(user, course_key):
    from lms.djangoapps.grades.course_grade_factory import CourseGradeFactory  # deferred
    return CourseGradeFactory().read(user, course_key=course_key)
```

You will see this pattern throughout [lms/djangoapps/grades/api.py](lms/djangoapps/grades/api.py):

```python
# From lms/djangoapps/grades/api.py (approximately lines 40-45)
def graded_subsections_for_course_id(course_id):
    from lms.djangoapps.grades.context import graded_subsections_for_course
    return graded_subsections_for_course(...)
```

The comment in [lms/djangoapps/grades/api.py](lms/djangoapps/grades/api.py) does not explain why this import is deferred — but the reason is that grades, courseware, and course_blocks form an import triangle. Deferring the import to function call time breaks the cycle.

> **Senior aside:** *Deferred imports are a code smell for architectural coupling that has not been resolved. Each one in this codebase represents a place where two modules depend on each other in ways the authors did not want to acknowledge at design time. The import-linter contracts in [pyproject.toml](pyproject.toml) are the attempt to prevent new cycles from forming.*

## Reading `pyproject.toml` Like a Senior

The [pyproject.toml](pyproject.toml) file is the authoritative source for what this project is and how it is built. The most important sections:

**`[project.entry-points."xblock.v1"]`** — This is how XBlock types are registered. When XBlock encounters a block type string (e.g., `"problem"`), it looks up the entry point to find `xmodule.capa_block:ProblemBlock`. The `stevedore` library discovers these at runtime. If you add a new XBlock type without adding an entry point here, it cannot be instantiated.

**`[project.entry-points."lms.djangoapp"]` and `[project.entry-points."cms.djangoapp"]`** — This is how optional Django apps are registered. The `edx-django-utils` plugin system reads these entry points and automatically installs the apps into `INSTALLED_APPS`. This is why some apps appear in the running system without being explicitly listed in the settings file.

**`[[tool.importlinter.contracts]]`** — These are enforced at CI time by `import-linter`. The `"lms and cms are independent"` contract prevents LMS apps from importing CMS internals, and vice versa. The `ignore_imports` list is the debt register: every entry is a known violation that has not been fixed. Reading this list tells you which boundaries are most porous.

**`[tool.pytest.ini_options]`** — Key flags:
- `--nomigrations` — tests run without applying migrations, using the model's `Meta` to create the schema directly. Faster, but means you cannot test migration code with this runner.
- `--reuse-db` — reuses the test database between runs if the schema has not changed. Makes repeated test runs faster.
- `DJANGO_SETTINGS_MODULE = "lms.envs.test"` — tests use LMS test settings, not CMS. CMS tests override this.

## The Requirements Files

This project uses a layered requirements structure under `requirements/edx/`:

- `kernel.in` — production dependencies the platform cannot run without.
- `bundled.in` — additional production dependencies.
- `testing.in` — test-only dependencies (pytest, factory-boy, freezegun, etc.).
- `*.txt` — the compiled, pinned versions generated by `pip-compile`.

The `requirements/constraints.txt` file pins upper bounds and known-bad versions. When a dependency upgrade breaks something, the constraint goes here with a comment explaining why.

The `.txt` files are what actually gets installed — they have exact versions with hashes for reproducibility. The `.in` files are the human-maintained source that gets compiled to `.txt` by `make upgrade`.

## Ruff: The Linter

Ruff replaces flake8, pylint (partially), and isort. The configuration is in `[tool.ruff]` in [pyproject.toml](pyproject.toml). Key settings:

- `line-length = 120` — longer than PEP 8's 79 character recommendation.
- `exclude = ["migrations", ...]` — migration files are excluded from linting because Django generates them.
- `ignore = ["E501", ...]` — line-too-long errors are silenced because pylint handles that separately.

Running `ruff check .` from the repo root will check all Python files. `ruff check --fix .` applies auto-fixable suggestions. This is faster than flake8 and should be part of your pre-commit workflow.

## Pitfall Checklist

- `from .models import MyModel` (relative import) only works inside a package (directory with `__init__.py`). Using it in a script that is run directly (not imported) raises `ImportError`.
- Modifying `sys.path` at runtime is fragile. If you see it done in this codebase (e.g., in management commands), treat it as technical debt.
- Import order matters for side effects. If `apps.py`'s `ready()` method imports signal handlers before the models they reference are fully loaded, you get `AppRegistryNotReady`.
- `__all__` controls what `from module import *` exports, but does not prevent direct imports of non-listed names. It is a convention, not enforcement.
- Entry points in `pyproject.toml` are cached by the environment. Adding a new entry point requires reinstalling the package (`pip install -e .` again) for it to take effect.
- `--nomigrations` in pytest means that fields added to models will be present in the test schema, but the migration that adds them may not work correctly in production. Always run migrations against a real database to verify them.
- `import-linter` only runs in CI by default. Local development does not check import contracts unless you run `lint-imports` explicitly.
- Circular imports caught at import time produce `ImportError: cannot import name 'X' from partially initialized module`. Circular imports that manifest at function call time produce `NameError` or return the wrong thing silently. The latter is harder to catch.

## Drills

1. Open [lms/djangoapps/grades/apps.py](lms/djangoapps/grades/apps.py). Find the `ready()` method. Which signal handler modules does it import? Why can't those imports be at the top of the file instead?

2. Open [pyproject.toml](pyproject.toml). Count the number of entries in the `ignore_imports` list under the "lms and cms are independent" contract. For any three entries, read the comment and explain: what real architectural problem does each entry represent?

3. Find a deferred import (import inside a function body) in [lms/djangoapps/courseware/courses.py](lms/djangoapps/courseware/courses.py) or [lms/djangoapps/grades/api.py](lms/djangoapps/grades/api.py). Trace why the import is deferred — what circular dependency does it break?

4. Read `requirements/edx/kernel.in` and find three dependencies you did not know were here. For each, find where it is used in the codebase (`rg 'import dependency_name'` or search in your IDE).

5. Run `python -c "import lms.djangoapps.grades.tasks"` from the repo root (with the virtual environment active). Does it succeed? What gets executed at import time? What does NOT get executed?
