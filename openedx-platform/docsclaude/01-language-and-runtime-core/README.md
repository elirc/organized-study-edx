# Module 01: Language and Runtime Core

A junior with shaky Python fundamentals stays junior regardless of how many framework APIs they memorize. This module builds the mental model you need to predict Python program behavior before running it, read tracebacks without panic, and recognize the language-level traps that cause real bugs in this codebase.

The module covers Python 3.12 specifically, because that is what this repo requires (`requires-python = ">=3.12"` in [pyproject.toml](pyproject.toml)). Some features referenced here (e.g., `tomllib` in stdlib, improved error messages) are version-specific.

## Files in This Module

| File | What it teaches |
|------|----------------|
| [01-mental-model.md](01-mental-model.md) | Names, objects, scope, closures, mutable defaults — the model needed to predict behavior |
| [02-concurrency-and-io.md](02-concurrency-and-io.md) | Django's sync/async story, Celery's task model, the GIL, real concurrency patterns in this repo |
| [03-modules-and-tooling.md](03-modules-and-tooling.md) | Import system, package manager, pyproject.toml, entry points, build tooling |
| [04-type-system-essentials.md](04-type-system-essentials.md) | Type hints, runtime contracts, `isinstance` checks, the type annotation patterns in this repo |
| [05-type-system-power-tools.md](05-type-system-power-tools.md) | Protocol, TypedDict, Generic, dataclasses, `attrs`, and where each appears in production code |
| [exercises.md](exercises.md) | Predict-then-run drills with self-grading rubrics |

## Prerequisites

You should already be able to: write a Python function, use a class, read a traceback, and understand what `import` does at a surface level. This module goes below that surface.

## What Makes This Codebase Interesting for Language Study

This is a 10+ year old Python codebase that has been updated over time. It contains:

- Old-style code using `six` for Python 2/3 compatibility that was never cleaned up.
- New-style code using `dataclasses`, `attrs`, and structural subtyping.
- `from __future__ import annotations` used inconsistently across files.
- Circular imports avoided through deferred imports inside function bodies.
- The XBlock framework's own metaclass and descriptor machinery layered on top of standard Python.

None of these are pathological. They are what production code looks like. The language module prepares you to read all of them without being confused by which era of Python you are looking at.
